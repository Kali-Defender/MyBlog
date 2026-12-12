---
title: 别被 pidfile 骗了！Redis 持久化实战与“连环假死”排错实录
date: 2026/11/27
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Redis
banner: /img/head.png
description: 用 6380 第二实例复现 Redis 7.4 的 RDB、AOF 和混合持久化，拆解 pidfile 过期与权限造成的假死、假阳性，并给出故障注入和修复过程。
---

实验机器是 Debian 13，Redis 7.4.10，配置文件 `/etc/redis/redis.conf`，服务名 `redis`，运行用户 `redis`，没有设密码。数据目录在 `/var/lib/redis`，分区 `/dev/sda1` 挂的是 `/`，可用空间 14G，Redis 常驻内存只有 0.97MB 左右，写数据撑不满盘，所以后面那些“磁盘写不进去”的故障得靠权限来伪造。

原 6379 实例我全程没动，另起了一个 6380 做实验，数据目录用隔离的 `/var/lib/redis/persist-lab`，跑完整体回滚。实验开始前我给自己定了几条规矩，权限要分层，看实验目录里的文件用 `sudo` 临时提权，启停 6380 服务用 `sudo -u redis` 服务降权；探活只认 `ss -ltnp` 和 `PING`，绝不信任 pidfile；每轮“杀死后重启”都得用 `sudo kill -0` 和 pid 变化证明它真的死了、真的又起来了。这三条后面各对应一次翻车。

## 一、先把实验台搭起来

动手前先把原实例的持久化状态摸一遍，版本、`dir`、`appendonly`、`appendfsync`、`save`、`stop-writes-on-bgsave-error`、混合持久化开关和两个重写阈值，一条条读出来记在笔记里。配置文件另外存一份带日期时间的备份，后面参数改乱了直接换回去，比现场回忆哪行被动过靠谱。

```bash
# 查看 Redis 版本，确认是 7.4
redis-cli INFO server | grep redis_version

# 查看原实例持久化状态（rdb/aof 最近状态、fork 耗时）
redis-cli INFO persistence

# 查看原实例数据目录
redis-cli CONFIG GET dir

# 查看原实例是否开启 AOF
redis-cli CONFIG GET appendonly

# 查看原实例 AOF 刷盘策略
redis-cli CONFIG GET appendfsync

# 查看原实例 RDB 自动保存规则
redis-cli CONFIG GET save

# 查看 bgsave 失败时是否拒绝写入（保护开关）
redis-cli CONFIG GET stop-writes-on-bgsave-error

# 查看混合持久化开关
redis-cli CONFIG GET aof-use-rdb-preamble

# 查看 AOF 自动重写的最小文件大小阈值
redis-cli CONFIG GET auto-aof-rewrite-min-size

# 查看 AOF 自动重写的增长百分比阈值
redis-cli CONFIG GET auto-aof-rewrite-percentage

# 确认 redis-server 进程运行用户
ps -o user= -C redis-server

# 检查配置文件里可能干扰第二实例的项（port/dir/cluster/replicaof/include 等）
sudo grep -nE '^(port|dir|dbfilename|appendonly|appendfilename|appenddirname|logfile|pidfile|unixsocket|supervised|daemonize|save|appendfsync|aof-use-rdb-preamble|enable-protected-configs|cluster-enabled|replicaof|maxmemory |include )' /etc/redis/redis.conf

# 备份原配置文件，文件名带日期时间
sudo cp -a /etc/redis/redis.conf /etc/redis/redis.conf.bak.$(date +%F-%H%M)

# 创建实验隔离目录，属主 redis，权限 750
sudo install -d -o redis -g redis -m 750 /var/lib/redis/persist-lab
```

配置文件那行 `grep -nE` 把可能干扰第二实例的项全筛出来，漏一项它就会跟着原实例的配置跑。实验目录用 `sudo install -d -o redis -g redis -m 750` 建，属主是 redis，权限 750，我这个 `debian` 用户连 `ls` 都进不去，后面两次误判都是从这 750 开始的。

## 二、两个启动模板，差别只在几行参数

