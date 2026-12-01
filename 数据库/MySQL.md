# SQL 笔记（AI辅助整理小写版）

- [北方习题](北方习题.md)
- [补充内容](窗口函数与自关联查询.md)

> 说明：SQL 关键字、函数名等统一改为小写以便阅读。  
> 北方习题是SQL查表的的练习题,可直接导入数据库连接失效了,但网上有相同效果的数据库

---

## 0. 总览：sql 语句分类

| 分类 | 全称 | 作用 | 关键字 |  
| --- | --- | --- | --- |  
| ddl | 数据定义语言 | 操作数据库、数据表、字段（增删改查） | create、drop、alter、show |
| dml | 数据操作语言 | 操作表数据（增删改，统称"更新语句"） | insert、delete、update |
| dql | 数据查询语言 | 查询表数据 | select、from、where |
| dcl | 数据控制语言 | 创建用户、设置权限、隔离级别等 | grant、revoke 等 |

### 通用语法

1. 可写一行或多行，最后以分号 `;` 结尾。
2. 不区分大小写；建议关键字大写，其余小写。
3. 注释写法：`/* 多行注释 */`、`# 单行注释`、`-- 单行注释`。

### 常用基础命令

```sql
select version();      -- 查看数据库版本
select database();     -- 查看当前所在数据库
show databases;        -- 查看所有数据库
use day01;             -- 进入/切换数据库
show tables;           -- 查看当前库中所有表
desc t2;               -- 查看表结构（desc 也可用于降序排列）
```

---

## 1. ddl：操作数据库（database）

```sql
-- 创建
create database day01;
create database day02 character set 'gbk';
create database if not exists day03;          -- 不存在才创建

-- 删除
drop database day01;

-- 修改
alter database day01 charset 'utf8mb4';

-- 查看
show databases;
show create database day01;                   -- 查看创建语句、字符集、排序规则

-- 当前数据库
select database();
```

---

## 2. ddl：操作数据表（table）

### 建表模板

```sql
create table 表名 (
    字段名1 数据类型 [约束条件],
    字段名2 数据类型 [约束条件],
    字段名3 数据类型 [约束条件]
);
```

### 建表示例（含引擎/字符集/排序规则）

```sql
create table if not exists t1 (
    sid  int primary key auto_increment,      -- 主键 + 自增
    name varchar(20) collate utf8_unicode_ci default null,
    age  int
) engine=innodb default charset=utf8 collate=utf8_unicode_ci;
```

- `engine`：存储引擎；`innodb` 支持事务、外键、行级锁。
- `default charset`：字符集；`utf8` 是字符编码。
- `collate`：排序规则；`utf8_unicode_ci` 是具体排序规则。

### 查看 / 修改 / 删除表

```sql
show tables;                         -- 查看已有数据表
desc t1;                             -- 查看表结构

alter table t1 rename to t2;         -- 改表名方式一
rename table t1 to t2;               -- 改表名方式二

drop table if exists t2;             -- 存在则删除
```

---

## 3. ddl：操作字段（field）

> "三必做"：先 `use` 进库 → `show tables` 看表 → `desc` 看结构。

```sql
use day01;
show tables;
desc t2;

-- 添加字段
alter table t2 add id int not null;

-- 修改字段
alter table t2 modify id int not null;                       -- 只改属性，不能改名
alter table t2 change name sname varchar(20);                -- 改字段名
alter table t2 change age age int(3);                        -- 改字段类型
alter table t2 change id id int not null default 0;          -- 改字段约束

-- 删除字段
alter table t2 drop id;
```

### modify 与 change 的区别

- `modify`：只能改字段属性（类型、约束等），不能改字段名。
- `change`：可同时改字段名和属性，旧名新名都要写。

---

## 4. 数据类型与约束条件

### 4.1 数据类型

