---
title: 死锁排查：三种典型形态与定位方法
subtitle: Diagnosing Deadlocks
date: 2024-02-18
year: 2024
area: concurrency
tags: [concurrency, troubleshooting]
featured: true
summary: 应用死锁、数据库死锁、线程池饥饿，三种问题的现象很像，排查入口完全不同。先把它们分开，再谈工具。
---

服务“卡住”的时候，第一反应往往是去 jstack。但有两次用 jstack 什么都没看到：一次是数据库层面的死锁，一次是连接池被占满。这篇按现象和证据整理三条排查路径。

## 先做一个判断：是“锁住了”还是“等不到资源”

三种情况的表现都是请求不返回、线程不干活，但证据不同：

| 形态 | 线程状态 | 关键证据 |
| --- | --- | --- |
| 应用死锁 | BLOCKED / WAITING，互相持有 | jstack 的 deadlock 报告 |
| 数据库死锁 | 线程停在 socket read | 数据库错误日志、`innodb status` |
| 池/队列饥饿 | 全部 WAITING 在同一资源上 | 池指标、队列长度、线程栈同一位置 |

先看线程是不是**都停在同一个方法**。如果是，大概率是资源耗尽，不是锁。

## 一、应用死锁：jstack 能看到的那部分

`jstack` 会自动检测两类死锁：

- `synchronized` 持有的对象监视器；
- `ReentrantLock` 等 `OwnableSynchronizer`。

输出长这样：

```
Found one Java-level deadlock:
"thread-1":
  waiting to lock monitor 0x00007f... (object 0x000000076ab..., a java.lang.Object),
  which is held by "thread-2"
"thread-2":
  waiting to lock monitor 0x00007f... (object 0x000000076ac..., a java.lang.Object),
  which is held by "thread-1"
```

修法基本只有一条：**统一锁顺序**。如果业务上做不到，就用 `tryLock(timeout)`，拿不到第二把锁时释放第一把，退避重试。

但 jstack 的检测有边界：它只认对象监视器和 AQS 的 owner。以下情况它不会报：

- 线程在 `wait()` 上互相等待（没有锁环，但有等待环）；
- 通过数据库、Redis 分布式锁、文件锁形成的环；
- 线程池任务互相等待对方的结果（`Future.get()` 成环）。

## 二、数据库死锁：日志在数据库侧，不在应用侧

应用日志通常只有一句：

```
Deadlock found when trying to get lock; try restarting transaction
```

或者等锁超时：

```
Lock wait timeout exceeded; try restarting transaction
```

真正的证据在 MySQL：

```sql
SHOW ENGINE INNODB STATUS\G
```

看 `LATEST DETECTED DEADLOCK` 段，里面有两组事务的 SQL、持有和等待的锁、以及最终被回滚的一方。常见成因：

- 两个事务以不同顺序更新同一批行；
- 唯一索引冲突导致的插入意向锁竞争；
- 间隙锁在范围更新时互相阻塞（可重复读下尤其常见）。

修法：按主键或固定顺序更新；缩小事务范围；给查询加合适的索引，减少锁覆盖的行；必要时降低隔离级别，但要先确认业务能接受。

**注意**：数据库死锁通常会由 InnoDB 自动回滚一方，表现为“偶发失败”，而不是永久卡死。永久卡死更像锁等待超时或连接池问题。

## 三、线程池饥饿：最像死锁，但 jstack 没有 deadlock

现象：所有请求线程都停在 `Future.get()` 或 `getConnection()`，队列越来越长，CPU 不高。

线程栈长这样：

```
"http-nio-8080-exec-12" WAITING
  at java.util.concurrent.FutureTask.get
  at com.foo.OrderService.query
```

如果所有业务线程都在等同一个线程池的任务，而那个线程池的线程又在等业务线程的结果，就形成了**逻辑上的死锁**，但 jstack 不会报，因为没有任何锁环。

判断方法：

1. 数线程池的 `activeCount` 和 `queue.size()`；
2. 看是否所有线程都停在 `get()` / `take()` / `getConnection()`；
3. 确认这些等待的目标是不是同一个池。

修法：**隔离线程池**。不要让查询、写库、外部调用共用一个池；不要在线程池任务里同步等待同一个池的任务；给所有 `Future.get()` 加超时。

## 排查顺序

1. `jstack` 连打三次，间隔 5 秒，看线程是否停在原地；
2. 如果 jstack 没有 deadlock，按“同一位点”聚类，判断是哪个资源；
3. 应用侧排除后，查数据库 `innodb status`、连接池指标、Redis 慢查询；
4. 找到资源后，确认是谁持有、为什么没释放；
5. 修复时优先加超时和隔离，再考虑改锁顺序。

## 检查清单

- 所有跨对象加锁是否遵循统一顺序？
- `tryLock` 是否带超时，失败是否释放已持有的锁？
- 所有 `Future.get()` 是否带超时？
- 数据库事务是否足够短，更新顺序是否一致？
- 线程池是否按业务隔离，是否有队列长度告警？

死锁排查的关键不是工具，而是**先分类**。把“锁环”“资源耗尽”“逻辑等待”分开，工具才有用武之地。