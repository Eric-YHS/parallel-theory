# 02 并行硬件和并行软件：逐页覆盖表与复习清单

> 用途：确认 `2_parallel_hw_sw_part1(1).pdf` 中出现的每一页内容都已在结构化笔记中覆盖。  
> 主笔记：[`../notes/02-parallel-hw-sw-part1.md`](../notes/02-parallel-hw-sw-part1.md)

## 逐页覆盖表

| 页码 | PPT 内容 | 已整理到主笔记的位置 |
| --- | --- | --- |
| 1 | 标题：并行硬件和并行软件；Chap 2.1, 2.2；教师王桢 | 来源说明 |
| 2 | 目录：von Neumann architecture；内存和处理器分离是瓶颈；processes / multitasking / threads；caching；virtual memory；ILP；hardware multithreading | 0 总目录与学习主线 |
| 3 | von Neumann architecture：CPU/core/processor 通过 interconnect/bus 读写 main memory；分离原因；优点 cost/capacity、modularity/flexibility、scalability | 1.1-1.2 |
| 4 | CPU：control unit 与 ALU；register；program counter | 1.3 |
| 5 | Main memory：locations；存储 instructions 和 data；address 与 contents | 1.4 |
| 6 | Interconnect：连接 CPU 和 memory；传 address/data/control；bandwidth/latency；shared vs switched fabric；多核重要性 | 1.5 |
| 7 | Memory → CPU 的 fetch/read | 1.6 |
| 8 | CPU → Memory 的 write/store | 1.6 |
| 9 | von Neumann bottleneck 图示 | 1.7 |
| 10 | 目录页：进入 processes, multitasking, and threads；理解 OS 基本机制 | 2 章引入 |
| 11 | OS process 定义；进程组成：可执行程序、地址空间隔离、资源描述符、安全信息、状态信息；典型虚拟内存布局 | 2.1-2.2 |
| 12 | Threading：线程属于进程；把程序划分为独立任务；一个线程阻塞时另一个线程可运行 | 2.3 |
| 13 | Multitasking：单处理器上制造多程序同时运行错觉；time slice；轮流运行 | 2.4 |
| 14 | 一个进程和两个线程；master thread；starting thread = forking；terminating thread = joining | 2.5 |
| 15 | 目录页：进入 caching；掌握基本工作机制 | 3 章引入 |
| 16 | Cache 基本定义；CPU cache 通常在同一芯片或更快访问位置 | 3.1 |
| 17 | Cache 保存最近主存数据副本；不是新地址空间；cache line；常见 64B；容量有限会 eviction；并行代码可扩展性受 cache 影响 | 3.2 |
| 18 | Spatial locality 与 temporal locality；数组求和例子 `sum += z[i]` | 3.3 |
| 19 | Cache levels：L1/L2/L3；L1 最小最快；L3 最大最慢且常跨核心共享 | 3.4 |
| 20 | Cache hit 定义；fetch x 命中示意 | 3.5 |
| 21 | Cache miss 定义；L1 miss 与 L2 hit 的可能性；从 main memory 取 x 示意 | 3.5 |
| 22 | Coherence with memory；write-through；write-back；dirty line 被替换时写回 | 3.6 |
| 23 | Store miss；write-allocate / fetch-on-write；write-around / no-write-allocate；写回沿层次逐级传播 | 3.7 |
| 24 | Cache mappings：fully associative、direct mapped、n-way set associative | 3.8 |
| 25 | n-way set associative；多个主存 line 映射到多个位置；需要 replacement/eviction 策略；LRU | 3.10 |
| 26 | 表 2.1：16-line main memory 到 4-line cache 的 fully associative / direct mapped / 2-way 映射 | 3.9 |
| 27 | Caches and programs；两个循环顺序；`A[MAX][MAX]`、`x[MAX]`、`y[MAX]`；cache line 按行存放 A 元素 | 3.11 |
| 28 | 目录页：进入 virtual memory；掌握基本工作机制 | 4 章引入 |
| 29 | Virtual memory 定义：进程以为自己有大、连续、私有虚拟地址空间；OS+hardware 映射到 RAM 和 SSD/HDD；motivation | 4.1-4.2 |
| 30 | Virtual memory 利用空间/时间局部性；只把 active parts 放在主存 | 4.3 |
| 31 | Swap space；pages；页较大；常见固定 page size 4-16 KB | 4.4 |
| 32 | program A/B/C 的页映射到 main memory 的图示 | 4.5 |
| 33 | Virtual address；程序使用虚拟地址；虚拟页号映射到物理地址；page table | 4.6-4.7 |
| 34 | 表 2.2：Virtual address 分为 Virtual Page Number 与 Byte Offset；位 31..12 和 11..0 | 4.6 |
| 35 | TLB：页表可能增加运行时间；处理器中的地址翻译 cache；典型 16-512 entries；page fault | 4.8-4.9 |
| 36 | 目录页：进入 instruction-level parallelism；掌握基本工作机制 | 5 章引入 |
| 37 | ILP 定义：多个处理器组件/functional units 同时执行指令以提升性能 | 5.1 |
| 38 | ILP 两类：pipelining、multiple issue；流水线图与多发射图 | 5.2 |
| 39 | Pipelining 类比图 | 6.1 |
| 40 | 浮点加法例子：9.87×10^4 + 6.54×10^3；7 个阶段表 | 6.2 |
| 41 | `z[i] = x[i] + y[i]` 循环；每阶段 1 ns；非流水约 7000 ns | 6.3 |
| 42 | 把浮点加法器分成 7 个硬件/functional units；前一单元输出给后一单元 | 6.4 |
| 43 | 表 2.3：Pipelined Addition；表中数字为 operands/results 下标；流水线填充、推进、排空 | 6.4 |
| 44 | 单个加法仍需 7 ns；1000 个加法只需 1006 ns | 6.4-6.5 |
| 45 | Multiple Issue：复制 functional units；多个 adder 同时处理不同 `z[i]` | 7.1 |
| 46 | Static multiple issue：编译时调度，优缺点；dynamic multiple issue：运行时调度；superscalar | 7.2-7.3 |
| 47 | Speculation：系统需要找可同时执行指令；编译器或处理器做猜测并基于猜测执行 | 7.4 |
| 48 | Speculation 分支例子：`z=x+y; if(z>0) w=x; else w=y;`；若猜错需回退并计算 `w=y` | 7.4 |
| 49 | 目录页：进入 hardware multithreading；掌握基本工作机制 | 8 章引入 |
| 50 | Hardware multithreading 定义：一个物理 CPU core 跟踪多个线程 architectural state；stall 时继续做有用工作 | 8.1-8.2 |
| 51 | Fine-grained：每条指令后切换线程，跳过 stalled threads；优缺点 | 8.3 |
| 52 | Coarse-grained：只在线程等待耗时操作时切换；优缺点 | 8.4 |
| 53 | SMT：fine-grained 的变体；多个线程使用多个 functional units；并非总有好机会 | 8.5 |
| 54 | Conventional / CMT / FMT / SMT 图示；OS context switch、cache miss 切换、细粒度交错、同时多线程发射 | 8.6 |
| 55 | Q&A 结束页 | 已在全章总结中覆盖 |
| 56 | CPU vs Core：core 是 CPU 基本计算单元；可运行单个或多个 program context；CPU 可有多个 core；OS 调度进程/线程；X = cores × hardware threads/core | 9.1-9.2 |
| 57 | system / CPU / core / thread 层次关系；hyper-threading | 9.3 |
| 58 | Processor 泛称；multiprocessor system；SMP；multicore CPU | 9.4-9.5 |
| 59 | Multi-processor、Single-core CPU、Multi-Core CPU 对比图 | 9.6 |
| 60 | 单进程能否运行在多个 core：可以，多个线程可在不同 core 上运行 | 10.1 |
| 61 | 单线程能否运行在多个 core：不能同时；thread migration 可行；单线程内部可用 pipelining 和 out-of-order execution | 10.2 |
| 62 | Concurrent vs Parallel 定义：in progress at the same time vs executing simultaneously | 11.1-11.2 |
| 63 | 咖啡机类比：Concurrent = 两队列一咖啡机；Parallel = 两队列两咖啡机 | 11.3 |
| 64 | Parallel computing vs concurrent computing：parallel 发生在同一 physical instant；单核无法真正 parallel；concurrent 可时间片交错 | 11.4 |
| 65 | Concurrent Computing 与 Parallel Computing 图：交错执行 vs 同时执行 | 11.5 |
| 66 | 空白/页码页 | 无新增知识点 |

