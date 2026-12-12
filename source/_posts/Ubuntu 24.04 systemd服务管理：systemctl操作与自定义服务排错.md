---
title: Ubuntu 24.04 systemd服务管理：systemctl操作与自定义服务排错
date: 2026/8/21
categories: 
  - 运维基础  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Linux
  - 服务管理
banner: /img/head.png

description: 用 ssh 和 nginx 走一遍 systemctl 的日常操作，再拆开两次真实翻车：自定义服务报 203/EXEC 到底差在哪，mask 提示文件已存在为什么不是故障。
---

环境是 Ubuntu 24.04 Server，普通 ubuntu 用户操作，没有 root 直接登录，命令前面都带 sudo。下面这些是运维每天都会碰到的操作，两个服务足够把 systemctl 的脾气摸清楚，先装上练习用的 `openssh-server` 和 nginx，后面的操作都围着它们转。

```bash
# 更新源
sudo apt update
# 安装ssh服务
sudo apt install openssh-server -y
# 安装nginx（web服务，运维核心服务）
sudo apt install nginx -y
```

## 一、服务名和两个退出键

Ubuntu 的 SSH 服务叫 `ssh`，CentOS 上叫 `sshd`，旧教程照抄会直接提示 Unit sshd.service could not be found。另一件小事是退出，`systemctl status` 的界面要按 `q` 才退得出来，`journalctl -u nginx -f` 的实时日志按 `Ctrl+C` 停，第一次用的人经常在终端里干等它自己结束。

## 二、status 里该看哪几行

线上服务出问题，第一步永远是看它还活着没有，status 输出里盯三样东西就够了，Active 状态是 running 还是 dead、启动时间、主进程 PID，三个信息合起来能判断它是挂了、刚重启过还是压根没起来，命令本身是 `systemctl status xxx`，xxx 换成服务名。

```bash
# 1. 查看nginx详细运行状态（重点观察：running/dead、启动时间、进程PID）
sudo systemctl status nginx
# 2. 查看ssh服务状态
sudo systemctl status ssh
# 3. 列出所有设置开机自启的服务
sudo systemctl list-unit-files --type=service | grep enabled
# 4. 判断服务是否开机自启（脚本、自动化排查常用）
sudo systemctl is-enabled nginx
sudo systemctl is-enabled ssh
```

要批量确认哪些服务开机自启，用 list-unit-files 配 grep；脚本里判断单个服务，用 is-enabled 更干净，它只回一个 enabled 或者 disabled。

## 三、启停和 reload 的取舍

日常操作就四条，停、启、重启、重载，真正需要想一下的是后两个。restart 会把进程彻底杀掉再拉起来，挂在上面的业务连接全断；reload 只是让进程重新读一遍配置，连接不断。我改 nginx 配置时如果只是加个 server 块，一律 reload，只有进程本身卡死才 restart。

```bash
# 1. 停止服务
sudo systemctl stop nginx
# 查看状态验证
sudo systemctl status nginx
# 2. 启动服务
sudo systemctl start nginx
# 3. 重启服务（会断开业务，服务卡死异常时使用）
sudo systemctl restart nginx
# 4. 重载配置（平滑生效，不中断业务，修改配置后优先使用）
sudo systemctl reload nginx
```

## 四、开机自启跟运行状态是两回事

`start/stop` 管的是现在跑不跑，`enable/disable` 管的是下次开机跑不跑，两者互不影响，这是新手最容易混的一对。disable --now 把两件事一起做掉，故障维护时很顺手。

```bash
# 1. 设置开机自启
sudo systemctl enable nginx
# 2. 关闭开机自启
sudo systemctl disable nginx
# 3. 同时关闭开机自启并且立刻停止服务，故障维护常用
sudo systemctl disable --now nginx
```

## 五、日志才是根因所在

status 只告诉你服务死了，死因在 journalctl 里。-u 指定服务，-f 实时滚动，--since today 看今天开机以来的全部输出，这三条基本覆盖了排错要用的场景。

```bash
# 1. 查看nginx服务日志，排错首选
sudo journalctl -u nginx
# 2. 实时滚动跟踪日志，线上问题实时排查
sudo journalctl -u nginx -f
# 3. 查看本次开机以来该服务全部日志
sudo journalctl -u nginx --since today
```

## 六、nginx 配置改坏之后

练的时候我故意把 nginx.conf 改坏，删掉一段或者写错一个分号，restart 立刻失败，终端只丢下一句 Job for nginx.service failed，具体哪一行错还得翻日志。

```bash
# 修改配置，可以故意写错语法，也可以直接删除部分配置内容
sudo vim /etc/nginx/nginx.conf
# 尝试重启服务，会启动失败
sudo systemctl restart nginx
# 通过服务日志排查问题
sudo journalctl -u nginx
```

重启时的报错和日志里指出的行号是下面两张图，日志会直接给出出错的文件和原因。
![nginx报错信息](/img/Linux2/error.png)
![nginx日志信息](/img/Linux2/rizhi.png)

