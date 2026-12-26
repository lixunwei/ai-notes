# Linux iptables 与 nftables 使用笔记

判断一条规则写在哪里，先问两个问题：**包是发给本机、由本机发出，还是经过本机转发？执行到这条规则时，地址和端口是否已被改写？**

例如外部访问网关的 `203.0.113.1:8080`，经 DNAT 转到 `10.0.0.2:8000`。放行的是 `FORWARD` 上的 `10.0.0.2:8000`，不是 `INPUT` 上的 `8080`。下面用同一套拓扑验证。

## 1. 先确认谁在管理规则

```bash
iptables -V
sudo iptables -S
sudo ip6tables -S
sudo iptables -t nat -vnL --line-numbers
sudo nft -a list ruleset
```

| 工具 | 实际作用 |
| --- | --- |
| Netfilter | Linux 内核提供的 packet processing hooks 等基础设施 |
| iptables-legacy | 使用传统 x_tables 接口；IPv4 规则由 `ipt_do_table()` 等处理 |
| iptables-nft | 使用 iptables 语法，经兼容层操作 nf_tables；版本输出含 `(nf_tables)` |
| nft | 原生管理 nf_tables；`nft_do_chain()` 评估 expression，支持 Set、Map 和批量事务 |
| firewalld / UFW | 高层策略管理器，适合按 zone、service 或主机端口管理；实际 backend 取决于配置 |
| eBPF/XDP | 适合在驱动接收路径提前过滤流量或采集统计，不直接替代完整的 stateful firewall 和 NAT |

新建手工维护的 Linux 防火墙，优先考虑原生 nftables。已有 firewalld、UFW、Docker 或 Kubernetes 管理的机器，先查清规则归属。`iptables -S` 看不到所有原生 nft 规则，`nft list ruleset` 也不展示 legacy 规则。不要用多个工具轮流清空、重建同一套策略。

## 2. 数据包路径与规则顺序

```text
网卡接收 -> PREROUTING -> 路由判断 -> 本机: INPUT -> socket
                                  -> 转发: FORWARD -> POSTROUTING -> 网卡
本机进程 -> 初始路由 -> OUTPUT -> 必要时重新路由 -> POSTROUTING -> 网卡
```

这是常规 IP 路径，不包含 bridge、XDP、flow offload 等旁路。五个 Hook 是内核处理位置；Table 用于组织规则，不是包依次经过的五个阶段。

| iptables Table | 常用 Chain / 用途 |
| --- | --- |
| raw | PREROUTING、OUTPUT，在常规 conntrack 前设置 NOTRACK 等 |
| mangle | 五个 Hook，设置 packet mark、修改 DSCP 等 |
| nat | PREROUTING、OUTPUT 常做 DNAT，POSTROUTING 常做 SNAT；也有 INPUT |
| filter（默认） | INPUT、FORWARD、OUTPUT，决定是否放行 |
| security | INPUT、FORWARD、OUTPUT，在 filter 后执行 MAC 安全策略，如 SECMARK |

- 同一 Hook 按 priority 从小到大调用。典型 PREROUTING 顺序：raw (-300) → conntrack (-200) → mangle (-150) → DNAT (-100)。路由判断看到的是转换后的目标。
- Chain 内按顺序匹配。`LOG`、`MARK` 通常继续执行；`DROP` 丢弃，`REJECT` 拒绝并通知对端，`ACCEPT` 结束当前评估，但后续 Hook 或其他 base chain 仍可能丢包。
- `-j NAME` 跳入自定义 Chain，`RETURN` 或走到其末尾就回到调用点的下一条。内置 Chain 走到末尾或执行 `RETURN` 时应用 policy。
- nft 的 Table 名称不决定行为。只有指定 `type`、`hook`、`priority` 的 base chain 才挂到处理路径；普通 chain 需被调用。不要依赖相同 priority 的执行顺序。

### conntrack 和 NAT

