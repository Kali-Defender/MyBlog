---
title:  Redis 核心数据类型与 Key 管理：场景、避坑与命令速查
date: 2026/12/11
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Redis
banner: /img/head.png
description: 整理 Redis 十种数据结构的常用命令、适用场景与常见坑，每条命令给出语法与示例，并附 Key 过期与删除的注意事项。
---

Redis 的命令本身不难记，难的是在哪个场景用哪个结构，以及哪条命令会在生产上捅出阻塞。下面按数据类型把语法、示例、适用场景和常见错误放在一处，方便查也方便对照。

## 一、字符串（String）

字符串是二进制安全的，长度已知，不依赖任何特殊终止字符，Hash、List、Set、ZSet、bitmap 这些类型的底层都由它派生。

缓存写入时带 EX 或 PX，防止脏数据无限存活；分布式锁靠 `SET key value NX EX seconds` 这一条命令拿到的原子性；计数器用 `SET counter 100` 写初值，之后走 INCR 或 DECR，不要反复 SET；会话状态用 `SET session:userId token EX 3600` 存，过期时间一到自动登出，比回库查询快得多。

坑集中在三处。value 超过 10KB 就该考虑拆成 Hash 或压缩，否则容易阻塞；对非 String 类型的 key 执行 GET 会报 WRONGTYPE，先用 `TYPE key` 确认类型，或者换成对应类型的读取命令；key 数量超过 1000 时用 Pipeline 拆成多次 MGET，避免单条命令体积过大。

- SET 设置指定 key 的值

```bash
# 语法
SET key value [EX seconds | PX milliseconds] [NX | XX]
# 示例
127.0.0.1:6379> SET k1 helloredis EX 100
OK
## 设置键对，100秒过期
127.0.0.1:6379> TTL k1
(integer) 97
## 查看期限
127.0.0.1:6379> SET k1 hello XX EX 10
OK
## 存在时设置键对
127.0.0.1:6379> GET k1
"hello"
```

- GET 获取指定 key 的值

```bash
# 语法
GET key
# 示例
127.0.0.1:6379> GET k1
"hello"
```

- MSET 同时设置一个或多个 key-value 对

```bash
# 语法
MSET k1 v1 k2 v2
# 示例
127.0.0.1:6379> MSET k2 world k3 redis
OK
```

- MGET 获取所有(一个或多个)给定 key 的值

```bash
# 语法
MGET k1 k2
# 示例
127.0.0.1:6379> MGET k2 k3
1) "world"
2) "redis"
```

- INCR/DECR 将 key 中储存的数字值增一或减一

```bash
# 语法
INCR/DECR key
# 示例
127.0.0.1:6379> SET num 1
OK
127.0.0.1:6379> INCR num
(integer) 2
```

- SETNX 只有在 key 不存在时设置 key 的值

```bash
# 语法
SETNX key value
# 示例
127.0.0.1:6379> SETNX k4 four
(integer) 1
127.0.0.1:6379> SETNX k4 five
(integer) 0
```

## 二、列表（List）

列表按插入顺序排列，可以从头部（左边）或尾部（右边）压入元素，底层是双向链表 quicklist，头尾操作都是 O(1)，所以天然适合当队列或栈。

进出方向决定语义。RPUSH 尾进配 LPOP 头出是 FIFO，先进先出；反向的 LPUSH 配 RPOP 同样是队列，只是进出方向相反，只要一头进一头出就是队列。LPUSH 配 LPOP 同侧进出则是 LIFO 的栈，区别只在于进出是否同侧，阻塞消费用 `BRPOP key timeout` 等元素，比轮询省资源。

私信、站内信、通知这类消息列表靠 LRANGE 分页拉取，Feed 流则用 LPUSH 把新内容压到头部，再 LRANGE 0 N 拿最新 N 条，配 `LTRIM key 0 N` 只留最新几条，防止列表无限增长。

对非 List 类型操作会返回 WRONGTYPE；队列长度用 `LTRIM key 0 999` 卡住；BLPOP 的最后一个参数必须是 timeout，容易遗漏。

- LPUSH 在 List 头部（左侧）插入一个或多个元素

```bash
# 语法
LPUSH key element
# 示例
127.0.0.1:6379> LPUSH mylist l1
(integer) 1
127.0.0.1:6379> LPUSH mylist l2
(integer) 2
127.0.0.1:6379> LPUSH mylist l3
(integer) 3
```

- RPUSH 在 List 尾部（右侧）插入一个或多个元素

