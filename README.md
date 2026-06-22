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
- cache 映射：fully associative、direct mapped、n-way set associative、LRU。
- 程序访问顺序对 cache 的影响，尤其是二维数组按行/按列访问差异。
- virtual memory、swap space、page、virtual address、page table、TLB、page fault。
- ILP 中 pipelining、multiple issue、static/dynamic scheduling、superscalar、speculation。
- hardware multithreading 中 fine-grained、coarse-grained、SMT 的区别。
- CPU / core / processor / multiprocessor / multicore / SMP 的层次关系。
- concurrent 与 parallel 的区别：in progress at the same time vs executing simultaneously。

第 2 讲下半部分 `3_parallel_hw_sw_part2.pdf` 是并行系统结构篇，需要重点掌握：

- Flynn 分类法：SISD、SIMD、MISD、MIMD 的指令流/数据流数量和例子。
- SIMD 的数据级并行、阵列计算机、向量计算机、interleaved memory、strided access、scatter/gather。
- SIMT 与 SIMD 的区别，以及 GPU 为什么不是纯 SIMD。
- MIMD 按内存组织方式分为 shared memory 和 distributed memory。
- Shared memory 中 CSM/SMP/UMA 与 DSM/NUMA、ncNUMA、ccNUMA 的区别。
- Distributed memory 中 MPP 与 COW/WSC 的结构和应用差异。
- 互连网络 ICN 的四个范围：WAN、LAN、SAN、On-Chip Network。
- 拓扑指标：diameter、average distance、degree、bisection width、bisection bandwidth。
- direct/indirect interconnect、ring、toroidal mesh、hypercube、omega network。
- 通信公式：`Message transmission time = l + n / b`。
- Cache coherence problem、cache coherence protocol、snooping、directory-based coherence。
- False sharing：不同数组元素落在同一 cache line 时导致不必要一致性开销。

第 3 讲 `03-MPI.pdf` 是 MPI 分布式内存编程篇，需要重点掌握：

- distributed memory 与 shared memory 的结构差异，以及 MPI 的消息传递模型。
- rank、communicator、`MPI_COMM_WORLD`、SPMD。
- MPI 程序骨架：`MPI_Init`、`MPI_Finalize`、`MPI_Comm_size`、`MPI_Comm_rank`。
- 编译和运行：`mpicc -g -Wall -o ...` 与 `mpiexec -n ...`。
- 点对点通信：`MPI_Send`、`MPI_Recv`、tag、message matching、`MPI_Status`、`MPI_Get_count`。
- 梯形积分法、MPI 并行划分、0 号进程汇总、`MPI_Reduce` 改写。
- 集合通信：`MPI_Reduce`、`MPI_Allreduce`、`MPI_Bcast`、`MPI_Scatter`、`MPI_Gather`、`MPI_Allgather`。
- collective communication 必须所有进程以兼容参数、相同顺序调用；不使用 tag。
- 数据分布：block、cyclic、block-cyclic partitioning。
- 派生数据类型与 `MPI_Type_create_struct`、`MPI_Get_address`、`MPI_Aint`、`MPI_Type_commit`、`MPI_Type_free`。
- 性能评价：`MPI_Wtime`、`MPI_Barrier`、speedup、efficiency、strong/weak scalability。
- 并行 odd-even transposition sort 与 MPI 安全性、`MPI_Ssend`、ring communication deadlock、`MPI_Sendrecv`。

第 4 讲 `04-Pthreads.pdf` 是 Pthreads 共享内存编程篇，需要重点掌握：

- shared memory system：多个 CPU/core 经 interconnect 访问同一 memory。
- process 与 thread 的区别；同一进程内多线程共享全局变量。
- POSIX Threads / Pthreads、`pthread.h` 与 `-lpthread`。
- `pthread_t`、`pthread_create`、线程函数 `void* f(void*)`、`pthread_join`。
- 矩阵向量乘法的按行划分。
- π 的 Leibniz 级数估计，以及多个线程更新共享 `sum` 产生 race condition。
- critical section、busy-waiting、mutex、semaphore、barrier、condition variable、read-write lock。
- cache coherence 与 false sharing。
- thread safety：`strtok` 非线程安全，多线程应使用 `strtok_r`。

第 5 讲 `CUDA-4.pdf` 是 CUDA 内存结构篇，需要重点掌握：

- CUDA 线程组织与数据组织可以互相独立。
- 矩阵相加中二维写法的 `x/y` 全局坐标、`dim3 block/grid`、边界判断，以及一维 `tid<n*m` 写法。
- 二级指针 `int **A` 只是访问方式，真实数据常是连续 `A_data`；`A[y][x]` 会增加内存访问次数。
- 局部性原则：时间局部性、空间局部性，以及多级内存层次结构的目的。
- CUDA 内存模型：每线程寄存器/本地内存，每 block 共享内存，所有线程全局/常量/纹理内存。
- CUDA 变量修饰符：无修饰符变量、无修饰符数组、`__shared__`、`__device__`、`__constant__` 的存储器、作用域、生存周期。
- 本地内存 local memory 的触发条件：未知索引本地数组、大本地数组、寄存器放不下的变量。
- 全局内存、unified memory、deep copy、coalesced access。
- 常量内存、只读缓存、纹理内存、共享内存、`__syncthreads()`、shared memory tile、bank conflict。
- 最终原则：全局/常量/只读/纹理/共享内存的选择取决于访问模式。