| 类别 | 类型 | 说明 |
| --- | --- | --- | --- |
| 整数 | tinyint / smallint / mediumint / int / bigint | 分别占 1 / 2 / 3 / 4 / 8 字节 |
| 浮点 | float / double / decimal(总位数, 小数位数) | float 4 字节，double 8 字节；decimal 定点精确存储 |
| 字符串 | char(固定长度) / varchar(可变长度) / text(大文本) | char 定长，varchar 变长 |
| 日期 | date(天) / time(时) / datetime(日期时间) | — |

### 4.2 约束条件

| 约束 | 含义 |
| --- | --- |  
| not null | 不允许为空 |
| default | 默认值 |
| primary key | 主键（唯一且非空） |
| unique | 唯一 |
| auto_increment | 自增 |
| foreign key | 外键 |

---

## 5. 主键约束（primary key）

### 三种添加方式

```sql
-- 方式一：建表末尾声明
create table t1 (
    id int,
    name varchar(20),
    age int,
    primary key (id)
);

-- 方式二：字段后直接声明
create table t2 (
    id int primary key,
    name varchar(20),
    age int
);

-- 方式三：建表后追加
create table t3 (
    id int,
    name varchar(20),
    age int
);
alter table t3 add primary key (id);

-- 删除主键（保留数据，但不再唯一约束）
alter table t3 drop primary key;
```

---

## 6. dml：操作表数据

> **忠告：删除、修改前一定要备份！**

### 添加数据

```sql
insert into 表名 (列名1, 列名2, ...) values (值1, 值2, ...);
insert into 表名 values (值1, 值2, ...);                 -- 不写列名=全列
insert into 表名 values (值1, 值2, ...), (值1, 值2, ...); -- 多行
```

>细节：

1. 值的个数必须与列名及其类型对应。
2. 不写列名默认按全列顺序插入。

### 修改数据

```sql
update 表名 set 字段名 = 值, 字段名 = 值, ... where 条件;
```

### 删除数据

```sql
delete from 表名 where 条件;     -- 不重置主键 id
truncate table 表名;             -- 相当于摧毁重建，会重置主键 id
```

### 示例

```sql
use day01;
show tables;
desc t2;

-- 插入
insert into t2 values (1, 'zhangsan', 18);                       -- 单行全列
insert into t2 (sid, name, age) values (2, 'lisi', 19);          -- 单行指定列
insert into t2 (name, age) values ('wangwu', 20), ('zhaoliu', 21);-- 多行
insert into t2 (sid, name, age) values (4, 'tianqi', 22), (5, 'jim', 23);

-- 查询
select * from t2;
select sid, name from t2;

-- 更新（务必带 where 或先备份）
update t2 set age = 20 where sid = 1;

-- 删除
delete from t2 where sid = 2;
delete from t2;          -- 删除全部，不重置 id（正式环境慎用）
truncate table t2;       -- 删除全部，重置 id
```

### 扩展：备份数据表

```sql
create table t2_tmp select * from t2;         -- 场景一：备份表不存在
insert into t2_tmp select * from t2;          -- 场景二：备份表已存在
```

---

## 7. dql：查询数据

### 查询语法骨架

```sql
select
    [distinct] 列名 [as 列别名], 列名 [as 列别名]
from
    表名
where
    条件
group by
    列名
having
    条件
order by
    列名 [asc|desc]
limit
    开始索引, 数量
```

### 7.1 简单查询

```sql
select * from t1;                                 -- 查全部
select id, name from t1;                          -- 查部分列
select name as 名字, age as 年龄 from t1 as 表1;   -- 起别名
select name 名字, age 年龄 from t1 表1;            -- 省略 as
select name as 名字, age + 1 as 年龄 from t1;      -- 修改列值
```

### 7.2 条件查询

```sql
select * from t1 where id = 1;

-- 比较运算符：<、>、<=、>=、=、<>、!=
select * from t1 where age > 18;

-- 逻辑运算符：and、or、not
select * from t1 where age > 18 and id = 1;

-- like 模糊查询：% 任意字符任意次数，_ 任意单个字符
select * from t1 where name like 'a%';      -- 以 a 开头
select * from t1 where name like '%a';      -- 以 a 结尾
select * from t1 where name like 'a%b';     -- a 开头 b 结尾
select * from t1 where name like '_a%';     -- 第 2 个字符是 a
select * from t1 where name like '%a%';     -- 包含 a

-- 范围查询
select * from t1 where age between 18 and 20;   -- 包左包右
select * from t1 where id in (1, 2, 3);         -- 非连续值

-- 空值查询
select * from t1 where name is null;
select * from t1 where name is not null;
```

