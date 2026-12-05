---
title: record、sealed 与不可变设计
subtitle: Records, Sealed Types, and Immutability
date: 2026-05-31
year: 2026
area: jvm
tags: [jvm]
featured: true
summary: record 不只是省掉 getter，它把「这个对象不可变」写进了类型里。配合 sealed 使用时，编译器能帮你检查遗漏的分支。
---

我们在一批 DTO 上换成 record，代码量少了大概四成，但更重要的是它顺带暴露了几处“本该不可变却能被改动”的设计问题。这篇讲 record、sealed 与模式匹配配合使用时的实际收益。

## record 的语义，不只是语法糖

```java
public record OrderCreated(String orderId, long amount, Instant at) {}
```

编译器生成：

- 全字段的 `private final`；
- 全参构造器；
- `equals` / `hashCode` / `toString`；
- 访问器 `orderId()`，不是 `getOrderId()`。

和 Lombok 的 `@Value` 相比，差别在**语义来源**：record 是语言级特性，编译器、序列化框架、模式匹配都认识它；Lombok 是注解处理器，生成的是普通类，行为依赖插件。

实际影响：

- record 可以被 `switch` 模式匹配直接解构；
- 一些框架（Jackson、JPA）对 record 有专门支持，但版本要求更明确；
- record 不能被继承，也不能继承别的类——这是设计约束，不是缺陷。

## 浅不可变是个陷阱

```java
public record Order(String id, List<Item> items) {}
```

这个 record 的 `items` 字段是 final，但列表内容可以被修改：

```java
order.items().add(new Item());   // 编译通过，破坏了不可变
```

正确写法是在构造器里做防御性拷贝：

```java
public record Order(String id, List<Item> items) {
    public Order {
        items = List.copyOf(items);
    }
}
```

**record 保证的是“引用不变”，不是“对象图不可变”。** 这一点不搞清楚，record 反而会给人虚假的安全感。

## sealed：把“有哪些子类型”写进类型

```java
public sealed interface Payment
        permits Alipay, WechatPay, CardPay {}

public record Alipay(String tradeNo) implements Payment {}
public record WechatPay(String prepayId) implements Payment {}
public record CardPay(String cardToken) implements Payment {}
```

`sealed` 的价值：

- 子类型是封闭的，编译器知道全部可能；
- 配合 `switch` 可以做穷尽性检查，漏一个分支编译失败；
- 不需要 `default` 分支，新增子类型时编译器会强制你处理。

```java
String describe(Payment p) {
    return switch (p) {
        case Alipay a -> "支付宝: " + a.tradeNo();
        case WechatPay w -> "微信: " + w.prepayId();
        case CardPay c -> "银行卡: " + c.cardToken();
    };
}
```

这比以前“接口 + 多个实现 + if-else + default 抛异常”清楚太多。**default 分支是穷尽性检查的天敌**——它会让新增类型静默走到错误逻辑。

## 什么时候不该用 record

- **需要可变状态**：比如需要 setter 的实体、JPA Entity（多数 ORM 要求无参构造和可变字段）；
- **字段很多且需要分步构建**：超过 7~8 个字段，构造器参数会难以阅读，用 Builder；
- **需要继承**：record 不能继承类；
- **需要懒加载**：record 的字段在构造时就必须赋值；
- **框架要求无参构造**：部分序列化/映射框架仍然依赖它。

不可变的代价是每次修改都要创建新对象。对大多数 DTO、事件、值对象，这个代价可以忽略；对高频修改的大对象，要考虑对象分配的压力。

## 我们在项目里的用法

- **DTO / API 响应**：全部 record，配合 `List.copyOf`；
- **领域事件**：record + sealed 接口，switch 处理；
- **配置对象**：record，构造时校验；
- **JPA 实体**：保持不变，不强行改；
- **需要 Builder 的复杂对象**：普通类 + 不可变字段，或 record + 静态工厂。

## 检查清单

1. record 里的集合字段，是否做了防御性拷贝？
2. sealed 接口的子类型是否真的封闭，未来扩展是否可接受？
3. switch 是否覆盖了所有分支，有没有多余的 default？
4. 这个对象真的需要可变吗，还是只是习惯了 setter？
5. 框架是否支持 record（Jackson、MyBatis、JPA 的版本）？

record 和 sealed 最大的价值，不是少写代码，而是**把“不可变”和“封闭”这两个设计意图，变成编译器能检查的约束**。这比注释和约定可靠得多。