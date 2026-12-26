# Linux ip 命令使用笔记

`ip` 是 iproute2 提供的 Linux 网络管理工具。**临时改地址、查内核实际选路、排查容器网络，优先用 ip；需要重启保留或自动恢复配置，再选 NetworkManager、systemd-networkd 等管理器。** 后者管理期望配置，最终仍要核对内核实际状态。

## 1. 一分钟定位问题

例如访问 `203.0.113.80` 超时，先在应用所在的 network namespace 中执行以下只读命令。把文档示例地址替换成真实目标。

```bash
ip -br link
ip -br addr
ip route get 203.0.113.80
ip rule show
ip route show table all
ip neigh show
```

假设第三条返回：

```text
203.0.113.80 via 192.0.2.1 dev wan0 src 192.0.2.10 uid 1000
    cache
```

内核准备用 `192.0.2.10` 从 `wan0` 发出，二层下一跳是 `192.0.2.1`。此时查 `ip neigh show to 192.0.2.1 dev wan0`，不是查远端服务器的 MAC。`route get` 只查路由，没有发测试包，也不能证明防火墙放行、对端监听或回程可达。

| 要查什么 | 命令 | 重点 |
| --- | --- | --- |
| 设备类型、MTU、VLAN、master | `ip -d link show dev wan0` | `UP` 是管理员启用，`LOWER_UP` 是驱动报告下层可用 |
| 收发统计 | `ip -s -s link show dev wan0` | 比较两次 RX/TX errors、dropped 的增量 |
| IPv4 / IPv6 地址 | `ip -4 addr show dev wan0`、`ip -6 addr` | 前缀、scope、生命周期、tentative、dadfailed |
| 实际匹配的路由条目 | `ip route get fibmatch 203.0.113.80` | 和普通 get 的解析后结果对照 |
| IPv6 默认路由 | `ip -6 route show default` | link-local gateway 必须结合出口接口理解 |
| 地址、路由何时改变 | `ip -ts monitor link address route rule neigh` | 看变化时间与对象，再关联管理器日志；事件本身不保证给出修改者 |
| 指定 namespace | `ip -n blue -br a`、`ip netns exec blue ss -lnt` | 前者运行 ip 子命令，后者运行任意程序 |

### 命令结构

`ip [OPTIONS] OBJECT COMMAND ...`。交互时 `ip a`、`ip r`、`ip n` 分别是 addr、route、neigh 的缩写；脚本建议用完整名称。`ip -n blue` 中的 `-n` 是 namespace 选项，不是 neigh。

| 传统 net-tools | iproute2 | 差别 |
| --- | --- | --- |
| `ifconfig -a` | `ip -br link`、`ip -br addr` | 分开看设备和地址，一个设备可有多个地址 |
| `ifconfig eth0 up` | `ip link set dev eth0 up` | 只启用链路，不会主动请求 DHCP |
| `route -n`、`netstat -rn` | `ip route`、`ip -6 route` | 默认看 main，策略路由还要看 rule 和其他表 |
| `arp -an` | `ip -4 neigh`、`ip -6 neigh` | 分别对应 ARP 和 IPv6 NDP |
| `brctl show` | `ip link show type bridge`、`bridge link` | bridge 子工具还可查 FDB 和 VLAN |
| `netstat -lntp` | `ss -lntp` | socket 不归 ip 管，见 [netstat 与 ss](netstat-ss.md) |

## 2. 从 ip 到内核

大部分网络对象通过 `NETLINK_ROUTE` 与内核交互。下面是对象和典型写操作的对应关系，不代表所有子命令只发一条消息。

| 对象 | rtnetlink 消息 | 内核侧关注点 |
| --- | --- | --- |
| link | RTM_NEWLINK | net_device、接口状态与上下层关系 |
| addr | RTM_NEWADDR | 接口地址、本地地址路由和自动生成的前缀路由 |
| neigh | RTM_NEWNEIGH | 下一跳 IP 到链路层地址的映射 |
| route | RTM_NEWROUTE | FIB（Forwarding Information Base） |
| rule | RTM_NEWRULE | RPDB（Routing Policy Database） |

常规 IPv4 单播选路可按下面三步理解：