```bash
# 语法
RPUSH key element
```

- LPOP 移除并返回 List 头部（左侧）的一个元素

```bash
# 语法
LPOP key [count]
# 示例
127.0.0.1:6379> LPOP mylist
"l3"
```

- RPOP 移除并返回 List 尾部（右侧）的一个元素

```bash
# 语法
RPOP key [count]
# 示例
127.0.0.1:6379> RPOP mylist
"l1"
```

- LRANGE 返回 List 中指定区间内的元素

```bash
# 语法
LRANGE key start stop
# 示例
127.0.0.1:6379> LRANGE mylist 0 -1
1) "l3"
2) "l2"
3) "l1"
```

- BLPOP 阻塞式移除并返回 List 头部元素，List 为空时阻塞等待，直到有元素或超时

```bash
# 语法
BLPOP key [key ...] timeout
# 示例
127.0.0.1:6379> BLPOP mylist 10
1) "mylist"
2) "l2"
```

## 三、哈希（Hash）

哈希是 string 类型的 field 与 value 组成的映射表，一个 key 下挂多个 field，相当于把对象的多个属性塞进同一个 key。用户、商品、订单这类结构化对象都用它，属性对应 field，避免大 String 频繁整存整取。

购物车是典型例子，`HSET cart:userId productId 2` 里商品 ID 是 field、数量是 value，改数量只动一个 field；昵称、性别、等级这种散字段用 HGET 按需取单个，不用把整个对象拉出来。

几个容易忽略的报错。HSET 的 field 和 value 必须成对出现，数量对不上直接报错；field 的值不是整数，或者自增溢出 64 位整数范围，HINCRBY 都会返回错误；field 不存在返回 nil，跟 key 不存在在返回值上分不开，要确定就用 `HEXISTS key field`。

真正的事故在 HGETALL。大 Hash 全量拉取是最常见的 Redis 性能事故之一，平均可造成 10ms-100ms 的阻塞，field 超过 5000 就改用 `HSCAN key 0 COUNT 100` 渐进遍历，不要先用 HGETALL 拉全量再在本地过滤。

- HSET 设置 Hash 中指定 field 的 value，field 已存在则覆盖，key 不存在则创建新 Hash

```bash
# 语法
HSET key field value
# 示例
127.0.0.1:6379> HSET user:1 name "Alice"
(integer) 1
127.0.0.1:6379> HSET user:1 age "22"
(integer) 1
127.0.0.1:6379> HSET user:1002 name "Charlie" age "25" city "Beijing"
(integer) 3
```

- HGET 返回 Hash 中指定 field 的 value

```bash
# 语法
HGET key field
# 示例
127.0.0.1:6379> HGET user:1 name
"Alice"
```

- HGETALL 返回 Hash 中所有的 field 和 value

```bash
# 语法
HGETALL key
# 示例
127.0.0.1:6379> HGETALL user:1
1) "name"
2) "Alice"
3) "age"
4) "22"
```

- HDEL 删除 Hash 中一个或多个 field

```bash
# 语法
HDEL key field
# 示例
127.0.0.1:6379> HDEL user:1 name age
(integer) 2
```

- HINCRBY 对 Hash 中指定 field 的整数值做增量添加

```bash
# 语法
HINCRBY key field increment
# 示例
127.0.0.1:6379> HINCRBY user:1 age -1
(integer) 21
```

## 四、无序集合（Set）

Set 是 string 类型的无序集合，成员唯一，没有重复数据，底层用哈希表实现，增删查都是 O(1)。

打标签是 SADD 进一个 set 加 SISMEMBER 判断命中；共同好友是两个好友的 set 做 SINTER 取交集，直接算出来；SADD 天然去重，重复添加返回 0 被忽略；抽奖把参与者 SADD 进 set，SRANDMEMBER 随机抽中、SPOP 抽中后移除，后者保证不重复中；黑白名单是 SADD 添加、SREM 移除、SISMEMBER 检查；权限判断是用户权限 Set 与资源要求 Set 取交集，看是否满足。

别用 SMEMBERS 代替 SISMEMBER 做存在性检查，遍历大 Set 性能极差，单个判断永远用 SISMEMBER；数据量极大（过亿）又允许误判时，换 RedisBloom 模块的 BF.EXISTS；多个大 Set 做 SUNION，或者大数据量做 SINTER，计算成本都可能让 Redis 长时间阻塞。

- SADD 向 Set 中添加一个或多个成员，已存在的成员会被忽略

