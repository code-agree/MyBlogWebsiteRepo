+++
title = '云环境下 DPDK 收包路径中的时间可观测性缺口'
date = 2026-11-17T16:30:00+08:00
lastmod = 2026-12-25T16:32:00+08:00
draft = false
tags = ["HFT", "Network", "Performance", "Linux"]
+++

在 AWS 上接收行情时，假设我们测到一个包从硬件收包到应用取回用了 5 µs。下一步该优化什么？是设备交付慢，收包线程轮询得不够勤，还是驱动取包花的时间太长？

要回答这个问题，得知道这 5 µs 里发生了哪些事件，以及我们能给其中哪些事件打时间戳。

### 把一个包的 5 µs 拆开

先看同一条接收队列上的一个单段包。假设所有时钟已经校准，暂时忽略读钟本身的开销。

| 时刻 | 发生了什么 | 如何观测 |
|---|---|---|
| `H` | 包经过设备的硬件接收打点位置 | 设备随包提供硬件时间戳 |
| `V` | 设备发布的完成项对收包线程可见 | 通常缺少这个状态变化本身的时间戳 |
| `P` | 轮询驱动（PMD）第一次检查到该完成项就绪 | 在检查成功处插桩 |
| `R` | 应用从 `rte_eth_rx_burst()` 取回包含该包的一批数据 | 在调用返回后立即读钟 |

```text
H ── 设备交付 ── V ── 等待检查 ── P ── 等待与处理 ── R

R - H = (V - H) + (P - V) + (R - P)
```

只有首尾两个时间戳时，我们知道总耗时。加上 `P`，就能把总耗时分成驱动看到包之前和之后两段。**即使这三个时间戳都精确无误，前一段里仍有两种原因分不开。**

#### 同一组读数，两种原因

以硬件收包为时间零点。4 µs 后驱动第一次看到完成项，5 µs 后应用取回包。下面两种情况都会产生这组读数。数字仅用于推导。

| 情况 | 完成项何时可见 `V` | 设备交付 `V - H` | 等待检查 `P - V` | 观测后到返回 `R - P` |
|---|---:|---:|---:|---:|
| A | 0.5 µs | 0.5 µs | 3.5 µs | 1 µs |
| B | 3.5 µs | 3.5 µs | 0.5 µs | 1 µs |

在 A 中，更早轮询可能省下大部分等待。在 B 中，即使收包线程一直空转，也要等到第 3.5 µs 才能看到这个包。单看 `P - H = 4 µs`，无法决定是否值得为这条队列多占一个核。

还可以多记一个时刻。假设第 3 µs 检查了**同一个完成项**，确认它尚未就绪，第 4 µs 再查时已经就绪。若期间没有其他消费者取走或复用该项，且就绪状态持续到消费，那么 `3 µs < V ≤ 4 µs`。这就排除了 A，并把等待检查的时间限制在 1 µs 以内。

实际打点时，可以在上一次检查前和本次检查后分别有序读钟，给 `V` 留出包含检查开销的区间。若上一轮用完收包预算就返回，根本没检查到该项，就不能拿上次返回时间当作 `V` 的下界。

### 一次 burst 能告诉我们什么

一次 `rte_eth_rx_burst()` 取回 8 个包，应用在返回后读一次 CPU 时间戳计数器（TSC），就得到了这 8 个包共享的终点 `R`。在调用前后各做一次有序读数，可以估计整次调用用时。但包可能在调用开始前就已排队，调用耗时无法代表它等了多久。

