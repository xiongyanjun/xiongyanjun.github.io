---
title: AQS 与 ReentrantLock：为什么需要它
subtitle: AQS and ReentrantLock
date: 2024-04-28
year: 2024
area: concurrency
tags: [concurrency]
featured: true
summary: 用 synchronized 能做的事，为什么要再加一套锁？差别在可中断、可超时、可公平——以及它们在有界队列和背压场景里的价值。
---

`ReentrantLock` 常被当成“更高级的 synchronized”，但它真正的价值在于把“等待”变成了一个可以被中断、可以被限时的动作。这篇用一个有界缓冲区的实现说明这种能力在什么时候是必需的。

## 先看 synchronized 做不到什么

`synchronized` 拿到锁之前只能等，等多久、能不能取消，都不由你决定。它还有两个限制：

- 不能尝试获取：要么阻塞，要么进去；
- 只有一个等待队列：想区分“队列不满”和“队列不空”，只能 `notifyAll()` 把所有线程叫醒再抢。

`ReentrantLock` 补上的正是这三点：

```java
lock.tryLock();                       // 立即返回
lock.tryLock(200, TimeUnit.MILLISECONDS);  // 限时等待
lock.lockInterruptibly();             // 可被中断
```

在有界队列、连接池、网关限流这类**资源有限、必须背压**的场景里，这三点不是锦上添花，而是避免雪崩的前提。

## AQS 在做什么

AQS 的核心只有两样东西：一个 `volatile int state`，和一个 CLH 变体的双向等待队列。

- `state` 表示资源状态。`ReentrantLock` 用它记重入次数，`Semaphore` 用它记剩余许可，`CountDownLatch` 用它记倒计数；
- 获取失败的线程被包装成 Node，挂到队列尾部，然后 `park`；
- 释放时修改 state，并唤醒后继节点。

子类只需要实现 `tryAcquire` / `tryRelease` 这几个钩子，排队、阻塞、唤醒的逻辑由 AQS 统一处理。这就是它能把“锁”和“同步器”抽象出来的原因。

条件变量是另一条队列。`Condition.await()` 会把当前线程从等待队列移到条件队列，并完全释放锁；`signal()` 把它移回等待队列，等重新拿到锁才返回。**一个 Lock 可以有多个 Condition，这是它比 `synchronized` 的 `wait/notify` 更强的地方。**

## 用两个条件实现有界缓冲区

```java
public class BoundedBuffer<T> {
    private final Object[] items;
    private int putIndex, takeIndex, count;

    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    public void put(T x) throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (count == items.length) {
                notFull.await();          // 满了，等“不满”
            }
            items[putIndex] = x;
            putIndex = (putIndex + 1) % items.length;
            count++;
            notEmpty.signal();            // 只叫醒一个消费者
        } finally {
            lock.unlock();
        }
    }

    public T take() throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (count == 0) {
                notEmpty.await();
            }
            T x = (T) items[takeIndex];
            takeIndex = (takeIndex + 1) % items.length;
            count--;
            notFull.signal();
            return x;
        } finally {
            lock.unlock();
        }
    }
}
```

三个细节值得注意：

- **`while` 而不是 `if`**：被唤醒后要重新检查条件，防止虚假唤醒和竞争；
- **`signal` 而不是 `signalAll`**：条件分离后，只需叫醒对方队列里的一个线程，减少无效唤醒；
- **`lockInterruptibly` + `finally unlock`**：等待可取消，锁一定释放。

## 公平锁为什么慢

公平锁在 `tryAcquire` 里多了一步 `hasQueuedPredecessors()`：队列里有人排队时，新来的线程不能插队。这保证了顺序，但代价是吞吐下降——线程切换更频繁，且刚释放锁的线程往往缓存还热，却被要求让给队首。

我的用法：**默认非公平**。只有对顺序有明确要求（比如按提交顺序处理的任务队列）才用公平锁。绝大多数业务锁要的是吞吐，不是严格 FIFO。

## tryLock 的真正用途

`tryLock(timeout)` 最大的价值不是“性能”，而是**打破死锁**：

```java
if (from.tryLock(100, MILLISECONDS)) {
    try {
        if (to.tryLock(100, MILLISECONDS)) {
            try { transfer(from, to); }
            finally { to.unlock(); }
        }
    } finally { from.unlock(); }
}
```

拿不到第二把锁就释放第一把，退避后重试。这样即使两个线程以相反顺序转账，也不会永久互等。这是 `synchronized` 给不了的能力。

## 使用建议

- 读多写少且不需要超时：`synchronized` 更简单，JVM 还会持续优化；
- 需要超时、中断、公平、多条件：用 `ReentrantLock`；
- 读远多于写：考虑 `StampedLock` 的乐观读，但它不可重入，用法要谨慎；
- 无论用哪个，`unlock` 必须放 `finally`，且只在成功 `lock` 之后调用。

AQS 不是让你自己写锁的框架，而是理解 `ReentrantLock`、`Semaphore`、`CountDownLatch` 为什么长这样的钥匙。理解了 state 和队列，这些类的行为就都能推出来。