1. **先选表**：按 rule 的 priority 从小到大查。默认常见为 `0: local`、`32766: main`、`32767: default`。最后一个是名为 default 的表，不等于 `default via ...` 这条默认路由。
2. **表内选路**：优先最长前缀，再在同前缀的可比路由中优先较低 metric。`/32` 优先于 `/24`，`/24` 优先于 `/0`。不同表不比较 metric。
3. **决定是否继续**：当前表查不到可用路由或命中 `throw`，通常继续下一条 rule；找到可用路由，或命中 `blackhole`、`unreachable`、`prohibit` 等终止结果，就不再去后面的表找更具体的路由。

`ip route show` 列出条目，`ip route get` 针对一次查询进行决策。模拟已绑定源地址的应用应加 `from`；模拟转发包还应给出 `iif`；依赖 mark 的策略要提供 `mark`。路由条目的 `src` 是首选源地址，不是源地址匹配条件。

## 3. 搭建一次性双出口实验

后续第 3 至 7 节的写操作在同一个隔离 Bash 中按顺序运行。需要 iproute2、util-linux、ping；JSON 示例另需 jq。下面用 user、network、mount namespace 隔离权限、网络和命名空间挂载，不需要修改宿主机网卡。

```bash
unshare -Urnm --propagation private bash -ec '
    mount -t tmpfs tmpfs /run
    export IP_LAB=isolated
    exec bash --norc
'
```

**完整执行上一段，确认进入新 shell，且 `ip -br link` 仅有 lo，再继续。** 私有 /run 用于存放实验的命名 namespace，不能把 mount 命令拆出来单独执行。若系统禁用 user namespace，改用一次性 VM。实验期间不加 sudo。

```text
                       veth
  wan0 192.0.2.10/24 ---------- gw0 192.0.2.1/24     [isp0] lo 203.0.113.80/32
 [lab]
  wan1 198.51.100.10/24 ------- gw1 198.51.100.1/24  [isp1] lo 203.0.113.80/32
```

两端各自拥有同一个测试地址，不依赖外网。`lab` 是当前 shell 所在的匿名 namespace，不是 `ip netns list` 中的名字。

```bash
: "${IP_LAB:?请先进入隔离实验环境}"
set -e
ip link set lo up
ip netns add isp0
ip netns add isp1
ip link add wan0 type veth peer name gw0 netns isp0
ip link add wan1 type veth peer name gw1 netns isp1
ip -n isp0 addr add 192.0.2.1/24 dev gw0
ip -n isp1 addr add 198.51.100.1/24 dev gw1
for i in 0 1; do
    ip -n "isp$i" link set lo up
    ip -n "isp$i" addr add 203.0.113.80/32 dev lo
    ip -n "isp$i" link set "gw$i" up
    ip link set "wan$i" up
done
ip addr add 192.0.2.10/24 dev wan0
ip addr add 198.51.100.10/24 dev wan1
ip route add default via 192.0.2.1 dev wan0 metric 100
ip route add default via 198.51.100.1 dev wan1 metric 200
sleep 1
ip netns list
ip -br addr
ip route show
ip route get 203.0.113.80
ping -c 2 -W 1 203.0.113.80
```

预期走 wan0，源地址 `192.0.2.10`。两个网关都在直连网段，目标就在对端 lo，不需要打开 ip_forward。若对端也要继续转发，再配置转发开关、回程路由和防火墙。

**整体回滚**：停止实验进程后执行 `exit`。若 `set -e` 因错误退出，下一条命令可能已回到宿主机，应从头新建实验。不要在生产 SSH 会话里试 `ip addr flush`、删除默认路由或关闭管理网卡。

## 4. link、addr、neigh：从设备到邻居

### 多地址与 MTU

```bash
ip link set dev wan0 mtu 1400
ip -d link show dev wan0
ip link set dev wan0 mtu 1500
ip addr add 192.0.2.11/24 dev wan0
ip -4 addr show dev wan0
ping -I 192.0.2.11 -c 1 -W 1 192.0.2.1
ip addr del 192.0.2.11/24 dev wan0
ip route show table local dev wan0
```

- 加 `192.0.2.10/24` 时通常会在 main 生成 `192.0.2.0/24 dev wan0 proto kernel scope link`，local 表还会有该主机地址。`noprefixroute` 可禁止自动生成前缀路由。
- `scope global` 不等于公网可达；`valid_lft` 表示地址有效期，`preferred_lft` 到期后通常不再优先用于新连接。
- `ip addr replace` 可新增或更新指定地址，不会把接口上的其他地址全部替换掉。改变 IPv4 主地址前先检查 secondary 地址和 `promote_secondaries`。

