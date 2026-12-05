---
title: Spring Boot 自动配置的加载顺序与覆盖
subtitle: Autoconfiguration Ordering
date: 2025-01-19
year: 2025
area: spring
tags: [spring]
featured: true
summary: 我写的配置类没有生效，原因不是写错了，而是被另一个自动配置用 `@ConditionalOnMissingBean` 抢先了。
---

引入一个 starter 之后，我们自己的 `DataSource` 配置突然失效。花了一下午才明白：自动配置的生效顺序由 `AutoConfiguration.imports` 和条件注解共同决定，光看代码顺序没有意义。这篇把判断逻辑讲清楚。

## 自动配置不是“按包扫描顺序加载”

Spring Boot 3 之后，自动配置类列在：

```
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

启动时，`AutoConfigurationImportSelector` 把这些类读进来，排序，然后**在用户配置之后**统一注册。这就是为什么用户自己定义的 Bean 通常能覆盖自动配置——自动配置的 `@ConditionalOnMissingBean` 在它被处理时，已经能看到用户 Bean 了。

但“通常”之外还有例外，例外就是踩坑的地方。

## `@ConditionalOnMissingBean` 依赖什么

它判断的是“容器里当前是否已有这个类型的 Bean”。关键在于“当前”：

- 条件在配置类被解析时求值；
- 如果 A 自动配置先于 B 处理，A 注册了 Bean，B 的 `@ConditionalOnMissingBean` 就会失败；
- 反过来，B 先处理，就会注册自己的。

所以它**强依赖顺序**。而顺序由三样东西决定：

1. `@AutoConfigureBefore` / `@AutoConfigureAfter`；
2. `@AutoConfigureOrder`；
3. 以上都没有时，按类名字母序。

注意：**`@Order` 不参与自动配置排序**。它管的是组件、拦截器、Advice 这类，不要拿它来调自动配置顺序——这是最常见的误解。

## 我们那次为什么失效

我们的配置长这样：

```java
@Configuration
public class DataSourceConfig {
    @Bean
    public DataSource dataSource() { ... }
}
```

引入的 starter 里有一个自动配置：

```java
@AutoConfiguration
@ConditionalOnMissingBean(DataSource.class)
public class StarterDataSourceAutoConfiguration {
    @Bean
    public DataSource dataSource() { ... }
}
```

按说用户配置先注册，自动配置应该退让。问题出在：我们的 `DataSourceConfig` 不是被组件扫描到的，而是被另一个 starter 通过 `@Import` 引入的普通配置类，处理时机晚于自动配置。于是 starter 的 `DataSource` 先注册，我们的 `@Bean` 后注册——同名 Bean 覆盖失败，启动报冲突，或者干脆用了 starter 的。

**判断“谁是用户配置、谁是自动配置”，不能看包名，要看注册时机。**

## 怎么查“为什么没生效”

三个工具，按代价从低到高：

**一、`--debug` 启动。** 会打印 `ConditionEvaluationReport`，列出每个自动配置的匹配/不匹配原因：

```
DataSourceAutoConfiguration matched:
  - @ConditionalOnClass found required class 'javax.sql.DataSource'
StarterDataSourceAutoConfiguration did not match:
  - @ConditionalOnMissingBean (types: javax.sql.DataSource) found beans: dataSource
```

**二、Actuator 的 `/actuator/conditions`。** 运行中也能看，不用重启。

**三、直接看 Bean 定义来源。** `ConfigurableApplicationContext.getBeanDefinition("dataSource").getResourceDescription()` 能告诉你是哪个类注册的。Arthas 的 `vmtool` 或 `ognl` 也能查。

## 正确的覆盖方式

按可靠性排序：

1. **排除自动配置**：`@SpringBootApplication(exclude = StarterDataSourceAutoConfiguration.class)`，或 `spring.autoconfigure.exclude`。最干脆。
2. **用 `@AutoConfigureBefore` 调整顺序**：适合你自己也在写 starter 的场景。
3. **Bean 名称一致 + `@Primary`**：能解决注入歧义，但解决不了“自动配置先注册”的问题。
4. **把用户配置放进组件扫描范围**：让它在自动配置之前被处理。这是最符合 Spring Boot 设计的方式。

如果是在写 starter，记住一条：**自动配置类里不要用 `@Import` 引入用户的普通配置**，那会打乱“用户优先”的默认假设。

## 条件注解的几个边界

- `@ConditionalOnMissingBean` 不加类型时，按方法返回类型推断；泛型信息可能丢失，最好显式写 `type`；
- `@ConditionalOnBean` 依赖顺序，官方文档明确建议只在自动配置里用，且要配合 `@AutoConfigureAfter`；
- `@ConditionalOnProperty` 的 `havingValue` 为空时，表示“存在且不为 false”，不是“等于空字符串”；
- 条件求值发生在**配置类解析阶段**，不是 Bean 实例化阶段，所以不能用它判断运行时的动态状态。

## 检查清单

1. 失效的配置是用户配置还是自动配置？注册时机在哪？
2. 是否用了 `@Order` 调自动配置顺序？（大概率无效）
3. `--debug` 的 ConditionEvaluationReport 里，不匹配原因是什么？
4. 覆盖方式是否用了 exclude，而不是依赖同名覆盖？
5. 写 starter 时，是否保证了“用户 Bean 优先”？

自动配置的顺序问题，本质是**“谁先注册”**。把这个问题问清楚，条件注解的行为就都能推出来。