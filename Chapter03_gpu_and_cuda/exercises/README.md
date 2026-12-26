# 💪 Assignment 3（阶段 3 实战：E3）

> 极简速通计划（暂定，可调整）；尚未执行。预计耗时：~1–1.5 小时（学完 3.1 后立刻在 Colab / NVIDIA GPU 动手）。

- **必做（E3）**：**Part 1 `/saxpy`** — 跑通 CUDA 最小闭环（`cudaMalloc` / `cudaMemcpy` / `<<<grid, block>>>`），对比含/不含 PCIe 拷贝耗时并测算显存带宽墙。
- **只看代码 / 选做**：对照参考仓库读懂 **Part 2 `/scan`（`exclusive_scan`）** 核心逻辑，不强求花 3–4 小时手调；`find_repeats` 选做。
- **跳过**：**Part 3 `/render`**（工程调试量极大，速通跳过）。

[官方参考仓库](https://github.com/stanford-cs149/asst3) · [自学参考仓库](https://github.com/PKUFlyingPig/CS149-parallel-computing)。

[返回章节](../README.md)