### IPv6 与 NDP

在启用了 IPv6 的实验环境执行。这里使用文档前缀，等待 DAD 完成后再 ping。

```bash
ip -6 addr add 2001:db8:1::10/64 dev wan0
ip -n isp0 -6 addr add 2001:db8:1::1/64 dev gw0
sleep 3
ip -6 addr show dev wan0
ping -6 -c 1 -W 2 2001:db8:1::1
ip -6 neigh show dev wan0
ip -6 addr del 2001:db8:1::10/64 dev wan0
ip -n isp0 -6 addr del 2001:db8:1::1/64 dev gw0
```

若仍为 `tentative`，继续等待；出现 `dadfailed` 则查重复地址。配置 link-local 下一跳时要带设备，例如 `ip -6 route add default via fe80::1 dev wan0`，前提是该地址确实属于相邻路由器。

### ARP 表与静态邻居

```bash
ip -4 neigh show dev wan0
mac=$(ip -n isp0 -j link show dev gw0 | jq -er '.[0].address')
ip neigh replace 192.0.2.1 lladdr "$mac" nud permanent dev wan0
ip neigh show to 192.0.2.1 dev wan0
ip neigh del 192.0.2.1 dev wan0
ping -c 1 -W 1 192.0.2.1
ip -s neigh show dev wan0
```

| State | 如何判断 |
| --- | --- |
| INCOMPLETE / FAILED | 正在解析 / 探测失败；检查 peer、VLAN、掩码和二层可达性 |
| REACHABLE | 最近确认过可达 |
| STALE | 仍有可用映射，只是最近未确认，不等于断网 |
| DELAY / PROBE | 使用旧映射后延迟确认 / 正在主动探测 |
| PERMANENT | 人工固定；网关更换 MAC 时不会自动跟随 |

## 5. route 与 rule：双出口选路

### 为什么高 metric 的路由反而生效

```bash
ip route add 203.0.113.0/24 via 198.51.100.1 dev wan1 metric 900
ip route get fibmatch 203.0.113.80
ip route get 203.0.113.80
ping -c 1 -W 1 203.0.113.80
ip route replace 203.0.113.0/24 via 192.0.2.1 dev wan0 metric 900
ip route get 203.0.113.80
ip route del 203.0.113.0/24 via 192.0.2.1 dev wan0 metric 900
```

第一次命中 wan1 的 `/24`，即使 metric 900 也优先于 wan0 的 `/0`。replace 保持前缀和 metric 不变，只换下一跳；改变 metric 可能增加另一条路由。两条不同 metric 的默认路由也不等于有健康检查，上游失联而接口仍 UP 时未必自动切换。

### 让绑定 wan1 地址的连接从 wan1 返回

常见问题：服务监听两张网卡，从 wan1 收到请求，回复却被 main 表默认路由送往 wan0。为第二个地址单独建表，同时保留该表所需的直连路由。

```bash
ip route get 203.0.113.80 from 198.51.100.10
ip route add 198.51.100.0/24 dev wan1 scope link src 198.51.100.10 table 100
ip route add default via 198.51.100.1 dev wan1 table 100
ip rule add priority 100 from 198.51.100.10/32 lookup 100
ip rule show
ip route show table 100
ip route get 203.0.113.80 from 198.51.100.10
ip route get 203.0.113.80
ping -I 198.51.100.10 -c 2 -W 1 203.0.113.80
```

预期带 `from` 的查询从 wan0 切换到 `wan1 table 100`；不指定源地址时仍走 wan0。源地址规则不会自动给未绑定地址的程序分配 wan1 地址。表 100 有默认路由，连其他内网目的也可能匹配它，生产配置要补齐必要内网路由或更高优先级的例外规则。

### 按 fwmark 选路

```bash
ip rule add priority 110 fwmark 0x2/0xff lookup 100
ip route get 203.0.113.80 mark 0x2
ip route get 203.0.113.80 mark 0x1
ip rule del priority 110 fwmark 0x2/0xff lookup 100
ip rule del priority 100 from 198.51.100.10/32 lookup 100
ip route del default via 198.51.100.1 dev wan1 table 100
ip route del 198.51.100.0/24 dev wan1 table 100
```

