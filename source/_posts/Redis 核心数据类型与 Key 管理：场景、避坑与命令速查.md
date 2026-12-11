---
title:  Redis 核心数据类型与 Key 管理：场景、避坑与命令速查
date: 2026/12/11
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Redis
banner: /img/head.png
description: Redis是内存数据库，提供多种内置数据结构，用于缓存、计数、队列等场景，需注意大key、命令阻塞与过期管理。
---


## 一、Redis字符串（String）

### 1、定位

在 Redis 数据库中，字符串是二进制安全的。这意味着它们具有已知长度，并且不受任何特殊终止字符的影响。它是最基础的类型，其他类型（Hash、List、Set、ZSet、bitmap）底层都是字符串派生的。

### 2、场景

- **缓存场景**：设置EX或PX，防止脏数据无限存活
- **分布式锁**：`SET key value NX EX seconds` 是原子实现锁的标准方式
- **计数器**：`SET counter 100` 后使用 [INCR]/[DECR]，不要反复 SET。
- **Session**：用 String 存会话状态，`SET session:userId token EX 3600`，配合过期时间自动登出，比数据库查询快得多

### 3、注意

- **大 value**：String 超过 10KB 时考虑 Hash 拆分或压缩，避免阻塞。

- **WRONGTYPE**：对非 String 类型的 key 执行 GET。应先用 `TYPE key` 确认类型，或使用对应类型的读取命令。

- **Pipeline 替代**：key 数量极大（>1000）时，用 Pipeline 分多个 MGET 批量请求，避免单次命令过大。

### 4、常见命令

- SET：设置指定key的值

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

- GET：获取指定 key 的值

```bash
# 语法
GET key
# 示例
127.0.0.1:6379> GET k1
"hello"
```

- MSET：同时设置一个或多个 key-value 对

```bash
# 语法
MSET k1 v1 k2 v2
# 示例
127.0.0.1:6379> MSET k2 world k3 redis
OK
```

- MGET：获取所有(一个或多个)给定 key 的值

```bash
# 语法
MGET k1 k2
# 示例
127.0.0.1:6379> MGET k2 k3
1) "world"
2) "redis"
```

- INCR/DECR：将 key 中储存的数字值增一或减一

```bash
# 语法
INCR/DECR key
# 示例
127.0.0.1:6379> SET num 1
OK
127.0.0.1:6379> INCR num
(integer) 2
```

- SETNX：只有在 key 不存在时设置 key 的值

```bash
# 语法
SETNX key value
# 示例
127.0.0.1:6379> SETNX k4 four
(integer) 1
127.0.0.1:6379> SETNX k4 five
(integer) 0
```

## 二、Redis列表（List）

### 1、定位

Redis 列表是按插入顺序排序的字符串列表。可以在列表的头部（左边）或尾部（右边）添加元素。底层是双向链表（quicklist），头尾操作 O(1)，所以天然适合当队列/栈。

### 2、场景

- **阻塞消费**：使用 `BRPOP key timeout` 阻塞等待元素，避免轮询

- **FIFO 队列**：[RPUSH]（尾进）+ [LPOP]（头出）实现先进先出；反向 [LPUSH]+[RPOP] 同样是队列，只是进出方向相反。只要"一头进一头出"就是队列

- **栈（LIFO）**：[LPUSH]+[LPOP] 同一侧进、同一侧出，后进先出。区别只在于进出是否同侧

- **消息列表**：LRANGE 分页拉取，如私信、站内信、通知

- **时间线/Feed流**：LPUSH 新内容到头部，LRANGE 0 N 取最新 N 条，天然是"最新在最前"

- **最新消息**：LPUSH 配合 `LTRIM key 0 N` 只保留最新 N 条，防止无限增长

### 3、注意

- **对非 List 类型使用**：返回 WRONGTYPE。

- **控制 List 长度**：配合 `LTRIM key 0 999` 限制队列长度，防止无限增长。

