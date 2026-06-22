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

第 2 讲 `2_parallel_hw_sw_part1(1).pdf` 是硬件/软件基础篇，需要重点掌握：

- von Neumann architecture 中 CPU、main memory、interconnect 的关系，以及 von Neumann bottleneck。
- CPU 的 control unit、ALU、register、program counter。
- process 的定义、组成、独立地址空间，以及 thread、multitasking、time slice、forking、joining。
- cache 的基本机制：cache line、局部性、L1/L2/L3、cache hit/miss。
- cache 写策略：write-through、write-back、dirty line、write-allocate、write-around。
- cache 映射：fully associative、direct mapped、n-way set associative、LRU，以及 16-line memory 到 4-line cache 的映射表。
- 程序访问顺序对 cache 的影响，尤其是二维数组按行/按列访问差异。
- virtual memory 的机制、swap space、page、virtual address、page table、TLB、page fault。
- ILP 中 pipelining、multiple issue、static/dynamic scheduling、superscalar、speculation。
- 7-stage 浮点加法流水线中 1000 次加法从 7000 ns 变为 1006 ns 的原因。
- hardware multithreading 中 fine-grained、coarse-grained、SMT 的区别。
- CPU / core / processor / multiprocessor / multicore / SMP 的层次关系。
- 单进程可通过多线程运行在多个 core；单线程不能同时运行在多个 core，但可迁移并可利用 ILP。
- concurrent 与 parallel 的区别：in progress at the same time vs executing simultaneously。

第 2 讲下半部分 `3_parallel_hw_sw_part2.pdf` 是并行系统结构篇，需要重点掌握：

- Flynn 分类法：SISD、SIMD、MISD、MIMD 的指令流/数据流数量和例子。
- SIMD 的数据级并行、阵列计算机、向量计算机，以及向量寄存器、interleaved memory、strided access、scatter/gather。
- SIMT 与 SIMD 的区别，以及 GPU 为什么不是纯 SIMD。
- MIMD 按内存组织方式分为 shared memory 和 distributed memory。
- Shared memory 中 CSM/SMP/UMA 与 DSM/NUMA、ncNUMA、ccNUMA 的区别。
- Distributed memory 中 MPP 与 COW/WSC 的结构和应用差异。
- COW vs HPC：通信网络/芯片、并行粒度、负载模式的区别。
- 互连网络 ICN 的四个范围：WAN、LAN、SAN、On-Chip Network。
- 拓扑指标：diameter、average distance、degree、bisection width、bisection bandwidth。
- 共享内存互连中的 bus interconnect 与 switched interconnect / crossbar。
- 分布式内存互连中的 direct interconnect、indirect interconnect、ring、toroidal mesh、hypercube、omega network。
- 通信公式：`Message transmission time = l + n / b`。
- Cache coherence problem、cache coherence protocol、I/S/M/O/F 状态、snooping、directory-based coherence。
- False sharing：不同数组元素落在同一 cache line 时导致不必要一致性开销。

第 3 讲 `03-MPI.pdf` 是 MPI 分布式内存编程篇，需要重点掌握：

- distributed memory 与 shared memory 的结构差异，以及 MPI 的消息传递模型。
- rank、communicator、`MPI_COMM_WORLD`、SPMD。
- MPI 程序骨架：`MPI_Init`、`MPI_Finalize`、`MPI_Comm_size`、`MPI_Comm_rank`。
- 编译和运行：`mpicc -g -Wall -o ...` 与 `mpiexec -n ...`。
- 点对点通信：`MPI_Send`、`MPI_Recv`、tag、message matching、`MPI_Status`、`MPI_Get_count`。
- `MPI_Send` 行为实现相关，`MPI_Recv` 阻塞，不能依赖 MPI buffering。
- 梯形积分法公式、串行伪代码、MPI 并行划分、0 号进程汇总、`MPI_Reduce` 改写。
- MPI I/O：通常 0 号进程读 `stdin`，再向其他进程分发。
- 集合通信：`MPI_Reduce`、`MPI_Allreduce`、`MPI_Bcast`、`MPI_Scatter`、`MPI_Gather`、`MPI_Allgather`。
- collective communication 必须所有进程以兼容参数、相同顺序调用；不使用 tag。
- 数据分布：block、cyclic、block-cyclic partitioning。
- 矩阵向量乘法：C row-major 存储、`MPI_Allgather` 得到完整 `x`、局部行计算 `local_y`。
- 派生数据类型：`MPI_Type_create_struct`、`MPI_Get_address`、`MPI_Aint`、`MPI_Type_commit`、`MPI_Type_free`。
- 性能评价：`MPI_Wtime`、`MPI_Barrier`、speedup、efficiency、strong/weak scalability。
- 并行 odd-even transposition sort：phase、partner、`MPI_PROC_NULL`。
- MPI 安全性：unsafe program、`MPI_Ssend`、ring communication deadlock、`MPI_Sendrecv`。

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
│   └── 03-mpi.md
└── exam/
    ├── 00-overview-checklist.md
    ├── 01-why-parallel-checklist.md
    ├── 02-parallel-hw-sw-part1-checklist.md
    ├── 02-parallel-hw-sw-part2-checklist.md
    └── 03-mpi-checklist.md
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