```bash
# 语法
SADD key member
# 示例
127.0.0.1:6379> SADD user1 k1 k2 k3
(integer) 3
127.0.0.1:6379> SADD user2 k2 k3 k4
(integer) 3
```

- SREM 移除 Set 中的一个或多个成员

```bash
# 语法
SREM key member
# 示例
127.0.0.1:6379> SREM user1 k3
(integer) 1
```

- SMEMBERS 返回 Set 中的所有成员

```bash
# 语法
SMEMBERS key
# 示例
127.0.0.1:6379> SMEMBERS user1
1) "k1"
2) "k2"
```

- SISMEMBER 判断 member 是否在 Set 中

```bash
# 语法
SISMEMBER key member
# 示例
127.0.0.1:6379> SISMEMBER user1 k4
(integer) 0
```

- SINTER 返回多个 Set 的交集，至少要传两个 key，单 key 交集就是它自己，没有意义

```bash
# 语法
SINTER key [key ...]
# 示例
127.0.0.1:6379> SINTER user1 user2
1) "k2"
2) "k3"
```

- SUNION 返回多个 Set 的并集

```bash
# 语法
SUNION key [key ...]
# 示例
127.0.0.1:6379> SUNION user1 user2
1) "k1"
2) "k2"
3) "k3"
4) "k4"
```

## 五、有序集合（ZSet）

ZSet 是带 score 的 String 成员集合，成员唯一而 score 可以重复，按 score 从小到大自动排序。底层由哈希表加跳表（skiplist）实现，哈希表保证查成员是 O(1)，跳表保证按 score 范围查询是 O(logN)，相当于一个自带排名的 Set。

排行榜是最常见的用法，`ZADD rank:game 100 "playerA"` 写入分数，ZREVRANGE 按降序取前 N 名；延时队列把到期时间戳放进 score，轮询 `ZRANGEBYSCORE key 0 now` 取出到期任务执行；滑动窗口限流把请求时间戳当 score，用 `ZCOUNT` 统计窗口内的请求数判断是否超限；实时热度用 ZINCRBY，点击或播放一次加一次分；优先级队列里 score 越小越先被 ZRANGE 取出。

要注意 score 是 double，超过 2^53 会丢精度，大整数场景慎用；score 相同时按 member 的字典序排列；ZRANGE 和 ZREVRANGE 的复杂度是 O(logN+M)，超大 ZSet 全量拉取会阻塞，改用 ZSCAN 渐进遍历；区间边界的写法是 `(inf` 表示开区间、`+inf` 表示正无穷，`(` 与 `[` 的区别别写反。

- ZADD 向 ZSet 中添加一个或多个成员，或更新已有成员的 score

```bash
# 语法
ZADD key [NX | XX] [GT | LT] score member [score member ...]
# 示例
127.0.0.1:6379> ZADD rank 100 "playerA" 90 "playerB"
(integer) 2
```

- ZRANGE 返回 ZSet 中指定排名区间的成员，按 score 从小到大排序

```bash
# 语法
ZRANGE key start stop [WITHSCORES]
# 示例
127.0.0.1:6379> ZRANGE rank 0 -1 WITHSCORES
1) "playerB"
2) "90"
3) "playerA"
4) "100"
```

- ZREVRANGE 返回 ZSet 中指定排名区间的成员，按 score 从大到小排序，排行榜常用

```bash
# 语法
ZREVRANGE key start stop [WITHSCORES]
# 示例
127.0.0.1:6379> ZREVRANGE rank 0 1
1) "playerA"
2) "playerB"
```

- ZSCORE 返回 ZSet 中指定 member 的 score

```bash
# 语法
ZSCORE key member
# 示例
127.0.0.1:6379> ZSCORE rank "playerA"
"100"
```

- ZINCRBY 对 ZSet 中指定 member 的 score 做增量添加

```bash
# 语法
ZINCRBY key increment member
# 示例
127.0.0.1:6379> ZINCRBY rank 5 "playerB"
(integer) 95
```

- ZRANGEBYSCORE 返回 ZSet 中 score 在指定范围内的成员，只查询不删除

```bash
# 语法
ZRANGEBYSCORE key min max [WITHSCORES]
# 示例
127.0.0.1:6379> ZRANGEBYSCORE rank 90 100 WITHSCORES
1) "playerB"
2) "95"
3) "playerA"
4) "100"
```

- ZREMRANGEBYSCORE 移除 ZSet 中 score 在指定范围内的所有成员