- **timeout 参数遗忘**：BLPOP 最后一个参数必须是 timeout，容易遗漏。

### 4、常见命令

- LPUSH：在 List 头部（左侧）插入一个或多个元素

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

- RPUSH：在 List 尾部（右侧）插入一个或多个元素。

```bash
# 语法
RPUSH key element
```

- LPOP：移除并返回 List 头部（左侧）的一个元素。

```bash
# 语法
LPOP key [count]
# 示例
127.0.0.1:6379> LPOP mylist
"l3"
```

- RPOP：移除并返回 List 尾部（右侧）的一个元素。

```bash
# 语法
RPOP key [count]
# 示例
127.0.0.1:6379> RPOP mylist
"l1"
```

- LRANGE：返回 List 中指定区间内的元素。

```bash
# 语法
LRANGE key start stop
# 示例
127.0.0.1:6379> LRANGE mylist 0 -1
1) "l3"
2) "l2"
3) "l1"
```

- BLPOP：阻塞式移除并返回 List 头部元素。当 List 为空时阻塞等待，直到有元素或超时

```bash
# 语法
BLPOP key [key ...] timeout
# 示例
127.0.0.1:6379> BLPOP mylist 10
1) "mylist"
2) "l2"
```

## 三、Redis哈希（Hash）

### 1、定位

Redis hash 是一个 string 类型的 field 和 value 的映射表，hash 特别适合用于存储对象。一个 key 下有多个 field，相当于把对象的多个属性塞进一个 key。

### 2、场景

- **对象存储**：用户、商品、订单等结构化对象，属性对应 field，避免大 String 频繁整存整取

- **购物车**：`HSET cart:userId productId 2`，每个商品 ID 是 field、数量是 value，改数量只动一个 field

- **用户属性**：昵称、性别、等级等散列字段，`HGET` 按需取单个属性，不用把整个对象拉出来

### 3、注意

- **参数数量不对**：HSET 的 field 和 value 必须成对出现，否则报错。

- **对非 Hash 类型 key 使用**：返回 WRONGTYPE

- **field 不存在返回 nil**：与 key 不存在难以区分，可用 `HEXISTS key field` 明确判断

- **按需读取**：用 HGET 读取单个 field，不要用 [HGETALL]读取全部后再过滤，避免传输大 Hash。

- **field 值非整数**：返回错误。**溢出 64 位整数范围**：返回错误

- **阻塞服务**：HGETALL 大 Hash 是最常见的 Redis 性能事故之一，平均可造成 10ms-100ms 阻塞

- **生产禁用大 Hash HGETALL**：field > 5000 时，改用 `HSCAN key 0 COUNT 100` 渐进式遍历。

### 4、常见命令

- HSET：设置 Hash 中指定 field 的 value。若 field 已存在则覆盖，key 不存在则创建新 Hash。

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

- HGET：返回 Hash 中指定 field 的 value。

```bash
# 语法
HGET key field
# 示例
127.0.0.1:6379> HGET user:1 name
"Alice"
```

- HGETALL：返回 Hash 中所有的 field 和 value。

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

- HDEL：删除 Hash 中一个或多个 field。

```bash
# 语法
HDEL key field
# 示例
127.0.0.1:6379> HDEL user:1 name age
(integer) 2
```

- HINCRBY：对 Hash 中指定 field 的整数值做增量添加。

```bash
# 语法
HINCRBY key field increment
# 示例
127.0.0.1:6379> HINCRBY user:1 age -1
(integer) 21
```

## 四、Redis无序集合（Set）

### 1、定位

Redis 的 Set 是 string 类型的无序集合。

集合成员是唯一的，这就意味着集合中没有重复的数据。底层用哈希表实现，增删查 O(1)。

### 2、场景

- **标签**：给文章/商品打多个标签，SADD 一个 set，SISMEMBER 判断是否命中

