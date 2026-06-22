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

第 4 讲 `04-Pthreads.pdf` 是 Pthreads 共享内存编程篇，需要重点掌握：

- shared memory system：多个 CPU/core 经 interconnect 访问同一 memory。
- process 与 thread 的区别：thread 是 light-weight process；同一进程内多线程共享全局变量。
- POSIX Threads / Pthreads 的定义、适用系统、`pthread.h` 与 `-lpthread`。
- Pthreads Hello World：`pthread_t`、`pthread_create`、线程函数 `void* f(void*)`、`pthread_join`。
- `pthread_t` 是 opaque object；`pthread_create` 的 `attr_p` 本讲传 `NULL`。
- 矩阵向量乘法的按行划分：`local_m`、`my_first_row`、`my_last_row`。
- π 的 Leibniz 级数估计，以及多个线程更新共享 `sum` 产生 race condition。
- critical section 的定义：更新共享资源且一次只能一个线程执行的代码块。
- busy-waiting：用 flag + 空 while 控制顺序，但浪费 CPU，线程数大于 core 数时表现很差，且可能受编译器优化影响。
- mutex：`pthread_mutex_t`，`pthread_mutex_init/lock/unlock/destroy`，只保证互斥，不保证顺序。
- semaphore：`sem_t`，`sem_init/sem_wait/sem_post/sem_destroy`，不属于 Pthreads，需 `<semaphore.h>`；`pshared=0` 表示进程内线程共享。
- producer-consumer / message sending：每线程一个 semaphore 初始为 0，发送后 `sem_post(dest)`，接收前 `sem_wait(my_rank)`。
- barrier：所有线程到达同步点后才继续；可用于计时最慢线程和调试。
- condition variable：总与 mutex 关联；`pthread_cond_wait` 会释放 mutex 并阻塞，被唤醒后重新获得 mutex。
- read-write lock：`Member` 用读锁，`Insert/Delete` 用写锁；读多写少时优势明显，写多时接近单 mutex。
- cache coherence 与 false sharing：缓存一致性以 cache line 为单位，多个线程写同一 cache line 中不同变量也会拖慢性能。
- thread safety：`strtok` 因 static cached state 非线程安全，多线程应使用 `strtok_r`；`random`、`localtime` 也可能不安全。

第 5 讲 `CUDA-4.pdf` 是 CUDA 内存结构篇，需要重点掌握：

