---
title: 结构化并发：虚拟线程之后的下一个问题
subtitle: Structured Concurrency
date: 2026-03-29
year: 2026
area: concurrency
tags: [virtual-threads, concurrency]
featured: true
summary: 虚拟线程解决了“怎么创建很多线程”，结构化并发解决的是“怎么保证它们一起结束、一起失败”。后者更容易写错。
---

一次并行调用三个下游的接口，其中一个超时后我们返回了降级结果，但另外两个任务还在跑，最后把连接池占满了。虚拟线程让创建线程变便宜，也让“忘记处理失败的子任务”这件事更常见。

## 问题：子任务的生命周期没有主人

`CompletableFuture` 的写法：

```java
CompletableFuture<A> a = CompletableFuture.supplyAsync(() -> callA());
CompletableFuture<B> b = CompletableFuture.supplyAsync(() -> callB());
CompletableFuture<C> c = CompletableFuture.supplyAsync(() -> callC());

// 只要 A 失败就返回降级
return a.handle((r, ex) -> ex != null ? fallback() : r).join();
```

问题：

- B、C 没人取消，继续占用线程和连接；
- 如果外层请求已经返回，B、C 的结果无人接收，异常被吞；
- 任务之间没有“同一个作用域”的概念，无法统一超时、统一清理。

**虚拟线程让“起一个任务”变得几乎没有成本，于是这种泄漏会更多，而不是更少。**

## StructuredTaskScope 的两种策略

JDK 21 的预览 API：

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<A> a = scope.fork(() -> callA());
    Subtask<B> b = scope.fork(() -> callB());

    scope.join();            // 等所有子任务
    scope.throwIfFailed();   // 有失败就抛出

    return combine(a.get(), b.get());
}
```

两种内置策略：

- **ShutdownOnFailure**：任一子任务失败，取消其余，适合“全部成功才有意义”的场景；
- **ShutdownOnSuccess**：任一子任务成功，取消其余，适合“多源竞速”，比如同时查本地缓存和远程。

关键点是 **try-with-resources 的作用域**：离开代码块时，所有子任务要么完成，要么被取消，不会留下孤儿线程。这是 `CompletableFuture` 给不了的保证。

## 失败时该取消还是继续

不是所有场景都该“一个失败全取消”：

- 查询多个下游拼装结果：一个失败可以降级，其余继续，用 `ShutdownOnFailure` 但自己处理异常；
- 写多个系统：一个失败要回滚，必须全取消；
- 竞速查询：谁先返回用谁，其余取消，用 `ShutdownOnSuccess`；
- 批量任务：单个失败不影响其他，用普通 scope，收集每个任务的结果。

**默认应该是“失败即取消”**，因为继续跑通常只是浪费资源。要“继续”，必须有明确的业务理由。

## 和 CompletableFuture 的差异

| 维度 | CompletableFuture | StructuredTaskScope |
| --- | --- | --- |
| 生命周期 | 分散，无统一作用域 | 作用域内统一管理 |
| 取消 | 手动 `cancel`，容易漏 | 关闭 scope 自动取消 |
| 异常 | 容易吞，需要终点 | `throwIfFailed` 统一处理 |
| 组合 | 灵活但复杂 | 结构清晰，表达力较弱 |
| 成熟度 | 稳定 | JDK 21 预览 |

我的判断：**新代码里的“并行调用多个下游”，优先用结构化并发**；复杂的异步编排、回调链，仍然用 `CompletableFuture`。两者可以混用，但不要在一个作用域里混得太深。

## 虚拟线程下的注意事项

- **不要池化虚拟线程**：每个任务一个虚拟线程，`Executors.newVirtualThreadPerTaskExecutor()` 就是为这个场景设计的；
- **`synchronized` 会 pin 住载体线程**：JDK 21 里在 `synchronized` 块中阻塞会占住平台线程，用 `ReentrantLock` 替代；
- **ThreadLocal 要清理**：虚拟线程数量大，ThreadLocal 不清理会放大内存；考虑用 ScopedValue（预览）；
- **连接池要限流**：虚拟线程很便宜，但数据库连接不是。并发上去了，池子会成为新瓶颈，必须配信号量或池上限。

## 一个实际改造

原来的并行查询：

```java
CompletableFuture<Price> p = CompletableFuture.supplyAsync(() -> priceService.get(id));
CompletableFuture<Stock> s = CompletableFuture.supplyAsync(() -> stockService.get(id));
return p.thenCombine(s, this::assemble).get(2, SECONDS);
```

改成：

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var p = scope.fork(() -> priceService.get(id));
    var s = scope.fork(() -> stockService.get(id));
    scope.joinUntil(Instant.now().plusSeconds(2));
    scope.throwIfFailed();
    return assemble(p.get(), s.get());
}
```

超时后 scope 关闭，两个子任务都被取消，连接立即释放。改造后，下游超时导致的连接池耗尽没有再出现。

## 检查清单

1. 并行任务的失败，是否会取消其余任务？
2. 外层请求结束后，子任务是否还在跑？
3. 超时是否作用在整个作用域，而不是单个 future？
4. 虚拟线程是否避开了 `synchronized` 长块？
5. 下游资源（连接、信号量）是否有限流？

结构化并发的价值，不是让代码更短，而是**让“任务的生命周期”有一个明确的主人**。虚拟线程把线程变便宜了，我们更需要这种纪律。