- **共同好友**：两个好友的 set 做 SINTER 取交集，直接算共同好友

- **去重**：SADD 天然去重，重复添加同成员会返回 0 被忽略

- **抽奖**：参与者 SADD 进 set，SRANDMEMBER 随机抽中、SPOP 抽中后移除（保证不重复中）

- **黑名单/白名单管理**：[SADD] 添加，SREM 移除，[SISMEMBER] 检查

- **权限交集**：用户权限 Set 和资源要求 Set 取交集，判断是否满足

### 3、注意

- **对非 Set 类型使用**：返回 WRONGTYPE。

- **用 SMEMBERS 替代 SISMEMBER**：遍历大 Set 检查存在性性能极差。单个检查永远用 SISMEMBER。

- **布隆过滤器替代**：数据量极大（>1亿）且允许误判时，可用 RedisBloom 模块的 [BF.EXISTS]

- **大 Set 并集阻塞**：多个大 Set 做 SUNION 可能耗时较长，阻塞 Redis。

- **大 Set 交集阻塞**：大数据量 SINTER 计算成本高，可能阻塞 Redis。

### 4、常见命令

- SADD：向 Set 中添加一个或多个成员。已存在的成员会被忽略。

```bash
# 语法
SADD key member
# 示例
127.0.0.1:6379> SADD user1 k1 k2 k3
(integer) 3
127.0.0.1:6379> SADD user2 k2 k3 k4
(integer) 3
```

- SREM：移除 Set 中的一个或多个成员。

```bash
# 语法
SREM key member
# 示例
127.0.0.1:6379> SREM user1 k3
(integer) 1
```

- SMEMBERS：返回 Set 中的所有成员

```bash
# 语法
SMEMBERS key
# 示例
127.0.0.1:6379> SMEMBERS user1
1) "k1"
2) "k2"
```

- SISMEMBER：判断 member 是否在 Set 中

```bash
# 语法
SISMEMBER key member
# 示例
127.0.0.1:6379> SISMEMBER user1 k4
(integer) 0
```

- SINTER：返回多个 Set 的交集。注意至少要传两个 key，单 key 交集就是它自己，没有意义。

```bash
# 语法
SINTER key [key ...]
# 示例
127.0.0.1:6379> SINTER user1 user2
1) "k2"
2) "k3"
```

- SUNION：返回多个 Set 的并集。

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

## 五、Redis有序集合（ZSet）

### 1、定位

Redis 的 ZSet（Sorted Set）是带 score（分数）的 String 成员集合，成员唯一但 score 可以重复，按 score 从小到大自动排序。底层由**哈希表 + 跳表（skiplist）**实现：哈希表保证"查成员 O(1)"，跳表保证"按 score 范围查询 O(logN)"。可以把它理解成"自带排名的 Set"。

### 2、场景

- **排行榜**：`ZADD rank:game 100 "playerA"` 写入分数，ZREVRANGE 按降序取前 N 名，天然就是榜单

- **延时队列**：score 存到期时间戳，轮询 `ZRANGEBYSCORE key 0 now` 取出到期的任务执行

- **滑动窗口限流**：score 存请求时间戳，`ZCOUNT` 统计窗口内的请求数判断是否超限

- **实时热度排序**：score 做热度值，ZINCRBY 点击/播放一次加一次分

- **优先级队列**：score 当优先级，数值越小越先被 ZRANGE 取出

### 3、注意

- **对非 ZSet 类型使用**：返回 WRONGTYPE。

- **score 精度**：score 是 double，超过 2^53 会丢精度，大整数场景慎用

- **同分排序**：score 相同时按 member 的字典序（lexicographical order）排列

- **全量范围查询阻塞**：ZRANGE/ZREVRANGE 是 O(logN+M)，超大 ZSet 全量拉取会阻塞，用 ZSCAN 渐进遍历

