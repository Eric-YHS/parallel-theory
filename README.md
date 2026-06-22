# 并行程序设计与算法 - 期末复习笔记

本仓库用于整理《并行程序设计与算法》课程 PPT 中出现的知识点，服务于期末闭卷复习。

整理原则：

1. **严格依据 PPT**：只整理 PPT 明确出现的内容，不把教材内容擅自扩展成“老师可能会考”的范围。
2. **不漏页、不漏点**：按 PPT 页码逐页覆盖，再抽象成复习模块。
3. **考试导向**：凡是与考试范围、课程模块、考核形式有关的内容，单独标出。
4. **后续可追加**：每份 PPT 对应一篇笔记，并在本 README 汇总。

## 已整理 PPT

| 序号 | PPT / PDF | 主题 | 笔记 | 复习清单 |
|---|---|---|---|---|
| 00 | `0_overview (1).pdf` | 课程简介、课程内容、教材、考核方式 | [`notes/00-overview.md`](notes/00-overview.md) | [`exam/00-overview-checklist.md`](exam/00-overview-checklist.md) |
| 01 | `1_why_parallel (1).pdf` | 为什么要并行计算、串行性能瓶颈、并行系统、数据并行/任务并行、并行框架与术语 | [`notes/01-why-parallel.md`](notes/01-why-parallel.md) | [`exam/01-why-parallel-checklist.md`](exam/01-why-parallel-checklist.md) |

## 课程总览

课程名称：**并行程序设计与算法**。

这门课面向没有接触过并行计算的学生，目标是掌握并行计算的基本原理，了解若干经典框架和算法。

从课程简介 PPT 来看，复习主线可以先按以下 8 个模块建立框架：

1. 并行计算的有关概念
2. 并行计算系统的硬件和软件
3. 并行程序的性能评价方法和设计思想
4. 多机多核条件下消息传递接口 MPI 的基本原理
5. 单机多核条件下的 Pthread 应用
6. 单机多核条件下的 OpenMP 应用
7. 异构编程 CUDA 的基本知识和方法
8. 典型的并行算法

## 当前重点

第 1 讲 `1_why_parallel (1).pdf` 是整门课的动机篇，需要重点掌握：

- 串行程序性能公式：`Execution time = Instructions/Program × Cycles/Instruction × Time/Cycle`。
- `Performance ∝ Clock Rate / CPI`。
- 频率缩放结束、ILP 依赖墙、Moore's Law 和 Dennard scaling 的失效。
- Power Density Wall / Thermal Wall 与多核时代的到来。
- 为什么串行程序通常不能自动受益于多核。
- 为什么自动并行化困难，很多时候要重新设计并行算法。
- 求和例子中 `O(p)` 的 master 汇总和 `O(ln p)` 的树形归约。
- 数据并行、任务并行、communication、load balancing、synchronization。
- MPI、OpenMP、Pthreads、CUDA 与共享内存/分布式内存/混合系统的对应关系。
- concurrent、parallel、distributed 三个术语的区别。

## 期末复习重点提醒

- **期末考试占 60%**。
- **期末考试为闭卷**。
- 平时作业占 40%，包括编程、理论和考勤。
- 作业通过超算习堂平台 `easyhpc.net` 在线提交。

## 仓库结构

```text
parallel-theory/
├── README.md
├── notes/
│   ├── 00-overview.md
│   └── 01-why-parallel.md
└── exam/
    ├── 00-overview-checklist.md
    └── 01-why-parallel-checklist.md
```

## 后续整理规范

后续每加入一份 PPT，建议按以下格式命名：

```text
notes/02-xxx.md
notes/03-xxx.md
...
exam/02-xxx-checklist.md
exam/03-xxx-checklist.md
...
```

每篇笔记统一包含：

1. PPT 定位
2. 逐页知识点
3. 课程/考试相关信息
4. 术语表
5. 复习清单
6. 容易漏掉的细节
7. 逐页覆盖表
