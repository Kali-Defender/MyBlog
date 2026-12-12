---
title: Redis 无法写入？一次 MISCONF 报错与重启死锁的排查实录
date: 2026/11/18
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Redis
banner: /img/head.png
description: 源码安装的 Redis 把 dir 落在根目录，BGSAVE 失败触发写保护，CONFIG SET 被拒、systemctl 重启卡死，排查与修复经过。
---

## 一、删一个键删出了 `MISCONF`

在测试机上删一个临时键，`DEL` 被拒了，终端回了一行 `MISCONF`，我起初以为只是这个键或者权限的问题，可读命令在同一个连接上照常返回，被拦的是整类写操作。

```redis
127.0.0.1:6379> DEL k2
(error) MISCONF Redis is configured to save RDB snapshots, but it's currently unable to persist to disk.
Commands that may modify the data set are disabled...
```

报错里 Redis 说得很清楚，它按配置要保存 RDB 快照，但当前没办法把数据落到磁盘，于是把可能修改数据集的命令全部禁用，读路径一点没受影响。

## 二、写保护是它自己开的

Redis 有一个保护开关 `stop-writes-on-bgsave-error`，默认值是 `yes`，它按 `save` 规则定期在后台执行 `BGSAVE`，把内存快照写进 `dump.rdb`。`BGSAVE` 失败时 Redis 认定持久化已经不可靠，若继续接收写命令，重启之后这些新数据会全部丢失，所以它宁可中断服务也要拒绝写入，这就是 `MISCONF` 的本质，不是 `DEL` 有问题，是 Redis 不肯让数据静默丢失。

```redis
redis-cli CONFIG GET dir   →  "/"
```

`CONFIG GET dir` 打出来是 `/`，而 Redis 进程以 `redis` 用户运行，普通用户对根目录没有写权限，`BGSAVE` 想在那里创建 `dump.rdb` 时被内核直接拒绝，内核返回的是 `Permission denied`，保存这一步必然失败。

再往上追是安装方式留下的坑，源码编译时 `redis.conf` 默认写着 `dir ./`，systemd 单元又没设 `WorkingDirectory=`，进程工作目录是 `/`，`./` 就解析成了 `/`。安装文档只 `chown` 了 `/var/lib/redis`，没人动 `dir` 那一行，Redis 从头到尾没往那个目录写过东西。

## 三、`CONFIG SET` 改不动

知道原因之后我第一个念头是热改，省得再来一次会卡死的重启，`CONFIG SET dir /var/lib/redis` 敲下去，回过来的却是另一条错。

```redis
(error) ERR CONFIG SET failed ... can't set protected config
```

Redis 7.0 之后把 `dir`、`dbfilename` 这类能控制写入位置的配置标成了 `PROTECTED_CONFIG`。攻击者若能动态改 `dir`，就能让 Redis 往 `/etc/cron.d/`、`~/.ssh/` 这类地方写文件，提权和写恶意文件都靠这一手，所以这几个参数在运行时锁死，只能改配置文件再重启。

## 四、重启也退不出去

那就重启，`systemctl restart redis` 敲下去之后终端挂住不动。Redis 收到 `SIGTERM` 时会先尝试把内存数据同步保存到磁盘，成功才退出，而此时 `dir` 还是 `/`，这次保存必然失败，它为了不丢数据拒绝退出，systemd 的停止作业就一直等。`dir` 错误让 `BGSAVE` 失败，停止时那次保存同样失败，进程不退，restart 自然卡死。

## 五、我的处理顺序

### 1. 先断开卡住的 restart

卡住的前台 `systemctl restart` 用 `Ctrl + C` 中断，再用 `pkill -9` 把拒绝退出的 Redis 强杀，这一步只为拿回控制权。

```bash
Ctrl + C          # 中断前台 systemctl restart
sudo pkill -9 redis-server   # 强制终止拒绝退出的 Redis
```

进程杀掉之后先别急着改 `dir`，把 `save` 规则全部注释掉更稳妥，停止时 Redis 跳过 RDB 保存直接退出，`systemctl restart` 就不再卡住。

```bash
sudo sed -i 's/^save /# save /' /etc/redis/redis.conf
```

