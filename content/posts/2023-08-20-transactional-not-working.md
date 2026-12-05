---
title: @Transactional 失效的几种场景
subtitle: When @Transactional Silently Fails
date: 2023-08-20
year: 2023
area: spring
tags: [spring, transaction]
featured: true
summary: 事务失效最麻烦的地方是它不报错。方法正常返回、日志正常打印、数据就是没回滚。这篇按触发条件整理常见场景和验证方式。
---

一次数据不一致的排查最后落到一行代码上：同类内部调用了一个带 `@Transactional` 的方法。代理没被走到，事务自然不存在。这篇把失效场景按“为什么代理失效”“为什么异常没被感知”两类整理。

## 第一类：代理根本没被走到

Spring 的声明式事务是 AOP 代理实现的。只要调用没经过代理，注解就只是一行注释。

**同类内部调用。** 最常见，也最隐蔽：

```java
public void outer() {
    this.inner();          // 走的是 this，不是代理
}

@Transactional
public void inner() { ... }
```

`this` 指向原始对象，代理没有参与。修法有三种：把方法拆到另一个 Bean；注入自身代理（`@Lazy` 自注入或 `AopContext.currentProxy()`）；或者干脆用 `TransactionTemplate` 显式控制。

**方法不是 public。** JDK 动态代理只能代理接口方法，CGLIB 也代理不了 `private`、`static`、`final` 方法。Spring 6 之后对非 public 方法有部分支持，但不要依赖这个边界，声明式事务老老实实写 public。

**对象不是 Spring 管理的。** `new` 出来的对象、自己写的工具类里注入的字段、反射创建的对象，都不会有代理。判断方法很简单：看这个类有没有被注入，而不是看它有没有注解。

**异步线程里调用。** `@Async` 方法内部再调事务方法，事务上下文不会自动传播。异步线程需要自己的事务边界。

## 第二类：异常没被事务管理器感知

**默认只回滚 `RuntimeException` 和 `Error`。** 受检异常（`IOException`、`SQLException` 包装前）不会触发回滚。要么显式写 `@Transactional(rollbackFor = Exception.class)`，要么在方法里转成运行时异常。

**异常被 catch 掉了。** 这是最冤的一种：

```java
@Transactional
public void save() {
    try {
        dao.insert();
        throw new IllegalStateException("boom");
    } catch (Exception e) {
        log.error("忽略", e);   // 事务管理器什么都不知道
    }
}
```

方法正常返回，事务提交。要么别 catch，要么 catch 后重新抛出，要么手动 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`。

**传播行为选错。** `REQUIRES_NEW` 会挂起外层事务，内层回滚不影响外层；`NESTED` 依赖保存点，只对部分数据源有效；`SUPPORTS` 在没有外层事务时根本不会开启事务。排查时先确认传播行为，再看异常。

**多数据源没有指定事务管理器。** 一个 `@Transactional` 默认只绑定一个 `PlatformTransactionManager`。多数据源场景要写 `@Transactional(transactionManager = "orderTxManager")`，否则可能操作了 A 库、事务管的是 B 库。

**只读事务里做写操作。** `readOnly = true` 不一定报错，但某些驱动会忽略写或抛异常，行为依赖实现。

## 怎么证明事务真的生效

不要靠肉眼检查代码。三个层次：

**第一层，运行时断言当前有没有事务：**

```java
TransactionSynchronizationManager.isActualTransactionActive()
```

在方法入口打一行日志，能立刻区分“代理没走到”和“走了但没回滚”。

**第二层，确认调用经过代理：**

```java
AopUtils.isAopProxy(this)
AopContext.currentProxy()
```

后者需要开 `@EnableAspectJAutoProxy(exposeProxy = true)`。

**第三层，集成测试直接查库。** 这里有个陷阱：测试类上加了 `@Transactional`，测试本身就在一个事务里，方法回滚了但测试能看到未提交的数据，断言会通过。正确做法是测试方法不加 `@Transactional`，或者用 `TestTransaction` 显式控制边界，然后在异常之后**新开一个连接**查库。

```java
@Test
void shouldRollback() {
    assertThrows(IllegalStateException.class, () -> service.save());
    // 不带 @Transactional 的测试，这里查到的就是真实提交结果
    assertThat(jdbc.queryForObject("select count(*) from orders", Integer.class)).isZero();
}
```

## 我的检查清单

1. 调用方和被调方是不是同一个 Bean？同类调用直接判定失效；
2. 方法是不是 public？类是不是 Spring Bean？
3. 异常是不是运行时异常？有没有被吞掉？
4. 传播行为、事务管理器、数据源是否匹配？
5. 有没有测试能在“不回滚”时失败？

事务失效之所以难查，是因为它**默认成功**。所以验证方式也必须是“证明它失败时会失败”，而不是“看代码觉得没问题”。