6380 从原配置文件启动，再用命令行参数把端口、目录、pidfile、日志、socket 和 RDB/AOF 文件名全部覆盖掉，配置本身一行不改，清理起来也干净。模板 A 关掉 AOF 和自动 save，专门看 RDB；模板 B 打开 AOF 和 `everysec` 刷盘，专门看 AOF 与混合持久化。两个都带 `--enable-protected-configs yes`，不加的话后面用 `CONFIG SET dir` 会被直接拒绝，故障注入那一步就做不下去。

```bash
# 以 redis 用户启动 6380 第二实例：覆盖端口/目录/pid/日志/socket/文件名，关闭 AOF 和自动 save，开启 protected config 以便运行时改 dir，关闭集群
sudo -u redis redis-server /etc/redis/redis.conf --port 6380 --supervised no --daemonize yes --dir /var/lib/redis/persist-lab --pidfile /var/lib/redis/persist-lab/redis-6380.pid --logfile /var/lib/redis/persist-lab/redis-6380.log --unixsocket /var/lib/redis/persist-lab/redis-6380.sock --dbfilename dump-6380.rdb --appendfilename appendonly-6380.aof --appenddirname appendonlydir-6380 --appendonly no --save "" --enable-protected-configs yes --cluster-enabled no

redis-cli -p 6380 PING
redis-cli -p 6380 INFO persistence | grep -E 'loading|rdb_last_bgsave_status|aof_last_write_status'
```

```bash
# 以 redis 用户启动 6380 第二实例：开启 AOF，everysec 刷盘，开启混合持久化，其余同上
sudo -u redis redis-server /etc/redis/redis.conf --port 6380 --supervised no --daemonize yes --dir /var/lib/redis/persist-lab --pidfile /var/lib/redis/persist-lab/redis-6380.pid --logfile /var/lib/redis/persist-lab/redis-6380.log --unixsocket /var/lib/redis/persist-lab/redis-6380.sock --dbfilename dump-6380.rdb --appendfilename appendonly-6380.aof --appenddirname appendonlydir-6380 --appendonly yes --appendfsync everysec --aof-use-rdb-preamble yes --enable-protected-configs yes --cluster-enabled no

redis-cli -p 6380 PING
redis-cli -p 6380 INFO persistence | grep -E 'aof_enabled|aof_last_write_status'
```

## 三、RDB 快照与那个 Permission denied

模板 A 起来后写一个 key，`BGSAVE` 打一次快照，快照后再写一个，`SHUTDOWN NOSAVE` 关掉重启。第一个 key 还在第二个没了，中间这段就是 RDB 的丢失窗口，`latest_fork_usec` 顺带看得出这次 fork 花了多久。

```bash
# 写入一个快照前 key
redis-cli -p 6380 SET lab:rdb:before v1

# 后台触发 RDB 快照（fork 子进程，不阻塞主线程）
redis-cli -p 6380 BGSAVE

# 查看快照状态、最近一次 fork 耗时
redis-cli -p 6380 INFO persistence | grep -E 'rdb_last_bgsave_status|latest_fork_usec|rdb_last_save_time'

# 快照之后再写一个 key，用于演示丢失窗口
redis-cli -p 6380 SET lab:rdb:after v2

# 确认 RDB 文件已生成（注意权限加 sudo）
sudo ls -lh /var/lib/redis/persist-lab/dump-6380.rdb

# 关闭第二实例，NOSAVE 表示不额外写盘，模拟“快照后、下次快照前”的宕机
redis-cli -p 6380 SHUTDOWN NOSAVE

# 用模板 A 重新启动第二实例，验证恢复
redis-cli -p 6380 GET lab:rdb:before   # 预期返回 v1
redis-cli -p 6380 GET lab:rdb:after    # 预期返回 nil（丢失窗口）

# 停止并清理，进入阶段 2
redis-cli -p 6380 SHUTDOWN NOSAVE
sudo rm -f /var/lib/redis/persist-lab/dump-6380.rdb
sudo rm -rf /var/lib/redis/persist-lab/appendonlydir-6380
```

第一次跑的时候我把 `sudo` 漏了，`ls -lh ...` 和 `cd ...` 都甩回来一句 `Permission denied`。我第一反应是快照根本没写成功，翻日志、重跑 `BGSAVE` 找了一圈，最后才发现文件是有的，只是我看不见。

