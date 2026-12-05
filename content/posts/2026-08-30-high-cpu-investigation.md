---
title: 一次线上 CPU 飙高的排查过程
subtitle: Chasing a CPU Spike
date: 2026-08-30
year: 2026
area: jvm
tags: [performance, troubleshooting]
featured: true
summary: CPU 从 30% 涨到 90%，QPS 没变——这类“无缘无故变忙”的问题，通常不是用户量引起的。
---

监控告警的时候，四个实例里有两个 CPU 打满，但流量曲线平得像一条直线。这类问题往往指向两个方向：定时任务或后台线程变忙，或者某段代码的执行路径变了。这篇记录定位过程。

## 先分清：是流量忙，还是后台忙

CPU 高的时候，最容易犯的错是直接去看接口耗时。如果 QPS 没变、p99 也没明显变化，业务线程大概率不是元凶——它们只是被抢了 CPU 的受害者。

我固定先做一件事：把进程里每个线程的 CPU 占用拉出来看。

```bash
# 找出进程里最耗 CPU 的线程，按 CPU 排序取前 10
top -Hp 12345 -b -n 1 | head -20

# 拿到线程 ID 后转成十六进制，用于和 jstack 对齐
printf '%x\n' 12358
```

当时的结果很集中：排在前面的不是 `http-nio-8080-exec-*`，而是两个 `pool-3-thread-*`。业务线程池安安静静，后台线程池烧掉了接近两个核。

到这一步，方向已经定了：**不是流量问题，是后台任务问题**。剩下的是找出它在干什么。

## 火焰图：宽条不等于问题

确认是哪个线程之后，下一步是看它把时间花在哪。我用 async-profiler 采 60 秒 CPU：

```bash
./profiler.sh -d 60 -e cpu -f /tmp/cpu.html 12345
```

打开火焰图，第一眼看到的是顶部一条很宽的 `java.util.regex.Pattern.compile`，下面挂着 `String.split`。按照“宽条就是热点”的直觉，这里就该动手了。

但火焰图有个容易忽略的前提：**它回答的是“CPU 花在哪”，不是“哪里写错了”。** 一个每分钟跑一次、每次跑 40 秒的任务，在 60 秒的采样窗口里会显得比真正的问题还大；反过来，一个每秒都跑、每次只花 1 毫秒的代码路径，可能宽得理所当然。

所以我一般会连着看三件事：

1. **采样窗口对不对得上告警时间。** 这次我把窗口从 60 秒拉到 10 分钟，宽条的比例没变，说明它不是偶发任务，而是持续在跑。
2. **宽条下面的调用链是不是业务入口。** 如果顶端是 `G1 Young RemSet`、`JIT Compiler` 这类 JVM 自己的线程，那是结果不是原因，得回头看分配和编译。
3. **同一个方法是不是在多个线程里重复出现。** 这次 `Pattern.compile` 出现在四个 `pool-3-thread-*` 里，说明是并行任务，不是单点慢。

三条都指向同一个结论：有个后台任务在并行地做大量的字符串切分和正则编译，而且频率远高于设计预期。

## 我们那次：一个“每分钟全量刷新”的缓存

顺着线程栈往回找，代码是这样：

```java
@Scheduled(cron = "0 * * * * ?")
public void refreshTenantConfig() {
    List<Tenant> tenants = tenantMapper.selectAll();      // 约 3000 条
    for (Tenant t : tenants) {
        String[] parts = t.getRule().split("\\|");        // 每次重新编译正则
        Map<String, String> map = new HashMap<>();
        for (String p : parts) {
            map.put(p.split("=")[0], p.split("=")[1]);    // 一行编译两次
        }
        cache.put(t.getId(), map);
    }
}
```

问题不止一处：

- **全量刷新**。配置一天改不了几次，但任务每分钟把所有租户重算一遍。3000 个租户 × 每个几十条规则，一分钟内的字符串操作是百万级的。
- **正则在循环里编译**。`split("\\|")` 和 `split("=")` 每次调用都会走一遍 `Pattern.compile`，而 compile 本身是有锁和缓存查找成本的。这也是火焰图顶部宽的原因。
- **任务没有并发控制**。上一轮没跑完，下一轮已经被调度器触发，两个线程叠着跑，CPU 自然越堆越高。
- **没有超时和降级**。数据库慢的时候，这个任务会挂很久，但调度器照常往下派。

