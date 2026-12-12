---
title: Ubuntu24.04 tar备份恢复实战踩坑全记录——从备份、增量、rsync到单文件精准恢复（大量真实报错现场）
date: 2026/8/21
categories: 
  - 运维基础  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Linux
  - 日志管理
banner: /img/head.png
description: 在 Ubuntu 24.04 虚拟机上把 tar 全量、增量、rsync 与 crontab 各跑一遍，恢复时撞上路径嵌套、假性恢复和 sudo 重定向权限，记下排查过程与取舍。
---

## 一、先造一个能搞坏的现场

Ubuntu24.04 Server 装完系统，我先造了个假业务目录，放配置、日志和一个 10M 的库文件，模拟线上配置、日志、数据分开的部署形态。真机上我不敢拿 /etc 这么玩，虚拟机坏了重装一遍就行，后面所有报错都是在这个目录里真删真恢复弄出来的。

```bash
# 创建业务测试目录
mkdir -p ~/project/{config,log,data}
# 生成模拟配置文件、日志文件
echo "server_port=8080" > ~/project/config/app.conf
echo "2026-08-21 service start success" > ~/project/log/service.log
dd if=/dev/zero of=~/project/data/test.db bs=1M count=10
```

## 二、第一次恢复栽在路径嵌套

按最朴素的写法打一个整包，接着 rm -rf 把 `~/project` 删掉，模拟一次手滑，再从包里往回解。解压没报错，可我 `ls ~/project` 什么都看不到，业务目录像凭空没了。

```bash
# 备份整个 project 业务目录，附加日期后缀便于版本管理
tar -zcvf project_full_$(date +%Y%m%d).tar.gz ~/project/
```

```bash
rm -rf ~/project
```

翻包内路径才看明白，打包用的是 `~/project` 这种带家目录的写法，包里真实路径是 `home/ubuntu/project/xxx`，直接解压会就地展开成 `~/home/ubuntu/project`，所以 `ls ~/project` 是空的。

`--strip-components=2` 丢掉前面两层 `home、ubuntu`，只把 project 释放到家目录，改完再 `ls ~/project`，config、log、data 都在。

```bash
# ❌错误写法（原教程坑：会解压到 ~/home/ubuntu/project，目录嵌套，找不到业务目录）
tar -zxvf project_full_*.tar.gz -C ~/

# ✅正确生产写法：--strip-components 剥离路径前缀，精准恢复到用户家目录
tar -zxvf project_full_*.tar.gz --strip-components=2 -C ~/
```

![正确答案](/img/Linux2/daan.png)

## 三、只丢一个文件时怎么捞

整个目录恢复稳了，我又试了只丢一个配置文件的场景，删掉 `~/project/config/app.conf` 就够了。动手前先用 `tar -ztvf` 看包里的真实路径，再照着包内路径下单文件恢复，写成 `~/project/xxx` 这种系统路径，tar 只会回一句 `Not found in archive`。

```bash
# 模拟误删核心配置文件
rm -rf ~/project/config/app.conf

# 第一步：务必查看压缩包内部真实路径（关键！杜绝报错）
tar -ztvf project_full_*.tar.gz

# ✅正确单文件恢复命令：填写【压缩包内部真实路径】，不是系统磁盘路径
# 包内路径为：home/ubuntu/project/config/app.conf
tar -zxvf project_full_*.tar.gz home/ubuntu/project/config/app.conf --strip-components=2 -C ~/

# 校验恢复
ls ~/project/config/
```

路径写错和写对的对比在下面两张图里，区别只在参数填的是包内路径还是系统路径，`ls ~/project/config/` 里能看到 app.conf 回来，这一轮才算过关。

![路径错误](/img/Linux2/cuowulujing.png)
![正确路径](/img/Linux2/zhengquelujing.png)

## 四、增量与 rsync 先把日常兜住

同一天我还跑了增量，理由很实际，全量包一份一份堆在磁盘上吃不消。第一次打包带 `--listed-incremental=backup.snap`，tar 把每个文件的状态写进这份快照，之后同一条命令再跑只处理改动过的部分，省空间，适合日常定时备份。

```bash
tar -zcvf project_all.tar.gz ~/project --listed-incremental=backup.snap
```

快照落盘后我往 app.conf 末尾追加一行 new_config=123，别的文件没动，第二次打包的结果才有可比性。Ubuntu24.04 已经废弃 dump/restore 那套老工具，增量和异地同步基本靠 rsync，支持断点续传，业务数据备份里用得最多，改完日志再同步一遍，第二遍只传变化的部分。

```bash
echo "new_config=123" >> ~/project/config/app.conf
```

```bash
tar -zcvf project_inc.tar.gz ~/project --listed-incremental=backup.snap
```

```bash
# 将 project 完整同步到 backup 备份目录
rsync -avz ~/project/ ~/project_backup/
```

```bash
echo "update log" >> ~/project/log/service.log
rsync -avz ~/project/ ~/project_backup/
```

## 五、定时任务不能靠记性

备份靠人记不住，企业服务器上都是定时任务无人值守跑，分用户级和系统级两种。业务数据用用户级 crontab 就够，加一行每日凌晨两点打包 project，日期后缀靠 date 拼，百分号要写成 \%Y\%m\%d。

```bash
# 编辑个人定时任务
crontab -e
```