```bash
# 语法
ZREMRANGEBYSCORE key min max
# 示例
127.0.0.1:6379> ZREMRANGEBYSCORE rank 0 95
(integer) 1
```

## 六、地理空间（GEO）

GEO 底层就是一个 ZSet，经纬度编码成 geohash 存进 score，于是按坐标算两点距离、按半径或矩形查附近都复用了 ZSet 的排序能力，存的虽然是位置，用的却是现成的排序结构。

附近的人或门店用 GEOSEARCH 按半径、矩形查找周边 POI；配送距离用 GEODIST 算取件点到收货点的直线距离，运费和时效估算都靠它；打车与共享位置把司机乘客坐标入库后匹配半径内的车；门店签到打卡是先 GEOADD 用户坐标，再用距离判断有没有进店。

底层既然是 ZSet，score 里的 geohash 不要手动改，读写都走 GEO 命令；geohash 的误差在几米级，毫米级、厘米级定位做不了；旧命令 GEORADIUS 从 Redis 6.2+ 起被 GEOSEARCH 取代，新代码优先用后者；经纬度范围是经度 -180 到 180、纬度 -85.05112878 到 85.05112878，超出直接报错；距离单位 m、km、ft、mi 漏写会让结果差几个数量级。

- GEOADD 添加一个或多个位置的经纬度

```bash
# 语法
GEOADD key longitude latitude member [longitude latitude member ...]
# 示例
127.0.0.1:6379> GEOADD city 116.397128 39.916527 "beijing" 121.473701 31.230416 "shanghai"
(integer) 2
```

- GEODIST 返回两个成员之间的直线距离

```bash
# 语法
GEODIST key member1 member2 [m | km | ft | mi]
# 示例
127.0.0.1:6379> GEODIST city beijing shanghai km
"1067.6457"
```

- GEOPOS 返回一个或多个成员的经纬度坐标

```bash
# 语法
GEOPOS key member [member ...]
# 示例
127.0.0.1:6379> GEOPOS city beijing
1) 1) "116.397127470254"
   2) "39.916527429901"
```

- GEOSEARCH 按半径或矩形查找成员，Redis 6.2+ 推荐

```bash
# 语法
GEOSEARCH key FROMMEMBER member BYRADIUS radius m|km|ft|mi [ASC|DESC] [COUNT count]
# 示例
127.0.0.1:6379> GEOSEARCH city FROMMEMBER beijing BYRADIUS 1200 km ASC
1) "beijing"
2) "shanghai"
```

- GEORADIUS 旧版按中心点坐标加半径查找，兼容老版本时用

```bash
# 语法
GEORADIUS key longitude latitude radius m|km|ft|mi [ASC|DESC]
```

## 七、基数统计（HyperLogLog）

HyperLogLog 用固定约 12KB 内存统计一个集合里不重复元素的数量，也就是基数。它是概率算法，标准误差约 0.81%，只回答大概有多少个不同元素，记不住具体是哪些，等于一个省内存的去重计数器。

UV 统计是主场景，`PFADD page:uv user1 user2 ...` 往里加访客，内存几乎不随量增长；独立 IP、独立设备的去重计数量级到百万、亿级也不怕；多日数据每天一个 HLL，用 PFMERGE 合并求 N 天总 UV，比天天堆 Set 省太多内存。

限制也清楚。只能计数不能取元素，除了 PFCOUNT 拿到一个数什么都读不出来；不能删单个元素，只能 DEL 整个 key；需要精确去重就换 Set 或 bitmap；元素量小于 1000 时 Set 更简单也更准，HLL 的优势在大基数。

- PFADD 向 HLL 中添加一个或多个元素，重复元素会被自动忽略

```bash
# 语法
PFADD key element [element ...]
# 示例
127.0.0.1:6379> PFADD uv u1 u2 u3
(integer) 1
```

- PFCOUNT 统计 HLL 中不重复元素的数量

```bash
# 语法
PFCOUNT key [key ...]
# 示例
127.0.0.1:6379> PFADD uv u2 u3 u4
(integer) 1
127.0.0.1:6379> PFCOUNT uv
(integer) 4
```

- PFMERGE 合并多个 HLL 到目标 key

```bash
# 语法
PFMERGE destkey sourcekey [sourcekey ...]
# 示例
127.0.0.1:6379> PFMERGE uv-total uv-1 uv-2
OK
```

## 八、位图（bitmap）

bitmap 本质是一个 String，把每个 bit 当成布尔标记，8 个 bit 占 1 字节，用极小的内存表达海量的是非状态，1 亿用户的在线标记只占约 12MB。单个 key 最多 2^32 位，约 4.29 亿位、512MB。