`0x2` 走 wan1，`0x1` 走 wan0。查询时模拟 mark 不会真的给业务包打标；实际设置见 [iptables 与 nftables](iptables-nftables.md) 的 MARK、CONNMARK 示例。先撤销引用表的 rule，再删除路由。

## 6. 虚拟设备与多路径

### VLAN：同一对 veth 上传递带 tag 的流量

沿用 wan0 ↔ gw0，在两侧各创建 VLAN 42，使用另一段测试地址。

```bash
ip link add link wan0 name wan0.42 type vlan id 42
ip -n isp0 link add link gw0 name gw0.42 type vlan id 42
ip addr add 10.42.0.10/24 dev wan0.42
ip -n isp0 addr add 10.42.0.1/24 dev gw0.42
ip link set wan0.42 up
ip -n isp0 link set gw0.42 up
ip -d link show wan0.42
ping -c 1 -W 1 10.42.0.1
ip link del wan0.42
ip -n isp0 link del gw0.42
```

检查 `vlan protocol 802.1Q id 42`。设备名中的 `.42` 只是命名习惯，真正的 VLAN ID 由 `id` 设置。物理交换机端口还要允许对应 tag 通过。

### bridge：两个 namespace 像接在同一台交换机上

新建独立的 `left:eth0 ↔ p0 — br0 — p1 ↔ right:eth0`，不动原来的 WAN。两端同网段，bridge 只做二层转发，无需地址和 ip_forward。

```bash
ip link add br0 type bridge
ip link set br0 up
ip netns add left
ip netns add right
ip link add p0 type veth peer name eth0 netns left
ip link add p1 type veth peer name eth0 netns right
for port in p0 p1; do
    ip link set "$port" master br0
    ip link set "$port" up
done
ip -n left addr add 10.20.0.1/24 dev eth0
ip -n right addr add 10.20.0.2/24 dev eth0
ip -n left link set eth0 up
ip -n right link set eth0 up
ip netns exec left ping -c 2 -W 1 10.20.0.2
ip link show master br0
bridge fdb show br br0
ip -n left neigh show
ip netns del left
ip netns del right
ip link del br0
```

`bridge fdb` 回答“目标 MAC 在哪个端口”，`ip neigh` 回答“下一跳 IP 对应哪个 MAC”。如果本机也要参与该网段的三层通信，通常把 IP 配在 br0 上，而不是它的从端口。`ip netns del` 只删除名字；若进程仍持有 namespace，它不会立即销毁。

### ECMP：不同流可以选择不同下一跳

```bash
ip route add 203.0.113.0/24 \
    nexthop via 192.0.2.1 dev wan0 weight 1 \
    nexthop via 198.51.100.1 dev wan1 weight 1
ip route show 203.0.113.0/24
for host in 80 81 82 83 84 85; do
    ip route get "203.0.113.$host"
done
ip route del 203.0.113.0/24
```

同一条路由有两个等权 nexthop，通常按流哈希，而不是每个包交替发送。少量样本不保证各占一半。这里仅 `.80` 配在对端，其他地址只用于查路由。哈希字段受 `net.ipv4.fib_multipath_hash_policy` 等配置影响。

## 7. 脚本与事件监控

### JSON 和批处理

```bash
ip -j -4 addr show | jq -r '.[] | .ifname as $dev | .addr_info[]
  | select(.scope == "global") | [$dev, .local, .prefixlen] | @tsv'
ip -j route get 203.0.113.80 | jq -e '.[0] | {dev, gateway, prefsrc}'
ip -batch - <<'IP'
link add test0 type dummy
link set dev test0 up
addr add 10.99.0.1/32 dev test0
IP
ip -br addr show dev test0
ip link del test0
```

JSON 比按空格切列可靠。直连路由可能没有 `gateway`，指定源地址的查询也不一定有 `prefsrc`。`-batch` 每行省略开头的 ip，默认遇错停止，`-force` 可继续；**不是原子事务**，失败前的操作不会自动回滚。

### 捕捉短暂变化

```bash
ip -ts monitor address dev wan0 & watcher=$!
sleep 0.2
ip addr add 192.0.2.55/24 dev wan0
ip addr del 192.0.2.55/24 dev wan0
sleep 0.2
kill "$watcher"
```