| ctstate | 排查时怎么理解 |
| --- | --- |
| NEW | 新流或尚未观察到双向报文，可能包括重传，不等价于 TCP SYN |
| ESTABLISHED | 已观察到双向通信，也适用于 UDP，不等价于 TCP socket 状态 |
| RELATED | 与已有流相关，例如部分 ICMP 错误 |
| INVALID | 无法归入有效连接，例如部分异常报文 |
| UNTRACKED | 显式跳过跟踪，不可依赖普通 stateful NAT |

stateful NAT 通常由首包匹配 NAT 规则并建立映射，后续包和回包由 conntrack 关联并执行对应转换。**nat 计数器不是业务包总量**；修改映射后用新连接测试，不要为了验证一条规则清空整机 conntrack。

## 3. 安全实验环境

以下写操作默认在一次性 Bash 环境中执行。主机策略、网关策略和两种 backend 示例各用一个全新环境。需要 Linux、iproute2、util-linux、Python 3、curl 和相应防火墙工具。禁止 unprivileged user namespace 的系统可在一次性 VM 中实验。

```bash
unshare -Urn bash --norc
```

先确认进入新 shell 且 `ip link` 只有 `lo`，失败就停止。**不要在宿主机继续执行，不要在实验 shell 中加 sudo**。当前 namespace 是网关，另建两端：

```text
wan: w0 203.0.113.2/24 --- wan0 203.0.113.1 [gw] 10.0.0.1 lan0 --- l0 10.0.0.2/24 :lan
```

```bash
set -e
unshare -n sleep 3600 & W=$!
unshare -n sleep 3600 & L=$!
trap 'kill "$W" "$L" ${WEB:-} ${EXT:-} 2>/dev/null || true' EXIT
for p in "$W" "$L"; do
    until [ "$(readlink /proc/$p/ns/net)" != "$(readlink /proc/self/ns/net)" ]; do
        kill -0 "$p"
        sleep 0.05
    done
    nsenter -t "$p" -n ip link set lo up
done
wan() { nsenter -t "$W" -n "$@"; }
lan() { nsenter -t "$L" -n "$@"; }
ip link set lo up
ip link add wan0 type veth peer name w0 netns "$W"
ip link add lan0 type veth peer name l0 netns "$L"
ip addr add 203.0.113.1/24 dev wan0
ip addr add 10.0.0.1/24 dev lan0
ip link set wan0 up
ip link set lan0 up
wan ip addr add 203.0.113.2/24 dev w0
wan ip link set w0 up
lan ip addr add 10.0.0.2/24 dev l0
lan ip link set l0 up
lan ip route add default via 10.0.0.1
nsenter -t "$L" -n python3 -m http.server 8000 --bind 10.0.0.2 & WEB=$!
nsenter -t "$W" -n python3 -m http.server 9000 --bind 203.0.113.2 & EXT=$!
sleep 1
get() { nsenter -t "$1" -n curl --noproxy '*' -fsSI --max-time 3 "http://$2/"; }
get "$L" 10.0.0.2:8000
get "$W" 203.0.113.2:9000
```

两个自测都应返回 HTTP 200。外侧没有到 LAN 的路由，便于验证 SNAT。HTTP 服务仅用于实验，建议从空目录启动。预期失败的命令用 `||` 处理，避免 `set -e` 退出。**回滚整组实验执行 `exit`**，结束后台进程并释放 namespace；不要在其中留下其他后台任务。

## 4. 基础命令与主机防火墙

### 增删改查

先用不挂接流量的临时 Chain 练习：

```bash
iptables -N DEMO
iptables -A DEMO -p tcp --dport 80 -j ACCEPT
iptables -I DEMO 1 -s 192.0.2.0/24 -j RETURN
iptables -C DEMO -p tcp --dport 80 -j ACCEPT
iptables -R DEMO 2 -p tcp --dport 443 -j ACCEPT
iptables -vnL DEMO --line-numbers
iptables -S DEMO
iptables -Z DEMO
iptables -D DEMO 2
iptables -F DEMO
iptables -X DEMO
```

