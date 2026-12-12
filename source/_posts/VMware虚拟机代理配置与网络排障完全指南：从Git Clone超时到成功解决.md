---
title: VMware虚拟机代理配置与网络排障完全指南：从Git Clone超时到成功解决
date: 2026/7/20
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - VMware
banner: /img/head.png
description: 一次 VMware 虚拟机 git clone 卡死的排查记录，从 ping 的误导、netstat 看代理绑定、curl 分层测试到防火墙入站规则与 Git 代理配置。
---

宿主机是 Windows 10/11，代理软件用 Clash 或 V2Ray，监听端口 7897，虚拟机是 NAT 模式的 Ubuntu 22.04/24.04。虚拟机状态栏显示已连接，`ping` 外网也有回应，可 `git clone` 一个 GitHub 仓库就挂在那里，最后抛出一句 `Failed to connect`。我起初认定是虚拟机网络没配好，在网卡和 NAT 设置上找了一圈，绕了三处弯路才找对方向。

## 一、ping 不通只是 ICMP 被挡

我最先做的是在虚拟机里 `ping 192.168.118.1`，看到 `100% packet loss` 就认定连宿主机都不通，转头去动 NAT 设置。实际情况是 Windows 防火墙默认屏蔽 ICMP 回显请求，这个 100% 只说明 ICMP 不通，说明不了链路断。NAT 模式下虚拟机只要拿到了正确 IP，底层链路就算畅通，判断这类问题该问的是流量能不能进代理管道，而不是有没有网。

## 二、代理默认只对外开 127.0.0.1

代理软件默认只监听 `127.0.0.1`，也就是只服务本机回环，而虚拟机在它眼里属于局域网里的另一台设备，请求自然连不进来。要在代理设置里打开 `Allow LAN`，打开之后监听地址才会变成 `0.0.0.0` 或者具体的 VMnet8 网卡 IP。

在宿主机的 CMD 里执行 `netstat -ano | findstr 7897` 就能看清它到底听在哪儿。看到 `127.0.0.1:7897` 说明还没对外放开，看到 `0.0.0.0:7897` 或者 `[::]` 才算真的敞开。

## 三、curl 比 git clone 快，三种返回要分开读

代理这一侧敞开之后，我先用 `curl` 试而没有继续 clone。带 `-x` 代理参数发一个短超时的请求，连接层的问题会暴露得更快：

```bash
# 设定5秒超时，快速判断连通性
curl -x http://[宿主机IP]:[代理端口] https://www.google.com -m 5
```

三种返回要分开读。超时（Timeout）说明物理机防火墙拦了或者路由不可达，拒绝连接（Refused）说明代理根本没在那个端口监听，只有返回 HTML 才说明链路和防火墙都通了。

## 四、那次排障的完整记录

| 步骤 | 操作/命令 | 反馈结果 | 诊断结论 |
| :--- | :--- | :--- | :--- |
| 1 | `ping 192.168.118.1 -c 4` | `100% packet loss` | 误导信息，ICMP 被防火墙屏蔽，忽略此报错。 |
| 2 | `netstat -ano`（宿主机） | `TCP 0.0.0.0:7897 LISTENING` | 宿主机代理监听正常，排除代理软件设置问题。 |
| 3 | `curl -x ... -m 5` | `Failed to connect after 132959 ms` | 症结确认，流量被宿主机墙或路由阻断。 |
| 4 | 临时关闭防火墙 | - | - |
| 5 | `curl -x ... -m 5` | `Returns HTML Data` | TCP 握手成功，链路打通，确认为防火墙拦截。 |
| 6 | 重新开启防火墙 + 添加入站规则 | - | - |
| 7 | `curl -x ... -m 5` | `Returns HTML Data` | 永久方案生效，无需关闭防火墙即可稳定使用。 |
| 8 | `git clone ...` | `Cloning into ...` | 业务正常，代理配置生效。 |

第 3 步那串 `Failed to connect after 132959 ms` 值得单独看。表里的结论是流量被宿主机的墙或路由阻断，不是虚拟机自己断网，那下一步就该去关一次防火墙验证。第 4 步关掉之后再 curl 一次就通了，这一步只用来确认症结，不能当方案留着。