```bash
0 2 * * * /usr/bin/tar -zcvf /home/$USER/project_auto_$(date +\%Y\%m\%d).tar.gz /home/$USER/project/
```

系统级那条用 `sudo crontab -e` 打开，写法一样，只是时间挪到每周日凌晨三点，备份对象从业务目录换成 /etc，两条任务分开写，出事的时候也便于定位是哪条没跑。

```bash
sudo crontab -e
```

```bash
0 3 * * 0 /usr/bin/tar -zcvf /etc_backup_$(date +\%Y\%m\%d).tar.gz /etc/
```

## 六、/etc 的备份只用来捞单文件

改系统配置之前我先把 /etc 整个打了一份，命令和打业务目录一样，只是多了 sudo。生产上有条红线，/etc 的备份包严禁整包解压覆盖，全盘还原会把网络、SSH、账号权限一起重置，服务器当场瘫痪，所以这份包只用来做单文件精准恢复，坏哪个捞哪个。

```bash
sudo tar -zcvf etc_backup_$(date +%Y%m%d).tar.gz /etc/
```

## 七、sshd_config 被我改坏之后

生产上最高频的故障是有人把 sshd_config 改坏，人还挂在远程会话上，一重启就彻底失联。真到这一步先别重启，在备份包里把目标文件的路径找出来，路径写错了后面全是白费功夫。

```bash
# 筛选查看ssh配置文件在备份包内的路径
tar -ztvf etc_backup_*.tar.gz | grep sshd_config
```

为了把整条路走一遍，我先把 sshd_config 改坏。这里有个很多人踩过的坑，`sudo echo xxx > 文件` 会报权限拒绝，因为重定向是当前 shell 干的活，sudo 只提升它后面那条命令，得套一层 `sh -c`，也就是 `sh -c 'xxx > file'` 这种写法。

```bash
# 正确写法：sudo 无法直接配合 > 重定向，需要套 sh -c 提升整体权限
# 模拟改错配置、破坏原始 ssh 配置文件
sudo sh -c 'echo "error_config_test" > /etc/ssh/sshd_config'

# 查看文件已被篡改
cat /etc/ssh/sshd_config
```

第一次恢复我直接解压，tar 刷了一屏正常输出，可 cat 出来的还是我刚写坏的那份。文件根本没被替换，原因是 tar 解压时会比对 mtime，磁盘上现有文件比包里新，单加 --overwrite 也不覆盖，于是解压输出成功、内容完全不变的假性恢复就出现了。

文件真丢了才轮到 tar -O 出场，把指定文件吐到 stdout 再重定向新建，绕开时间比对，也不依赖系统模板。还有一条更要紧的，别 rm 删系统核心配置，/etc/ssh/sshd_config 删除后没有现成模板可复制，新版 openssh 不给你留退路，SSH 很容易直接瘫掉。

```bash
# ✅针对文件彻底丢失的终极恢复方案：tar -O输出到stdout，重定向新建文件
# 规避tar时间比对BUG，不需要依赖系统模板，重建丢失配置文件
sh -c 'tar -zxvf /home/ubuntu/etc_backup_20260821.tar.gz etc/ssh/sshd_config -O > /etc/ssh/sshd_config'

# sshd对权限极其严格，必须修复属主与权限，否则服务启动失败
chown root:root /etc/ssh/sshd_config
chmod 644 /etc/ssh/sshd_config
```

## 八、把 sshd 拉起来并确认

恢复完属主和权限都是新的，sshd 对这两项挑得厉害，不改回 root:root 和 644 服务起不来。校验分两步，先 cat 确认内容和备份时一致，再重启服务让配置真正生效。

```bash
# 校验配置已恢复为备份时的原始正确内容
cat /etc/ssh/sshd_config

# Ubuntu24.04 专属适配：服务名为 ssh 不是 sshd
# 配置损坏场景必须重启服务才能生效，reload 无法修复异常配置
sudo systemctl restart ssh

# 最终校验服务正常运行
systemctl status ssh
```

Ubuntu 的服务名是 `ssh.service`，不是 CentOS 习惯的 `sshd.service`，混用会提示 Unit not found，配置损坏严重的场景 reload 也不管用，必须 restart，最后 systemctl status 看一眼 active 才算收工。

## 九、复盘留下的几条判断

回头复盘，真正花时间的不是备份，是恢复。tar 单文件恢复只认压缩包内部路径，sudo 管不了重定向，解压成功而文件不变多半是 mtime 比对的假性恢复，这几条第一次全踩了一遍，现在每次恢复前都要先过一遍。

备份方案的分工也清楚了，tar 适合本地文件备份，rsync 适合增量同步和异地备份，crontab 负责把定时串起来。/etc 的备份不是为了整包还原，是为了在改坏单个文件时能捞回来。

还有个坑跟权限有关，切到 root 之后相对路径会失效，备份包放在普通用户家目录下就找不到，我是用 `find / -name "xxx.tar.gz"` 找出真实绝对路径的。另外别一急就 apt 重装软件救配置，版本不一致容易触发依赖锁死，把系统搞得更难看。

最后是我自己的取舍，模拟故障尽量只改内容、不删文件，环境报废一次修回来的成本比省下那几分钟高得多。备份之后一定要做恢复演练，没验证过的备份等于没有备份。