| 参数 | 用法 |
| --- | --- |
| `-t`、`-N`、`-X` | 选表、新建、删除空且无引用的自定义 Chain |
| `-A`、`-I`、`-R` | 追加、按序号插入、替换；序号从 1 开始 |
| `-C`、`-D` | 按完整规则检查、删除；删除也可用序号，操作后重新查号 |
| `-L -v -n`、`-S` | 查看计数器和数字地址、查看规则定义 |
| `-Z`、`-F`、`-P` | 计数清零、清空规则、设置内置 Chain 默认策略 |
| `-i`、`-o`、`-s`、`-d` | 入口、出口、源和目标 IP/CIDR |
| `-p`、`--sport`、`--dport` | 协议、源端口、目标端口；TCP 范围如 `8000:8010` |
| `-m`、`-j` | 加载 match、选择 target 或跳转 Chain |

**远程操作风险**：`iptables -F` 不会把 DROP policy 改回 ACCEPT，可能立即断开 SSH。先从控制台确认管理地址、已有规则和回滚渠道，先放行管理连接，再收紧 policy。

### 仅允许管理地址访问 SSH，同时开放 Web

拓扑：wan → gw 本机。实验用 HTTP 模拟 22 和 80 上的 TCP listener，只验证网络可达性，不验证 SSH 协议。

```bash
iptables -N ADMIN
iptables -A ADMIN -s 203.0.113.2/32 -j ACCEPT
iptables -A ADMIN -p tcp -j REJECT --reject-with tcp-reset
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i wan0 -p tcp --dport 22 -j ADMIN
iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
iptables -A INPUT -m limit --limit 3/min --limit-burst 5 -j LOG --log-prefix "input-drop "
iptables -P INPUT DROP
```

等价的原生 nft 写法（新环境）。`inet` 可统一管理 IPv4/IPv6，这里限定 `ip` 以与 IPv4 iptables 对齐。真实双栈主机还要单独设计 IPv6 策略，包括必要的 ICMPv6、Neighbor Discovery 和 Path MTU Discovery。

```bash
nft -f - <<'NFT'
table ip hostfw {
    set admins { type ipv4_addr; elements = { 203.0.113.2 }; }
    chain admin {
        ip saddr @admins counter accept
        counter reject with tcp reset
    }
    chain input {
        type filter hook input priority filter; policy drop;
        iifname "lo" accept
        ct state invalid drop
        ct state established,related accept
        iifname "wan0" tcp dport 22 jump admin
        tcp dport { 80, 443 } counter accept
        limit rate 3/minute burst 5 packets log prefix "input-drop "
    }
}
NFT
```

任选一套后验证：

```bash
python3 -m http.server 22 --bind 203.0.113.1 & SSH_TEST=$!
trap 'kill "$W" "$L" "$WEB" "$EXT" "$SSH_TEST" ${HTTP_TEST:-} 2>/dev/null || true' EXIT
python3 -m http.server 80 --bind 203.0.113.1 & HTTP_TEST=$!
sleep 1
wan ip addr add 203.0.113.3/24 dev w0
get "$W" 203.0.113.1:22
wan curl --noproxy '*' --interface 203.0.113.3 -fsSI --max-time 3 http://203.0.113.1:22/ || echo "check ADMIN reject counter"
get "$W" 203.0.113.1:80
if nft list table ip hostfw 2>/dev/null; then :; else iptables -vnL ADMIN; fi
```

预期依次为 200、TCP reset、200。用 `iptables -vnL ADMIN` 或 `nft list chain ip hostfw admin` 确认命中。测试后 `exit`。删除白名单地址不会主动断开已在前面放行的 ESTABLISHED 连接。

## 5. 网关：内网出站与端口映射

回到第 3 节新建实验。目标：

| 发起方向 | 连接目标 | 服务端看到的源地址 |
| --- | --- | --- |
| LAN → WAN | 203.0.113.2:9000 | 203.0.113.1，网关做了 SNAT |
| WAN → LAN | 203.0.113.1:8080 → 10.0.0.2:8000 | 203.0.113.2，只有 DNAT |

先在网关打开 IPv4 forwarding。修改此开关可能重置部分 IPv4 参数，实际部署应先设置它，再配置其他 IPv4 sysctl。