### 7.3 排序查询

```sql
select * from t1 order by age asc;              -- 升序
select * from t1 order by age desc;             -- 降序
select * from t1 order by age asc, id desc;     -- 先 age 升序，再 id 降序
```

### 7.4 聚合查询

### 聚合函数

| 函数 | 作用 |
| --- | --- |  
| count() | 统计行数 |
| sum() | 求和 |
| avg() | 求平均 |
| max() | 最大值 |
| min() | 最小值 |
| round() | 四舍五入 |
| ceil() | 向上取整 |
| floor() | 向下取整 |

### count 的差异

- `count(*)` / `count(1)`：统计所有行（含 null 行）。
- `count(列)`：统计该列非 null 的行数。
- 速度：`count(主键列) > count(1) > count(列) > count(*)`。

```sql
select count(*) from t1;
select sum(age) from t1;
select avg(age) from t1;
select max(age) from t1;
select min(age) from t1;

select
    count(*)                     as 总行数,
    sum(age)                     as 总和,
    avg(age)                     as 平均值,
    max(age)                     as 最大值,
    min(age)                     as 最小值,
    round(avg(age), 2)           as 四舍五入平均值,
    ceil(avg(age))               as 向上取整平均值,
    floor(avg(age))              as 向下取整平均值
from t1;
```

### 7.5 分组查询

> 规则：`select` 中只能出现**分组列**和**聚合函数**，不能出现其他列。

### where 与 having 的区别（面试题）

| 维度 | where | having |
| --- | --- | --- |  
| 作用时机 | 分组之前过滤 | 分组之后过滤 |
| 能否用聚合函数 | 不能 | 能 |

```sql
select
    age,                     -- 分组列
    count(*) as 总行数,
    sum(age) as 总和,
    avg(age) as 平均值,
    max(age) as 最大值,
    min(age) as 最小值       -- 聚合函数
from t1
group by age
having avg(age) > 18
limit 0, 10;
```

### 7.6 去重查询

```sql
-- 思路一：distinct（小数据量）
select distinct name from t1;              -- 去 name 列重复
select distinct name, age from t1;         -- 两列都相同才去重

-- 思路二：group by（大数据量）
select name, age from t2 group by name, age;
```

### 7.7 分页查询

### 优点

1. 降低服务器端压力。
2. 降低浏览器端压力。
3. 提高用户体验。

### 4 条运算规则

1. 起始索引 = (当前页码 − 1) × 每页显示行数
2. 结束索引 = 当前页码 × 每页显示行数
3. 每页显示行数 = `limit 10, 10` 中的第二个值
4. 总页数 = 总行数 ÷ 每页显示行数；总行数 = `select count(*) from t1`

> 细节：sql 索引从 0 开始。

```sql
select * from t1 limit 0, 10;
```

---

## 8. 易错点汇总

1. `delete from 表` 不重置自增 id；`truncate table 表` 会重置。
2. `update` / `delete` 不带 `where` 会作用于全表，正式环境务必先备份。
3. 已生效的 ddl 不可回滚（innodb 的 dml 可事务回滚），修改前备份同理。
4. `modify` 不能改名，改名用 `change`。
5. `count(列)` 不统计 null，`count(*)` 统计所有行。
6. `between ... and ...` 包左包右；`in` 适用于非连续值。
7. 分组查询 `select` 里只能出现分组列和聚合函数。
8. `like` 中 `%` 匹配任意长度，`_` 匹配单个字符。
9. 排序默认升序，别把 `order by` 当成默认降序。

## 思维导图

>原图来自黑马程序员网课但断断续续的我就将它拼起来了,如果有问题我可以将它删除

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-5.png)

![alt text](image-6.png)

![alt text](image-4.png)