## 五、真正的修法，只给一个端口放入站

临时关掉防火墙能立刻验证问题，把它留着就是安全隐患，正确做法是重新开启防火墙，单独为代理端口添加一条入站规则，只允许虚拟机访问这一个端口。以管理员身份打开 CMD 执行：

```bash
netsh advfirewall firewall add rule name="Clash Proxy for VM" dir=in action=allow protocol=TCP localport=7897
```

`localport` 要换成你代理软件实际用的端口，代理把 HTTP 和 SOCKS5 分成两个端口的话，这两条规则得各加一次，其余几个参数照抄命令里那串就行。

| 参数 | 含义 |
| :--- | :--- |
| `name` | 规则名称（可自定义，方便识别） |
| `dir=in` | 入站规则（允许外部设备访问本机） |
| `action=allow` | 放行动作 |
| `protocol=TCP` | TCP协议（代理通常使用TCP） |
| `localport=7897` | 监听的端口号（务必与你代理软件的实际端口一致） |

不想敲命令也可以用图形界面，入口在 Windows Defender 防火墙的高级设置里，顺着向导走七步，配置文件要覆盖专用和公用，这样各种网络环境下都生效。

1. 打开 "Windows Defender 防火墙"，点击左侧"高级设置"。
2. 点击"入站规则"，右侧点击"新建规则..."。
3. 规则类型选择"端口"，下一步。
4. 协议选择 TCP，特定本地端口填写你的代理端口号（如 `7897`），下一步。
5. 操作选择"允许连接"，下一步。
6. 配置文件勾选"专用"和"公用"（确保所有网络环境生效），下一步。
7. 输入规则名称（如 `Clash Proxy for VM`），完成。

规则建完在入站规则列表里确认状态是已启用，回到 Ubuntu 再执行 `curl -x http://[宿主机IP]:[端口] https://www.google.com -m 5`，还通就说明规则生效，而且防火墙始终没关。

## 六、Git 这一层单独配

网络通了，Git 还有自己的一层，而这一层只该影响 Git。只给 Git 配代理，不动系统全局环境，其它程序的路由不受影响：

```bash
# 配置代理（请替换IP和端口）
git config --global http.proxy http://192.168.118.1:7897
git config --global https.proxy http://192.168.118.1:7897

# 验证配置
git config --global --get http.proxy
git config --global --get https.proxy
```

克隆完或者不再需要访问外网的时候记得清掉。否则公司内网的 GitLab 和私有仓库也会一并被送进代理，表现反而是内网地址连不上：

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

## 七、几个后来才踩到的坑

- IP 会漂。VMnet8 虚拟网卡的 IP（本例是 `192.168.118.1`）会随虚拟机重启或者 DHCP 重新分配变化，下次不通先在宿主机上用 `ipconfig` 确认一遍，别照着旧地址排查。
- 端口要一致。入站规则里的端口必须和代理实际监听的 `7897` 完全相同，代理同时开 HTTP 和 SOCKS5 时要分别添加。
- TUN 模式可以省掉 Git 代理这一步，Clash Meta 这类内核能让虚拟机流量直接由代理接管，代价是要留意系统路由表冲突。
- 大仓库用 `git clone --depth=1` 浅克隆，代理带宽有限的时候不要拉全量历史，容易一直没响应。
- 换代理或者改端口时，先删旧规则再加新规则：
    ```bash
    netsh advfirewall firewall delete rule name="Clash Proxy for VM"
    ```

## 八、如果重来一次，顺序应该反过来

如果再来一次，我会按链路层、传输层、应用层三层往上查。先确认虚拟机拿到了 IP、NAT 模式正常，再看代理有没有在 `0.0.0.0` 上监听、`curl` 能不能握手，最后才查 Git 的代理配置和 DNS 解析对不对。这次绕远是因为把第一层的 ping 当成了结论，而真正的原因基本都落在宿主机的防火墙策略和代理软件的监听范围这两处。

`curl -x` 加一条 `netsh advfirewall` 入站规则，这套组合的意义是从反复开关防火墙变成只放行一个端口，配置一次就能长期用下去。适用系统是 Windows 10/11 + VMware Workstation/Player + Ubuntu 20.04 以上。