```bash
sysctl -w net.ipv4.ip_forward=1
```

### 方案 A：iptables

```bash
iptables -P FORWARD DROP
iptables -A FORWARD -m conntrack --ctstate INVALID -j DROP
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i lan0 -o wan0 -s 10.0.0.0/24 -m conntrack --ctstate NEW -j ACCEPT
iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o wan0 -j MASQUERADE
iptables -t nat -A PREROUTING -i wan0 -d 203.0.113.1 -p tcp --dport 8080 \
    -j DNAT --to-destination 10.0.0.2:8000
iptables -A FORWARD -i wan0 -o lan0 -p tcp -d 10.0.0.2 --dport 8000 \
    -m conntrack --ctstate NEW --ctorigdst 203.0.113.1 --ctorigdstport 8080 -j ACCEPT
```

`MASQUERADE` 取出口地址，适合动态 IP。固定地址可以把该条的 target 换成 `-j SNAT --to-source 203.0.113.1`，不需要同时添加。`--ctorigdst` 和 `--ctorigdstport` 检查原始目的地址和端口，防止把直接访问内网服务的流量一并放开。

### 方案 B：nftables

在新实验中同样打开 forwarding。这里按用途在同一张 Table 内挂三个 base chain，固定地址可将 `masquerade` 换为 `snat to 203.0.113.1`。

```bash
nft -f - <<'NFT'
table ip lab_gw {
    chain prerouting {
        type nat hook prerouting priority dstnat; policy accept;
        iifname "wan0" ip daddr 203.0.113.1 tcp dport 8080 counter dnat to 10.0.0.2:8000
    }
    chain forward {
        type filter hook forward priority filter; policy drop;
        ct state invalid drop
        ct state established,related counter accept
        iifname "lan0" oifname "wan0" ip saddr 10.0.0.0/24 ct state new counter accept
        iifname "wan0" oifname "lan0" ip daddr 10.0.0.2 tcp dport 8000 ct state new ct original ip daddr 203.0.113.1 ct original proto-dst 8080 counter accept
    }
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        oifname "wan0" ip saddr 10.0.0.0/24 counter masquerade
    }
}
NFT
```

### 如何证明 NAT 生效

```bash
get "$L" 203.0.113.2:9000
get "$W" 203.0.113.1:8080
wan ip route add 10.0.0.0/24 via 203.0.113.1
get "$W" 10.0.0.2:8000 || echo "direct access should time out"
wan ip route del 10.0.0.0/24 via 203.0.113.1
if nft list table ip lab_gw 2>/dev/null; then :; else
    iptables -vnL FORWARD
    iptables -t nat -vnL
fi
```

前两次应返回 200，对照两端 HTTP 日志中的源地址。第三次临时补全路由后直连应超时，排除“客户端没路由”造成的假象。若只看到请求没有应答，检查 LAN 服务端的默认网关。不要从 gw 自己访问公网地址来测试 PREROUTING，本机请求走 OUTPUT。

### Hairpin NAT：内网也使用公网地址

沿用方案 A。为节省节点，让 LAN 服务端自己充当客户端，访问 gw 公网端口。DNAT 后流量从 lan0 原路转发出去；同网段服务端可能绕过网关直接回复，所以还要做 SNAT。代价是服务端看不到真实客户端地址。

```bash
iptables -t nat -A PREROUTING -i lan0 -s 10.0.0.0/24 -d 203.0.113.1 \
    -p tcp --dport 8080 -j DNAT --to-destination 10.0.0.2:8000
iptables -A FORWARD -i lan0 -o lan0 -s 10.0.0.0/24 -d 10.0.0.2 \
    -p tcp --dport 8000 -m conntrack --ctstate DNAT -j ACCEPT
iptables -t nat -A POSTROUTING -o lan0 -s 10.0.0.0/24 -d 10.0.0.2 \
    -p tcp --dport 8000 -m conntrack --ctstate DNAT -j SNAT --to-source 10.0.0.1
get "$L" 203.0.113.1:8080
```

预期返回 200，服务端看到 `10.0.0.1`。方案 B 则在对应三个 chain 中追加：

