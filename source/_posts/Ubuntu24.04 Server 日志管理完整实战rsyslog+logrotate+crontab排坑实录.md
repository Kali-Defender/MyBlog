---
title: Ubuntu24.04 Server 日志管理完整实战rsyslog+logrotate+crontab排坑实录
date: 2026/8/21
categories: 
  - 运维基础  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Linux
  - 日志管理
banner: /img/head.png

description: 用 journalctl、rsyslog、logrotate、crontab 把 Ubuntu 24.04 的日志管成一条链，记下时区、行尾注释与切割跳过这几个坑。
---

这次的环境是 Ubuntu 24.04 Server 纯净安装，只有一个 ubuntu 用户，没有图形界面，root 也不让直接登录，所以命令前面都带 sudo。需求摊开很朴素，系统日志要看得见，自研脚本的输出要落地，日志文件不能把磁盘吃满，每天的巡检最好有程序替我跑，四件事正好对上 journald、rsyslog、logrotate、crontab 四个东西。

Ubuntu 24.04 用的是 `systemd-journald + rsyslog` 的双日志体系，journald 存二进制，rsyslog 往 /var/log 写文本，两套都得会。很多教程还停在 CentOS 和旧版 Ubuntu 上，照抄会撞版本差异，我这次踩到的几个坑大半就落在这上面。

## 一、日志目录先摸一遍

登机器以后我习惯先进 /var/log 看一眼，目录里有哪些文件、谁最近在写、哪个已经长得很大，这一步比上来就 grep 顶用。文件名也要先对上，Ubuntu 的全局日志叫 syslog，认证日志叫 auth.log，CentOS 那边是 messages 和 secure，名字抄错了后面所有命令都在空跑。

```bash
cd /var/log
ls -lh
```

ls 的输出里我盯两个文件，syslog 收全量系统事件，auth.log 记 ssh 登录、sudo 提权和认证失败，刚装完的系统上它们就是下面这个样子。

![syslog](/img/Linux2/syslog.png)
![auth](/img/Linux2/auth.png)

日常排查就两个动作，tail 看尾巴，最近 50 行够判断系统当下的状态，grep 捞关键词，error 和 warn 分两遍捞，认证失败再单独捞一遍，auth.log 里成片的 failed 是入侵排查的起点。

```bash
# 查看最近50行系统全局日志，排查系统运行异常
tail -n 50 /var/log/syslog
# 查看最近50行认证日志，排查ssh登录、sudo提权、入侵异常
tail -n 50 /var/log/auth.log
```

```bash
tail -f /var/log/syslog
```

```bash
# 过滤系统所有错误日志
grep -i "error" /var/log/syslog
# 过滤系统所有警告日志
grep -i "warn" /var/log/syslog
# 过滤登录、认证失败日志（入侵排查重点）
grep -i "failed" /var/log/auth.log
```

`tail -f` 是实时滚动，问题正在复现的时候盯它，看够了按 Ctrl+C 收工，别指望它自己结束，grep 加 -i 忽略大小写，Error 和 error 都能捞出来。

## 二、journald 存的另一半

journald 是 systemd 自带的二进制日志，服务闪退、启动失败这类问题从它这里查最直接，进程输出到标准输出的东西只有它记着。rsyslog 落地的是文本，方便 grep 和 tail 处理，所以两套都要用，查系统级故障我优先 journald，翻业务关键词我回到 /var/log 里找那份文本。

```bash
journalctl -b
journalctl -p err
journalctl -f
journalctl -u sshd
journalctl -u sshd --no-pager
```

`-b` 只取本次开机，`-p err` 把级别压到错误，`-f` 跟实时，`-u` 指定服务。`-u sshd --no-pager` 是我后来加的习惯，sshd 起不来的时候日志动辄几百行，不让它接管分页器能一口气看全，写在脚本里也不用担心卡在 less 里等人按键。

## 三、业务日志交给 rsyslog，第一坑是时区

自研程序和 shell 脚本的输出可以整包交给 rsyslog，省得自己在脚本里写重定向和轮转。做法是挑一个空闲的日志设施位，local6 专给自定义业务用，然后在主配置末尾加一行规则，把这个设施的消息落到指定文件，动配置之前先备份，坏了能一键回滚。

```bash
sudo cp /etc/rsyslog.conf /etc/rsyslog.conf.bak
```

```bash
sudo vim /etc/rsyslog.conf
```

vim 里加在主配置文件末尾的就是下面这一行，`local6.*` 把这个设施所有级别的消息都写进 mytest.log，注释已经把用途写在那儿了。

```bash
# 自定义业务日志：所有local6级别日志落地到指定文件
local6.*    /var/log/mytest.log
```

改完先校验语法再重启，`sudo rsyslogd -N1` 在 Ubuntu 24.04 上可用，没有输出代表语法正常，这个判断有点反直觉，安静才是好消息。