- **区间边界**：ZRANGEBYSCORE 用 `(inf` 表示开区间、`+inf` 表示正无穷，注意 `(` 与 `[` 的区别

### 4、常见命令

- ZADD：向 ZSet 中添加一个或多个成员，或更新已有成员的 score。

```bash
# 语法
ZADD key [NX | XX] [GT | LT] score member [score member ...]
# 示例
127.0.0.1:6379> ZADD rank 100 "playerA" 90 "playerB"
(integer) 2
```

- ZRANGE：返回 ZSet 中指定排名区间的成员，按 score 从小到大排序。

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

- ZREVRANGE：返回 ZSet 中指定排名区间的成员，按 score 从大到小排序（排行榜常用）。

```bash
# 语法
ZREVRANGE key start stop [WITHSCORES]
# 示例
127.0.0.1:6379> ZREVRANGE rank 0 1
1) "playerA"
2) "playerB"
```

- ZSCORE：返回 ZSet 中指定 member 的 score。

```bash
# 语法
ZSCORE key member
# 示例
127.0.0.1:6379> ZSCORE rank "playerA"
"100"
```

- ZINCRBY：对 ZSet 中指定 member 的 score 做增量添加。

```bash
# 语法
ZINCRBY key increment member
# 示例
127.0.0.1:6379> ZINCRBY rank 5 "playerB"
(integer) 95
```

- ZRANGEBYSCORE：返回 ZSet 中 score 在指定范围内的成员（查询，不会删除）。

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

- ZREMRANGEBYSCORE：移除 ZSet 中 score 在指定范围内的所有成员。

```bash
# 语法
ZREMRANGEBYSCORE key min max
# 示例
127.0.0.1:6379> ZREMRANGEBYSCORE rank 0 95
(integer) 1
```

## 六、Redis地理空间（GEO）

### 1、定位

GEO 底层就是一个 ZSet：把经纬度编码成 **geohash** 存进 score，Redis 就能按坐标算两点距离、按半径/矩形查"附近的人/门店"。存储的是位置，却复用了 ZSet 的排序能力。

### 2、场景

- **附近的人/门店**：GEOSEARCH 按半径/矩形查找周边 POI

- **配送距离计算**：GEODIST 算取件点和收货点直线距离，用于运费/时效估算

- **打车/共享位置**：司机乘客坐标入库，匹配半径内的车

- **门店签到打卡**：用户坐标 GEOADD 后，用距离判断是否在门店范围内

### 3、注意

- **底层是 ZSet**：score 是 geohash 编码，不要手动改，用 GEO 命令读写

- **精度有限**：geohash 误差在几米级，不适合毫米级/厘米级定位场景

- **命令换代**：旧命令 `GEORADIUS` 在 Redis 6.2+ 被 `GEOSEARCH` 取代，新代码优先用 GEOSEARCH

- **经纬度范围**：经度 -180~180、纬度 -85.05112878~85.05112878，超出直接报错

- **距离单位**：m / km / ft / mi，容易漏写单位导致结果数量级错误

### 4、常见命令

- GEOADD：添加一个或多个位置的经纬度。

```bash
# 语法
GEOADD key longitude latitude member [longitude latitude member ...]
# 示例
127.0.0.1:6379> GEOADD city 116.397128 39.916527 "beijing" 121.473701 31.230416 "shanghai"
(integer) 2
```

- GEODIST：返回两个成员之间的直线距离。

```bash
# 语法
GEODIST key member1 member2 [m | km | ft | mi]
# 示例
127.0.0.1:6379> GEODIST city beijing shanghai km
"1067.6457"
```

- GEOPOS：返回一个或多个成员的经纬度坐标。

```bash
# 语法
GEOPOS key member [member ...]
# 示例
127.0.0.1:6379> GEOPOS city beijing
1) 1) "116.397127470254"
   2) "39.916527429901"
```

- GEOSEARCH：按半径/矩形查找成员（Redis 6.2+ 推荐）。