还有一个更隐蔽的点：这个任务在半年前是“每十分钟一次 + 只刷新变更的租户”。某次需求改成了全量，注释没更新，压测也没覆盖到定时任务，所以一直没人发现。**定时任务是最容易在评审里被跳过的代码**——它不在请求链路上，测试用例也常常不覆盖。

## 修法：不是把正则挪出去就完了

第一版改动很小：把正则提成常量、加 `@Scheduled` 的 `fixedDelay` 防止叠加。CPU 从 90% 降到 60%，有效，但不够。

真正解决问题的是第二版：

```java
private static final Pattern RULE_SEP = Pattern.compile("\\|");
private static final Pattern KV_SEP = Pattern.compile("=");

// 1. 只刷新变更的租户：用版本号或更新时间做增量
@Scheduled(fixedDelay = 60_000)
public void refreshTenantConfig() {
    List<Tenant> changed = tenantMapper.selectChangedSince(lastVersion);
    for (Tenant t : changed) {
        cache.put(t.getId(), parseRule(t.getRule()));
    }
    lastVersion = maxVersion(changed, lastVersion);
}

// 2. 解析逻辑单独抽出来，便于测试和复用
private Map<String, String> parseRule(String rule) {
    Map<String, String> map = new HashMap<>();
    for (String p : RULE_SEP.split(rule)) {
        String[] kv = KV_SEP.split(p, 2);
        if (kv.length == 2) map.put(kv[0], kv[1]);
    }
    return map;
}
```

另外两件事是结构性保证，不是优化：

- **后台任务用独立线程池**，和业务线程池隔离。这样即使任务再出问题，也不会拖垮接口线程。
- **给任务加执行时长监控**。超过阈值就告警，而不是等 CPU 打满。监控项是“任务耗时 p99”，不是“任务是否成功”——成功但跑十分钟，等于失败。

改完之后，这个任务的 CPU 占用从两个核降到 0.05 个核以内，告警消失。

## 后台 CPU 消耗源，按遇到频率排

后面又处理过几次类似问题，我把常见来源整理成了一张清单，排查时按顺序过一遍，基本能覆盖八成：

1. **定时任务与 `@Scheduled`**：全量刷新、重复计算、任务叠加，最常见。
2. **日志**：线上误开 DEBUG，循环里打对象 `toString()`，或者日志框架的异步队列满了转同步。
3. **序列化**：大对象反复 JSON 序列化，尤其是把整个响应体塞进日志或缓存 key。
4. **正则与字符串**：循环内 `compile`、`split`、`replaceAll`，以及超大字符串的 `substring`。
5. **GC 线程**：CPU 高但业务线程不高时，先看 GC 日志，可能是分配速率问题而不是计算问题。
6. **监控与探针**：APM agent、日志采集、健康检查频率过高，这类问题往往在接入新组件后出现。
7. **连接与握手**：频繁建连、TLS 握手、DNS 解析，通常伴随网络指标异常。

## 留下一套检查动作

现在再遇到“QPS 没变但 CPU 涨了”，我按这个顺序走：

1. `top -Hp` 找出耗 CPU 的线程，先判断是业务线程还是后台线程；
2. `jstack` 连打三次，看线程是不是停在同一个栈上（停住不动 = 计算型，来回变 = 等待型）；
3. 用 async-profiler 采 CPU 火焰图，窗口至少覆盖一个完整的任务周期；
4. 对照告警时间，确认热点是持续的还是周期性的；
5. 找到代码后，先问三个问题：频率对不对、有没有叠加、失败会不会重试。

最后补一句我自己的判断：**CPU 飙高很少是“突然变忙”，更多是“一直很忙，只是这次越过了阈值”。** 所以修完之后，值得再看一眼这个任务过去一个月的耗时曲线——如果它本来就在缓慢上涨，那今天这次只是迟早的事。