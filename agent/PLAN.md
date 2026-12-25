# 当前计划

## 目标

以 **Stanford CS149 Fall 2021** 为主线完成速成并行计算知识库：6 章共 14 篇正式学习笔记，并配套 **6 项速通必做 Assignment 实践**（另有 4 项选做、3 大耗时工程块跳过）。

---

## 一、正式笔记总清单（1/14）

<!-- plan-progress: 正式笔记总进度（6 章 / 14 篇） -->
### 第 1 章：并行计算基础（1/4）
- [x] N1-1 **1.1 并行计算的意义**（L1 · 速览）— 已完成课件核对、5 张高清原图提取、双技能规范返修与独立落盘终验，已推送 `origin/main`（`1802589`）。
- [ ] N1-2 **1.2 现代多核处理器**（L2 · 必学）
- [ ] N1-3 **1.3 并行编程抽象**（L3 · 必学）
- [ ] N1-4 **1.4 并行编程基础**（L4 · 必学）

### 第 2 章：性能优化与任务调度（0/2）
- [ ] N2-1 **2.1 任务分配与调度**（L5 · 必学）
- [ ] N2-2 **2.2 局部性、通信与竞争**（L6 · 必学）

### 第 3 章：GPU 与 CUDA 并行编程（0/2）
- [ ] N3-1 **3.1 GPU 架构与 CUDA 编程**（L7 · 必学）
- [ ] N3-2 **3.2 数据并行思维**（L8 · 必学）

### 第 4 章：分布式计算入门（0/1）
- [ ] N4-1 **4.1 Spark 分布式计算**（L9 · 速览）

### 第 5 章：内存模型与并发同步（0/3）
- [ ] N5-1 **5.1 缓存一致性**（L10 · 必学）
- [ ] N5-2 **5.2 内存一致性**（L11 · 必学）
- [ ] N5-3 **5.3 细粒度同步与无锁编程**（L12 · 必学）

### 第 6 章：异构计算与神经网络加速（0/2）
- [ ] N6-1 **6.1 异构并行处理**（L15 · 速览）
- [ ] N6-2 **6.2 高效神经网络计算**（L19 · 必学）
<!-- /plan-progress -->

---

## 二、速通精选 Assignment 实践计划（必做 0/6）