签到是经典用法，`SETBIT sign:user:202610 day 1` 按日期把对应位设为 1，GETBIT 判断某天签没签，BITCOUNT 数 1 的个数就知道签了几天；在线状态用 `SETBIT online userId 1` 标记、BITCOUNT 统计在线人数；BITOP 的 AND、OR 能做连续两天都活跃这类集合运算；也能用多个 bit 位拼一个精度有限的布隆过滤。

坑在于 offset 从 0 开始，最大到 2^32-1，别把 1 当成第 1 位；BITCOUNT 数的是 1 的个数，不是字节数也不是长度；BITOP 对超过 1KB 的大 key 运算耗时，可能阻塞 Redis；offset 很大时第一次 SETBIT 要分配空间，会比平时慢；一个 bit 只能存 0 或 1，三态以上用 bitfield 或 Hash。

- SETBIT 把 key 的第 offset 位设为 0 或 1，返回旧值

```bash
# 语法
SETBIT key offset value
# 示例
127.0.0.1:6379> SETBIT sign:user:202610 1 1
(integer) 0
```

- GETBIT 获取 key 的第 offset 位的值，0 或 1

```bash
# 语法
GETBIT key offset
# 示例
127.0.0.1:6379> GETBIT sign:user:202610 1
(integer) 1
```

- BITCOUNT 统计 key 中值为 1 的位数

```bash
# 语法
BITCOUNT key [start end [BYTE | BIT]]
# 示例
127.0.0.1:6379> BITCOUNT sign:user:202610
(integer) 1
```

- BITOP 对多个 key 做位运算（AND/OR/XOR/NOT），结果写入目标 key

```bash
# 语法
BITOP AND | OR | XOR | NOT destkey key [key ...]
# 示例
127.0.0.1:6379> BITOP OR active:today active:user1 active:user2
(integer) 2
```

## 九、位域（bitfield）

BITFIELD 在同一个 String key 里按位偏移读写多个小整数，位长度可以取 1 到 64 bit，相当于把一个字符串切成若干个计数器或字段打包存放。bitmap 只能存 0 和 1，bitfield 能存数值，还支持整数自增和溢出控制。

多个计数可以按位段塞进一个 key，点击量、收藏量、转发量挤在一起，省下大量 key；状态位和小字段也能打包，比如 0 表示未激活、1 表示已激活；小时级流量这种分段统计同样一个 key 装得下。

类型写法是 `u` 表示无符号、`i` 表示有符号，后面跟位数，如 u8、i16，位数不能超过 64。OVERFLOW 有 WRAP（回绕，默认）、SAT（饱和到边界）、FAIL（报错拒绝）三种策略。一条 BITFIELD 里可以混写 GET、SET、INCRBY 多个子命令，读超过 key 实际位数的部分按 0 处理，不报错。

- BITFIELD 在一个 key 上执行一个或多个位操作子命令

```bash
# 语法
BITFIELD key GET type offset | SET type offset value | INCRBY type offset increment [OVERFLOW WRAP | SAT | FAIL]
# 示例
127.0.0.1:6379> BITFIELD counter SET u8 0 5
(integer) 0
## 把第 0 位起的 8 位设为 5，返回旧值 0
127.0.0.1:6379> BITFIELD counter GET u8 0
(integer) 5
127.0.0.1:6379> BITFIELD counter INCRBY u8 0 10
(integer) 15
```

## 十、流（Stream）

Stream 从 Redis 5.0 开始引入，是消息队列和事件流类型，本质一条 append-only 日志，每条消息带全局唯一 ID，默认 `毫秒时间戳-序号`，只能往后追加。相比 List 它多了持久化、消费组、消息确认、pending 列表和回溯，是 Redis 内置最可靠的 MQ 实现，可以当成内存版 Kafka 理解。

可靠队列的写法是 XADD 生产、XREADGROUP 消费、XACK 确认，宕机重启后还能继续消费没 ACK 的消息；埋点、审计日志、实时事件按时间顺序追加和读取；消费组内的消息自动分给不同消费者，互不重复消费；下单后写一条订单事件流，下游服务各自按消费组拉取，解耦就完成了。

消息不会自动删除，得用 XTRIM 或 XDEL 清理，否则无限增长占内存；消息 ID 可以自己指定，但必须递增；消费后没 XACK 的消息进 PENDING 列表，也就是 pending entries list，重启时可以从 `>` 继续读新消息，也可以用 XAUTOCLAIM 处理挂起的那部分。