```bash
nft add rule ip lab_gw prerouting iifname lan0 ip saddr 10.0.0.0/24 ip daddr 203.0.113.1 tcp dport 8080 dnat to 10.0.0.2:8000
nft add rule ip lab_gw forward iifname lan0 oifname lan0 ip saddr 10.0.0.0/24 ip daddr 10.0.0.2 tcp dport 8000 ct status dnat accept
nft add rule ip lab_gw postrouting oifname lan0 ip saddr 10.0.0.0/24 ip daddr 10.0.0.2 tcp dport 8000 ct status dnat snat to 10.0.0.1
get "$L" 203.0.113.1:8080
```

### REDIRECT：转到网关本机

沿用网关实验，任选一条。与 DNAT 到内网服务不同，此时走 INPUT，本机服务必须监听入口地址对应的端口。

```bash
iptables -t nat -A PREROUTING -i wan0 -d 203.0.113.1 -p tcp --dport 8888 -j REDIRECT --to-ports 8001
```

```bash
nft add rule ip lab_gw prerouting iifname wan0 ip daddr 203.0.113.1 tcp dport 8888 redirect to :8001
```

```bash
python3 -m http.server 8001 --bind 203.0.113.1 & LOCAL=$!
sleep 1
get "$W" 203.0.113.1:8888
kill "$LOCAL"
```

返回 200 后用 `exit` 回滚网关实验。

## 6. 批量地址、限速与并发

### ipset 与 nft Set

沿用第 4 节 iptables 策略，需额外安装 ipset 和对应内核模块。把 ADMIN 的第一条替换为集合匹配，以后只改成员，不用逐条重建规则。

```bash
ipset create admins hash:ip family inet
ipset add admins 203.0.113.2
iptables -R ADMIN 1 -m set --match-set admins src -j ACCEPT
ipset add admins 203.0.113.3
ipset test admins 203.0.113.3
ipset del admins 203.0.113.3
iptables -R ADMIN 1 -s 203.0.113.2/32 -j ACCEPT
ipset destroy admins
```

原生 nft 使用第 4 节已有的 `@admins`，直接增删元素。可在删除前后重复第 4 节指定 `--interface 203.0.113.3` 的请求，预期先成功后拒绝。

```bash
nft 'add element ip hostfw admins { 203.0.113.3 }'
nft list set ip hostfw admins
nft 'delete element ip hostfw admins { 203.0.113.3 }'
```

### limit、hashlimit、connlimit

在第 4 节已有的 Web 放行规则**之前**插入限制。以下两条可独立使用。第一条按源地址限制 TCP SYN 速率，第二条限制每个 IPv4 源的并发连接。

```bash
iptables -I INPUT 1 -i wan0 -p tcp --dport 80 --syn -m hashlimit \
    --hashlimit-above 10/second --hashlimit-burst 20 --hashlimit-mode srcip \
    --hashlimit-name web_syn -j DROP
iptables -I INPUT 1 -i wan0 -p tcp --dport 80 --syn -m connlimit \
    --connlimit-above 30 --connlimit-mask 32 --connlimit-saddr -j REJECT --reject-with tcp-reset
iptables -vnL INPUT --line-numbers
```

`limit` 默认是整条规则共用一个 token bucket，适合限制日志；`hashlimit` 按 key 分桶；`connlimit` 关注跟踪中的连接数量。TCP SYN 包括重传，这些规则都不是 HTTP 请求限速。多个客户端共用出口 NAT 时，可能被当成一个来源。

原生 nft 按源地址限速示例：

```bash
nft 'insert rule ip hostfw input iifname "wan0" tcp dport 80 tcp flags & (syn | ack | rst | fin) == syn meter web_syn { ip saddr timeout 1m limit rate over 10/second burst 20 packets } counter drop'
nft -a list chain ip hostfw input
```

验证：在隔离环境中保持第 4 节的 80 端口服务运行，用 `wan` 发起短时并发请求，检查 DROP 计数；测试并发上限时单独启用 connlimit，保持 30 个 TCP 连接未关闭再试第 31 个。回滚时按最新序号或 handle 删除，或直接 `exit`。