应看到地址新增和 Deleted 事件。`ip monitor` 只看到订阅后的变化，不提供历史记录。服务长期监听可直接通过 rtnetlink（例如 Python 的 pyroute2）订阅事件并定期重新读取状态；简单脚本选 `ip -j` 即可。

实验结束，执行 `exit` 退出隔离 shell。下面的管理器示例不是该 shell 中的后续步骤。

## 8. 更现代的方案怎么选

`ip` 本身就是 ifconfig、route、arp 的现代替代品。它直接改变当前内核状态，重启后不会自行重放，管理器重新配置网卡时还可能覆盖手工改动。要持久化，先确认**这张接口由谁管理**。

```bash
nmcli device status
nmcli connection show --active
networkctl status wan1
sudo netplan get
```

只运行已安装的工具。服务处于 active 不代表接管了所有接口；检查对应 device、connection、Network File 和 Netplan renderer。配置可能含敏感信息，分享前脱敏。

| 场景 | 推荐方式 | 与 ip 的关系 |
| --- | --- | --- |
| 临时变更、救援、容器 namespace | iproute2 | 直接读写运行态，依赖少 |
| Wi-Fi、VPN、DHCP、多套连接切换 | NetworkManager / nmcli | 按 connection profile 保存和激活 |
| 固定服务器、精简系统 | systemd-networkd / networkctl | 用 .network 匹配接口，.netdev 创建虚拟设备 |
| 使用 Netplan 的发行版 | Netplan YAML | 生成 networkd 或 NetworkManager 配置，不是第三套底层网络栈 |
| 批量配置、状态核对 | Nmstate / Ansible | 以期望状态管理多台机器，先核对目标 backend 能力 |
| 进程频繁查询和监听 | rtnetlink / pyroute2 | 避免重复启动 CLI；仍需处理权限、事件丢失和状态同步 |

### 同一个需求的四种写法

目标：为专用测试接口 wan1 设置 `198.51.100.10/24`，让 `203.0.113.0/24` 经 `198.51.100.1`，metric 900，不新增默认路由。只比较这两项 IPv4 设置，不包含第 3 节的默认路由、DNS 或 IPv6 策略。

**只选一种配置入口**。下例用于有控制台的测试机，先备份已有配置。激活新 profile 或重新配置网卡可能断开 SSH；不要在已由云平台、Netplan 或其他服务托管的接口上叠加另一套配置。

#### A. ip：立即生效

```bash
sudo ip link set dev wan1 up
sudo ip addr add 198.51.100.10/24 dev wan1
sudo ip route add 203.0.113.0/24 via 198.51.100.1 dev wan1 metric 900
```

仅撤销本次新增的对象：先 `sudo ip route del 203.0.113.0/24 via 198.51.100.1 dev wan1 metric 900`，再 `sudo ip addr del 198.51.100.10/24 dev wan1`。若原来是 DOWN，确认没有其他使用者后再恢复。

#### B. NetworkManager：保存成 connection profile

```bash
sudo nmcli connection add type ethernet ifname wan1 con-name lab-wan1 \
    ipv4.method manual ipv4.addresses 198.51.100.10/24 \
    ipv4.routes "203.0.113.0/24 198.51.100.1 900" ipv4.never-default yes
sudo nmcli connection up lab-wan1
nmcli -f ipv4.addresses,ipv4.routes connection show lab-wan1
```

已有 profile 时优先修改对应连接，不要反复 add。`+ipv4.routes` 表示追加，直接设置 `ipv4.routes` 会替换该属性。回滚新建示例用 `sudo nmcli connection delete lab-wan1`，再激活原 profile。profile 名不一定等于网卡名。

#### C. systemd-networkd：按接口匹配

示例文件 `/etc/systemd/network/20-wan1.network`：

```ini
[Match]
Name=wan1

[Network]
Address=198.51.100.10/24

[Route]
Destination=203.0.113.0/24
Gateway=198.51.100.1
Metric=900
```

在已由 networkd 管理的测试机执行 `sudo networkctl reload`、`sudo networkctl reconfigure wan1`。匹配的首个 .network 文件生效，检查 `networkctl status wan1` 里的 Network File。回滚时恢复原文件，再 reload 和 reconfigure。