### 2. 改 dir 与 logfile，重启验证

真正要修的是 `dir` 和 `logfile` 这两行，顺手把 `/var/lib/redis` 和 `/var/log/redis` 的属主都改成 `redis`，否则路径对了、权限没对，`BGSAVE` 照样失败。

```bash
sudo sed -i 's|^dir .*|dir /var/lib/redis|' /etc/redis/redis.conf
sudo sed -i 's|^logfile .*|logfile /var/log/redis/redis-server.log|' /etc/redis/redis.conf
sudo chown -R redis:redis /var/lib/redis /var/log/redis
```

然后 daemon-reload 再重启，验证不能只看命令有没有报错，`CONFIG GET dir` 要返回 `/var/lib/redis`，`BGSAVE` 之后 `INFO persistence` 里的 `rdb_last_bgsave_status` 显示 `ok` 才算真落盘，`dump.rdb` 也要在目录里躺着。

```bash
sudo systemctl daemon-reload
sudo systemctl restart redis

redis-cli CONFIG GET dir        # 应为 /var/lib/redis
redis-cli BGSAVE
sleep 2
redis-cli INFO persistence | grep rdb_last_bgsave_status   # 应为 ok
ls -l /var/lib/redis/dump.rdb   # 文件应存在
```

### 3. 恢复 RDB，确认写保护解除

临时注释掉 `save` 只是应急，验完要把备份的配置还原，而还原会把 `dir` 和 `logfile` 覆盖回旧值，这两条 sed 还得再跑一遍。

```bash
sudo cp /etc/redis/redis.conf.bak /etc/redis/redis.conf
sudo sed -i 's|^dir .*|dir /var/lib/redis|' /etc/redis/redis.conf
sudo sed -i 's|^logfile .*|logfile /var/log/redis/redis-server.log|' /etc/redis/redis.conf
sudo systemctl restart redis
redis-cli INFO persistence | grep rdb_last_bgsave_status   # 确认 ok
```

`rdb_last_bgsave_status` 变成 `ok` 之后，`MISCONF` 写保护会自动解除，`DEL` 也跟着恢复正常。

## 六、这轮踩到的几个坑

| 问题 | 原因 | 处理 |
|---|---|---|
| `CONFIG SET dir` 报 protected config | Redis 7.0+ 安全限制 | 放弃动态改，改配置文件+重启 |
| `systemctl restart` 卡死 | 停止时尝试 RDB 保存，`dir=/` 失败，Redis 拒绝退出 | `Ctrl+C` → `pkill -9` → 临时禁用 `save` |
| 日志文件不存在 | `logfile ""`，日志走 journal | `journalctl -u redis`（服务名是 `redis` 不是 `redis-server`） |
| `journalctl -u redis-server` 无输出 | 服务名错误 | 用 `-u redis` |

## 七、装机时就该写死这几行

故障修完只是第一步，源码安装之后别依赖 `redis.conf` 里的默认值，安装文档里就得把这两行补上。

```bash
sudo sed -i 's|^dir .*|dir /var/lib/redis|' /etc/redis/redis.conf
sudo sed -i 's|^logfile .*|logfile /var/log/redis/redis-server.log|' /etc/redis/redis.conf
```

systemd 单元里显式设置工作目录，防止相对的 `./` 再次被解析成 `/`，这比在文档里反复提醒更管用。

```ini
[Service]
WorkingDirectory=/var/lib/redis
```

停止操作也该加个上限，防止将来任何原因让 Redis 拒绝退出时 `systemctl` 无限挂起，超过 60 秒 systemd 会强制 `SIGKILL`，终端不会再卡死。

```ini
[Service]
TimeoutStopSec=60
```

监控层面可以定期查 `rdb_last_bgsave_status`，在写保护触发之前发现磁盘和权限问题，接入 Prometheus 的 `redis_exporter` 或者写个简单的 cron 告警都行。

```bash
redis-cli INFO persistence | grep rdb_last_bgsave_status
```

最后一条是心态上的，`stop-writes-on-bgsave-error no` 只是应急开关，关掉它等于持久化失效时照样接收写入，数据会静默丢失，正确做法永远是修根因，去查磁盘、权限和 `dir`。