### MAC 匹配

在直接相连的以太网入口，可在放行规则前使用 `-i lan0 -m mac --mac-source 02:00:00:00:00:02`，nft 对应 `iifname "lan0" ether saddr 02:00:00:00:00:02`。跨路由看到的是上一跳 MAC，不能当作远程用户身份。

## 7. MARK、CONNMARK 与 Policy Routing

沿用第 5 节任一网关方案。让 LAN 到 TCP 9000 的连接查路由表 100。实验只有一个 WAN，因此用 `ip route get` 返回的表号验证选择，不凭请求成功推断选路。

```bash
ip route add 203.0.113.0/24 dev wan0 table 100
ip rule add pref 100 fwmark 0x1/0xff lookup 100
```

iptables 写法：

```bash
iptables -t mangle -A PREROUTING -i lan0 -j CONNMARK --restore-mark --nfmask 0xff --ctmask 0xff
iptables -t mangle -A PREROUTING -i lan0 -p tcp --dport 9000 -m conntrack --ctstate NEW -j MARK --set-xmark 0x1/0xff
iptables -t mangle -A PREROUTING -i lan0 -m mark --mark 0x1/0xff -j CONNMARK --save-mark --nfmask 0xff --ctmask 0xff
```

nft 写法（实验独占整个 mark）：

```bash
nft -f - <<'NFT'
table ip lab_pbr {
    chain pre {
        type filter hook prerouting priority mangle; policy accept;
        iifname "lan0" meta mark set ct mark
        iifname "lan0" tcp dport 9000 ct state new counter meta mark set 1
        iifname "lan0" meta mark 1 ct mark set meta mark
    }
}
NFT
```

`MARK` 修改当前包的 `skb->mark`，`CONNMARK` 读写连接的 mark。先恢复、再分类、最后保存，保证同一连接的后续包沿用决策。只在 LAN 入口恢复，避免把回包也导向 WAN。多业务共用 mark 时需分配掩码；本机发起的流量应考虑 mangle OUTPUT 或 nft 的 route output chain。

```bash
ip rule show
ip route get 203.0.113.2 from 10.0.0.2 iif lan0 mark 1
get "$L" 203.0.113.2:9000
conntrack -L -p tcp --dport 9000
```

预期路由含 `table 100`，新连接含 `mark=1`。若缺少 conntrack 工具，检查 mangle PREROUTING 或 lab_pbr 的 counter。执行 `exit` 一并撤销路由和规则。

## 8. 持久化、迁移和速查

### 查看、备份与恢复

以下是管理员维护流程，不属于前面的流量实验。在受保护的备份目录执行，备份文件名不要覆盖已有版本。

```bash
umask 077
sudo iptables-save > before.v4
sudo ip6tables-save > before.v6
sudo iptables-restore --test < before.v4
sudo ip6tables-restore --test < before.v6
sudo nft list ruleset > before.nft
```

- iptables：确认 backend 一致后用 `sudo iptables-restore < before.v4` 和 `sudo ip6tables-restore < before.v6` 分别恢复。外部 ipset 需另行保存并先恢复。远程变更可在安装有 iptables-apply 时用 `sudo iptables-apply -t 60 candidate.v4`，超时未确认则尝试回滚，仍应保留控制台。
- nft：`sudo nft -c -f candidate.nft` 只检查，`sudo nft -f candidate.nft` 按事务提交。加载文件不等于替换现有规则，重复添加可能造成重复规则。仅管理自有表，更新时可在同一事务先删除已存在的自有表，再完整定义。不要把混有 iptables-nft 自动生成规则的快照直接当作原生配置。
- 上述命令不保证开机恢复。按发行版确认 nftables.service 的实际加载路径，或由 netfilter-persistent 等统一恢复。已有高层管理器时修改它的持久配置。

### 从 iptables 迁移

```bash
iptables-translate -A INPUT -p tcp --dport 443 -j ACCEPT
iptables-restore-translate -f before.v4 > candidate.nft
```