```bash
# 语法
GEOSEARCH key FROMMEMBER member BYRADIUS radius m|km|ft|mi [ASC|DESC] [COUNT count]
# 示例
127.0.0.1:6379> GEOSEARCH city FROMMEMBER beijing BYRADIUS 1200 km ASC
1) "beijing"
2) "shanghai"
```

- GEORADIUS：旧版按中心点坐标 + 半径查找（兼容老版本用）。

```bash
# 语法
GEORADIUS key longitude latitude radius m|km|ft|mi [ASC|DESC]
```

## 七、Redis基数统计（HyperLogLog）

### 1、定位

HyperLogLog（HLL）用**固定约 12KB 内存**统计一个集合里"不重复元素"的数量（基数），是概率算法，标准误差约 0.81%。它只告诉你"大概有多少个不同元素"，记不住是哪些元素。可以把它理解成"省内存的去重计数器"。

### 2、场景

- **UV 统计**：`PFADD page:uv user1 user2 ...` 统计独立访客数，内存几乎不随量增长

- **独立 IP / 独立设备**：去重计数，量级到百万/亿级也不怕

- **多日去重合并**：每天一个 HLL，PFMERGE 合并求"N 天总 UV"，比 Set 省太多内存

### 3、注意

- **只能计数，不能取元素**：HLL 记不住具体元素，只有 PFCOUNT 一个数量

- **不能删单个元素**：只能 DEL 整个 key，没有"移除某元素"的命令

- **有 ~0.81% 误差**：需要精确去重用 Set/Bitmap，可接受误差才用 HLL

- **小数据用 Set**：元素量很小（<1000）时 Set 更简单准确，HLL 优势在大基数

### 4、常见命令

- PFADD：向 HLL 中添加一个或多个元素（重复元素会被自动忽略）。

```bash
# 语法
PFADD key element [element ...]
# 示例
127.0.0.1:6379> PFADD uv u1 u2 u3
(integer) 1
```

- PFCOUNT：统计 HLL 中不重复元素的数量。

```bash
# 语法
PFCOUNT key [key ...]
# 示例
127.0.0.1:6379> PFADD uv u2 u3 u4
(integer) 1
127.0.0.1:6379> PFCOUNT uv
(integer) 4
```

- PFMERGE：合并多个 HLL 到目标 key。

```bash
# 语法
PFMERGE destkey sourcekey [sourcekey ...]
# 示例
127.0.0.1:6379> PFMERGE uv-total uv-1 uv-2
OK
```

## 八、Redis位图（bitmap）

### 1、定位

bitmap 本质就是一个 String，只不过把每个 **bit（0/1）** 当做一个布尔标记，8 个 bit 占 1 字节。它用极小的内存表达海量的"是/否"状态：1 亿个用户的在线标记只占约 12MB。单个 key 最多 2^32 位（约 4.29 亿位，512MB）。

### 2、场景

- **用户签到**：`SETBIT sign:user:202610 day 1`，按日期把对应位设为 1，GETBIT 判断某天是否签

- **在线状态**：`SETBIT online userId 1`，BITCOUNT 统计在线人数

- **连续签到统计**：BITCOUNT 数 1 的个数，就知道签了几天

- **多集合布尔运算**：BITOP AND/OR 做"连续两天都活跃的用户"这类集合运算

- **简单布隆过滤**：用多个 bit 位标记存在性（精确度有限）

### 3、注意

- **offset 从 0 开始**，最大到 2^32-1，别把 1 当成第 1 位

- **BITCOUNT 数的是 1 的个数**，不是字节数也不是长度

- **大 key 位运算阻塞**：BITOP 对超过 1KB 的大 key 运算耗时，可能阻塞 Redis

- **首次分配慢**：offset 很大时第一次 SETBIT 需要分配空间，会比平时慢

- **一个 bit 只能存 0/1**：要多状态（如三态）用 bitfield 或 Hash