## 全局检查清单

- [x] von Neumann architecture
- [x] CPU / ALU / control unit / register / program counter
- [x] main memory / address / contents
- [x] interconnect / bandwidth / latency / shared vs switched fabric
- [x] fetch-read / write-store / von Neumann bottleneck
- [x] process / address space / process state / resource descriptor / security info
- [x] thread / multitasking / time slice / forking / joining
- [x] cache definition / cache line / locality / L1-L3 / hit / miss
- [x] write-through / write-back / dirty line
- [x] write-allocate / write-around
- [x] fully associative / direct mapped / n-way set associative / LRU
- [x] cache mapping table and loop-order cache example
- [x] virtual memory / swap space / pages / page table / TLB / page fault
- [x] ILP / pipelining / multiple issue / speculation
- [x] floating-point pipeline 7-stage example and 1006 ns calculation
- [x] fine-grained / coarse-grained / SMT hardware multithreading
- [x] CPU / core / processor / multiprocessor / SMP / multicore
- [x] single process vs single thread on multiple cores
- [x] concurrent vs parallel / coffee-machine analogy / time-sharing vs simultaneous execution

## 最容易遗漏的细节

1. Cache 不是新的地址空间；它对程序基本透明。
2. Cache line 是固定大小的数据搬运单位，PPT 提到当前 CPU 常见 64B。
3. Store miss 时有 write-allocate 和 write-around 两种策略。
4. Write-back 的 dirty line 写回是沿存储层次逐级传播。
5. 2-way set associative 的例子里，偶数 memory index 映射到 cache location 0 or 1，奇数映射到 2 or 3。
6. C 语言二维数组按行连续存储，所以 `i` 外层、`j` 内层的矩阵访问通常更 cache-friendly。
7. Virtual memory 可以理解为 main memory 对 secondary storage 的 cache。
8. TLB 是 processor 里的地址翻译 cache，PPT 给出典型 16-512 entries。
9. 流水线降低的是一串任务的总时间/提高吞吐，不是单个加法的 7 ns latency。
10. Dynamic multiple issue 又叫 superscalar。
11. SMT 允许不同线程同时使用多个 functional units，但并不保证总有并行机会。
12. 单线程不能同时在多个 core 上运行；thread migration 只是迁移，不是同时运行。
13. Concurrent 是同一时间段都在推进；parallel 是同一物理瞬间同时执行。