第 6 讲 `06-Development.pdf` 是并行程序开发篇，需要重点掌握：

- N-body problem 的输入输出、basic solver 串行伪代码、万有引力公式、牛顿第二定律与 Euler's Method。
- basic solver 与 reduced solver 的差异：计算量、通信复杂度和 race condition。
- OpenMP/Pthreads/MPI 版本中的并行划分、同步、通信与负载均衡。
- TSP 是 NP-complete，串行 DFS / 非递归 DFS / `NO_CITY` marker / tour-copy stack。
- best tour 更新的 `lock + test again` 模式。
- Pthreads/OpenMP tree search 的 static 与 dynamic partitioning。
- MPI static TSP 与 `MPI_Scatterv`、`MPI_Gatherv`、`MPI_Iprobe`、`NEW_COST_TAG`。
- MPI 四种 send mode：`MPI_Send`、`MPI_Ssend`、`MPI_Rsend`、`MPI_Bsend`。
- MPI dynamic partitioning、`MPI_Pack`、distributed termination detection、energy conservation termination detection。
- 最终 API 选择：内存需求、通信量、shared/distributed memory、OpenMP vs Pthreads 同步复杂度。

第 7 讲 `CUDA-7.pdf` 是 CUDA 性能优化篇，需要重点掌握：

- 优化心态：现实优化曲线前期慢、中间找到瓶颈后快速提升、后期进入平台期。
- 正确入手点：Visual Profiler，先找瓶颈再优化。
- CUDA 常见瓶颈：CPU-GPU transfer、coalescence、cache inefficiency、register spilling、divergent access、occupancy、instruction、divergence、compute intensity。
- CPU cache line 与连续访问：64B cache line、row-major、按行访问 `5.414s` vs 按列访问 `35.708s`。
- 矩阵乘法访问顺序：`i-j-k` 版本 `231.348s`，`i-k-j` 版本 `72.557s`。
- 对齐：非对齐访问可能跨两个 cache lines；`__align__(n)` 中 `n` 必须为 2 的幂。
- 全局内存读取缓存路径：一级/二级缓存、常量缓存、只读缓存；`__constant__`、`__ldg()`、`const __restrict__`。
- L1 cache line 为 128B，L2 cache line 为 32B；所有全局内存访问都经过 L2。
- 合并访问：理想连续对齐访问、非对齐访问、stride 访问对应的 transaction 数和总线利用率。
- AoS vs SoA：AoS 可能等价于固定步长访问，SoA 更利于相邻线程连续访问。
- L1 合并访问：`-Xptxas -dlcm=ca/cg`；GPU L1 只优化空间局部性；全局写入只能通过 L2。
- Occupancy：活跃线程束数量 / 最大活跃线程束数量；受寄存器、共享内存、block 线程数影响；不是越高越好。
- 线程块大小：block 内线程数应为 warp size 32 的整数倍；理解 waves and tails。
- 分支优化：抽取分支共同任务；循环展开可减少循环、同步和辅助指令开销。
- 矩阵转置：直接 GPU 转置存在非合并写；shared memory tile 可让全局读写都合并；padding 一列可把 stride 从 16 变为 17，消除 bank conflict。
- 并行归约：目标是带宽而不是 GFLOP/s；G80 峰值带宽 `86.4 GB/s`。
- 归约 7 版优化：分支分化 -> bank conflict -> sequential addressing -> global load 时先加 -> 展开最后 warp -> 完全展开 -> 每线程多个元素。
- 归约性能表：`8.054ms/2.083GB/s` 到 `0.268ms/62.671GB/s`，累计 `30.04x`；32M elements 可达约 `73GB/s`。
- `volatile` 在 `warpReduce` 中的意义：避免共享内存中间值被编译器缓存或重排。
- Amdahl's Law 与 Brent theorem：`t(n)=O(W(n)/p+T(n))`；解释 algorithm cascade 和每线程处理多个元素。
- 最后总结：内存对齐与合并访问、分支分化、存储体冲突、掩盖延迟；优化策略是设定目标、了解硬件、优化占用率、选择性应用串行优化。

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
│   └── 07-cuda-optimization.md
└── exam/
    ├── 00-overview-checklist.md
    ├── 01-why-parallel-checklist.md
    ├── 02-parallel-hw-sw-part1-checklist.md
    ├── 02-parallel-hw-sw-part2-checklist.md
    ├── 03-mpi-checklist.md
    ├── 04-pthreads-checklist.md
    ├── 05-cuda-memory-checklist.md
    ├── 06-development-checklist.md
    └── 07-cuda-optimization-checklist.md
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
