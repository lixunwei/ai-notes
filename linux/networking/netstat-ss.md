# netstat 和 ss 使用笔记

`netstat` 和 `ss` 都用于查看主机上的网络连接、监听端口、路由和协议统计信息。

- `ss` 来自 `iproute2`，直接通过内核 socket 诊断接口获取信息，速度更快，现代 Linux 上优先使用。
- `netstat` 来自 `net-tools`，很多旧系统和历史脚本仍在使用，但在新系统中通常被 `ss`、`ip route`、`ip -s link` 等命令替代。

## 常用选项

### ss

| 选项 | 作用 |
| --- | --- |
| `-t` | 只看 TCP socket |
| `-u` | 只看 UDP socket |
| `-l` | 只看监听中的 socket |
| `-a` | 显示全部 socket |
| `-n` | 不解析主机名、服务名，直接显示数字地址和端口 |
| `-p` | 显示占用 socket 的进程 |
| `-e` | 显示扩展信息 |
| `-o` | 显示 timer 信息 |
| `-s` | 显示 socket 汇总统计 |
| `-4` / `-6` | 只看 IPv4 / IPv6 |
| `-x` | 查看 Unix domain socket |

### netstat

| 选项 | 作用 |
| --- | --- |
| `-t` | 只看 TCP 连接 |
| `-u` | 只看 UDP 连接 |
| `-l` | 只看监听端口 |
| `-a` | 显示全部 socket |
| `-n` | 不解析主机名和端口名 |
| `-p` | 显示 PID/Program name |
| `-r` | 显示路由表 |
| `-i` | 显示网卡接口表 |
| `-s` | 显示协议统计信息 |
| `-c` | 持续刷新输出 |

## 速查命令

### 查看监听端口和进程

```bash
ss -tulpen
netstat -tulpen
```

含义：

- `-t`: TCP
- `-u`: UDP
- `-l`: listening
- `-p`: process
- `-e`: extended
- `-n`: numeric

常用于确认服务是否真的监听了目标端口，以及端口由哪个进程占用。

### 查看所有 TCP 连接

```bash
ss -tan
netstat -tan
```

常见状态：

| 状态 | 含义 |
| --- | --- |
| `LISTEN` | 服务正在监听连接 |
| `ESTABLISHED` | 连接已建立 |
| `SYN-SENT` | 本端已发送 SYN，等待对端响应 |
| `SYN-RECV` | 已收到 SYN，等待握手完成 |
| `TIME-WAIT` | 连接关闭后的等待状态 |
| `CLOSE-WAIT` | 对端已关闭，本端应用还没有关闭 |

### 按 TCP 状态过滤

`ss` 支持直接按状态过滤，排查大量连接时比 `netstat` 更方便。

```bash
ss -tan state established
ss -tan state time-wait
ss -tan state close-wait
```

如果想看某个状态的数量：

```bash
ss -tan state time-wait | wc -l
```

注意：输出包含表头时，数量会多 1。可以加 `-H` 去掉表头：

```bash
ss -Htan state time-wait | wc -l
```

### 查看指定端口

查看本地 8080 端口：

```bash
ss -ltnp 'sport = :8080'
ss -tanp 'sport = :8080'
```

查看连接到远端 443 端口的连接：

```bash
ss -tanp 'dport = :443'
```

查看特定源地址或目标地址：

```bash
ss -tanp 'src 10.0.0.10'
ss -tanp 'dst 10.0.0.20'
```

### 查看 socket 汇总

```bash
ss -s
```

适合快速判断当前 TCP、UDP、TIME_WAIT、established 等 socket 数量是否异常。

### 查看路由表

`netstat` 可以查看路由表，但现代系统更推荐 `ip route`。

```bash
netstat -rn
ip route
```

`netstat -rn` 中常见字段：

| 字段 | 含义 |
| --- | --- |
| `Destination` | 目标网段 |
| `Gateway` | 下一跳网关 |
| `Genmask` | 子网掩码 |
| `Flags` | 路由标记 |
| `Iface` | 出接口 |

常见 `Flags`：

- `U`: route is up
- `G`: 使用网关
- `H`: 目标是单台主机

### 查看协议统计

```bash
netstat -s
ss -s
```

`netstat -s` 更偏协议层详细统计，`ss -s` 更偏 socket 数量汇总。排查丢包、重传、连接异常时可以结合 `ip -s link`、`sar -n`、`nstat` 一起看。

## 排障场景

### 端口是否被监听

```bash
ss -ltnp 'sport = :8080'
```

如果没有输出，通常说明：

- 服务没有启动成功。
- 服务监听了其他端口。
- 服务只监听了 `127.0.0.1`，外部机器无法访问。
- 进程在容器或其他 network namespace 中，当前 namespace 看不到。

### 端口被哪个进程占用

```bash
ss -ltnp 'sport = :8080'
```

如果看不到进程信息，可能是权限不足，使用 `sudo` 再执行：

```bash
sudo ss -ltnp 'sport = :8080'
```

### CLOSE-WAIT 很多

```bash
ss -tan state close-wait
```

`CLOSE-WAIT` 表示对端已经关闭连接，但本端应用还没有关闭 socket。大量 `CLOSE-WAIT` 通常指向应用层连接释放问题，例如没有正确关闭连接、线程阻塞或连接池泄漏。

### TIME-WAIT 很多

```bash
ss -Htan state time-wait | wc -l
```

`TIME-WAIT` 是 TCP 正常关闭流程的一部分，不一定是故障。需要结合连接量、端口耗尽、服务角色和内核参数判断。客户端短连接很多时，`TIME-WAIT` 增多比较常见。

### 连接已经建立但业务不通

```bash
ss -tanp state established
```

如果 TCP 已经 `ESTABLISHED`，说明三次握手成功。后续排查应转向应用协议、TLS、认证、请求路径、反向代理或服务端日志。

### SYN-SENT 或 SYN-RECV 异常

```bash
ss -tan state syn-sent
ss -tan state syn-recv
```

- `SYN-SENT` 多：本机发起连接后对端没有响应，常见原因是路由、防火墙、安全组、目标服务未监听。
- `SYN-RECV` 多：本机收到 SYN 但握手未完成，可能是对端回包路径、防火墙、半连接队列压力或 SYN flood。

## netstat 到 ss 的常见替换

| netstat | ss |
| --- | --- |
| `netstat -tulpen` | `ss -tulpen` |
| `netstat -tan` | `ss -tan` |
| `netstat -anp` | `ss -anp` |
| `netstat -rn` | `ip route` |
| `netstat -i` | `ip -s link` |
| `netstat -s` | `ss -s` 或 `nstat` |

## 使用建议

- 新脚本优先使用 `ss`，避免依赖可能未安装的 `net-tools`。
- 排查连接状态时优先加 `-n`，避免 DNS 或服务名解析影响速度和判断。
- 查看进程信息时加 `-p`，权限不足时用 `sudo`。
- 端口监听要同时看地址：`127.0.0.1:8080` 只允许本机访问，`0.0.0.0:8080` 表示监听所有 IPv4 地址。
- 在容器环境中确认自己位于正确的 network namespace，否则看到的 socket 可能不是目标进程所在网络空间。