实验目录是 `redis:redis 750`，我在 other 位上没有任何权限，`ls`、`cd`、`head` 全被挡。数据早就由 `redis-server` 写进去了，报错来自我自己的查看动作。修法是访问实验目录里的一切都加 `sudo`，别想着直接拿 `redis` 用户登进去，服务账户是 `nologin` 的，日常巡检提权到 root 再降权去看文件最干净。

## 四、`appendfsync always`，kill 杀的是一团空气

AOF 从 `always` 开始测，这一步先要“杀死后重启”，读 pidfile 拿到 pid，`kill -9` 杀掉，删掉旧 pidfile，再按模板 B 起新实例。这条命令我第一遍是原样敲的，没加 `sudo`。

```bash
kill -9 $(cat /var/lib/redis/persist-lab/redis-6380.pid)
rm -f /var/lib/redis/persist-lab/redis-6380.pid
```

结果同时出来两条报错，`kill: usage: ...` 和 `rm: cannot remove ... Permission denied`，可紧接着 `GET` 又返回了 `v`。我当时以为重启之后数据恢复得挺好，这个判断是错的，请求从头到尾都打在旧进程上。

真相是 `cat` 没权限读 pidfile，读出来是空字符串，`kill -9` 拿空参数杀的是空气，旧实例从头到尾没死。它还占着 6380，新实例 bind 失败直接退出，那个 `v` 是旧进程给的。这种服务和测试对象根本不是同一个进程的情况，我后来统一叫假阳性。

修正写法是全链路加 `sudo`，先判 pid 非空再杀，再用 `kill -0` 轮询确认真的死了，最后清 pidfile。少任何一步，后面所有“宕机丢不丢数据”的结论都不成立。

```bash
PID=$(sudo cat /var/lib/redis/persist-lab/redis-6380.pid)
test -n "$PID" || { echo "pid 为空"; exit 1; }
sudo kill -9 "$PID"
for t in $(seq 10); do sudo kill -0 "$PID" 2>/dev/null || break; sleep 0.2; done
sudo kill -0 "$PID" 2>/dev/null && { echo "没杀死"; exit 1; }
sudo rm -f /var/lib/redis/persist-lab/redis-6380.pid
```

`always` 下同步前的数据留不留得住，一般留得住。命令返回之前 Redis 已经做过 `fsync`，`kill -9` 杀掉的是进程，数据在内核页缓存和磁盘上都在。断电是另一回事，页缓存里的内容会跟着一起没。

## 五、`everysec`，五轮全绿等于什么都没测

切到 `everysec` 之后我写了个循环跑 5 轮，每轮都是同一套动作，杀进程、起实例、写 key、读 key，5 轮全部返回 `v`，一次都没丢，看上去 `everysec` 稳得没有窗口。

回头查才发现是同一个 bug。循环里根本没校验新实例的 pid，旧进程一直在，5 轮测的都是健康实例连写 5 个 key 再读回来，跟宕机一点关系没有。多轮循环没提高可信度，反而把假阳性放大了 5 倍，改法是加一条 `NEWPID != PID`，不相等才继续往下测。

同一轮里还看了 `aof_delayed_fsync`，返回 0。它统计的是上一次 `fsync` 超过 1 秒没完成、导致本次被迫跳过的次数，实验数据量太小，每次 `fsync` 都是瞬间返回，不可能超时。

这个值放到生产上就有用了。它持续增长说明磁盘 I/O 已经饱和，`everysec` 的实际丢失窗口会远超 1 秒，这时候该拿 `iostat` 去看盘，而不是继续调 Redis 参数。

## 六、`no`，pidfile 过期杀的是已死进程

把 `appendfsync` 改成 `no` 之后又做了一次重启，这次 `kill` 直接报 `kill: No such process`。用 `ss -ltnp` 看 6380，监听它的进程是 pid=89821，可 pidfile 里写着 191889，两个数字对不上。

原因是 `daemonize` 模式下的启动顺序，子进程先把 pidfile 写下去，再去 bind 端口。上一轮那次“重启”因为端口还被旧进程占着，bind 失败直接退出，死掉的 pid 就留在文件里了。真正的进程 89821 一直在后台活着，我拿着 191889 去 `kill`，当然找不到。

