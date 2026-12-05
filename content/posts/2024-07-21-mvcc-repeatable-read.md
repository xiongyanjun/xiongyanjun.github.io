---
title: 事务隔离级别与 MVCC：可重复读到底读到了什么
subtitle: Isolation Levels and MVCC
date: 2024-07-21
year: 2024
area: data
tags: [mysql, transaction]
featured: true
summary: 快照是什么时候建立的、当前读和快照读的区别，决定了你在同一个事务里会不会看到“两副面孔”的数据。
---

同一段事务代码，在两次 `SELECT` 之间插入了一条更新，结果两次查出来的数据不一样——但埋点日志显示这两次查询确实在同一个事务里。问题出在快照建立时机和当前读的混用上。这篇把规则理清楚。

## 可重复读读的是快照，不是“锁住的行”

InnoDB 的可重复读（RR）靠 MVCC 实现：每行记录有隐藏的 `DB_TRX_ID`（最后修改它的事务）和 `DB_ROLL_PTR`（指向 undo log 的版本链）。读取时，InnoDB 沿着版本链往回找，直到找到一个“对当前事务可见”的版本。

判断可见性靠 ReadView，里面有四个关键值：

- `m_ids`：创建快照时活跃（未提交）的事务 ID 列表；
- `min_trx_id`：其中最小的；
- `max_trx_id`：下一个将要分配的事务 ID；
- `creator_trx_id`：当前事务自己。

规则可以简化成三句：

1. 版本的事务 ID 小于 `min_trx_id`：已提交，可见；
2. 大于等于 `max_trx_id`：快照之后才开始的，不可见；
3. 在 `m_ids` 里：当时还没提交，不可见。

不可见就顺着 `DB_ROLL_PTR` 找上一个版本，直到找到可见的，或者版本链走完。

## 快照是什么时候建立的

这是最容易记错的一点：**不是 `BEGIN` 的时候，而是第一条一致性读的时候。**

```sql
BEGIN;                      -- 此时没有 ReadView
SELECT * FROM orders;       -- 这里才创建
-- 另一个事务提交了更新
SELECT * FROM orders;       -- 仍然用同一个 ReadView，看不到
COMMIT;
```

由此带来两个实践结论：

- 如果事务开启后先做了一堆写操作，再读，快照是“写之后”的，早期提交的数据它看得到；
- 想明确“事务开始时就定格”，用 `START TRANSACTION WITH CONSISTENT SNAPSHOT`。

而读已提交（RC）是**每条语句**都新建 ReadView，所以同一事务里两次查询能看到不同结果。这也是 RC 和 RR 最本质的区别，不是“有没有间隙锁”那么简单。

## 当前读：同一事务里的“另一副面孔”

快照读只作用于普通 `SELECT`。下面这些是当前读，读的是最新已提交版本，并且会加锁：

```sql
SELECT ... FOR UPDATE;
SELECT ... LOCK IN SHARE MODE;
UPDATE ...;
DELETE ...;
INSERT ...;
```

于是就有了开头那个现象：

```sql
BEGIN;
SELECT balance FROM account WHERE id = 1;        -- 快照读，100
-- 另一个事务把 balance 改成 200 并提交
SELECT balance FROM account WHERE id = 1;        -- 仍然 100
SELECT balance FROM account WHERE id = 1 FOR UPDATE; -- 当前读，200
COMMIT;
```

同一个事务里，前两次是快照，第三次是当前读。**不是事务坏了，是你混用了两种读。**

## 间隙锁：RR 下才有的“锁住空隙”

RR 默认用 Next-Key Lock（记录锁 + 间隙锁），RC 在大多数场景下只加记录锁。间隙锁的目的是阻止其他事务在区间内插入，从而避免幻读。

它锁的是**索引记录之间的空隙**，不是行本身。条件很关键：

- 查询走的是索引；
- 是当前读；
- 隔离级别是 RR。

例如 `WHERE id BETWEEN 10 AND 20 FOR UPDATE`，会锁住这个区间以及边界，其他事务插不进 `id = 15`。如果查询没走索引，可能锁住整个范围，表现为“莫名其妙锁全表”。

间隙锁也是死锁的常见来源：两个事务分别持有不同区间的间隙锁，再尝试插入对方区间，互相等待。**排查时看 `SHOW ENGINE INNODB STATUS` 里的 `LATEST DETECTED DEADLOCK`，能看到具体锁的是哪段区间。**

## 实践上的几条建议

1. **不要在同一个事务里混用快照读和当前读**，尤其是“先查再判断再更新”的逻辑，判断依据可能已经过期；
2. 需要“查完就锁”的场景，直接用 `SELECT ... FOR UPDATE`，不要先普通查询再更新；
3. 事务尽量短，减少 ReadView 存活时间和锁持有时间；
4. RC 不是“更差”，很多互联网业务用 RC + 行锁，减少间隙锁带来的死锁，代价是同一事务内可能不可重复读；
5. 确认隔离级别不要靠猜：`SELECT @@transaction_isolation`。

## 检查清单

- 这个事务里哪些是快照读，哪些是当前读？
- 业务判断依赖的数据，是否可能在判断后被别人改掉？
- 更新条件是否带了足够的谓词，避免锁范围过大？
- 隔离级别是 RR 还是 RC，和代码假设一致吗？
- 出现死锁时，是否看过 InnoDB 的锁等待详情，而不是只看应用日志？

MVCC 不保证“你看到的是最新的”，它保证“你在一个快照里看到的是稳定的”。**把这两个目标分开，很多“数据不一致”的疑问就自然消解了。**