### 4、常见命令

- SETBIT：把 key 的第 offset 位设为 0 或 1，返回旧值。

```bash
# 语法
SETBIT key offset value
# 示例
127.0.0.1:6379> SETBIT sign:user:202610 1 1
(integer) 0
```

- GETBIT：获取 key 的第 offset 位的值（0 或 1）。

```bash
# 语法
GETBIT key offset
# 示例
127.0.0.1:6379> GETBIT sign:user:202610 1
(integer) 1
```

- BITCOUNT：统计 key 中值为 1 的位数。

```bash
# 语法
BITCOUNT key [start end [BYTE | BIT]]
# 示例
127.0.0.1:6379> BITCOUNT sign:user:202610
(integer) 1
```

- BITOP：对多个 key 做位运算（AND/OR/XOR/NOT），结果写入目标 key。

```bash
# 语法
BITOP AND | OR | XOR | NOT destkey key [key ...]
# 示例
127.0.0.1:6379> BITOP OR active:today active:user1 active:user2
(integer) 2
```

## 九、Redis位域（bitfield）

### 1、定位

BITFIELD 在同一个 String key 里，通过**位偏移**按任意位长度（1~64 bit）读写多个小整数，相当于"把一个字符串按位切成若干个计数器/字段打包存储"。相比 bitmap 只能存 0/1，bitfield 能存数值，还支持整数自增和溢出控制。

### 2、场景

- **紧凑计数器**：把点击量、收藏量、转发量等多个计数按位段塞进一个 key，省 key 数量

- **状态打包**：多个状态位/小字段（如 0=未激活、1=已激活）打包到一个字符串

- **分桶统计**：多个分段数值存一个 key，如小时级流量分段

### 3、注意

- **类型写法**：`u`（无符号）/ `i`（有符号）+ 位数，如 u8、i16，位数不能超过 64

- **溢出控制**：OVERFLOW 有三种策略——WRAP（回绕，默认）、SAT（饱和到边界）、FAIL（报错拒绝）

- **一次可带多个子命令**：一条 BITFIELD 里可混写 GET / SET / INCRBY

- **越界读取**：读超过 key 实际位数的部分按 0 处理，不报错

### 4、常见命令

- BITFIELD：在一个 key 上执行一个或多个位操作子命令。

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

## 十、Redis流（Stream）

### 1、定位

Stream 是 Redis 5.0+ 引入的**消息队列/事件流**类型，本质是一条 append-only 日志：每条消息有全局唯一 ID（默认 `毫秒时间戳-序号`），只能追加。相比 List，Stream 支持**持久化、消费组、消息确认（ACK）、pending 列表和回溯**，是 Redis 内置最可靠的 MQ 实现，可以当成"内存版 Kafka"来理解。

### 2、场景

- **可靠消息队列**：XADD 生产，XREADGROUP 消费，XACK 确认，宕机重启后可继续消费未 ACK 的消息

- **事件流 / 日志**：埋点、审计日志、实时事件，按时间顺序追加和读取

- **多消费者分片**：消费组内消息自动分给不同消费者，互不重复消费

- **异步解耦**：下单后写订单事件流，下游服务按消费组各自拉取

### 3、注意

- **消息不会自动删除**：需用 XTRIM / XDEL 清理，否则无限增长占内存

- **消息 ID**：默认 `毫秒时间戳-序号`，也可自己指定，但必须递增

- **未确认消息进 PENDING**：消费组里消费后未 XACK 的消息进 pending entries list，重启可从 `>` 继续读新消息，或用 XAUTOCLAIM 处理挂起消息

- **和 List 的区别**：List 消息被弹出即消失、无确认机制；Stream 支持 ACK 和回溯。单消费者、小数据量的简单队列用 List 更轻，需要可靠消费/多消费者才上 Stream

- **概念对照**：Stream≈Topic，consumer group≈Kafka 消费组

