---
title: JDK 21 的几个新特性，我在生产里用了哪些
subtitle: JDK 21 Features I Actually Use
date: 2025-10-12
year: 2025
area: jvm
tags: [jvm]
featured: true
summary: 虚拟线程、record pattern、模式匹配 switch、顺序集合、ScopedValue。有些立刻用上了，有些还在观察，有些暂时不适合。
---

升级到 JDK 21 之后，我把这些特性按“敢不敢用在生产代码里”分了三类。结论比想象中保守：真正改变写法的只有一两个，其余更多是让代码变短一点。

## 第一类：已经稳定用上的

**record。** 用在 DTO、事件、返回值上，收益最直接：不可变、自动 `equals/hashCode`、语义清晰。我们一批查询结果对象换掉 Lombok 的 `@Data` 后，代码少了约四成，也顺手修掉了几处“本该不可变却能被改”的问题。

注意 record 的边界：它是浅不可变，内部如果有 `List` 字段，仍然可以被修改。要真不可变，构造时做 `List.copyOf`。

**模式匹配 `instanceof`。** 以前：

```java
if (obj instanceof Order) {
    Order o = (Order) obj;
    ...
}
```

现在：

```java
if (obj instanceof Order o) {
    ...
}
```

小改动，但读起来顺很多，尤其是嵌套判断。

**文本块。** 写 SQL、JSON 模板、日志格式时，终于不用拼 `\n` 和转义引号。生产里主要用在测试和多行常量，收益稳定。

## 第二类：用了，但要小心

**switch 模式匹配。** 配合 sealed 类型很好用：

```java
sealed interface Event permits Created, Paid, Cancelled {}

String describe(Event e) {
    return switch (e) {
        case Created c -> "创建: " + c.id();
        case Paid p -> "支付: " + p.amount();
        case Cancelled c -> "取消: " + c.reason();
    };
}
```

编译器会检查穷尽性，漏一个分支直接编译失败。这是它比 `if-else` 强的地方。但要注意：**不要在 switch 里做副作用很重的操作**，表达式化的写法容易让人忽略执行顺序。

**顺序集合（SequencedCollection）。** `List.getFirst()/getLast()`、`reversed()` 这些方法统一了集合两端的操作。实际收益不大，主要是可读性。真正的价值是 `LinkedHashMap` 也有了统一的顺序视图 API。

**虚拟线程。** 这是唯一一个真正改变编程模型的特性，但也是最需要谨慎的：

- IO 密集型、每请求一线程的场景，收益明显；
- `synchronized` 块里做阻塞操作会导致载体线程被 pin 住，JDK 21 还没完全解决（JDK 24 才移除限制）；
- 线程池复用虚拟线程没有意义，虚拟线程本来就该随用随建；
- 连接池、`ThreadLocal` 的假设要重新检查。

我们的做法是：新服务默认用虚拟线程，老服务只在明确的 IO 边界试点，且避开 `synchronized` 长块。

## 第三类：还在观察，暂不上生产

**ScopedValue（预览）。** 它是 `ThreadLocal` 的替代品，解决了“线程池复用导致值泄漏”和“虚拟线程下 ThreadLocal 成本高”的问题。API 很优雅，但还是预览特性，需要 `--enable-preview`，不适合生产。

**结构化并发（预览）。** `StructuredTaskScope` 让一组子任务有明确的生命周期，失败时一起取消。这个方向是对的，但同样处于预览，且和现有 `CompletableFuture` 代码风格差异大，我们打算等正式版。

**字符串模板（预览）。** 语法还在调整，等定了再用。

## 升级本身要注意什么

- **依赖兼容**：Lombok、字节码增强框架（CGLIB、ByteBuddy）、Mockito 对新高版本的支持要确认；
- **GC 默认值**：JDK 21 默认还是 G1，ZGC 分代需要显式开启；
- **强封装**：`--illegal-access` 彻底移除，反射访问 JDK 内部类会直接失败；
- **虚拟线程的监控**：传统线程池指标看不到了，需要用 JFR 的虚拟线程事件。

## 我的判断

JDK 21 是一个“写法现代化”的版本，不是一个“性能飞跃”的版本。record 和模式匹配让代码更清楚，虚拟线程让高并发 IO 更简单，但它们都不会自动让你的系统变快。

**真正值得投入的是虚拟线程带来的架构简化**：不再需要为了省线程而把代码写成异步回调，同步写法就能支撑高并发。这个变化的影响，会比语法糖深远得多。

## 检查清单

1. 新代码是否优先用 record 和模式匹配，减少样板？
2. 虚拟线程是否避开了 `synchronized` 长块和线程池复用？
3. 依赖是否都支持 JDK 21，反射是否有强封装问题？
4. 预览特性是否只用在实验环境？
5. 升级后是否用 JFR 重新建立了性能基线？

新特性不是越多越好。**能用它把代码写简单，才算真的用对了。**