[DPDK 26.07 的 `rte_eth_rx_burst()` 实现](https://github.com/DPDK/dpdk/blob/v26.07/lib/ethdev/rte_ethdev.h#L6416-L6443)区分了两次返回。先由驱动的收包函数返回到 ethdev，再由 ethdev 返回到应用。

```text
应用调用 rte_eth_rx_burst()
    PMD 执行 rx_pkt_burst()
        检查完成项，组包，按需补充接收缓冲区
    PMD 返回到 ethdev
    ethdev 调用已注册的 RX 回调（若启用）    ← cb_tsc
rte_eth_rx_burst() 返回到应用
应用读取 TSC                               ← ret_tsc
```

用 `rte_eth_add_rx_callback()` 注册的回调在这两次返回之间运行。在回调入口读到的 `cb_tsc` 比应用返回后读到的 `ret_tsc` 更靠前，两者都无法恢复各个包的接收时刻。

如果每个包都带有同一硬件时基下的 `H`，情形就不同了。设第一个包和第八个包到返回时的延迟分别为 `L₁` 和 `L₈`。因为终点相同，`L₁ - L₈ = (R - H₁) - (R - H₈) = H₈ - H₁`。例如硬件记录第八个包晚到 2 µs，第一个包到返回的耗时就多了 2 µs。**只比较同一批内的延迟差，连 CPU 和硬件时钟的偏移都不必知道。**

### 在 AWS ENA 上取得起点 H

> **2026 年 12 月 25 日勘误**　原文说「AWS 上没有硬件时间戳，改驱动是唯一选择」，这个结论有误。符合条件的 EC2 实例支持入站硬件时间戳。原文也把首次软件观测到回调的整段耗时归给了驱动，后文用跨批取包的例子说明这项误差。

[AWS 在 2025 年 6 月 23 日宣布](https://aws.amazon.com/about-aws/whats-new/2025/06/amazon-time-sync-nanosecond-hardware-packet-timestamps/)，符合条件的 EC2 实例可为入站包附加 64 位纳秒时间戳。硬件打点使用 Amazon Time Sync 的 PTP 硬件时钟（PHC）作为参考。[EC2 文档](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.html)列出了 Linux 和 PHC 支持要求。虚拟机和裸金属实例都有支持的型号，具体还要核对[实例系列、区域和精确时间置放群组的条件](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configure-ec2-ntp.html)。

[上游 DPDK 25.11](https://doc.dpdk.org/guides-25.11/rel_notes/release_25_11.html) 为 ENA 加入了纳秒分辨率的 RX 硬件时间戳支持。[ENA 驱动文档](https://doc.dpdk.org/guides-25.11/nics/ena.html)明确要求平台支持这项功能。在 [DPDK 26.07 的实现](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/ena/ena_ethdev.c#L2718-L2723)中，驱动根据设备上报的能力决定是否向应用声明时间戳卸载。

因此，系统能用 PHC 校时，只能说明有参考时钟。要确认应用拿到了 `H`，还要沿着实际收包路径检查端口和包头。这里的 `H` 以 AWS 定义的硬件打点位置为准，无法据此推断某个比特到达物理端口 MAC 的时刻。

#### 怎样验证自己的 ENA 端口

以 DPDK 26.07 的 `net_ena` 为例，我们可以从端口一直查到包头。

1. 用 `rte_eth_dev_info_get()` 确认驱动名，并检查 `rx_offload_capa` 是否包含 `RTE_ETH_RX_OFFLOAD_TIMESTAMP`。缺少该位时，只能确认当前端口和驱动组合没有提供这项卸载。
2. 在 `rte_eth_dev_configure()` 前把该位加入 `port_conf.rxmode.offloads`。检查配置、队列初始化和启动的返回值，再用 `rte_eth_dev_conf_get()` 核对实际配置。
3. 在主进程初始化时用 [`rte_mbuf_dyn_rx_timestamp_register()`](https://doc.dpdk.org/api-25.11/rte__mbuf__dyn_8h.html) 取得标准动态字段的偏移和 RX 有效标志。注册成功只说明字段可用。每个包都要再检查标志。

```c
/* 初始化一次。以下片段假设已核对 ENA 端口并启用卸载。 */
int ts_offset;
uint64_t ts_flag;
if (rte_mbuf_dyn_rx_timestamp_register(&ts_offset, &ts_flag) != 0)
    return -1;

/* 遍历本次 burst 返回的包。 */
for (uint16_t i = 0; i < nb_rx; ++i) {
    const struct rte_mbuf *head = pkts[i];
    if (!(head->ol_flags & ts_flag)) {
        ++missing_hw_ts;
        continue;
    }
    const rte_mbuf_timestamp_t hw_ns =
        *RTE_MBUF_DYNFIELD(head, ts_offset, const rte_mbuf_timestamp_t *);
    record_hw_timestamp(i, hw_ns);
}
```

片段只展示时间戳采集，`i` 是批内下标。跨批分析时还要记录队列、批次和包序号。没有有效标志的包单独计数，避免用软件时间填进硬件样本。

在这个版本中，ENA 从[完成描述符](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/ena/base/ena_eth_com.c#L699-L705)取值，组好 mbuf 链后[对包头调用一次](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/ena/ena_ethdev.c#L2997-L3014) `ena_rx_mbuf_prepare()`，[写入时间戳并设置标志](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/ena/ena_ethdev.c#L728-L736)。一个包跨多个 mbuf 时，读头段就够了。

`rte_eth_read_clock()` 读的是设备当前的时钟值。即使调用失败，也不能据此判断设备没有给先前收到的包打时间戳。[26.07 的 ENA PMD 操作表](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/ena/ena_ethdev.c#L344-L369)没有实现 `.read_clock`，仍然可以交付逐包时间戳。换用其他 PMD 时，还要确认[动态字段的单位和时间原点](https://github.com/DPDK/dpdk/blob/v26.07/lib/mbuf/rte_mbuf_dyn.h#L271-L286)。

### 在驱动里观测 P

如果只关心 `R - H`，拿到逐包硬件时间戳并校准时钟就够了。要判断延迟主要出现在驱动看到包之前还是之后，才需要额外记录 `P`。用独立的动态字段记录检查成功后的 TSC 读数 `pmd_tsc`，保留硬件时间戳。下面分别看两种驱动如何判断「就绪」。

#### ENA 检查单个完成项

ENA 使用完成队列（CQ）。[驱动读取当前完成描述符的 phase 位](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/ena/base/ena_eth_com.c#L8-L33)，与队列预期值比较，匹配后执行读屏障。在这里读 TSC，记录的是本次检查成功后的时刻。对于跨多个描述符的包，要先约定测量首段可见还是所有段都已观察到。

#### virtio 一次可以看到多个完成项

在使用 split ring 并启用可合并接收缓冲区时，[virtio 的标量收包函数](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/virtio/virtio_rxtx.c#L1384-L1421)先通过 `virtqueue_nused()` 读取可消费的 used 项数，再根据本次预算决定取多少。把打点放在两步之间，逻辑可以简化为下面的伪代码。

```text
把接收缓冲区重新交给设备前，清除上一轮的观测标记

nb_used = virtqueue_nused(vq)
如果启用了观测且 nb_used > 0
    t = 有序读取 TSC
    遍历从当前消费位置开始的 nb_used 个完成项
        如果本轮还没有记录过该项，就记下 t
按原有预算取包并组装 mbuf 链
```

这里的 `nb_used` 计的是 used 项。一个包可以占用多个接收缓冲区。快照中的项共享一次读数，无法还原各项先后变为可见的时刻。若自定义探针按段记录，且所有段的记录都有效、时钟一致，可以取最大值表示探针已经见过全部段。还要覆盖[末包补取其余段的路径](https://github.com/DPDK/dpdk/blob/v26.07/drivers/net/virtio/virtio_rxtx.c#L1489-L1517)，漏记时标为缺失。这套按段规则仅适用于自定义软件探针。

**为什么要在缓冲区复用前清标记？** [`rte_pktmbuf_reset()`](https://github.com/DPDK/dpdk/blob/v26.07/lib/mbuf/rte_mbuf.h#L1009-L1024) 不会清空任意自定义动态字段。若只检查 `*field == 0`，复用的 mbuf 可能保留上一个包的非零 TSC。这个旧值甚至能通过「早于回调」的检查。

#### 一个跨两次轮询的反例

假设 32 个单段包已在 virtio 的 used ring 中，第一次快照给它们记下同一个 `pmd_tsc`，这次只交付前 8 个。应用处理完这 8 个包之后才再次轮询，取走第 9 个包。

第 9 个包的 `cb_tsc - pmd_tsc` 把应用处理前 8 个包的时间也算了进去。即使包在同一批返回，差值也可能包含同批其他包的处理、队列补充、插桩和线程被抢占的时间。要分析具体步骤，还得在对应代码段两端采样。

快照本身也会改变结果。上例只交付 8 个包，却查看了 32 个完成项。队列积压时，后续快照还可能重复扫描未取走的项。评估开销时，应在相同负载下比较探针开启和关闭时的吞吐、丢包和尾延迟，并记录队列积压与每批包数。

### 如何把时间戳换算成延迟

前面的推导假设所有事件都在同一条时间轴上。实际采集时，ENA 的 `hw_ns` 以纳秒表示，CPU 的 `pmd_tsc`、`cb_tsc` 和 `ret_tsc` 以计数器刻度表示。把两类原始值直接相减，结果没有时间意义。

在一段频率稳定的窗口内，可以用 `T(c) = t₀ + (c - c₀) × k` 将 TSC 读数 `c` 映射到硬件时基。`k` 是每个刻度对应的纳秒数，`(c₀, t₀)` 是对同一时刻的两种读数。用独立的交叉读时样本估计这两个时钟的关系，并定期复核漂移。若通过系统时钟中转，还要计入它与 PHC 的同步误差，核对闰秒处理方式。

| 要回答的问题 | 同一个包需要的读数 | 结果的含义 |
|---|---|---|
| 从硬件收包到应用取回用了多久 | `T(ret_tsc) - hw_ns` | 总延迟 `R - H` |
| 驱动看到包之前过了多久 | `T(pmd_tsc) - hw_ns` | 设备交付和等待检查之和 `P - H` |
| 驱动看到包之后多久才返回 | `(ret_tsc - pmd_tsc) × k` | 同一稳定 TSC 时基下的 `R - P`，可能跨多次轮询 |

一个常见的校准错误是拿第一包的硬件时间和返回时间当作 `(c₀, t₀)`。这样第一包的延迟按定义就成了零。假设第一包实际用了 5 µs，第二包用了 7 µs，算出来的第二包就只剩 2 µs。这个数表示相对第一包增加了多少，不能当作第二包的总延迟。

### 回到开头的 5 µs

如果只有硬件收包和应用返回两个时间戳，我们能确认的是总延迟。再测得驱动在第 4 µs 看到包，就可以先查前 4 µs。接下来要找的是，驱动上一次确认同一个完成项尚未就绪，是什么时候？

如果上次确认未就绪是在第 3 µs，等待检查最多占 1 µs，至少 3 µs 花在硬件打点到完成项可见之间。如果缺少这次检查记录，就只能报告两段合计 4 µs。提高读钟精度也无法补回这个缺失的事件。
