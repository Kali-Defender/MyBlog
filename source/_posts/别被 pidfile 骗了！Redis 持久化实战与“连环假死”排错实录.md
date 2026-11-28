---
title: 别被 pidfile 骗了！Redis 持久化实战与“连环假死”排错实录
date: 2026/11/27
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Redis
banner: /img/head.png
description: 这是一份 Redis7.4 持久化实战排错文档，通过搭建第二实例做可控实验，厘清 RDB/AOF/ 混合持久化行为，重点揭露 pidfile 不可信、权限、假死假阳性等生产坑位并给出可复现命令与修复方案。
---


**环境**：Debian 13，Redis 7.4.10，配置文件 `/etc/redis/redis.conf`，服务名 `redis`，运行用户 `redis`，无密码。
**数据目录**：`/var/lib/redis`，分区 `/dev/sda1` 挂载 `/`，可用 14G；Redis 内存约 0.97MB。
**实验方式**：原 6379 实例全程不动，用 6380 第二实例 + 隔离目录 `/var/lib/redis/persist-lab` 做实验，结束后整体回滚。

> **核心排坑原则（贯穿全程）**：
> - **权限**：看实验目录里的文件用 `sudo`（root 临时提权）；启停 6380 服务用 `sudo -u redis`（服务降权启动）。
> - **探活**：判断实例在不在，以 `ss -ltnp` 和 `PING` 为准，**绝不信任 pidfile**。
> - **杀进程**：每轮“杀死后重启”，必须用 `sudo kill -0` 和 pid 变化证明真的死了、真的起来了。

---

## 前置检查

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

---

## 第二实例启动模板

**模板 A：RDB 实验（AOF 关闭、自动 RDB 关闭）**

```bash
# 以 redis 用户启动 6380 第二实例：覆盖端口/目录/pid/日志/socket/文件名，关闭 AOF 和自动 save，开启 protected config 以便运行时改 dir，关闭集群
sudo -u redis redis-server /etc/redis/redis.conf --port 6380 --supervised no --daemonize yes --dir /var/lib/redis/persist-lab --pidfile /var/lib/redis/persist-lab/redis-6380.pid --logfile /var/lib/redis/persist-lab/redis-6380.log --unixsocket /var/lib/redis/persist-lab/redis-6380.sock --dbfilename dump-6380.rdb --appendfilename appendonly-6380.aof --appenddirname appendonlydir-6380 --appendonly no --save "" --enable-protected-configs yes --cluster-enabled no

redis-cli -p 6380 PING
redis-cli -p 6380 INFO persistence | grep -E 'loading|rdb_last_bgsave_status|aof_last_write_status'
```

**模板 B：AOF 实验（AOF 开启）**

```bash
# 以 redis 用户启动 6380 第二实例：开启 AOF，everysec 刷盘，开启混合持久化，其余同上
sudo -u redis redis-server /etc/redis/redis.conf --port 6380 --supervised no --daemonize yes --dir /var/lib/redis/persist-lab --pidfile /var/lib/redis/persist-lab/redis-6380.pid --logfile /var/lib/redis/persist-lab/redis-6380.log --unixsocket /var/lib/redis/persist-lab/redis-6380.sock --dbfilename dump-6380.rdb --appendfilename appendonly-6380.aof --appenddirname appendonlydir-6380 --appendonly yes --appendfsync everysec --aof-use-rdb-preamble yes --enable-protected-configs yes --cluster-enabled no

redis-cli -p 6380 PING
redis-cli -p 6380 INFO persistence | grep -E 'aof_enabled|aof_last_write_status'
```

---

# 阶段 1：RDB 触发与恢复（模板 A）

## 1.1 执行命令（已按问题 1 修正）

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

## 1.2 排坑：权限拒绝导致假报错
* **现象**：执行 `ls -lh ...` 或 `cd ...` 报 `Permission denied`。
* **原理**：实验目录是 `redis:redis 750`，当前用户 `debian` 无任何权限。数据其实已经由 `redis-server` 成功写入，只是你看不到。
* **解决**：访问实验目录文件一律加 `sudo`。**不能直接用 `redis` 用户登录**，因为服务账户是 `nologin` 的，日常巡检提权最干净。

---

# 阶段 2：AOF 三种刷盘策略（模板 B）

## 2.1 `always`

**原命令（⚠️ 会失败，仅用于对照）**
```bash
kill -9 $(cat /var/lib/redis/persist-lab/redis-6380.pid)
rm -f /var/lib/redis/persist-lab/redis-6380.pid
```

**排坑：权限导致进程假死**
* **现象**：`kill: usage: ...`，`rm: cannot remove ... Permission denied`，`GET` 却返回 `v`。
* **原理**：`cat` 无权限 -> 读取为空 -> `kill -9` 杀空气。旧实例没死，占着端口，新实例起不来，请求全打到了旧实例上（假阳性）。
* **修正解法**：
```bash
PID=$(sudo cat /var/lib/redis/persist-lab/redis-6380.pid)
test -n "$PID" || { echo "pid 为空"; exit 1; }
sudo kill -9 "$PID"
for t in $(seq 10); do sudo kill -0 "$PID" 2>/dev/null || break; sleep 0.2; done
sudo kill -0 "$PID" 2>/dev/null && { echo "没杀死"; exit 1; }
sudo rm -f /var/lib/redis/persist-lab/redis-6380.pid
```