解法是不再跟 pidfile 较劲，用 `SHUTDOWN NOSAVE` 让真实进程自己退出，再清掉过期 pidfile 和上一轮的垃圾数据，重启之后强制校验 `pidfile == ss`，对不上就当它没起来。

顺带澄清一个容易混的地方，`appendfsync no` 不等于不记录。只要 `appendonly yes`，AOF 一直在写，`appendfsync no` 只是不主动调 `fsync`，什么时候落盘交给操作系统。`kill -9` 不会丢页缓存，只有断电才会。

## 七、混合持久化，RDB 打底 AOF 补漏

纯 RDB 容易丢数据，纯 AOF 恢复慢，混合持久化就是冲着这两个痛点来的。执行 `BGREWRITEAOF` 时 fork 出的子进程把当前内存数据按 RDB 格式写成 `base.rdb` 打底，重写期间的新命令追加到 `incr.aof` 补漏，恢复时先秒读 RDB 头，再回放少量 AOF 尾部。

```bash
redis-cli -p 6380 SET lab:mix:a v
redis-cli -p 6380 SET lab:mix:b v
redis-cli -p 6380 BGREWRITEAOF

# 查看重写状态
redis-cli -p 6380 INFO persistence | grep -E 'aof_rewrite_in_progress|aof_last_bgrewrite_status'
# 预期 aof_rewrite_in_progress:0 且 aof_last_bgrewrite_status:ok
# 说明：数据量极小，重写瞬间完成，看不到进行中状态。

# 查看目录（注意：文件名编号如 .1. 或 .2. 随重写次数变化，务必以 ls 实际输出为准）
sudo ls -lh /var/lib/redis/persist-lab/appendonlydir-6380/

# 验证 base 文件的“RDB 头”身份
sudo head -c 5 /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.2.base.rdb
# 预期输出：REDIS（没有换行符，会直接连着后面的终端提示符）
# 原理：证明了 aof-use-rdb-preamble 生效，底层是 RDB 格式。

# 写入新 key（进入 incr.aof）
redis-cli -p 6380 SET lab:mix:after v

# 正常关闭并重启
redis-cli -p 6380 SHUTDOWN
# 用模板 B 重启...

# 验证恢复（预期三个 v）
redis-cli -p 6380 MGET lab:mix:a lab:mix:b lab:mix:after

# 工具校验（验证不是恢复，只是体检）
sudo redis-check-aof /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.manifest
sudo redis-check-rdb /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.2.base.rdb
```

数据量太小，重写一下就完事，`aof_rewrite_in_progress` 基本抓不到 1，读出来就是 0，`aof_last_bgrewrite_status` 是 ok。目录里 base 文件的编号会随重写次数变，`.1.` 还是 `.2.` 得按 `ls` 的实际输出来写，照抄我这里容易翻车。

用 `head -c 5` 读 base 文件的前五个字节，输出是 `REDIS`，没有换行符，会直接和后面的终端提示符连在一起。这就是 `aof-use-rdb-preamble` 生效的直接证据，说明该文件底层是 RDB 格式。最后那两个 `redis-check-*` 只做体检，不是恢复操作，别拿它当救命工具。

## 八、受控故障注入，写不进去和写坏了

### 1. 让 RDB 写盘失败

盘满或者权限不对的时候 RDB 会写失败，`stop-writes-on-bgsave-error yes` 会让 Redis 拒绝后续写命令，免得数据在内存里越堆越多。复现不用真去撑满磁盘，建一个 555 权限的目录把 `dir` 指过去就够了。

```bash
sudo install -d -o redis -g redis -m 555 /var/lib/redis/persist-lab/no-write
redis-cli -p 6380 CONFIG SET appendonly no
redis-cli -p 6380 CONFIG SET dir /var/lib/redis/persist-lab/no-write

# 触发失败
redis-cli -p 6380 BGSAVE
redis-cli -p 6380 INFO persistence | grep rdb_last_bgsave_status  # 预期 err
redis-cli -p 6380 SET lab:fail v                                  # 预期 MISCONF 报错
sudo tail -20 /var/lib/redis/persist-lab/redis-6380.log           # 预期 Permission denied

# 恢复
redis-cli -p 6380 CONFIG SET dir /var/lib/redis/persist-lab
redis-cli -p 6380 BGSAVE
redis-cli -p 6380 CONFIG SET appendonly yes

sudo chmod 755 /var/lib/redis/persist-lab/no-write
sudo rm -rf /var/lib/redis/persist-lab/no-write
```