翻译只生成草稿。检查未翻译的注释、扩展、Chain 优先级和默认 policy，在空 namespace 中验证；IPv6 单独翻译后再决定是否合并到 `inet`。不要同时启用新旧规则来判断新规则是否独立有效。

| 需求 | iptables | nft |
| --- | --- | --- |
| 看规则与编号 | `iptables -vnL INPUT --line-numbers` | `nft -a list chain ip hostfw input` |
| 删除一条 | `iptables -D INPUT 3` | `nft delete rule ip hostfw input handle 17` |
| 状态 | `-m conntrack --ctstate ESTABLISHED,RELATED` | `ct state established,related` |
| 多端口 | `-p tcp -m multiport --dports 80,443` | `tcp dport { 80, 443 }` |
| 地址集 | `-m set --match-set admins src` | `ip saddr @admins` |
| 统计 | 每条规则自带计数器 | 显式添加 `counter`，位置决定统计范围 |

序号和 handle 都要现查。Set 判断“是否属于”，Map 查找值，Verdict Map 直接查找动作。例如以下两条分别用于 nat prerouting 和 filter input，作为规则片段替换对应逻辑，而非追加到已有放行规则之后：

```nft
iifname "wan0" ip daddr 203.0.113.1 dnat to tcp dport map { 8080 : 10.0.0.2, 8081 : 10.0.0.3 }
iifname "wan0" tcp dport vmap { 22 : jump admin, 80 : accept, 443 : accept }
```

第一个 Map 只改地址，目标端口保持不变，不能直接替代前文 `8080 → 8000` 的端口映射。

## 9. 排查顺序

| 症状 | 先查什么 |
| --- | --- |
| 本机端口不通 | `ss -lntp` 检查监听地址，再看 INPUT。参考 [netstat 与 ss](netstat-ss.md) |
| 规则零命中 | 核对 namespace、IPv4/IPv6、backend、入口设备、前置终止规则，以及当前 Hook 看到的地址 |
| DNAT 命中但服务没收到 | `sysctl net.ipv4.ip_forward`、`ip route get 10.0.0.2`、FORWARD 计数和后端防火墙 |
| 能发不能回 | 后端默认路由、SNAT、反向路径过滤 `rp_filter`、非对称路由和上游 ACL |
| 改规则没有效果 | 用新连接复测，查 `conntrack -L`、旧 ESTABLISHED 规则、容器管理器是否回写 |
| 高负载时新连接失败 | 对比 `nf_conntrack_count` 和 `nf_conntrack_max`，检查内核日志是否提示 table full |

抓包要在正确的 namespace 中进行。对第 5 节的端口映射，在网关两个接口分别观察同一连接：

```bash
tcpdump -ni wan0 'tcp port 8080'
tcpdump -ni lan0 'tcp port 8000'
```

前者应看到发往公网地址的 SYN，后者应看到发往内网服务的 SYN。逐跳查看 nft 时，在实验的 lab_gw prerouting 开头插入 `nft insert rule ip lab_gw prerouting tcp dport 8080 meta nftrace set 1`，运行 `nft monitor trace` 后发起新连接。仅追踪目标流量，完成后按 handle 删除该规则。

## 参考

- [iptables(8)](https://man7.org/linux/man-pages/man8/iptables.8.html) 与 [iptables-extensions(8)](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html)：规则操作、match 和 target。
- [nft(8)](https://www.netfilter.org/projects/nftables/manpage.html) 与 [Netfilter NAT](https://wiki.nftables.org/wiki-nftables/index.php/Performing_Network_Address_Translation_(NAT))：base chain、集合、事务与 NAT。
- [Linux IP sysctl](https://docs.kernel.org/networking/ip-sysctl.html)：forwarding 和反向路径过滤。
- 本地内核分析目录 `/home/nio/sda/source/Linux/linux/darren/networking/`：`netfilter_conntrack_deep.md`、`netfilter_rule_engine_deep.md`、`conntrack_nat_cooperation_deep.md`。规则引擎分析基于 Linux v5.14，具体实现以运行内核为准。
