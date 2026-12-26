# 💪 Assignment 2 升级实战（阶段 2 实战：E2 — 完整 C++ 线程池）

> 极简速通计划（暂定，可调整）；尚未执行。预计耗时：v1 约 2.5–3.5 小时（学完 Ch02 + Ch05 后动手；也可学完 Ch02 先做 v1、学完 Ch05 补 v2 加固）。

- **必做（E2，直供 `kopiDB`）**：以 A2 Part A 的 `Sleeping` 线程池为地基，完善为独立、零依赖的单头文件现代 C++ 通用线程池：
  - **v1 完整可用版（必做）**：常驻工作线程 + `mutex`/`condition_variable` 休眠唤醒 + `submit(fn, args...) -> std::future<R>` 异步队列 + `parallel_for` 批量封装 + 无死锁优雅停机 + 基准测试。
  - **v2 数据库加固（按需选加，~1–1.5h）**：有界队列背压、队列状态监控、`alignas(64)` 防伪共享。
  - **v3 高吞吐进阶（纯可选）**：每线程本地队列 + Work-Stealing 或定时任务（视 `kopiDB` 压测需要）。
- **选做 / 跳过**：A1 `prog5_saxpy`（改在 E3 CUDA 体验带宽墙）、A2 Part B 异步 DAG 任务图。

[官方参考仓库](https://github.com/stanford-cs149/asst2) · [自学参考仓库](https://github.com/PKUFlyingPig/CS149-parallel-computing)。

[返回章节](../README.md)
