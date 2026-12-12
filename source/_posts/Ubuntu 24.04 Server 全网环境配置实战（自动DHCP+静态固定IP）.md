---
title: Ubuntu 24.04 Server 全网环境配置实战（自动DHCP+静态固定IP）
date: 2026/8/17
categories: 
  - 运维基础  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Linux
  - 网络配置
banner: /img/head.png

description: 装完 Ubuntu 24.04 Server 没有图形化网络界面，只能改 netplan：DHCP 怎么确认、静态 IP 模板与缩进坑、先 try 后 apply 的完整流程。
---

装完 Ubuntu 24.04 Server LTS，第一件让人愣住的事是没有图形化网络设置，改 IP 只能碰 netplan。20.04 之后系统就统一用 netplan 管网络，传统的 /etc/network/interfaces 已经废弃，网上那些旧教程在 24.04 上照抄多半不生效。

先想清楚这台机器要什么，临时测试机、随手起的虚拟机用 DHCP 省事，开机自动从路由器拿地址，缺点是重启或者重启网络之后地址可能变，远程连上去干活就不合适；服务器、要长期 SSH 的机器必须写静态地址，不然某天地址一变，连不上只能去机房。

## 一、先看现在是什么模式

netplan 的配置文件都放在 `/etc/netplan/` 下，文件名每台机器不一样，常见的是 00-installer-config.yaml 或者 01-network-manager-all.yaml，先列目录再决定改哪个。

```bash
# 查看netplan配置文件
ls /etc/netplan/

# 查看配置文件内容（替换为你自己的文件名）
cat /etc/netplan/xxx.yaml
```

打开文件看到 `dhcp4: true`，说明这台机器现在是 IPv4 自动获取，也就是 DHCP 模式，不用再写别的。

## 二、静态地址怎么写

改静态要先把 dhcp4 关掉，再补上地址、网关、DNS 三段。缩进必须用空格，Tab 一律不行，yaml 靠缩进认层级，一个 Tab 就能让整份配置报错。

```bash
# 编辑网络配置文件
vim /etc/netplan/xxx.yaml
```

官方示例里 nameservers 的缩进位置不一定对，照着抄会 DNS 失效。下面这份把 nameservers 放在和网卡同级的位置，可以直接用，地址换成自己网段的。

```yaml
network: 
  version: 2 
  ethernets: 
    ens33:      # 网卡名称（通过ip a可查看自己的网卡名）
      dhcp4: false  # 关闭自动DHCP，开启静态IP
      addresses: 
        - 192.168.118.134/24  # 本机静态IP+子网掩码
      routes: 
        - to: default 
          via: 192.168.118.2   # 网关地址
      nameservers: 
        addresses: 
          - 223.5.5.5       # 阿里公共DNS
          - 114.114.114.114 # 国内通用DNS
```

几个参数值得单独说，写错一个都是连着不上的结果，网卡名 ens33 是 VMware 的默认名，物理机上可能是 eth0 或 enp0s3，用 `ip a` 看真实名字再替换；地址后面的 /24 对应 255.255.255.0，网段不同要一起改；网关必须和局域网一致，填错了地址配得再对也出不去；DNS 选国内的公共地址，能解决 ping 得通 IP 却打不开网页的问题。

## 三、别急着 apply

改完直接 `netplan apply` 是新手最常见的翻车方式，配置里一个缩进错误，网络当场就断，而人往往是通过 SSH 连上去的，断了就再也回不来，所以正确的顺序是先让系统试跑一遍。

```bash
netplan try
```

它会把新配置临时生效一段时间，出现 Configuration accepted 说明语法和连通性都过了，按回车确认；报错会指到具体行号，基本都是缩进、参数拼写或者地址写错。试跑通过之后执行 `netplan apply`，配置永久生效，不用重启服务器。

## 四、验证真的通了

```bash
# 查看本机IP地址
ip a

# 测试外网连通性
ping www.baidu.com
```

`ip a` 看地址有没有按预期挂上去，ping 外网看 DNS 和路由通不通，两条都过才算配完，少一条都是假通。

## 五、几个容易踩的点

踩得最多的是 yaml 缩进，层级之间统一用两个或四个空格，全文保持一致，别一半两个一半四个。nameservers 必须和网卡名同级，缩进错位是最隐蔽的一种，命令不报错但 DNS 不生效。地址网段要跟宿主机局域网一致，网关填错的表现是 IP 有了、外网不通。最后一条还是那句，生产环境先 try 再 apply，多花的十几秒能省一次断网。

我的判断是，测试机要省事就用 DHCP，服务器要稳定就写静态，选错场景才出事；真正容易翻车的是改配置这一步，慢一点比返工快。