#### D. Netplan：YAML 描述，交给 renderer

示例文件 `/etc/netplan/60-wan1.yaml`，权限建议 0600。这里假设已使用 networkd，不要同时手写上面的 .network 文件。

```yaml
network:
  version: 2
  ethernets:
    wan1:
      renderer: networkd
      dhcp4: false
      addresses: [198.51.100.10/24]
      routes:
        - to: 203.0.113.0/24
          via: 198.51.100.1
          metric: 900
```

`sudo netplan generate` 生成 backend 配置，不直接切换网络。`sudo netplan try --timeout 120` 临时应用并等待确认；超时会尝试回滚，仍需核对运行态和磁盘配置。多个 YAML 文件会合并，恢复时还要检查其他文件和 cloud-init。

### 持久化 Policy Routing 时还要保存什么

第 5 节的源地址选路需要同时保存**路由表内容**和**选表规则**。以下对应关系用于在原配置中扩展，不是把上面那条 `/24` 路由直接挪到表 100。

| 管理器 | 在表 100 增加直连路由和默认路由 | 来源为 198.51.100.10 的选表规则 |
| --- | --- | --- |
| NetworkManager | 各条 `ipv4.routes` 指定 `table=100` | `ipv4.routing-rules "priority 100 from 198.51.100.10/32 table 100"` |
| networkd | 两段 [Route] 分别设 `Table=100` | [RoutingPolicyRule] 中设 `From=198.51.100.10/32`、`Priority=100`、`Table=100` |
| Netplan | 两条 routes 分别设 `table: 100` | routing-policy 列表项中设 from、priority、table |

### 验证不要只看配置文件

```bash
ip -4 addr show dev wan1
ip route show 203.0.113.0/24
ip route get 203.0.113.80
ip rule show
```

四种写法在干净测试环境下都应看到 `via 198.51.100.1 dev wan1`。如果还配置了 Policy Routing，再核对 `ip route show table 100` 和 `ip route get 203.0.113.80 from 198.51.100.10`。持久配置需要在重新激活连接或重启测试机后复查。

## 9. 常见故障

| 现象 | 排查动作 |
| --- | --- |
| RTNETLINK answers: File exists | 在目标 namespace 查同名设备、同地址或同前缀和 metric 的路由，不要直接 flush |
| Nexthop has invalid gateway | 查出口是否已有覆盖网关地址的直连路由、前缀是否写错；onlink 不会让不可达的二层邻居凭空可达 |
| Network is unreachable | 查地址族、设备状态、rule 和目标表，检查是否误把路由加到了另一 namespace |
| Operation not permitted | 写操作通常需要目标 namespace 的 CAP_NET_ADMIN；创建或进入 namespace 还可能需要额外权限 |
| ip route get 正常但业务不通 | 核对进程绑定的源地址、mark、VRF、下一跳邻居、MTU、回程与防火墙；ping 成功也不代表 TCP 端口可用 |
| 多网卡单向可达 | 对比正反向路由和 `rp_filter`，确认是否存在非对称路径，不要直接全局关闭检查 |
| 手工添加的地址过一会消失 | 对照 ip monitor、DHCP 租约、NetworkManager/networkd 日志和地址生命周期 |
| 宿主机正常，容器不通 | `ip netns list` 只列命名空间挂载；用 `sudo nsenter -t PID -n ip route` 查看指定进程所在网络 |

## 参考

- iproute2 手册：[ip(8)](https://man7.org/linux/man-pages/man8/ip.8.html)、[ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html)、[ip-rule(8)](https://man7.org/linux/man-pages/man8/ip-rule.8.html)、[ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html)。
- 配置字段：[NetworkManager nm-settings-nmcli](https://networkmanager.dev/docs/api/latest/nm-settings-nmcli.html)、[systemd.network](https://man7.org/linux/man-pages/man5/systemd.network.5.html)、[Netplan YAML](https://netplan.readthedocs.io/en/stable/netplan-yaml/)。
- 本地内核分析：`/home/nio/sda/source/Linux/linux/darren/networking/` 下的 `netlink_mechanism_deep.md`、`fib_routing_deep.md`、`veth_pair_deep.md`、`bridge_deep.md`。命令选项以本机 `ip -V` 和对应子命令 help 为准。