### 4、常见命令

- XADD：向 Stream 追加一条消息。

```bash
# 语法
XADD key [NOMKSTREAM] [MAXLEN | MINID ...] ID field value [field value ...]
# 示例
127.0.0.1:6379> XADD orders * user 1001 product "laptop"
"1720000000000-0"
```

- XRANGE：返回指定 ID 范围内的消息。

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

- XLEN：返回 Stream 中的消息条数。

```bash
# 语法
XLEN key
# 示例
127.0.0.1:6379> XLEN orders
(integer) 1
```

- XREAD：不依赖消费组的独立读取。

```bash
# 语法
XREAD [COUNT count] [BLOCK milliseconds] STREAMS key [key ...] id [id ...]
# 示例
127.0.0.1:6379> XREAD COUNT 10 BLOCK 0 STREAMS orders $
(nil)
## BLOCK 0 阻塞等待新消息
```

- XGROUP：创建/管理消费组。

```bash
# 语法
XGROUP CREATE key group id
# 示例
127.0.0.1:6379> XGROUP CREATE orders group1 0
OK
```

- XREADGROUP：从消费组内消费消息。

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

- XACK：确认消费组内已处理的消息。

```bash
# 语法
XACK key group id [id ...]
# 示例
127.0.0.1:6379> XACK orders group1 1720000000000-0
(integer) 1
```

- XTRIM：裁剪 Stream，控制长度上限。

```bash
# 语法
XTRIM key MAXLEN count
```

## 十一、键（Key）

### 1、注意

- **删除大 key 阻塞服务**：DEL 是同步删除，释放大 key 内存时会阻塞事件循环
- **删除大 key 用** [UNLINK]：`UNLINK bigkey` 会将 key 放入后台异步删除，不阻塞主线程
- **批量删除慎用**：一次 DEL 太多 key 会造成卡顿。大量 key 删除用 `SCAN + DEL/UNLINK` 分批处理。
- **缓存淘汰**：缓存场景优先使用 [EXPIRE](https://redis.com.cn/commands/expire.html) 让 Redis 自动淘汰，避免手动 DEL 的误操作风险
- **混淆 -1 和 -2**：-1 表示 key 存在但无 TTL；-2 表示 key 不存在。

### 2、场景
- **缓存必须设 [TTL]**：缓存场景写入时总是设置过期时间，防止脏数据和内存无限增长。
-  **滑动窗口**：需要延长会话时重新 EXPIRE，而非先 [DEL] 再 [SET]。
-  **精确控制**：需要毫秒级精度时使用 [PEXPIRE]，需要绝对时间使用 [EXPIREAT]。
- **永久缓存**：初始化时带 [TTL]，确认数据有效后 PERSIST 设为永久。
- **Session 续期**：登录验证成功后 PERSIST session key，避免 [TTL] 到期

### 3、基本命令

- DEL：删除指定的 key。若 key 不存在则忽略

```bash
# 语法
DEL key
# 示例
DEL k1
```

- EXISTS：判断 key 是否存在

```bash
# 语法
EXISTS key
# 示例
EXISTS k1
(integer) 1
```

- EXPIRE：为 key 设置过期时间（秒）。过期后 key 自动删除。

```bash
# 语法
EXPIRE key seconds [NX] [XX] [GT] [LT]
# 示例
127.0.0.1:6379> EXPIRE session:abc 3600 
(integer) 1
```

- PERSIST：移除 key 的过期时间，使 key 永不过期。

```bash
# 语法
PERSIST key
# 示例
PERSIST k1
```

- TTL：返回 key 剩余的生存时间（秒）

```bash
# 语法
TTL key
# 示例
> TTL nokey 
(integer) -2
```

- TYPE：返回 key 的数据类型

```bash
# 语法
TYPE key
# 示例
127.0.0.1:6379> SET strkey hello 
127.0.0.1:6379> TYPE strkey 
string
```