```bash
# 校验配置语法，无输出代表正常
sudo rsyslogd -N1
# 重启日志服务生效
sudo systemctl restart rsyslog
# 查看服务运行状态
sudo systemctl status rsyslog
```

验证用一条 logger 就够了，local6.info 这个级别正好被刚才那行规则接住，写进去的内容应该立刻出现在 mytest.log 里。

```bash
logger -p local6.info "Business log test: 2026 system running normal"
```

```bash
cat /var/log/mytest.log
```

第一次 cat 出来的时间跟我手表差了八小时，日期是对的，时分全错，我一开始怀疑 logger 的格式参数，又去翻 rsyslog 的时间模板，折腾半天没找到问题。

真正的原因在系统时区，Ubuntu 24.04 Server 纯净版默认 UTC，rsyslog 直接读系统时区生成时间戳，所以文件里写的是 UTC 时间，跟北京时间差八小时，第一张是日志里的那一行，第二张是系统时区的设置，对一下就看出来源。

![时间错误](/img/Linux2/time.png)
![时区](/img/Linux2/timezone.png)

改一条命令就完事，改完顺手看一眼 timedatectl 的输出，确认时区已经是 Asia/Shanghai，再重新写一条日志验证，时间戳就跟本地时间对上了。

```bash
sudo timedatectl set-timezone Asia/Shanghai
# 验证时区
timedatectl
# 再次测试写日志
logger -p local6.info "Business log: 北京时间时区校准完成"
cat /var/log/mytest.log
```

这件事让我改了装机的顺序，新机器落地第一件事就是校准时区，晚一天校准，前面那天的日志就永远带着时差，事后追一个故障时间点还得自己减八小时。

## 四、logrotate 连着踩三个坑

业务日志天天长，mytest.log 这种文件在生产上放几个月就能吃满根分区，logrotate 负责按天切、压缩、只留最近几份。业务规则不要写进 logrotate.conf 主配置，全部丢到 /etc/logrotate.d/ 下面，一个业务一个文件，主配置改坏了也不影响它，配置内容照下面这份写，行尾别加中文说明。

```bash
cd /etc/logrotate.d/
```

```bash
sudo vim mytest
```

```bash
/var/log/mytest.log {
    su root root
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 0644 root root
}
```

- `su root root` 以 root 用户执行轮转，适配 Ubuntu 24.04 的安全校验
- `daily` 按天轮转
- `rotate 7` 保留 7 份历史日志
- `compress` gzip 压缩历史日志，省磁盘
- `missingok` 日志文件不存在也不报错
- `notifempty` 空文件不轮转
- `create 0644 root root` 轮转后新建文件的权限和属主

这里连着踩了三个坑，都在 logrotate 上。注释那条最冤，我图省事在 `create 0644 root root` 后面补了句中文说明，解析到行尾就报错，整段规则不生效，注释必须另起一行。

执行身份那条最隐蔽，新版给 /var/log 加了组可写权限，logrotate 判定父目录不安全就跳过切割，一条日志都不动，解法是在配置里写 `su root root`。校验参数那条来自老教程，-N 在 Ubuntu 24.04 上已经移除，调试只剩 `logrotate-d` 这一种写法。

```bash
sudo logrotate -d /etc/logrotate.d/mytest
```

`-d` 是 dry run，把每一步打算做什么打出来，语法错、路径不存在、权限不安全都在这份输出里显形，而且它不动文件，比直接上手切安全。

```bash
sudo logrotate -vf /etc/logrotate.d/mytest
```

`-vf` 是 verbose 加 force，不等定时任务、立刻切一次，验证配置和看效果都用它，切完用 ls 确认目录里多了什么，比读日志输出直观。

```bash
ls -lh /var/log/ | grep mytest
```

然后我等来的是空结果，目录里还是只有 mytest.log 一个文件。原因说简单也简单，文件太小，logrotate 认为没必要轮转，notifempty 又让它连空文件都跳过，测试想看到效果得先把文件喂大。

![日志结果](/img/Linux2/result.png)

补日志的办法是循环写一千行，每条都走 local6 进 mytest.log，灌完再看一次目录，体积就上去了，这时候再去切才有东西可切。

```bash
# 循环写入1000行日志，制造大文件
for i in {1..1000};do logger -p local6.info "test log $i";done
```

```bash
ls -lh /var/log/ | grep mytest
```

```bash
sudo logrotate -vf /etc/logrotate.d/mytest
```

```bash
ls -lh /var/log/ | grep mytest
```

![切割前](/img/Linux2/before.png)
![切割后](img/Linux2/after.png)

第一张是切割前，目录里只有一个 mytest.log，日志全堆在一起，第二张是切割后，多出来 mytest.log.1.gz，原来的 mytest.log 变成一个全新的空文件，权限和属主就是配置里 create 那行给的 0644 root root。

## 五、crontab 把巡检交出去

