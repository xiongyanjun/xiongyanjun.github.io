---
title: 类加载与双亲委派：从一次 NoClassDefFoundError 说起
subtitle: ClassLoader and Parent Delegation
date: 2023-03-19
year: 2023
area: jvm
tags: [jvm, troubleshooting]
featured: true
summary: 同一个类被两个加载器加载，就会变成两个不同的类型。所有“类转换异常”和静态变量不共享的怪事，源头都在这里。
---

我们当时遇到的现象很反直觉：代码里明明判断了单例，日志里却打印出两份初始化的记录。查到最后，是热部署插件和业务代码各用了一个加载器加载同一个类。这篇整理类加载的可见性规则和排查方法。

## 双亲委派在解决什么问题

一句话：**保证同一个类在同一个可见范围内只有一份**。

加载一个类时，先委托父加载器去找，父加载器找不到才自己找。这样 `java.lang.String` 永远由启动类加载器提供，不会出现“你自己写了个 String 然后核心库不认”的情况。它同时解决了两件事：核心类的安全，以及类型的一致性。

“类型的一致性”比听起来重要。JVM 判断两个类是否相同，看的是**类名 + 定义它的加载器**。同一个 `com.foo.User`，被 loader A 和 loader B 各加载一次，就是两个完全不同的类型：

```java
obj instanceof User   // false，哪怕它确实是 User
(User) obj            // ClassCastException: cannot cast User to User
```

日志里两份静态初始化、单例变成两个、缓存各存一份，都是这个机制的表现。看到“同一个类却不相等”，第一反应就该是加载器。

## 什么时候会打破双亲委派

双亲委派是默认行为，不是强制规则。常见的“打破”有三类，而且大多有正当理由：

**第一类：父加载器要回调子加载器的类。** 典型是 JDBC。`DriverManager` 在 rt.jar 里，由启动类加载器加载，但它要加载各厂商的 Driver——那些类在应用 classpath 上，父加载器根本看不见。解决办法是线程上下文类加载器（TCCL）：

```java
Thread.currentThread().setContextClassLoader(myLoader);
```

SPI、JNDI、JAXP 都是这个路子。所以排查类加载问题时，除了看 `getClass().getClassLoader()`，还要看 TCCL——很多框架用的是后者。

**第二类：容器需要隔离。** Tomcat 每个 webapp 一个 `WebappClassLoader`，先自己找、找不到再问父加载器，目的就是让两个应用可以用不同版本的同一个库。

**第三类：热部署与插件化。** 每次重新部署换一个新加载器，旧类和旧实例才能被回收。代价是：旧加载器一旦被某个线程、ThreadLocal 或静态字段引用，就回收不掉，表现为 Metaspace 缓慢上涨。

## `ClassNotFoundException` 和 `NoClassDefFoundError`

这两个异常经常被混着说，但它们对应不同阶段：

- **`ClassNotFoundException`**：显式加载时找不到。`Class.forName`、`ClassLoader.loadClass`、`ServiceLoader` 抛的就是它。属于“加载阶段”失败，通常是类名写错、依赖没打进来、加载器看不见。
- **`NoClassDefFoundError`**：JVM 在解析或初始化时需要一个类，但找不到它的定义。它常常不是“类不存在”，而是**类在第一次初始化时失败了**——静态块抛异常，后续再访问就变成 `NoClassDefFoundError`，真正的根因是前面那条 `ExceptionInInitializerError`。
- **`ClassCastException: A cannot be cast to A`**：不是加载失败，是两个加载器各自加载了一份。

排查时先看异常栈里的 `Caused by`。如果只有一个 `NoClassDefFoundError`，往前翻日志找第一次初始化失败的位置。

## 线上怎么确认“加载了几次、由谁加载”

按代价从低到高：

```bash
# 启动时打印类加载日志，定位重复加载
java -Xlog:class+load=info:file=/tmp/classload.log ...

# 看某个类由哪个加载器加载、加载了多少个
jcmd 12345 VM.classloader_stats

# 看类加载器的层次和数量
jmap -clstats 12345
```

如果用了 Arthas，`sc -d com.foo.User` 能直接看到 `classLoaderHash`；`classloader -t` 能列出整棵树。比较两个同名类的 hash 是否一致，是最快的判断方式。

还有一个偏门但有效的办法：在疑似类里加一行静态初始化日志，打印 `getClass().getClassLoader()`。如果日志出现两次、加载器不同，问题就确认了。

## 修法与边界

- 热部署环境里，不要把业务类塞进容器的公共加载器，也不要让容器线程持有业务类的引用；
- 自定义加载器用完要能关闭，尤其是 URLClassLoader，JDK 7 之后实现了 Closeable；
- 插件化场景显式管理 TCCL，进入插件前 set，退出时 restore，不要污染线程池里的线程；
- 依赖冲突先看 `mvn dependency:tree`，但别忽略容器自身的 lib 目录——它可能比你的依赖优先级更高。

最后留一句判断：**类加载问题几乎都能用一句话概括——“你以为是一个类，其实是两个”。** 顺着这个方向找加载器边界，比逐行读代码快得多。