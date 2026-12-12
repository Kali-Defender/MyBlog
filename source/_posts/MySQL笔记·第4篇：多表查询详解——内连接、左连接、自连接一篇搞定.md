---
title: MySQL笔记·第4篇：多表查询详解——内连接、左连接、自连接一篇搞定
date: 2026/10/28
categories: 
  - 运维进阶  # 注意这里用的是列表，即使只有一个也可以写成单行
tags: 
  - Linux
  - MySQL
banner: /img/head.png
description: 用学生表和成绩表演示内连接、左连接与自连接的差别，讲清哪张表会被整张保留、匹配不到时补 NULL 还是直接丢掉，并给出三种连接的记忆要点。
---

数据库查询很少只碰一张表，学生表存学号和姓名，成绩表存分数，想知道谁考了多少分，就得把两张表按学号拼起来看，这就是多表查询要解决的问题。

```sql
-- 学生表
CREATE TABLE student (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);
INSERT INTO student VALUES (1, '张三'), (2, '李四'), (3, '王五');

-- 成绩表
CREATE TABLE score (
    id INT PRIMARY KEY,
    student_id INT,
    score INT
);
INSERT INTO score VALUES (1, 1, 90), (2, 1, 85), (3, 2, 78);
```

两张表的样子如下，张三有两门成绩，李四一门，王五还没考。

| student表 | | score表 | | |
|-----------|-----|---------|-----|-----|
| id | name | id | student_id | score |
| 1 | 张三 | 1 | 1 | 90 |
| 2 | 李四 | 2 | 1 | 85 |
| 3 | 王五 | 3 | 2 | 78 |

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eac6b400dc1b438e9a8951116b803ff5.png#pic_center)

## 一、内连接，两边都要有

内连接只保留两张表都能对上的行。

```sql
SELECT * FROM student INNER JOIN score ON student.id = score.student_id;
```

| name | score |
|------|-------|
| 张三 | 90 |
| 张三 | 85 |
| 李四 | 78 |

王五没有出现在结果里，他在学生表里有记录，但成绩表里没有他的分数，内连接看的是两边都成立，缺一边这条记录就进不来。

## 二、左连接，左边全要

把 INNER 换成 LEFT，结果就变了。

```sql
SELECT * FROM student LEFT JOIN score ON student.id = score.student_id;
```

| name | score |
|------|-------|
| 张三 | 90 |
| 张三 | 85 |
| 李四 | 78 |
| 王五 | NULL |

王五出现了，成绩是 NULL。左连接把左表整张保留，右表能匹配就填上，匹配不到就补空值，这个差别在统计"每个人考了几次"时特别关键，用内连接会悄悄漏掉没考试的人。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/77f9c8da5136493e9ea3eea64b42fbb8.png)

右连接是同一件事的反面，右表整张保留，实际开发中用得少，需要的时候把两张表换个位置写左连接就行，不用专门记。

## 三、自连接，一张表自己连自己

员工表的 manager_id 指向本表的 id，要查每个人的上级，就得让这张表跟自己连一次。

```sql
-- 员工表
CREATE TABLE employee (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    manager_id INT
);
INSERT INTO employee VALUES (1, '张三', NULL), (2, '李四', 1), (3, '王五', 1);

-- 查每个员工的上级
SELECT e.name AS 员工, m.name AS 上级
FROM employee e
LEFT JOIN employee m ON e.manager_id = m.id;
```

自连接主要处理同一张表内的层级或者比较逻辑，相比其他方案更省数据库资源。写法上必须给同一张表起两个别名，不然分不清哪边是员工、哪边是上级。

| 员工 | 上级 |
|------|------|
| 张三 | NULL |
| 李四 | 张三 |
| 王五 | 张三 |

多表查询的内容就这些，我的判断是，先分清哪张表要整张保留，再挑关键字，比背语法管用。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b2b809a814d54daa932efdcd250c6582.gif#pic_center)
