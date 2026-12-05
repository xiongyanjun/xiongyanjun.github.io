---
title: 连接池参数怎么配：一次连接泄漏的排查
subtitle: Connection Pool Tuning and a Real Leak
date: 2023-11-06
year: 2023
area: data
tags: [mysql, troubleshooting]
featured: true
summary: 连接池的两个数字要分开看：池子大小决定吞吐上限，泄漏检测决定你什么时候知道出事。
---

服务跑三天就会卡住，重启就好。最后定位到一处手动获取连接的代码没有归还。这篇记录完整排查路径，以及我后来固定使用的一组参数和监控项。

## 先看现象：是“慢”还是“没有连接”

连接池耗尽的表现很有辨识度：

- 请求线程大量停在 `getConnection`，日志里出现 `Connection is not available, request timed out after 30000ms`；
- 数据库侧 `show processlist` 的连接数并不高，甚至低于池上限；
- 重启后立刻恢复，几天后再次出现。

第三条几乎就是泄漏的签名。真正的流量问题会随负载波动，泄漏是单调的：池子慢慢被借空，直到没有可用连接。

## 池大小不是越大越好

先算一个下限。按 Little 定律：

```
并发连接数 ≈ QPS × 平均持有时长（秒）
```

1000 QPS、每条 SQL 平均 2ms，理论上 2 个连接就够；但连接持有时间包含事务、网络往返和业务处理，实际可能要 10~20 个。再留 2 倍余量，30~50 个是比较常见的量级。

上限则受数据库约束：`max_connections` 是所有应用共享的，一个服务开 200 个连接，五个服务就把数据库打满。连接数过多还会带来上下文切换和锁竞争，吞吐反而下降。**池子的意义是复用和排队，不是无限扩容。**

HikariCP 的默认值值得注意：`maximumPoolSize` 默认 10，`minimumIdle` 默认等于最大值。很多服务线上只有 10 个连接，却以为是 100，压测时怎么调都上不去。

## 泄漏检测：让问题自己说出来

HikariCP 有一个被低估的参数：

```yaml
spring:
  datasource:
    hikari:
      leak-detection-threshold: 60000
```

含义是：一个连接被借出超过 60 秒还没归还，就打一条带**借用点堆栈**的警告。它不是强制回收，只是让你在池子耗尽前看到证据。

代价是每个连接借出时要记录时间戳和堆栈，开销很小，但会占用内存。我的用法是：预发和压测环境设 30~60 秒，生产设 5~10 分钟——生产上正常的长事务（批量任务、报表）可能超过 1 分钟，阈值太短会淹没在误报里。

Tomcat JDBC 的 `removeAbandoned` 是另一种思路：直接回收超时连接。它更激进，可能把正在用的连接抢走，只在确认安全时用。

## 不改代码，怎么找“谁借走了连接”

**第一，看池子的实时指标。** Hikari 通过 Micrometer 暴露 `hikaricp.connections.active`、`.idle`、`.pending`、`.acquire`。`active` 长期等于 `maximumPoolSize`、`pending` 持续大于零，就是耗尽。

**第二，看数据库侧。** `show full processlist` 里 Sleep 很久的连接，通常就是借了没还的。结合 `information_schema.innodb_trx` 能看到长事务。

**第三，在获取点抓栈。** Arthas：

```bash
watch javax.sql.DataSource getConnection -x 3
```

或者在测试环境用 p6spy 打印每次获取/归还。我们那次就是靠这个定位到一处 `Connection conn = dataSource.getConnection();` 之后 `try` 块里提前 `return`，`close()` 写在块尾，异常路径直接跳过。

## 修法：结构性保证，而不是“记得关”

```java
// 错误写法：异常或提前返回都会漏
Connection conn = dataSource.getConnection();
PreparedStatement ps = conn.prepareStatement(sql);
...
conn.close();

// 正确写法：try-with-resources，编译器保证关闭
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    ...
}
```

如果是框架托管（MyBatis、JdbcTemplate），不要手动拿连接；确实需要时，用 `DataSourceUtils.getConnection` / `releaseConnection`，让 Spring 的事务上下文管理生命周期。

## 我现在固定用的一组参数

```yaml
maximum-pool-size: 30          # 按 QPS × 持有时间估算，再看数据库上限
minimum-idle: 10               # 不要等于最大值，留出弹性
connection-timeout: 3000       # 拿不到连接快速失败，别让线程堆 30 秒
validation-timeout: 1000
idle-timeout: 600000           # 10 分钟
max-lifetime: 1800000          # 30 分钟，必须小于数据库 wait_timeout
leak-detection-threshold: 300000
```

四个要点：

1. `connection-timeout` 要短。拿不到连接时，快速失败比让请求线程排队 30 秒更有价值；
2. `max-lifetime` 必须小于 MySQL 的 `wait_timeout`，否则会拿到被服务端单方面关闭的连接；
3. `minimum-idle` 小于最大值，避免空闲连接长期占着数据库配额；
4. 监控 `pending` 和获取耗时，比监控“连接数”更早发现问题。

## 检查清单

- 池上限是否按“并发 × 持有时间”算过，而不是抄的默认值？
- 所有获取连接的地方是否都在 try-with-resources 里？
- `max-lifetime` 是否小于数据库 `wait_timeout`？
- 泄漏检测阈值是否按环境区分？
- 有没有 `pending`、`acquire` 两个指标的告警？

连接泄漏最难的地方是它不报错，只是慢慢把池子吃掉。**让它在耗尽之前留下借用人堆栈，比事后重启有用得多。**