参考来源：[Stanford CS149 Fall 2021](https://gfxcourses.stanford.edu/cs149/fall21/)、[PKUFlyingPig/CS149-parallel-computing](https://github.com/PKUFlyingPig/CS149-parallel-computing)。按“35–45 小时速通、抓核心原理、避开高耗时工程坑”的原则，拆分为 **6 项必做 + 4 项选做 + 跳过清单**：

<!-- plan-progress: 速通必做 Assignment（0/6） -->
### A1：Quad-Core CPU Performance（挂钩 Ch01 & Ch02，本地 C++ 可跑）
- [ ] E1 **必做**：`prog1_mandelbrot_threads` — 用 `std::thread` 划分行块，实测 1–8 线程加速比与负载不均（配合 1.2–1.4）。
- [ ] E2 **必做**：`prog2_vecintrin` — 用 `CS149intrin.h` 软件模拟 SIMD 向量掩码与向量利用率，无需特定硬件指令集（配合 1.2–1.3）。
- [ ] E3 **必做**：`prog5_saxpy` — 大数组 SAXPY 基准分析，直观理解内存带宽墙与算术强度（配合 2.2）。
- *选做*：`prog3_mandelbrot_ispc`、`prog4_sqrt`（体验 ISPC 与 SIMD 分支发散，需安装 ISPC 编译器）。
- *跳过*：`prog6_kmeans`（工程调优耗时较长，核心概念已由前几题覆盖）。

### A2：Task Graph Scheduler（挂钩 Ch02 & Ch05，纯 C++11 零依赖，性价比最高）
- [ ] E4 **必做**：**Part A 三种同步任务系统** — 依次实现 `TaskSystemParallelSpawn`（每次建线程）→ `TaskSystemParallelThreadPoolSpinning`（自旋线程池）→ `TaskSystemParallelThreadPoolSleeping`（`mutex` + `condition_variable` 休眠线程池）（配合 2.1 / 5.3）。
- *选做*：**Part B** 异步 DAG 任务依赖图 `runAsyncWithDeps`（状态机与调试耗时较长，按剩余时间选做）。

### A3：Simple CUDA Renderer（挂钩 Ch03，需 NVIDIA GPU / Colab / 云卡）
- [ ] E5 **必做**：**Part 1 `/saxpy`** — CUDA 入门（`cudaMalloc` / `cudaMemcpy` / `<<<grid, block>>>`）与 Host–Device 拷贝开销、带宽实测（配合 3.1）。
- [ ] E6 **必做**：**Part 2 `/scan`（`exclusive_scan`）** — 并行前缀和（Blelloch 上扫/下扫），掌握 GPU 数据并行思维核心原语（配合 3.2）。
- *选做*：**Part 2 `find_repeats`**（基于前缀和做并行数组压缩/筛选）。
- *跳过*：**Part 3 `/render`**（Tile 圆渲染器，调试与工程量极大，速通跳过）。

### A4 & Extra Credit（挂钩 Ch06 / 选学）
- *选做*：**A4 Part 1 `PageRank`**（OpenMP 轻量体验 `#pragma omp parallel for` 与原子更新；macOS 需 `libomp` 或 Linux GCC）。
- *跳过*：**A4 Part 2–4 BFS**（Top-Down / Bottom-Up / Hybrid，对应 L17 已暂缓）、**Extra Credit Fast MatMul**（高强度底层调优，速通不列入）。
<!-- /plan-progress -->

---

## 三、历史已完成阶段

### 初始化知识仓库（6/6）
- [x] P1 检查 Modern_CPP 的根目录、章节、小节、协作入口。
- [x] P2 读取用户协作指令并核对 CS149 Fall 2021 课程目录。
- [x] P3 创建根目录及各章导航、小节占位文件、练习导航。
- [x] P4 创建 STATE、PLAN、AUDIT、技能和来源地图。
- [x] P5 静态核对 Markdown 相对链接、文件命名及数量。
- [x] P6 接入目标 GitHub 仓库并上传框架，远端读回验证（提交：`725b088543b7de7a318802821feaf52ee6be756e`）。

### 1.1 并行计算的意义（L1 速览）收口（6/6）
- [x] 课件核对、5 张高清原图提取、双技能规范沉淀（`deliver-note`）与返修重写、独立终检及推送 `origin/main`（`1802589`）。

---

## 当前停点与下一步

- **1.1 收尾停点（2026-12-26）**：1.1 正式笔记已终验并同步至 `origin/main`（`1802589`）；用户已读完 `id1–id4`，`id5`（大规模并行与异构专用化）暂缓留待后续回看（按速成约定不记为缺陷）。
- **本轮规范更新**：已将“聊天汇报强制采用总体任务概览”写入 [plan-progress/SKILL.md](skills/plan-progress/SKILL.md)，并将速通精选 Assignment 计划（6 项必做 + 4 项选做）写入本计划。
- **下一轮待授权行动**：按用户选定顺序进入 **1.2 现代多核处理器（L2 · 必学）**（或待 Ch01 笔记完成后配套启动 A1 `E1`/`E2` 实战）。

## 验证记录

| 日期 | 对象 | 检查方式 | 结果 | 待验证 |
|---|---|---|---|---|
| 2026-12-13 | 本地框架 | 静态检查 Markdown 相对链接、命名和占位数量 | 通过 | GitHub 远端内容 |
| 2026-12-13 | 远端仓库 | GitHub API 检查完整文件树、读回关键文件；提交前核查全部相对文件链接 | 36 文件、14 个小节占位路径，原 LICENSE 保留 | 未逐篇读回全部 Markdown；具体课件尚未开始 |
| 2026-12-22 | L1 5 张配图 | 逐张视觉检查与 1-based PDF 页码交叉核对（verifier） | 通过（p.46/48/50/55/60） | 写入仓库后的图文相对路径与整体验证 |
| 2026-12-22 | 1.1 正式笔记与状态更新 | 独立验收 5 张配图、相对路径与 `#id1`–`#id5` 锚点、状态一致性、scratch 清理与 `git status`（verifier） | 通过 | 远端同步与用户学习完成度 |
| 2026-12-24 | 1.1 双技能规范返修落盘与状态更新 | 独立核验正式笔记五项写作硬门禁、5 张配图与锚点、`Chapter01/README.md` 索引同步、`PLAN/STATE/sources` 一致性及 scratch 清理（note-verifier） | 通过（ALL CHECKS PASS） | 远端同步与用户学习完成度 |
| 2026-12-26 | 1.1 远端同步与收尾盘点 | 核对 `git log` / `git status` 与四份追踪文档；同步更新 `plan-progress` 总体概览规范与速通 Assignment 计划 | `1802589` 已同步 `origin/main`；1.1 收口完成 | 本次 `agent/` 更新待用户确认是否提交推送 |

关联：[AUDIT A1](AUDIT.md#a1)。
