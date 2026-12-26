# AGENTS.md

本仓库是 CS149 并行计算中文学习笔记。正式成果按章节组织，`agent/` 保存内部协作资料。

## 接手任务

1. 核对用户本轮要求，阅读 [STATE](agent/STATE.md)、[PLAN](agent/PLAN.md)。
2. 按任务读取下方技能和相关 [AUDIT](agent/AUDIT.md) 条目。
3. 打开实际笔记与 [课程来源地图](agent/sources/cs149.md)，核对真实现场。

| 工作 | 技能 |
|---|---|
| 逐篇整理、审阅与写入 | [deliver-note](agent/skills/deliver-note/SKILL.md) |
| 为二维切分、硬件布局、多队列拓扑等难点编程绘制高清配图 | [draw-note-diagram](agent/skills/draw-note-diagram/SKILL.md) |
| 逐知识点来源核对 | [trace-note-sources](agent/skills/trace-note-sources/SKILL.md) |
| 任务计划、进度与验收 | [plan-progress](agent/skills/plan-progress/SKILL.md) |

项目技能需按链接显式读取，是否自动读取本入口取决于所用工具。环境存在全局 `course-notes-generator` 时，起草或返修笔记前必须显式读取并与 `deliver-note` 共同生效。

## 协作方式

仓库框架已完成，后续按 4 阶段穿插路线逐篇学习、逐篇整理；默认先展示草稿、由用户确认后写入。未授权不得改写既有正式笔记、批量补写或删除。正式笔记制作、极简实战、用户学习理解与远端同步四条进度严格分开记录。章节编号为仓库内部编号，Lecture 编号保持官方版本。

文件命名、双语术语、正文模板和 7 项硬门禁见 [deliver-note](agent/skills/deliver-note/SKILL.md)。不要将未整理的占位文件标记为已完成。

## 全仓导航排版与链接卫生约定

- **小节笔记返回栏**：每篇正式笔记在标题与导语正下方（`## 🧠 核心概念总览` 上方）及文末均保留单行返回栏：`[← 返回本章导航](./README.md) · [↑ 返回根目录](../README.md)`；严禁在开头添加复述目录的 `## 🗺️ 知识体系图` 思维导图。
- **章节 `README.md` 跨章导航栏**：每份章节 `README.md` 在顶部（标题与导语下方、`## 📑 小节导航` 上方）与底部均保留单行跨章及回总目录导航栏：`[← 上一章](...) · [↑ 返回总目录](../README.md) · [→ 下一章](...)`（第 1 章省上一章，第 6 章省下一章）。
- **链接卫生硬门禁**：
  - 链接文本中若包含方括号或括号代码（例如 `` `[capture](params)` ``）必须套反引号，防止 GFM 截断成死链；
  - 禁止不可见变体选择符 `U+FE0F` 混入显式锚点；
  - 任何目录或文件调整大小写必须走两步 `git mv`（先改临时名再改目标名），验收时同步核查磁盘 `os.listdir()` 与 `git ls-files` 精确大小写一致。