和 List 的区别在于 List 的消息被弹出就消失、没有确认机制，而 Stream 支持 ACK 和回溯。单消费者、小数据量的简单队列用 List 更轻，需要可靠消费或多消费者再上 Stream；概念上 Stream 对应 Kafka 的 Topic，消费组对应 Kafka 的消费组。

- XADD 向 Stream 追加一条消息

```bash
# 语法
XADD key [NOMKSTREAM] [MAXLEN | MINID ...] ID field value [field value ...]
# 示例
127.0.0.1:6379> XADD orders * user 1001 product "laptop"
"1720000000000-0"
```

- XRANGE 返回指定 ID 范围内的消息

```bash
# 语法
XRANGE key start end [COUNT count]
# 示例
127.0.0.1:6379> XRANGE orders - +
1) 1) "1720000000000-0"
   2) 1) "user"
      2) "1001"
      3) "product"
      4) "laptop"
```

- XLEN 返回 Stream 中的消息条数

```bash
# 语法
XLEN key
# 示例
127.0.0.1:6379> XLEN orders
(integer) 1
```

- XREAD 不依赖消费组的独立读取

```bash
# 语法
XREAD [COUNT count] [BLOCK milliseconds] STREAMS key [key ...] id [id ...]
# 示例
127.0.0.1:6379> XREAD COUNT 10 BLOCK 0 STREAMS orders $
(nil)
## BLOCK 0 阻塞等待新消息
```

- XGROUP 创建或管理消费组

```bash
# 语法
XGROUP CREATE key group id
# 示例
127.0.0.1:6379> XGROUP CREATE orders group1 0
OK
```

- XREADGROUP 从消费组内消费消息

```bash
# 语法
XREADGROUP GROUP group consumer COUNT count STREAMS key id
# 示例
127.0.0.1:6379> XREADGROUP GROUP group1 consumerA COUNT 10 STREAMS orders >
1) 1) "orders"
   2) 1) 1) "1720000000000-0"
         2) 1) "user"
            2) "1001"
```

- XACK 确认消费组内已处理的消息

```bash
# 语法
XACK key group id [id ...]
# 示例
127.0.0.1:6379> XACK orders group1 1720000000000-0
(integer) 1
```

- XTRIM 裁剪 Stream，控制长度上限

```bash
# 语法
XTRIM key MAXLEN count
```

## 十一、键（Key）

Key 的坑大多跟删除和过期有关。DEL 是同步删除，释放大 key 的内存时会阻塞事件循环，删除大 key 改用 `UNLINK bigkey` 丢到后台异步删，不阻塞主线程；一次 DEL 太多 key 同样会卡顿，大量删除用 `SCAN + DEL/UNLINK` 分批处理；缓存场景优先交给 [EXPIRE](https://redis.com.cn/commands/expire.html) 自动淘汰，少用手工 DEL，误操作的风险小得多。

过期时间该设就设。缓存写入时总是带 TTL，防止脏数据和内存无限增长；需要延长会话就重新 EXPIRE，不要先 DEL 再 SET；毫秒级精度用 PEXPIRE，按绝对时间过期用 EXPIREAT；确实要永久缓存，先带 TTL 初始化，确认数据有效后再 PERSIST；登录验证成功后 PERSIST session key，可以避免 TTL 到期。

TTL 的两个返回值容易混，-1 表示 key 存在但没有过期时间，-2 表示 key 根本不存在。

- DEL 删除指定的 key，key 不存在则忽略

```bash
# 语法
DEL key
# 示例
DEL k1
```

- EXISTS 判断 key 是否存在

```bash
# 语法
EXISTS key
# 示例
EXISTS k1
(integer) 1
```

- EXPIRE 为 key 设置过期时间（秒），过期后 key 自动删除

```bash
# 语法
EXPIRE key seconds [NX] [XX] [GT] [LT]
# 示例
127.0.0.1:6379> EXPIRE session:abc 3600 
(integer) 1
```

- PERSIST 移除 key 的过期时间，使 key 永不过期

```bash
# 语法
PERSIST key
# 示例
PERSIST k1
```

- TTL 返回 key 剩余的生存时间（秒）

```bash
# 语法
TTL key
# 示例
> TTL nokey 
(integer) -2
```

- TYPE 返回 key 的数据类型

```bash
# 语法
TYPE key
# 示例
127.0.0.1:6379> SET strkey hello 
127.0.0.1:6379> TYPE strkey 
string
```
