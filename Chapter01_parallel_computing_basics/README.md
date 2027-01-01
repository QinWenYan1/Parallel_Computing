# 📘 Chapter 01 - 并行计算基础 (Parallel Computing Basics)

> Stanford CS149 Fall 2021 学习笔记导航。

## 📑 小节导航

- [1.1 并行计算的意义 (Why Parallelism and Efficiency)](./note_1_1_why_parallelism_and_efficiency.md) — L1 · 速览 · 已写入
- [1.2 现代多核处理器 (A Modern Multi-Core Processor)](./note_1_2_a_modern_multi_core_processor.md) — L2 · 必学 · 已写入
- [1.3 并行编程抽象 (Parallel Programming Abstractions)](./note_1_3_parallel_programming_abstractions.md) — L3 · 必学 · 已写入
- [1.4 并行编程基础 (Parallel Programming Basics)](./note_1_4_parallel_programming_basics.md) — L4 · 必学 · 待整理

## 💪 选做实践

[查看练习安排](exercises/README.md)

## 🎯 知识点索引

### 1.1 并行计算的意义
- [并行计算机靠协作提速，但加速比受通信与负载不均制约](./note_1_1_why_parallelism_and_efficiency.md#id1)
- [写好并行程序需兼顾并行思维、硬件机制与效率标准](./note_1_1_why_parallelism_and_efficiency.md#id2)
- [单核自动挖掘指令级并行存在上限，超标量收益迅速递减](./note_1_1_why_parallelism_and_efficiency.md#id3)
- [功耗墙锁死单核主频，硬件被迫转向显式并行](./note_1_1_why_parallelism_and_efficiency.md#id4)
- [现代算力增长依赖两大趋势：大规模并行与异构专用化](./note_1_1_why_parallelism_and_efficiency.md#id5)

### 1.2 现代多核处理器
- [最简核心由三大件构成，单核超标量算 sinx 时仍会被串行依赖卡死](./note_1_2_a_modern_multi_core_processor.md#id1)
- [多核靠复制简化核心扩大总算力，但串行程序会变慢且必须由软件显式并行](./note_1_2_a_modern_multi_core_processor.md#id2)
- [SIMD 让多个执行单元共用一套控制电路，用极小芯片面积换出成倍算力](./note_1_2_a_modern_multi_core_processor.md#id3)
- [分支发散会让 SIMD 与 GPU SIMT 效率暴跌，三种并行形态各有适用边界](./note_1_2_a_modern_multi_core_processor.md#id4)
- [内存延迟动辄上百周期会拖停核心，多级缓存与硬件预取用来缓解访存等待](./note_1_2_a_modern_multi_core_processor.md#id5)
- [硬件多线程靠保留多套执行上下文隐藏内存延迟，以牺牲单线程响应换取总吞吐](./note_1_2_a_modern_multi_core_processor.md#id6)
- [现代 CPU 与 GPU 叠加同一套并行积木，跑满算力必须满足三项软件前提](./note_1_2_a_modern_multi_core_processor.md#id7)
- [内存带宽打满后硬件多线程彻底失效，总线送货速率成为算力终极天花板](./note_1_2_a_modern_multi_core_processor.md#id8)
- [突破带宽受限靠三条软件优化原则：数据复用、线程共享与算力换带宽](./note_1_2_a_modern_multi_core_processor.md#id9)

### 1.3 并行编程抽象
- [流水线把单条指令拆成多阶段错开执行，靠指令吞吐实现每周期完成一次运算](./note_1_3_parallel_programming_abstractions.md#id1)
- [区分编程抽象与底层实现：ISPC 用 SPMD 抽象编程，编译器将其映射到单核 SIMD 硬件](./note_1_3_parallel_programming_abstractions.md#id2)
- [交错分配与分块分配在抽象层等价，却在 SIMD 层分化出连续加载与昂贵 Gather 的性能差](./note_1_3_parallel_programming_abstractions.md#id3)
- [共享地址空间让线程读写同一片线性内存完成通信，背后隐藏着多级缓存等复杂硬件](./note_1_3_parallel_programming_abstractions.md#id4)
- [共享变量并发读改写会交错丢更新，必须用互斥锁或原子原语保住原子性](./note_1_3_parallel_programming_abstractions.md#id5)
- [共享地址空间硬件靠片上互联打通核心与内存，总线易堵车而交叉开关随核数平方膨胀](./note_1_3_parallel_programming_abstractions.md#id6)
- [核数从 4 核扩到 72 核，真实芯片的片上互联被迫从环与交叉开关演进到二维网格](./note_1_3_parallel_programming_abstractions.md#id7)
- [非统一内存访问（NUMA）打破了全局等距内存假象，不同核心访问同一地址的延迟和带宽各不相同](./note_1_3_parallel_programming_abstractions.md#id8)
- [消息传递模型隔离各线程私有地址空间，靠显式收发消息换取跨机器集群的廉价扩展](./note_1_3_parallel_programming_abstractions.md#id9)
- [纯数据并行模型靠无副作用的序列映射约束结构，让底层拥有任意重排与并行的自由](./note_1_3_parallel_programming_abstractions.md#id10)
- [工程数据并行语言放宽下标写入限制，一旦两个并行迭代写进同一格就会触发未定义行为](./note_1_3_parallel_programming_abstractions.md#id11)
- [ISPC 求和规约不能直写单一共享累加器，必须先各算私有局部和再调用 `reduce_add()`](./note_1_3_parallel_programming_abstractions.md#id12)
- [`sumall2` 落到底层对应 8 宽 AVX2 向量并行累加，只在循环结束后做一次横向求和](./note_1_3_parallel_programming_abstractions.md#id13)

---

[返回总目录](../README.md) · [下一章](../Chapter02_performance_optimization/README.md)
