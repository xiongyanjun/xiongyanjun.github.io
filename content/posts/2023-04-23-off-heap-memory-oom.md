---
title: 堆外内存：为什么 OOM 的时候堆看起来很健康
subtitle: Off-Heap Memory
date: 2023-04-23
year: 2023
area: jvm
tags: [jvm, troubleshooting]
featured: true
summary: 容器被 OOM Killer 杀掉，堆内存曲线却一路平稳。堆外内存、元空间、线程栈、DirectByteBuffer 都在堆的账本之外。
---

那次事故里，堆监控一切正常，但容器每两天被杀一次。最后定位到是 Netty 的直接内存没有上限，加上一个忘记 `release` 的 path。这篇梳理 JVM 进程内存的完整构成和排查顺序。

## 一个 Java 进程的内存账本

`-Xmx` 只覆盖堆。一个 Java 进程的 RSS 至少包含这些部分：

| 区域 | 大致内容 | 受什么控制 |
| --- | --- | --- |
| Java 堆 | 对象 | `-Xmx` / `-Xms` |
| Metaspace | 类元数据、常量池 | `-XX:MaxMetaspaceSize` |
| Code Cache | JIT 编译后的机器码 | `-XX:ReservedCodeCacheSize` |
| 线程栈 | 每个线程 512KB~1MB | `-Xss` × 线程数 |
| Direct Memory | NIO / Netty 的直接缓冲区 | `-XX:MaxDirectMemorySize` |
| GC 结构 | 卡表、标记位图、RSet | 堆大小与收集器 |
| Native | JNI、glibc malloc、压缩库 | 不受 JVM 直接控制 |

容器被 OOM Killer 杀，看的是 cgroup 的 `memory.current`，不是堆使用率。所以“堆很健康”和“进程要被杀了”完全可以同时成立。

## 先分清楚是“泄漏”还是“上限没设”

第一步永远是看容器指标和进程 RSS 的关系：

```bash
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
ps -o pid,rss,vsz,cmd -p 12345
```

如果 RSS 贴近 limit，而堆只占一半，剩下的一半要挨个排除。我一般按这个顺序：

1. **线程数**：`jcmd 12345 Thread.print | grep -c '^"'`。线程栈是常被忽略的大头，500 个线程按 1MB 算就是 500MB。
2. **Metaspace**：`jcmd 12345 VM.metaspace`。热部署或动态生成类（CGLIB、Groovy）容易涨。
3. **Direct Memory**：看 `BufferPoolMXBean` 的 `memoryUsed`，或 NMT。
4. **Native**：NMT 里 `Other`、`malloc` 部分，以及第三方库（压缩、加密、JNI）。

## DirectByteBuffer 的两个坑

**坑一：默认上限等于堆上限。** 没有显式设置 `-XX:MaxDirectMemorySize` 时，JDK 默认取 `Runtime.maxMemory()`，也就是 `-Xmx`。这意味着一个 8G 堆的服务，最多可以再吃掉 8G 直接内存。在容器里，这几乎必然超限。

**坑二：释放依赖 GC。** `DirectByteBuffer` 的回收靠 Cleaner，只有对象被回收时才 `free` 底层内存。堆压力不大时，GC 不频繁，直接内存就一直不释放。看起来像泄漏，其实是“延迟释放”。真正的泄漏则是 `ByteBuf` 忘记 `release`，引用计数永远不归零。

Netty 提供了泄漏检测，值得在预发和压测环境开：

```bash
-Dio.netty.leakDetection.level=paranoid
```

`simple` 采样约 1%，`advanced` 约 1%，`paranoid` 全量、开销明显。定位阶段用 paranoid，稳定后关掉。

## Native Memory Tracking 怎么用

启动加参数：

```bash
-XX:NativeMemoryTracking=summary
```

运行时：

```bash
jcmd 12345 VM.native_memory summary
jcmd 12345 VM.native_memory baseline   # 打基线
jcmd 12345 VM.native_memory summary.diff
```

`summary` 的开销大约 5% 以内，`detail` 更高，一般只在短时间排查时开。它的价值在于**分类**：能看出增长发生在 `Java Heap`、`Class`、`Thread`、`Code` 还是 `Internal`。如果 `Internal` 里的 `malloc` 一直涨，基本就是堆外分配或第三方 native 库。

注意 NMT 也有盲区：通过 `Unsafe.allocateMemory` 或 JNI 直接 malloc 的内存，未必能准确归因。这时候要回到 `pmap`：

```bash
pmap -x 12345 | sort -k3 -n | tail -20
```

看大块匿名映射的地址段，再结合 `smaps` 判断是 64M 的 thread arena 还是直接内存。

## 我们那次的修法

三处一起改，缺一不可：

```bash
# 1. 给直接内存设一个明确上限，留出堆和元数据的空间
-XX:MaxDirectMemorySize=1g

# 2. Netty 池化并限制单块大小，避免大 buffer 绕过池
-Dio.netty.maxDirectMemory=0   # 使用 JVM 的直接内存上限
```

```java
// 3. 所有 ByteBuf 的释放放进 try-finally，或使用 SimpleChannelInboundHandler 自动释放
ByteBuf buf = allocator.directBuffer();
try {
    // ...
} finally {
    buf.release();
}
```

改完之后 RSS 稳定在 limit 的 70% 左右，不再被杀。

## 留下的检查动作

现在遇到“堆正常但进程被杀”，我固定做四件事：

1. 对比 cgroup limit、RSS、堆使用，确认缺口有多大；
2. 数线程、看 Metaspace、看 Direct Buffer，先排除三个大头；
3. 开 NMT 打基线，跑一段时间看 diff 的分类增长；
4. 仍然定位不到时，用 `pmap`/`smaps` 看大块映射，再回到代码找对应的分配点。

最后一句经验：**堆外问题不是“没有 OOM”，而是“OOM 发生在 JVM 之外”。** 容器只认 RSS，不认你的堆曲线。