* **疑问**：同步前的数据能留住吗？
  **答**：`always` 策略下，命令返回前已 `fsync`，`kill -9` 一般留得住。但断电会丢内核页缓存。

## 2.2 `everysec`

**排坑：多轮循环放大假阳性**
* **现象**：5 轮测试，每轮都报错，且每轮 `GET` 都返回 `v`。
* **原理**：和 `always` 同一个 bug。因为进程没死，测的根本不是“宕机丢不丢”，而是“健康实例连写 5 个 key 再读回来”。
* **修正解法**：循环内加入 `NEWPID != PID` 的校验，保证每轮真的重启了新实例。

**观测：`aof_delayed_fsync`**
* **现象**：返回 `0`。
* **原理**：它统计的是“上一次 `fsync` 超过 1 秒未完成，导致本次被迫跳过”的次数。由于实验数据量太小，每次 `fsync` 瞬间完成，不可能超时。
* **生产意义**：若该值持续增长，说明磁盘 I/O 已饱和，`everysec` 实际丢失窗口可能远超 1 秒，需联动 `iostat` 排查。

## 2.3 `no`

**排坑：pidfile 过期，`kill` 杀的是已死进程**
* **现象**：`kill: No such process`，`ss` 显示是 pid=89821，但 pidfile 里是 191889。
* **原理**：`daemonize` 模式下，子进程先写 pidfile，再 bind 端口。之前的“重启”由于端口被占导致 bind 失败退出，留下了死 pid。真正的进程（89821）一直在后台活着。
* **解法**：用 `SHUTDOWN NOSAVE` 停掉真实进程，清理过期 pidfile 和垃圾数据，重启后强制校验 `pidfile == ss`。

**概念澄清：`appendfsync no` 是不记录吗？**
**答**：不是！只要 `appendonly yes`，AOF 就在记录。`appendfsync no` 只是不主动调 `fsync`，交给 OS 刷盘。`kill -9` 不丢页缓存，只有断电才会丢。

---

# 阶段 3：混合持久化与 AOF 重写（模板 B）

**原理**：混合持久化为了解决纯 RDB（易丢数据）和纯 AOF（恢复慢）的痛点，采用 **“打底” + “补漏”** 机制。
执行 `BGREWRITEAOF` 时，fork 子进程将当前内存数据以 RDB 格式写成 `base.rdb`（打底），期间的新命令追加到 `incr.aof`（补漏）。恢复时先秒读 RDB 头，再回放少量 AOF 尾。

**执行命令**：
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

---

# 阶段 4：受控故障注入（模板 B）

## 4.1 模拟 RDB 写盘失败（权限拒绝）

**原理**：如果磁盘满或权限不对，RDB 写入失败，触发 `stop-writes-on-bgsave-error yes` 保护，拒绝后续写命令，防止数据堆积。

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

## 4.2 模拟 AOF 文件损坏与修复

**原理**：AOF 尾部损坏会导致 Redis 拒绝启动。`redis-check-aof --fix` 会截断损坏部分强行启动（代价是丢数据）。

```bash
# 1. 备份
sudo cp -a /var/lib/redis/persist-lab/appendonlydir-6380 /var/lib/redis/persist-lab/appendonlydir-6380.bak

# 2. 制造损坏（以实际的 incr 文件名称为准）
echo 'GARBAGE_INCOMPLETE_COMMAND' | sudo tee -a /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.2.incr.aof

# 3. 校验并修复
sudo redis-check-aof /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.manifest
sudo redis-check-aof --fix /var/lib/redis/persist-lab/appendonlydir-6380/appendonly-6380.aof.manifest
```

---

# 贯穿观测点 & 回滚

**观测点**
```bash
redis-cli -p 6380 INFO persistence
redis-cli -p 6380 INFO memory | grep -E 'used_memory_human|latest_fork_usec'
sudo tail -50 /var/lib/redis/persist-lab/redis-6380.log
```

**回滚清理**
```bash
redis-cli -p 6380 SHUTDOWN NOSAVE
sudo rm -rf /var/lib/redis/persist-lab
redis-cli INFO persistence
sudo systemctl status redis --no-pager
```

---

# 附录：核心问题索引（快速回查）

| 编号 | 阶段 | 核心现象 | 根本原因 | 关键解法 |
|---|---|---|---|---|
| 问题 1 | 1 RDB | 文件看不到（Permission denied） | 隔离目录 `750` 权限，`debian` 用户无法访问 | 读文件加 `sudo`，服务降权 `sudo -u redis` |
| 问题 2 | 2.1 always | `kill` 报 usage，进程没死 | `cat`/`kill` 无 `sudo`，杀的是空 pid，旧实例产生假阳性 | 全链路加 `sudo`，用 `kill -0` 验证死透 |
| 问题 3 | 2.2 everysec | 5 轮测试全返回 `v` | 多轮循环放大了“进程没死”的假阳性 | 脚本中校验 `NEWPID != PID` 保证真重启 |
| 问题 4 | 2.3 no | `No such process` | `daemonize` 先写 pidfile 再 bind，失败留下过期 pid | `SHUTDOWN NOSAVE` 清场，比对 `pidfile == ss` |
| 概念 | 2.3 no | 认为 `no` 不记录日志 | 混淆了 `appendonly no`（关闭 AOF）和 `appendfsync no`（不主动刷盘） | `appendfsync no` 仍记录，只是断电会丢页缓存 |