- CUDA 线程组织与数据组织可以互相独立：二维矩阵可用一维连续数组存储，二维 grid/block 不一定最高效。
- 矩阵相加中二维写法的 `x/y` 全局坐标、`dim3 block/grid`、边界判断，以及一维 `tid<n*m` 写法。
- 二级指针 `int **A` 只是访问方式，真实数据常是连续 `A_data`；`A[y][x]` 会增加内存访问次数。
- 局部性原则：时间局部性、空间局部性，以及多级内存层次结构的目的。
- CUDA 内存模型：每线程寄存器/本地内存，每 block 共享内存，所有线程全局/常量/纹理内存。
- CUDA 变量修饰符：无修饰符变量、无修饰符数组、`__shared__`、`__device__`、`__constant__` 的存储器、作用域、生存周期。
- 本地内存 local memory 的触发条件：未知索引本地数组、大本地数组、寄存器放不下的变量；物理上与全局内存同区域。
- 不同 GPU 架构中 L1、共享内存、只读/纹理缓存组织不同；要用 `cudaGetDeviceProperties` 查询硬件。
- 全局内存：动态 `cudaMalloc/cudaMemcpy/cudaFree` 与静态 `__device__`、`cudaMemcpyToSymbol/FromSymbol`。
- unified memory：`cudaMallocManaged` 简化编程，但只是虚拟统一，仍需 PCIe/NVLINK，效率可能低于手动管理。
- deep copy：含指针结构体需要拷贝外层结构和指针指向数据；可用 index + 连续数据数组减少拷贝复杂度。
- 合并访问 coalesced access：warp 内线程访问连续 global memory 地址最有利；列优先访问可能无法合并。
- 常量内存：少量只读数据、SM 常量缓存、`__constant__`、`cudaMemcpyToSymbol`、warp 同地址广播快、多地址串行慢。
- 常量内存 vs 宏定义：宏定义适合编译后不再修改；常量内存适合运行时设置但 kernel 执行中不变。
- 卷积适合常量内存：滤波器小，warp 内线程访问相同 filter 位置。
- 只读缓存：`__ldg()` 与 `const __restrict__`；常量缓存适合统一读取，只读缓存适合分散读取。
- 纹理内存：高维空间局部性、texture fetch units、绑定纹理/无绑定 texture object、`tex1Dfetch`、`tex2D`。
- 纹理参数：Datatype、Type、ReadMode；二维绑定中 pitch 是内存对齐/行跨度，不是分配空间大小。
- address mode：Clamp、Border、Wrap、Mirror；filter mode：Linear、Point。
- 共享内存：片上、可编程缓存、block 内共享、显式载入/同步、不能同步不同 block。
- stencil 一阶偏导：六阶中心差分、7 点窗口、朴素 `BDIM*6` global 读 vs 实际 `BDIM+6` 数据，shared memory + halo 优化。
- `__syncthreads()` 必须放在 shared memory 装载之后、计算之前。
- 矩阵乘法使用 shared memory tile，global memory traffic 潜在减少 `Width`。
- shared memory 静态/动态分配：`__shared__ int smem[N]`、`extern __shared__ int smem[]`，以及 launch 第三个参数。
- bank conflict：32 个 bank、同一 warp 内发生、多地址同 bank 串行、广播不冲突；步长 1 无冲突，步长 2 有 2-way，步长 3 无冲突。
- char shared memory 例子：步长 0.25 旧规则下有冲突，可增大步长或重排 index；当前 CUDA multicast 使步长小于 1 时已无冲突。
- 最终原则：全局/常量/只读/纹理/共享内存的选择取决于访问模式。

第 6 讲 `06-Development.pdf` 是并行程序开发篇，需要重点掌握：

- N-body problem 的输入输出，以及 basic solver 串行伪代码。
- 万有引力公式、总力公式、牛顿第二定律与 Euler's Method 更新。
- basic solver 与 reduced solver 的差异：计算量、通信复杂度和 race condition。
- OpenMP basic solver 中两个内部循环为什么无 race。
- OpenMP reduced solver 中 `critical`、per-particle lock、two-phase local forces 三种方案的取舍。
- block partition 与 cyclic partition 在 reduced first phase 中的负载均衡差异。
- Pthreads 版本中 private/local、global/shared、手动循环划分、显式 barrier。
- MPI basic solver 的 `Allgather local positions into global pos array`。
- MPI reduced solver 的 ring pass algorithm 及性能结论。
- TSP 是 NP-complete，串行 DFS / 非递归 DFS / `NO_CITY` marker / tour-copy stack。
- best tour 更新的 `lock + test again` 模式。
- Pthreads/OpenMP tree search 的 static 与 dynamic partitioning。
- OpenMP emulated condition wait 是 busy-waiting。
- MPI static TSP 中 `MPI_Scatterv`、`MPI_Gatherv`、`MPI_Iprobe` 和 `NEW_COST_TAG`。
- MPI 四种 send mode：`MPI_Send`、`MPI_Ssend`、`MPI_Rsend`、`MPI_Bsend`。
- MPI dynamic partitioning 中 work request、`MPI_Pack`、distributed termination detection。
- `oow` 副本终止检测为什么会错，以及 energy conservation termination detection。
- 最终 API 选择：内存需求、通信量、shared/distributed memory、OpenMP vs Pthreads 同步复杂度。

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
│   └── 06-development.md
└── exam/
    ├── 00-overview-checklist.md
    ├── 01-why-parallel-checklist.md
    ├── 02-parallel-hw-sw-part1-checklist.md
    ├── 02-parallel-hw-sw-part2-checklist.md
    ├── 03-mpi-checklist.md
    ├── 04-pthreads-checklist.md
    ├── 05-cuda-memory-checklist.md
    └── 06-development-checklist.md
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