`BGSAVE` 之后 `rdb_last_bgsave_status` 变成 err，再 `SET` 会拿到 `MISCONF` 报错，日志尾巴上是 `Permission denied`，保护开关确实把写入拦住了。恢复时先把 `dir` 改回实验目录、重新 `BGSAVE` 成功，再打开 `appendonly`，最后删那个 555 的目录，照代码里的顺序走，别自己调换。

### 2. 把 AOF 尾部写坏

AOF 尾部有半条命令时 Redis 会拒绝启动，`redis-check-aof --fix` 的做法是把损坏段截断再强行起来，代价是丢掉损坏点之后的数据。这一步先备份整个 `appendonlydir-6380`，再用 `tee -a` 往 incr 文件尾部追加一行垃圾，文件名以 `ls` 的实际输出为准。

```bash
# 1. 备份
sudo cp -a /var/lib/redis/persist-lab/appendonlydir-6380 /var/lib/redis/persist-lab/appendonlydir-6380.bak

# 2. 制造损坏（以实际的 incr 文件名称为准）
echo 'GARBAGE_INCOMPLETE_COMMAND' | sudo tee -a /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.2.incr.aof

# 3. 校验并修复
sudo redis-check-aof /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.manifest
sudo redis-check-aof --fix /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.manifest
```

先跑不带参数的 `redis-check-aof` 会报错，加 `--fix` 之后再跑一次就干净了，被截掉的那段数据找不回来，这也是为什么先备份。

## 九、观测、回滚与问题索引

每轮实验之间我固定看三样东西，`INFO persistence` 的全量输出、带 `used_memory_human` 和 `latest_fork_usec` 的内存信息，还有日志最后 50 行。看完再决定下一步是继续还是先回滚。

```bash
redis-cli -p 6380 INFO persistence
redis-cli -p 6380 INFO memory | grep -E 'used_memory_human|latest_fork_usec'
sudo tail -50 /var/lib/redis/persist-lab/redis-6380.log
```

回滚按顺序来，先 `SHUTDOWN NOSAVE` 关掉 6380，再删整个实验目录，然后 `redis-cli INFO persistence` 看原实例有没有被带歪，最后 `systemctl status redis --no-pager` 确认服务还在。

```bash
redis-cli -p 6380 SHUTDOWN NOSAVE
sudo rm -rf /var/lib/redis/persist-lab
redis-cli INFO persistence
sudo systemctl status redis --no-pager
```

6380 那套东西删干净之后实验随时可以重来。四个坑和一条概念混淆的索引在下面这张表里，编号对应上面的现场，出问题按编号回查最快。

| 编号 | 阶段 | 核心现象 | 根本原因 | 关键解法 |
|---|---|---|---|---|
| 问题 1 | 1 RDB | 文件看不到（Permission denied） | 隔离目录 `750` 权限，`debian` 用户无法访问 | 读文件加 `sudo`，服务降权 `sudo -u redis` |
| 问题 2 | 2.1 always | `kill` 报 usage，进程没死 | `cat`/`kill` 无 `sudo`，杀的是空 pid，旧实例产生假阳性 | 全链路加 `sudo`，用 `kill -0` 验证死透 |
| 问题 3 | 2.2 everysec | 5 轮测试全返回 `v` | 多轮循环放大了“进程没死”的假阳性 | 脚本中校验 `NEWPID != PID` 保证真重启 |
| 问题 4 | 2.3 no | `No such process` | `daemonize` 先写 pidfile 再 bind，失败留下过期 pid | `SHUTDOWN NOSAVE` 清场，比对 `pidfile == ss` |
| 概念 | 2.3 no | 认为 `no` 不记录日志 | 混淆了 `appendonly no`（关闭 AOF）和 `appendfsync no`（不主动刷盘） | `appendfsync no` 仍记录，只是断电会丢页缓存 |

这轮实验真正改掉的是我的习惯，判断实例在不在先看 `ss -ltnp` 和 `PING`，再看 pidfile，两者对不上就以 `ss` 为准。pidfile 只是一个由进程自己写下的便条，它没法证明写便条的人还活着。