修的时候分两种情况。只是语法写错、自己改的内容还想留着，先跑 `nginx -t`，它会把错误行号和原因打出来，照着改就行；配置已经改得面目全非，直接重装回出厂状态最快，Ubuntu 没有 `.default` 备份模板，网上那套 cp 模板的办法在这儿用不了。我的判断是，动手改配置之前先 `nginx -t`，比 restart 失败再回头查省时间，也少一次业务中断。

```bash
# Ubuntu应急恢复默认nginx配置
sudo apt reinstall nginx -y
# 校验配置是否合法
nginx -t
# 平滑重载配置恢复业务
sudo systemctl reload nginx
# 确认服务状态
sudo systemctl status nginx
```

## 七、自定义服务，203/EXEC 那次

把自己写的脚本交给 systemd 托管是常规需求，脚本放 /opt，unit 放 /etc/systemd/system，流程就三步，写脚本、写 unit、daemon-reload。脚本本身很简单，每五秒往日志文件里写一行运行状态。

```bash
sudo vim /opt/test_server.sh
```

```bash
#!/bin/bash
while true
do
    echo "服务正常运行 $(date)" >> /opt/server_log.txt
    sleep 5
done
```

```bash
sudo chmod 755 /opt/test_server.sh
sudo chown root:root /opt/test_server.sh
```

```bash
sudo vim /etc/systemd/system/test.service
```

unit 文件里有两行值得留意，Restart=always 让进程退出后自动拉起，RestartSec=3 是重试间隔，生产上这两个参数比什么都实用。

```ini
[Unit]
Description=自定义业务测试服务
After=network.target

[Service]
Type=simple
ExecStart=/opt/test_server.sh
# 服务崩溃自动重启，生产非常常用
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

改完 unit 必须 daemon-reload，systemd 才会读到新文件，然后 start、enable，再看 status。

```bash
# 重新加载systemd配置
sudo systemctl daemon-reload
# 启动自定义服务
sudo systemctl start test
# 设置开机自启
sudo systemctl enable test
# 查看服务运行状态
sudo systemctl status test
```

第一次我就栽在这儿。脚本是用普通用户 vim 建的，chmod 755 做了，chown 到 root:root 也做了，服务还是起一阵退一阵，status 里反复出现 activating (auto-restart)，主进程那一行直接给 `Main PID: xxx (code=exited, status=203/EXEC)`。
![自定义服务203EXEC报错](/img/Linux2/203EXEC.png)

203/EXEC 的意思是 systemd 没法执行 ExecStart 指向的那个文件。systemd 系统服务以 root 身份运行，可普通用户创建的脚本带了一层看不见的隔离标记，事后改权限、改属主都抹不掉。解法是删掉重建，用 sudo 直接以 root 身份写文件，再 reload、restart，服务才老实。

```bash
# 1. 删除普通用户创建的旧脚本（带有隐性隔离BUG）
sudo rm -f /opt/test_server.sh
# 2. sudo以root身份重建脚本
sudo vim /opt/test_server.sh
# 粘贴脚本内容后，加固权限
sudo chmod 755 /opt/test_server.sh
sudo chown root:root /opt/test_server.sh
# 重载systemd配置，重启服务
sudo systemctl daemon-reload
sudo systemctl restart test
# 验证状态
sudo systemctl status test
```

重建之后重启服务，status 里能看到它正常跑起来，不会再反复退出。
![服务成功](/img/Linux2/success.png)

## 八、验证自动重启

验证的办法很直接，ps 找到业务进程，kill -9 掉，看 systemd 有没有在三秒内把它拉回来。两个细节要注意，`ps -ef | grep test_server.sh` 会把自己的 grep 进程也列出来，别当成业务进程；服务一直起不来的时候，进程一闪就没，ps 根本抓不到，只能看 status。

```bash
# 查找进程PID
ps -ef | grep test_server.sh
# 杀死业务进程，观察是否自动拉起
sudo kill -9 对应业务PID
# 再次查看服务状态，验证自动重启效果
sudo systemctl status test
```

杀掉进程之后，等三四秒再看 status，能看到它已经被重新拉起来。
![服务管理根源](/img/Linux2/auto.png)

## 九、mask 的那句提示不是错误

想彻底禁掉一个服务用 mask，它的原理是建一个指向 /dev/null 的软链接。对我们手动放进 `/etc/systemd/system/` 的自定义 unit，mask 会报 File /etc/systemd/system/test.service already exists.，很多人以为失败了，其实文件本来就在那儿，这句提示属于正常现象。unmask 更安静，执行完没有任何输出，那代表成功了，启停和开机自启都恢复原样。

```bash
# mask：彻底屏蔽服务，无法start、enable
sudo systemctl mask test
# unmask：解除屏蔽
sudo systemctl unmask test
```

对自定义 unit 执行 mask，终端给出的提示是这样的，并不是执行失败。
![屏蔽报错](/img/Linux2/mask.png)

systemctl 的命令其实不多，坑都在语义上，start 和 enable 不是一回事，restart 和 reload 不是一回事，mask 的报错也不是报错。把这几个分清楚，出故障的时候手就不慌。
