---
title: MyBatis 一对多映射为什么返回重复行
subtitle: Duplicated Rows in MyBatis Mappings
date: 2023-09-24
year: 2023
area: data
tags: [mysql]
featured: true
summary: join 之后一对多会变成笛卡尔积，MyBatis 靠 `<id>` 标签做去重。漏写 id 映射时，你会得到一堆“看起来一样但对象不同”的记录。
---

那次分页接口返回的数量是对的，列表里的对象却重复出现。原因是 `<collection>` 里的 resultMap 少写了 id 映射，MyBatis 无法判断两行属于同一个主对象。这篇讲清嵌套映射的去重机制。

## 重复行从哪来

一对多 join 之后，结果集本来就会膨胀。一个订单三个明细，就是三行；十个订单各三个明细，就是三十行。**这是 SQL 的正常结果，不是 bug。**

MyBatis 要做的，是把这三十行折叠成十个对象。它靠什么判断“这两行是同一个订单”？靠你配置的 `<id>`：

```xml
<resultMap id="orderMap" type="Order">
    <id column="order_id" property="id"/>
    <result column="order_no" property="orderNo"/>
    <collection property="items" ofType="OrderItem">
        <id column="item_id" property="id"/>
        <result column="sku" property="sku"/>
    </collection>
</resultMap>
```

`<id>` 和 `<result>` 的区别不在“主键不主键”，而在**MyBatis 是否用它参与对象身份判断**。只写 `<result column="order_id">`，每一行都会被当成一个新订单，于是你得到十个“订单”，每个只挂一个明细——或者更常见的是，外层看起来重复，内层各有一条。

从源码角度看，MyBatis 用 `<id>` 的值构造 `CacheKey`，在 `nestedResultObjects` 里查是否已有对象。没有 id，cache key 里就没有这个维度，去重必然失效。

## 分页为什么会失真

如果 SQL 是：

```sql
select o.*, i.* from orders o
left join order_items i on i.order_id = o.id
order by o.id
limit 0, 10
```

`limit` 限制的是**join 之后的行数**，不是订单数。一个订单有 20 个明细，第一页可能只有半个订单。返回给前端就是“10 条”，实际订单数可能只有 1 个。

两种常见解法，各有代价：

**先查主表分页，再查子表。** 第一步只查订单 id（或整行），第二步用 `where order_id in (...)` 查明细，在内存里组装。两次查询，但分页准确，也避免了宽结果集。这是我现在默认用的方式。

**嵌套 select（N+1）。** 主表查完后，每个订单触发一次子查询。优点是映射简单、分页准确；缺点是 N+1，订单多时数据库压力大。可以开懒加载，但要小心“在序列化时触发查询”导致连接被占用。

```xml
<collection property="items" column="id"
            select="selectItemsByOrderId" fetchType="lazy"/>
```

## 大结果集的两个坑

**坑一：join 出来的宽行。** 订单和明细字段全都拼在一起，一页 100 个订单 × 平均 20 个明细 = 2000 行宽记录。网络传输和内存都会放大，且大部分字段是重复的。

**坑二：嵌套映射的对象创建开销。** MyBatis 需要为每一行做一次 resultMap 匹配。行数上万时，CPU 和 GC 都会明显。此时 `resultOrdered="true"` 有帮助——它假设结果按主键排序，可以提前释放已完成的嵌套对象，降低内存峰值。

## 怎么选

| 场景 | 建议 |
| --- | --- |
| 列表页、分页接口 | 主表分页 + 批量查子表，两次查询 |
| 单个详情 | join 或嵌套 select 都可以，注意 `<id>` |
| 导出、大批量 | 避免 collection join，用流式查询 + 手动分组 |
| 子集合很大 | 不要一次查全，按需分页或懒加载 |

## 一个容易忽略的细节

`<collection>` 的 `ofType` 和 `javaType` 不是一回事：`javaType` 是集合类型（`List`），`ofType` 是元素类型。写错时报错还算好的，某些情况下会静默映射成空集合。

另外，如果主表和子表有同名字段（比如都叫 `id`、`create_time`），一定要用别名区分，否则子对象的字段会被主表的值覆盖，表现为“明细的时间总是和订单一样”。这种错误不会报错，只会让数据悄悄错掉。

## 检查清单

1. 每个嵌套 resultMap 都有 `<id>`，且列名有别名、不冲突；
2. 分页 SQL 确认 `limit` 作用在主表上，不是 join 结果；
3. 大集合评估 N+1 与内存峰值，必要时改批量查询；
4. 用真实数据量做一次压测，别用三条测试数据验证分页。

一对多映射的坑，本质上都是“SQL 的行”与“对象的结构”不是一一对应。想清楚在哪一层做折叠，问题就解决了一半。