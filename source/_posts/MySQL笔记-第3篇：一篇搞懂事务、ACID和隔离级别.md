---
title: MySQL笔记-第3篇：一篇搞懂事务、ACID和隔离级别
date: 2026/10/28
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Linux
  - MySQL
banner: /img/head.png
description: 从转账的例子讲事务的开启、提交与回滚，ACID 四个特性到底在管什么，自动提交的坑，以及 MySQL 四种隔离级别怎么取舍。
---

你给朋友转一百块，落到 SQL 上是两条 UPDATE，一条从你账上扣钱，一条给朋友加上，单独看每条都没毛病。麻烦出在两条之间，第一条执行完、第二条还没执行的时候系统崩了，你的钱扣了朋友没收到，这笔账就对不上；事务把这两条打包成一个整体，要么都成功，要么都失败，不允许中间状态。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9a856cb11c2643ccbf02309547c68264.png#pic_center)

```sql
UPDATE account SET money = money - 100 WHERE id = 1;  -- 你扣钱
UPDATE account SET money = money + 100 WHERE id = 2;  -- 朋友加钱
```

用法不复杂，三个命令就够，开事务、执行、提交，中间出错就回滚；系统没出故障就提交结果，出了故障就回滚，避免错误的结果进数据库，这就是事务最朴素的作用。

```sql
START TRANSACTION;           -- 开启事务
UPDATE account SET money = money - 100 WHERE id = 1;
UPDATE account SET money = money + 100 WHERE id = 2;
COMMIT;                      -- 没问题就提交
-- 如果出问题，用 ROLLBACK 回滚
ROLLBACK;
```

| 命令 | 作用 |
|------|------|
| `START TRANSACTION` | 开启事务，执行 SQL 语句 |
| `COMMIT` | 提交结果，让所有修改生效 |
| `ROLLBACK` | 回滚事务，撤销所有修改 |

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/357339931a494f2497c21d6261b3409d.png#pic_center)

## 一、ACID 在说什么

ACID 四个词是在描述这个整体靠不靠得住，原子性和一致性管的是钱不能凭空消失，隔离性管的是两笔转账别互相踩，持久性管的是提交之后不会反悔。

| 特性 | 人话 |
|------|------|
| 原子性 | 要么全成功，要么全失败 |
| 一致性 | 钱不会凭空消失或出现 |
| 隔离性 | 你转账不会影响别人转账 |
| 持久性 | 转完了，钱就在那儿了 |

这四个词知道就行，平时写代码用得上的还是流程，开启、执行，然后提交或者回滚。

## 二、自动提交这个坑

MySQL 默认开着自动提交，每执行一条 SQL 就自动 COMMIT 一次，所以第一条 UPDATE 执行完其实已经提交了，想改也改不回来。

```sql
UPDATE account SET money = money - 100 WHERE id = 1;
-- 这条执行完，自动提交了，改不回来了
UPDATE account SET money = money + 100 WHERE id = 2;
```

想让多条 SQL 当一个事务，必须手动 START TRANSACTION。

```sql
START TRANSACTION;
UPDATE account SET money = money - 100 WHERE id = 1;
UPDATE account SET money = money + 100 WHERE id = 2;
COMMIT;
```

我的判断是，工作中别依赖自动提交，会修改多张表的操作更是如此，手工开事务的成本很低，提交错了却要担责任。

## 三、隔离级别怎么选

事务并发执行会互相影响，脏读、不可重复读、幻读都是从这儿来的，MySQL 为此给了四档隔离等级。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1a817c31bddc4d01a0d39bcfe57d3a45.png#pic_center)

| 隔离级别 | 能解决 | 仍有问题 | 性能 |
|---------|--------|---------|------|
| 读未提交 | 无 | 脏读、不可重复读、幻读 | 最好 |
| 读已提交 | 脏读 | 不可重复读、幻读 | 较好 |
| 可重复读（MySQL默认） | 脏读、不可重复读 | 幻读 | 一般 |
| 串行化 | 全部 | 无 | 最差 |

级别越高，能挡住的问题越多，性能也越差，这是绕不开的取舍，MySQL 默认的可重复读对大多数业务够用，没有明确理由别去改它。

事务的笔记到这里，感谢查阅。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/988d51c596064ca3ada2e942c1af7169.gif#pic_center)
