---
name: draw-note-diagram
description: 当 CS149 并行计算笔记涉及二维空间切分、缓存行布局、硬件流水线/GPU 拓扑、多队列调度或双方案面积对比，且课件无清晰原图时，使用零依赖代码绘制 2× Retina 高清技术配图 PNG 并完成视觉自检。
---

# 高清技术配图绘制

## 1. 触发条件与选型边界

在 CS149 笔记起草或返修阶段，严格按以下优先级决定图示方式：

1. **第 1 优先级 — 提取课件高清原图**：先检查对应 Lecture PDF 是否已有清晰架构图、曲线图或芯片布局图；若有，优先高清导出原图至章节 `images/`，并在正文图注与 [来源地图](../../sources/cs149.md) 中标明 1-based PDF 页码与来源。
2. **第 2 优先级 — 主动编程绘制 2× Retina PNG（无需等用户催促）**：当课件无图、原图模糊/英文拥挤，或需要把“低效方案 vs 优化方案”同屏对比时，立即按本技能绘制高清 PNG：
   - **二维空间 / 网格 / 任务切分**：Mandelbrot 连续块 vs 交错行负载对比、矩阵分块（Tiling）、64 字节缓存行（Cache Line）与伪共享布局、内存对齐与填充。
   - **硬件架构 / 执行流水线 / 多队列拓扑**：多核 + SIMD 向量通道 + 超线程（SMT）时隙填充、GPU Grid / Block / Warp / SM 二维映射、线程池多本地双端队列与 Work-Stealing。
   - **依赖面积/位置/颜色一眼看懂的双方案对比**：Roofline 模型计算屋顶 vs 带宽屋顶、局部性优化前后访存热区对比。
3. **继续优先用 Mermaid**：线性步骤流程、条件分支、多线程交互时序图（`sequenceDiagram` / `flowchart LR`）或简短状态机。
4. **两条严禁**：
   - **严禁用 ASCII / Unicode 字符画**充当二维网格、内存布局或硬件结构图；
   - **严禁用文生图模型生成带中文标注的精确技术图**（易文字乱码、网格错位、比例失真）。

## 2. 五步绘制工作流

### 第 1 步：核查课件原图与归属
确认对应 Lecture PDF 确实缺少合适的清晰原图后，再启动自绘；并在 [来源地图](../../sources/cs149.md) 及笔记 `## 📚 来源` 节如实注明“配图由 Agent 据课件数据编程绘制”。

### 第 2 步：定画布尺寸、语义配色与四层信息结构
- **画布与清晰度**：逻辑画布 `1000–1080 × 640–780 pt`，**2 倍 Retina 缩放**输出（实际宽度 `2000+ px`），**纯白底色 `#FFFFFF`**（兼容明暗阅读主题）。
- **统一语义配色**：
  - 问题 / 冲突 / 瓶颈区：底色 `#FFFBFB`、边框 `#FECACA`、高亮 `#FB923C` / `#DC2626`；
  - 优化 / 均衡 / 结果区：底色 `#F7FEFA`、边框 `#A7F3D0`、高亮 `#10B981` / `#047857`；
  - 主体输入 / 计算单元：主色 `#3B82F6`、深强调 `#1D4ED8`；
  - 文本与细网格：Slate 灰系（标题 `#0F172A`、正文 `#334155`、辅助标注 `#64748B`、网格线 `#CBD5E1`）。
- **四层信息结构**：
  1. 顶部：主标题 + 比例尺/前提副标；
  2. 中部：左右或上下对比圆角卡片（左上方案名 + 右上结论胶囊）；
  3. 图形区：等比例精确网格、块、箭头与坐标标注；
  4. 底部：3–4 条极短结论卡，不堆长句。

### 第 3 步：零依赖代码渲染高清 PNG
- **macOS 首选（系统原生 `AppKit` / `CoreGraphics`，零网络与第三方依赖）**：
  - 在 `/tmp/` 编写简短 Objective-C 绘图程序并编译运行：
    ```bash
    clang -fobjc-arc -framework Foundation -framework AppKit /tmp/gen_diagram.m -o /tmp/gen_diagram && /tmp/gen_diagram <out.png>
    ```
  - 字体优先 `PingFangSC-Semibold`（标题/标签）与 `PingFangSC-Regular`（正文/注释），等宽代码用 `Menlo-Regular`。
  - **两条必避的 macOS CoreGraphics 血泪坑**：
    1. **防文字上下倒立**：创建 `NSBitmapImageRep` 后，必须先对 `CGContextRef` 执行 `CGContextTranslateCTM(cg, 0, H); CGContextScaleCTM(cg, 1.0, -1.0);`，再包装为 **`[NSGraphicsContext graphicsContextWithCGContext:cg flipped:YES]`** 并设为当前上下文——切勿仅用 `NSAffineTransform` 翻转，否则 `NSString drawInRect:` 会画出倒立镜像文字！
    2. **浮层标签与胶囊底色必须 100% 不透明（`alpha = 1.0`）**，防止底层网格线或辅助线穿透文字。
- **非 macOS 兜底**：使用 Python `Pillow` / `matplotlib` 或 `SVG → rsvg-convert` 遵循同一画布、配色与 2× 缩放规范输出高清 PNG。

### 第 4 步：强制视觉自检（严禁盲发）
生成 PNG 后，**必须立刻使用 `read_file` 打开图片肉眼核查**：
- 所有中文/英文/数字正向无倒立、无乱码、无截断溢出；
- 网格、箭头、卡片边距对齐，无文字遮挡或线穿字；
- 遮住笔记正文，10 秒内能直接看懂核心对比或结构机制。
发现哪怕像素级瑕疵，立刻修正代码重绘并再次 `read_file` 复检，通过后才允许交付。

### 第 5 步：草稿区与正式区隔离 + 临时产物清理
- **草稿阶段**：输出至会话产物/缓存目录 `<artifactDir>/images/<descriptive_snake_case>.png`（如 `note_2_1_static_vs_interleaved.png`），**绝不提前写入仓库工作区**；
- **用户批准落盘后**：复制至对应章节 `ChapterNN_topic/images/<descriptive_snake_case>.png`，笔记内使用相对路径 `![简洁图题](./images/<name>.png)`（或 `images/<name>.png`）引用；
- **立即清理**：删除 `/tmp/` 下的临时 `.m`/`.py` 源码与编译二进制，以及会话缓存目录中的临时图稿，不留垃圾文件。
