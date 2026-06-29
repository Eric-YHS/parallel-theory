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
| 02 | `2_parallel_hw_sw_part1(1).pdf` | 并行硬件和并行软件：von Neumann 架构、进程/线程/多任务、Cache、虚拟内存、ILP、硬件多线程、CPU/Core/Processor、并发与并行 | [`notes/02-parallel-hw-sw-part1.md`](notes/02-parallel-hw-sw-part1.md) | [`exam/02-parallel-hw-sw-part1-checklist.md`](exam/02-parallel-hw-sw-part1-checklist.md) |
| 02b | `3_parallel_hw_sw_part2.pdf` | 并行硬件和并行软件：Flynn 分类法、SIMD/SIMT、MIMD 共享/分布式内存、MPP/COW、互连网络、Cache coherence、False sharing | [`notes/02-parallel-hw-sw-part2.md`](notes/02-parallel-hw-sw-part2.md) | [`exam/02-parallel-hw-sw-part2-checklist.md`](exam/02-parallel-hw-sw-part2-checklist.md) |
| 03 | `03-MPI.pdf` | 用 MPI 进行分布式内存编程：MPI 基础、点对点通信、梯形积分、集合通信、数据分布、派生数据类型、性能评价、并行排序与安全性 | [`notes/03-mpi.md`](notes/03-mpi.md) | [`exam/03-mpi-checklist.md`](exam/03-mpi-checklist.md) |
| 04 | `04-Pthreads.pdf` | 用 Pthreads 进行共享内存编程：Pthreads 基础、线程创建与回收、临界区、busy-waiting、mutex、semaphore、barrier、condition variable、read-write lock、cache coherence、false sharing、thread safety | [`notes/04-pthreads.md`](notes/04-pthreads.md) | [`exam/04-pthreads-checklist.md`](exam/04-pthreads-checklist.md) |
| 05 | `CUDA-4.pdf` | GPU Programming with CUDA：CUDA 内存结构、线程组织与数据组织、CUDA 内存模型、全局/常量/只读/纹理/共享内存、合并访问、bank conflict | [`notes/05-cuda-memory.md`](notes/05-cuda-memory.md) | [`exam/05-cuda-memory-checklist.md`](exam/05-cuda-memory-checklist.md) |
| 06 | `06-Development.pdf` | 并行程序开发：N-body 求解器、TSP 树搜索、Foster 方法、OpenMP/Pthreads/MPI 并行化、动态负载划分与分布式终止检测 | [`notes/06-development.md`](notes/06-development.md) | [`exam/06-development-checklist.md`](exam/06-development-checklist.md) |
| 07 | `CUDA-7.pdf` | GPU Programming with CUDA：CUDA 性能优化、全局内存对齐与合并访问、occupancy、线程块大小、分支与循环展开、矩阵转置、并行归约 | [`notes/07-cuda-optimization.md`](notes/07-cuda-optimization.md) | [`exam/07-cuda-optimization-checklist.md`](exam/07-cuda-optimization-checklist.md) |
| 08 | `05-OPENMP (1)(1).pdf` | 用 OpenMP 进行共享内存编程：OpenMP 基础、parallel/parallel for、scope、reduction、schedule、barrier、atomic、locks、thread safety | [`notes/08-openmp.md`](notes/08-openmp.md) | [`exam/08-openmp-checklist.md`](exam/08-openmp-checklist.md) |

## 课程总览

课程名称：**并行程序设计与算法**。

这门课面向没有接触过并行计算的学生，目标是掌握并行计算的基本原理，了解若干经典框架和算法。

从课程简介 PPT 来看，复习主线可以先按以下 8 个模块建立框架：

1. 并行计算的有关概念。
2. 并行计算系统的硬件和软件。
3. 并行程序的性能评价方法和设计思想。
4. 多机多核条件下消息传递接口 MPI 的基本原理。
5. 单机多核条件下的 Pthread 应用。
6. 单机多核条件下的 OpenMP 应用。
7. 异构编程 CUDA 的基本知识和方法。
8. 典型的并行算法。

## 当前重点

- 第 1 讲 `1_why_parallel (1).pdf`：串行性能瓶颈、功耗墙、多核动机、数据并行/任务并行、通信、负载均衡、同步、MPI/OpenMP/Pthreads/CUDA 的适用场景。
- 第 2 讲 `2_parallel_hw_sw_part1(1).pdf`：von Neumann 架构、进程/线程、cache、virtual memory、ILP、硬件多线程、CPU/core/processor、concurrent 与 parallel。
- 第 2 讲下半部分 `3_parallel_hw_sw_part2.pdf`：Flynn 分类法、SIMD/SIMT、MIMD、共享/分布式内存、互连网络、通信公式、cache coherence、false sharing。
- 第 3 讲 `03-MPI.pdf`：MPI 基础、点对点通信、梯形积分、集合通信、数据分布、派生数据类型、性能评价、并行排序、deadlock 与 `MPI_Sendrecv`。
- 第 4 讲 `04-Pthreads.pdf`：Pthreads 线程创建与回收、矩阵向量乘法、π 估计、race condition、busy-waiting、mutex、semaphore、barrier、condition variable、read-write lock、thread safety。
- OpenMP PPT `05-OPENMP (1)(1).pdf`：OpenMP API、`#pragma omp`、`parallel`、`parallel for`、变量 scope、`reduction`、循环依赖、odd-even sort、loop scheduling、barrier、atomic、named critical、locks、thread safety。
- 第 5 讲 `CUDA-4.pdf`：CUDA 线程组织、数据组织、内存模型、变量修饰符、local/global/unified/constant/texture/shared memory、coalesced access、bank conflict。
- 第 6 讲 `06-Development.pdf`：N-body、TSP、Foster 方法、OpenMP/Pthreads/MPI 并行化、动态负载划分、MPI send modes、distributed termination detection。
- 第 7 讲 `CUDA-7.pdf`：CUDA 性能优化、Profiler、访存合并、occupancy、线程块大小、分支优化、矩阵转置、并行归约、Amdahl's Law、Brent theorem。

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
│   ├── 01-why-parallel.md
│   ├── 02-parallel-hw-sw-part1.md
│   ├── 02-parallel-hw-sw-part2.md
│   ├── 03-mpi.md
│   ├── 04-pthreads.md
│   ├── 05-cuda-memory.md
│   ├── 06-development.md
│   ├── 07-cuda-optimization.md
│   └── 08-openmp.md
└── exam/
    ├── 00-overview-checklist.md
    ├── 01-why-parallel-checklist.md
    ├── 02-parallel-hw-sw-part1-checklist.md
    ├── 02-parallel-hw-sw-part2-checklist.md
    ├── 03-mpi-checklist.md
    ├── 04-pthreads-checklist.md
    ├── 05-cuda-memory-checklist.md
    ├── 06-development-checklist.md
    ├── 07-cuda-optimization-checklist.md
    └── 08-openmp-checklist.md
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

1. PPT 定位。
2. 逐页知识点。
3. 课程/考试相关信息。
4. 术语表。
5. 复习清单。
6. 容易漏掉的细节。
7. 逐页覆盖表。
