---
title: CompletableFuture 的异常处理陷阱
subtitle: Exception Handling in CompletableFuture
date: 2024-03-24
year: 2024
area: concurrency
tags: [concurrency]
featured: true
summary: 忘了 get 的 CompletableFuture，异常会像不存在一样消失。异步链路里“错误被吞掉”是默认行为，不是意外。
---

一次批量任务里，三分之一的记录静默丢失，日志干净得像什么都没发生。原因是 `thenApply` 里抛出的异常没有落到任何 `exceptionally` 分支。这篇按“异常去哪了”梳理 API 的行为差异。

## 异常被存在 Future 里，而不是被抛出

`CompletableFuture` 的异常不会主动冒泡。它被包装成 `CompletionException`，存进 future 的结果里，只有在你调用 `get()`、`join()`，或者链路上有处理节点时才会出现。

```java
CompletableFuture.supplyAsync(() -> {
    throw new IllegalStateException("boom");
});
// 没有 get，没有 exceptionally：异常就此消失
```

这就是“静默丢失”的根源。异步任务的异常需要一个**终点**来接，否则它只是躺在某个对象里，等 GC 回收。

## 四个 API 的差别

| 方法 | 是否收到正常结果 | 是否收到异常 | 返回值 |
| --- | --- | --- | --- |
| `thenApply` | 是 | 否（异常直接穿透） | 新值 |
| `thenCompose` | 是 | 否（异常直接穿透） | 新 Future |
| `handle` | 是 | 是 | 新值（可恢复） |
| `whenComplete` | 是 | 是 | 原结果/原异常（不改变） |
| `exceptionally` | 否 | 是 | 兜底值 |

三个容易踩的点：

**`thenApply` 不处理异常，只传递。** 上游失败时，下游的 `thenApply` 根本不会执行，异常继续往下游传。所以你在每一步加 `try-catch` 是没用的——它压根没被调用。

**`whenComplete` 不会吞掉异常。** 它做观测（记日志、打点）很合适，但如果里面不重新抛出，异常仍然会继续传播；它不会把失败变成成功。

**`handle` 会吞掉异常。** 只要 `handle` 正常返回一个值，后续链路就认为成功了。这既是恢复能力，也是风险：一不小心就把失败“洗白”了。

## 给整条链路设一个兜底

不要给每一步加 try-catch，而是在链路末端统一处理：

```java
CompletableFuture<Result> future = loadOrder(id)
        .thenCompose(this::loadItems)
        .thenApply(this::assemble)
        .handle((result, ex) -> {
            if (ex != null) {
                log.error("组装订单失败, id={}", id, ex);
                return Result.failed(ex);
            }
            return result;
        });
```

`allOf` 的场景要额外注意：它返回 `CompletableFuture<Void>`，任何一个子任务失败，`allOf` 会以 `CompletionException` 完成，但**其余子任务不会被自动取消**。要等全部结束再统一收集：

```java
CompletableFuture<Void> all = CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]));
all.whenComplete((v, ex) -> {
    for (CompletableFuture<Result> f : futures) {
        if (f.isCompletedExceptionally()) {
            log.error("子任务失败", f.exceptionNow());
        }
    }
});
```

Java 19 之后可以用 `exceptionNow()`；更早的版本用 `handle` 把每个 future 转成“结果或错误”的对象，避免 `get()` 抛异常打断循环。

## 超时：不要只依赖下游

```java
future.orTimeout(2, TimeUnit.SECONDS)
      .exceptionally(ex -> fallback());
```

`orTimeout` 会让 future 以 `TimeoutException` 完成，但**底层任务不会自动中断**——它还在跑，还在占线程和连接。所以真正的超时要在 IO 客户端或线程池层面也设一份，`orTimeout` 只是让调用方早点返回。

## 线程池：别混用 commonPool

`supplyAsync` 不传 executor 时用的是 `ForkJoinPool.commonPool()`。它有两个问题：

- 池大小默认是 CPU 核数 - 1，阻塞型任务会把它占满；
- 它是全局共享的，一个业务的阻塞会拖慢其他业务。

```java
ExecutorService pool = new ThreadPoolExecutor(
        8, 16, 60, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(200),
        new ThreadPoolExecutor.CallerRunsPolicy());

CompletableFuture.supplyAsync(() -> callRemote(), pool);
```

阻塞型任务（HTTP、数据库）用独立线程池；纯计算任务才适合 commonPool。并且要保证同一个链路里用的池是一致的，否则会出现“父任务在 A 池、子任务在 B 池”的隐蔽阻塞。

## 检查清单

1. 每个创建的 future 是否都有终点（get/join/handle/exceptionally）？
2. `thenApply` 里抛的异常，链路上有没有节点接住？
3. `allOf` 失败时，是否收集了所有子任务的异常，而不是只拿到第一个？
4. 异步任务是否用了独立线程池，是否设置了有界队列？
5. 超时是否同时设在 future 和 IO 客户端两层？

异步代码最容易给人一种“已经处理了”的错觉。**异常不会消失，它只是去了一个你没看的地方。**