手工 grep 每天来一遍不现实，漏一次可能就漏掉入侵的第一行。巡检脚本的思路是把四类日志各捞最近二十行，拼成一份带时间戳的报告，报告放 /opt/logcheck，由 cron 每小时跑一次，再挂一条每天凌晨的任务清掉七天前的旧报告。

```bash
sudo mkdir -p /opt/logcheck
sudo vim /opt/logcheck/check_log.sh
```

脚本内容照抄就行，路径和文件名都写死在开头几行，要改目录得连 REPORT 一起改，否则 cron 里那条 find 清理的就不是同一批文件。

```bash
#!/bin/bash
# 系统日志定时巡检脚本（Ubuntu24.04专用）
# 定义巡检报告文件名（带时间戳）
TIME=$(date +%Y-%m-%d_%H-%M)
LOG_DIR="/var/log"
REPORT="/opt/logcheck/report_${TIME}.log"

# 写入巡检头部信息
echo "===================== 服务器日志定时巡检报告 =====================" > $REPORT
echo "巡检时间：${TIME}" >> $REPORT
echo "==================================================================" >> $REPORT

# 1. 检测系统错误日志
echo -e "\n【1. 系统Error错误日志】" >> $REPORT
grep -i "error" $LOG_DIR/syslog | tail -20 >> $REPORT

# 2. 检测系统警告日志
echo -e "\n【2. 系统Warn警告日志】" >> $REPORT
grep -i "warn" $LOG_DIR/syslog | tail -20 >> $REPORT

# 3. 检测登录失败、暴力破解异常
echo -e "\n【3. 账号登录异常日志】" >> $REPORT
grep -i "failed" $LOG_DIR/auth.log | tail -20 >> $REPORT

# 4. 检测自定义业务日志异常
echo -e "\n【4. 自定义业务日志异常】" >> $REPORT
grep -i "error\|fail" $LOG_DIR/mytest.log | tail -20 >> $REPORT

echo -e "\n===================== 巡检结束 =====================" >> $REPORT
```

第四条里的或条件写成 `error\|fail`，反斜杠不能丢，丢了这条 grep 只会去匹配一个带竖线的字符串，什么都捞不到。脚本写完先给执行权限，再手动跑一次，确认报告真的生成了才轮到 cron。

```bash
sudo chmod +x /opt/logcheck/check_log.sh
```

```bash
sudo /opt/logcheck/check_log.sh
# 查看生成的巡检报告
ls /opt/logcheck/
cat /opt/logcheck/report_$(date +%Y-%m-%d_%H-%M).log
```

手动跑通以后才轮到定时任务，`crontab -e` 编辑当前用户的任务，第一次打开会问用哪个编辑器，选 vim.basic 就行，然后往文件末尾加两条规则。

```bash
crontab -e
```

![第一次编辑](/img/Linux2/first.png)

```bash
# 每小时第0分钟自动执行日志巡检
0 * * * * /opt/logcheck/check_log.sh >/dev/null 2>&1

# 每天凌晨2点清理7天前巡检报告，防止报告占满磁盘
0 2 * * * find /opt/logcheck/ -name "report_*.log" -mtime +7 -delete
```

第一条后面的 `>/dev/null 2>&1` 不是装饰，巡检结果已经进了报告文件，标准输出和错误再往外丢，cron 才不会每天往邮箱里塞一堆东西。第二条只清七天前的报告，删除条件是文件名匹配 report_*.log，删早了会丢证据。

验证要看三处，`crontab -l` 确认规则写进去了，`systemctl status cron` 确认服务在跑，最后翻执行日志确认任务真的被触发过。测试阶段可以把第一条改成 `*/1 * * * *` 每分钟跑一次，等报告文件按分钟长大，再改回每小时。

```bash
# 查看当前用户所有定时任务
crontab -l
# 查看crontab服务状态（root权限）
sudo systemctl status cron
# cron任务执行日志
sudo tail -f /var/log/cron.log
```

cron 不执行脚本，先看脚本写的是不是绝对路径、有没有执行权限，再翻 /var/log/cron.log 看任务到底跑没跑，权限那条最容易犯。

## 六、坑位清单

1. 系统时区默认 UTC，日志时间差八小时，`timedatectl set-timezone Asia/Shanghai` 校准。
2. logrotate 配置不支持行尾中文注释，注释必须单独一行，否则整段规则解析失败。
3. /var/log 组可写，logrotate 判定父目录不安全会直接跳过切割，配置里要加 `su root root`。
4. -N 校验参数在 Ubuntu 24.04 已移除，调试改用 `logrotate-d` 模式。
5. 空文件或过小的文件不会轮转，测试前先循环灌一千行日志。
6. cron 任务不执行，先查脚本绝对路径和执行权限，再看 /var/log/cron.log。

这几条里只有第一条算新知识，其余都是流程，改配置先备份、改完先校验、测试环境验证过再上生产。时区校准我挪到了装机第一步，因为日志时间是后面所有排查的坐标系。
