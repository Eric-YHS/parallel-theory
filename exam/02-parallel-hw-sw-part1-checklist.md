# 02 - 并行硬件和并行软件 Part 1 复习清单

对应笔记：[`notes/02-parallel-hw-sw-part1.md`](../notes/02-parallel-hw-sw-part1.md)

这份清单用于快速检查 `2_parallel_hw_sw_part1(1).pdf` 是否复习到位。

---

## 一、本讲总主线

- [ ] 能说明本讲主题：并行系统的硬件和软件基础。
- [ ] 能说出本讲覆盖 Chap 2.1 和 Chap 2.2。
- [ ] 能说出本讲从 von Neumann architecture 出发。
- [ ] 能说明核心矛盾：CPU 和 memory 分离，导致数据搬运可能成为性能瓶颈。
- [ ] 能说明现代系统为了缓解瓶颈，引入了 OS 抽象、cache、virtual memory、ILP、hardware multithreading、多核/多处理器等机制。
- [ ] 能把本讲内容分成 8 条线：von Neumann architecture、process/thread、caching、virtual memory、ILP、hardware multithreading、CPU/Core/Processor、Concurrent vs Parallel。

---

## 二、von Neumann architecture

- [ ] 能画出/说出基本结构：CPU / core / processor 通过 interconnect / bus 访问 main memory。
- [ ] 能说明 von Neumann architecture 把计算和存储分开。
- [ ] 能说明 CPU 负责执行 instructions，main memory 负责保存 instructions 和 data。
- [ ] 能解释为什么计算和存储要分离：compute vs. storage want different physics。
- [ ] 能说出分离带来的优点：cost & capacity、modularity & flexibility、scalability across many cores / devices。
- [ ] 能解释 von Neumann bottleneck：CPU 速度可能远快于内存供应数据的速度，导致 CPU 等待数据。
- [ ] 能用一句话背出：瓶颈不一定在计算，而可能在 CPU-memory 之间的数据移动。

---

## 三、CPU、main memory 和 interconnect

- [ ] 能说明 CPU 包含 control unit 和 ALU。
- [ ] 能解释 control unit：决定程序中哪条指令应该被执行。
- [ ] 能解释 ALU：执行算术和逻辑运算。
- [ ] 能解释 register：CPU 内部极快的存储单元。
- [ ] 能解释 program counter, PC：保存下一条待执行指令的地址。
- [ ] 能说明 main memory 由很多 memory locations 组成。
- [ ] 能说明 memory location 可以保存 instructions 或 data。
- [ ] 能区分 address 和 contents：address 是位置编号，contents 是该位置保存的内容。
- [ ] 能解释 interconnect：连接 CPU 和 memory 的 wires and hardware。
- [ ] 能说明 interconnect 传输三类信号：address signals、data signals、control signals。
- [ ] 能解释 bandwidth：单位时间能传多少数据。
- [ ] 能解释 latency：一次访问从发起到得到结果需要多久。
- [ ] 能区分 shared fabric / shared bus 和 switched fabric。
- [ ] 能解释 fetch / read：CPU 从 memory 读取指令或数据。
- [ ] 能解释 write / store：CPU 把计算结果写回 memory。

---

## 四、processes、multitasking 和 threads

- [ ] 能定义 process：an instance of a computer program that is being executed。
- [ ] 能说明 process 不是单纯的代码文件，而是“代码 + 运行状态 + OS 资源”。
- [ ] 能说出进程包含 executable machine language program。
- [ ] 能说出进程包含 address space，并且不同进程地址空间相互隔离。
- [ ] 能说出进程包含 OS 分配的 resource descriptors。
- [ ] 能说出进程包含 security information。
- [ ] 能说出进程包含 state information。
- [ ] 能说出典型进程虚拟内存布局：Text、Data、BSS、Heap、Stack。
- [ ] 能定义 thread：进程内部的执行流。
- [ ] 能说明 threads are contained within processes。
- [ ] 能说明一个进程可以有多个线程。
- [ ] 能说明同一进程内多个线程共享地址空间和部分资源。
- [ ] 能解释 threading 的作用：把一个程序划分为若干相对独立的任务。
- [ ] 能解释一个线程阻塞时，另一个线程可能仍可运行。
- [ ] 能解释 multitasking：单处理器上通过快速切换制造多个程序同时运行的错觉。
- [ ] 能解释 time slice：每个进程轮流获得一小段运行时间。
- [ ] 能说明单核 multitasking 通常不是物理意义上的同时执行。
- [ ] 能说明 master thread 是原始线程。
- [ ] 能说明 PPT 中 starting a thread = forking。
- [ ] 能说明 PPT 中 terminating / waiting for a thread = joining。
- [ ] 能注意：POSIX 语境里 `fork` 常指创建进程，但本 PPT 用 forking 表示启动线程。

---

## 五、cache 的基本机制

- [ ] 能定义 cache：一组比普通内存位置访问更快的 memory locations。
- [ ] 能说明 CPU cache 通常在 CPU 同一芯片上，或在比 ordinary memory 更快访问的位置。
- [ ] 能说明 cache 本质：用更小、更快、更贵的存储保存近期可能再次使用的数据副本。
- [ ] 能说明 cache 保存的是最近使用过的 main memory 数据副本。
- [ ] 能说明 cache 不是新的地址空间，对程序基本透明。
- [ ] 能解释 cache line：cache 和下层存储之间搬运数据的固定大小单位。
- [ ] 能记住 PPT 提到当前 CPU 常见 cache line 大小约为 64B。
- [ ] 能解释 eviction / replacement：cache 容量有限，旧 cache line 可能被替换。
- [ ] 能说明并行程序可扩展性会受到 cache 行为影响。
- [ ] 能解释 spatial locality：访问某个地址后，很可能很快访问附近地址。
- [ ] 能解释 temporal locality：访问某个位置后，很可能不久后再次访问同一位置。
- [ ] 能用 `sum += z[i]` 说明数组连续访问利用 spatial locality。
- [ ] 能区分 L1 / L2 / L3 cache。
- [ ] 能说明 L1 最小最快，离核心最近。
- [ ] 能说明 L3 最大最慢，通常跨核心共享。
- [ ] 能说明一般规律：越靠近 CPU 越快但容量越小，越靠近主存容量越大但越慢。
- [ ] 能定义 cache hit：CPU 要找的信息已经在 cache 中。
- [ ] 能定义 cache miss：CPU 要找的信息不在当前 cache 中。
- [ ] 能解释 L1 miss but L2 hit：L1 没有，但 L2 有，不必访问更慢的层次。

---

## 六、cache 写策略和映射方式

- [ ] 能说明 CPU 写 cache 后，cache 和 main memory 可能暂时不一致。
- [ ] 能解释 write-through：写 cache 的同时立刻写 main memory。
- [ ] 能说出 write-through 优点：主存较新，一致性容易维护。
- [ ] 能说出 write-through 缺点：每次写都向下层传播，写入开销较高。
- [ ] 能解释 write-back：只写 cache，把 cache line 标记为 dirty，替换时再写回。
- [ ] 能说出 write-back 优点：减少重复写回，提高性能。
- [ ] 能说出 write-back 缺点：cache 和主存可能暂时不一致，需要 dirty bit 和写回机制。
- [ ] 能说明 dirty line 写回会沿存储层次逐级传播。
- [ ] 能定义 store miss：写操作目标地址不在 cache 中。
- [ ] 能解释 write-allocate / fetch-on-write：store miss 时先把整条 cache line 拉进 cache，再写并标记 dirty。
- [ ] 能解释 write-around / no-write-allocate：store miss 时绕过当前 cache，直接写下一层存储。
- [ ] 能说明 write-allocate 适合写完后还会继续访问该 cache line 的场景。
- [ ] 能说明 write-around 适合写完后短期内不再访问的场景，避免污染 cache。
- [ ] 能定义 cache mapping：决定主存 cache line 可以放到 cache 的哪些位置。
- [ ] 能解释 fully associative：任意主存 line 可放到 cache 任意位置，冲突少但硬件复杂。
- [ ] 能解释 direct mapped：每个主存 line 只能映射到唯一 cache 位置，硬件简单但容易冲突。
- [ ] 能解释 n-way set associative：每个主存 line 可放到某个 set 内 n 个位置之一。
- [ ] 能说明 n-way 是 fully associative 和 direct mapped 的折中。
- [ ] 能记住 16-line main memory 到 4-line cache 的 direct mapped 规律：位置 = memory index mod 4。
- [ ] 能记住 2-way set associative 例子：偶数 memory index 映射到 cache location 0 or 1，奇数映射到 2 or 3。
- [ ] 能解释 LRU：Least Recently Used，优先替换最近最少使用的 cache line。

---

## 七、cache 与程序性能

- [ ] 能说明 C 语言二维数组按 row-major 顺序存储。
- [ ] 能说明 `A[i][j]` 随 `j` 增加通常是连续访问同一行。
- [ ] 能看懂 PPT 的矩阵向量乘循环：`y[i] += A[i][j] * x[j]`。
- [ ] 能解释 `i` 外层、`j` 内层为什么更 cache-friendly。
- [ ] 能解释 `j` 外层、`i` 内层为什么通常 cache locality 较差。
- [ ] 能说明仅改变循环顺序，就可能显著改变 cache miss 数量和性能。
- [ ] 能把这个例子和 spatial locality、cache line 联系起来。

---

## 八、virtual memory

- [ ] 能定义 virtual memory：让每个进程以为自己拥有大的、连续的、私有的 virtual address space。
- [ ] 能说明 OS + hardware 会把虚拟地址空间映射到 physical RAM 和 secondary storage。
- [ ] 能说出 virtual memory 的三个动机：memory management、作为 secondary storage 的 cache、memory protection。
- [ ] 能说明 virtual memory 利用 spatial locality 和 temporal locality。
- [ ] 能说明 virtual memory 只把程序 active parts 放在主存中。
- [ ] 能解释 swap space：暂时 idle 的程序部分可保存在二级存储中。
- [ ] 能解释 pages：虚拟内存和物理内存之间以 page 为单位管理数据和指令。
- [ ] 能记住 PPT 提到 page size 通常为 4 KB 到 16 KB。
- [ ] 能说明每个程序都有自己的虚拟地址空间。
- [ ] 能说明主存中只放各程序当前活跃的页。
- [ ] 能说明不同程序的虚拟页可以映射到物理内存的不同位置。
- [ ] 能解释 virtual address：程序使用的地址，不一定等于真实物理地址。
- [ ] 能把 virtual address 分成 Virtual Page Number, VPN 和 Byte Offset。
- [ ] 能记住 32-bit 虚拟地址例子：31...12 是 VPN，11...0 是 Byte Offset。
- [ ] 能从低 12 位 offset 推出 page size = `2^12` bytes = 4 KB。
- [ ] 能解释 page table：把 virtual address / VPN 翻译成 physical address / physical page frame 的表。
- [ ] 能说明没有 page table，CPU 无法知道虚拟地址对应真实内存哪里。

---

## 九、TLB 和 page fault

- [ ] 能说明查页表可能显著增加程序运行时间。
- [ ] 能定义 TLB：Translation-lookaside buffer，是 processor 里的 special address translation cache。
- [ ] 能说明 TLB 缓存少量 page table entries。
- [ ] 能记住 PPT 给出的 TLB 典型大小：16-512 entries。
- [ ] 能解释 TLB 的目的：减少每次访存都查页表的开销。
- [ ] 能解释 page fault：访问的合法虚拟页当前不在 RAM，而只在 disk / backing store 中。
- [ ] 能说明 page fault 发生后 OS 需要把该页加载回内存，可能还要驱逐其他页。
- [ ] 能说明 page fault 通常比普通 cache miss 代价高很多。
- [ ] 能说明 virtual memory 可以理解为 main memory 对 secondary storage 的 cache。

---

## 十、instruction-level parallelism, ILP

- [ ] 能定义 ILP：通过让多个 processor components / functional units 同时执行指令来提升性能。
- [ ] 能说明 ILP 发生在单线程/单指令流内部。
- [ ] 能说明 ILP 不一定需要程序员显式创建多线程。
- [ ] 能说出 PPT 中两类 ILP 机制：pipelining 和 multiple issue。
- [ ] 能解释 pipelining：functional units 被组织成多个 stages。
- [ ] 能解释 multiple issue：多条指令可以同时被启动执行。

---

## 十一、pipelining

- [ ] 能用生产线/修车类比解释流水线。
- [ ] 能说明流水线把一个复杂任务拆成多个阶段。
- [ ] 能说明不同任务可以处在不同阶段上并行推进。
- [ ] 能说明流水线通常提高 throughput，不一定降低单个任务 latency。
- [ ] 能记住 PPT 的浮点加法例子：`9.87×10^4 + 6.54×10^3`。
- [ ] 能说出浮点加法被拆成 7 个阶段。
- [ ] 能说明非流水情况下，如果每阶段 1 ns，1000 个加法大约需要 7000 ns。
- [ ] 能说明流水线情况下，单个 floating point addition 仍需 7 ns。
- [ ] 能说明流水线填满后，每 1 ns 可以完成一个新结果。
- [ ] 能算出 1000 个加法在 7 阶段流水线中需要 `1000 + 7 - 1 = 1006 ns`。
- [ ] 能写出一般公式：`N + k - 1`。
- [ ] 能解释流水线有填充和排空开销。
- [ ] 能说明短任务流收益不如长任务流明显。

---

## 十二、multiple issue 和 speculation

- [ ] 能定义 multiple issue processors：复制 functional units，并尝试同时执行不同指令。
- [ ] 能用 `z[i] = x[i] + y[i]` 例子说明多个 adder 可同时处理不同元素。
- [ ] 能解释 static multiple issue：functional units 在编译时由编译器安排。
- [ ] 能说出 static multiple issue 优点：编译器有时间做深入分析。
- [ ] 能说出 static multiple issue 缺点：编译器不知道运行时状态。
- [ ] 能解释 dynamic multiple issue：functional units 在运行时调度。
- [ ] 能说明 dynamic multiple issue 又叫 superscalar。
- [ ] 能说明 dynamic multiple issue 能利用实际运行状态做决策。
- [ ] 能解释 speculation：编译器或处理器做猜测，并基于猜测提前执行。
- [ ] 能用 `if (z > 0) w = x; else w = y;` 说明分支推测。
- [ ] 能说明推测正确可以提高吞吐和并行度。
- [ ] 能说明推测错误需要回退错误结果并重新计算正确路径。

---

## 十三、hardware multithreading

- [ ] 能定义 hardware multithreading：一个物理 CPU core 能在硬件中跟踪多个线程的 architectural state。
- [ ] 能举出 architectural state：registers、program counter、其他线程状态。
- [ ] 能说明 hardware multithreading 允许 core 在硬件层面在线程之间切换。
- [ ] 能说明目的：当当前任务 stall 时，继续做有用工作。
- [ ] 能举出典型 stall：线程等待 memory load。
- [ ] 能解释 fine-grained multithreading：每条指令后切换线程，并跳过 stalled threads。
- [ ] 能说出 fine-grained 优点：有机会避免 stall 浪费机器时间。
- [ ] 能说出 fine-grained 缺点：ready 线程也可能被频繁轮转，单线程延迟变差。
- [ ] 能解释 coarse-grained multithreading：只有当前线程因为耗时操作 stall 时才切换。
- [ ] 能说出 coarse-grained 优点：硬件要求较低。
- [ ] 能说出 coarse-grained 缺点：短 stall 可能仍会空闲，切换也有延迟。
- [ ] 能解释 SMT：Simultaneous multithreading，是 fine-grained 的一种变体。
- [ ] 能说明 SMT 允许多个线程同时使用多个 functional units。
- [ ] 能说明 SMT 不保证总有并行机会，因为线程可能争用同一执行资源、cache、带宽。
- [ ] 能区分 Conventional Processor、CMT、FMT、SMT 四种图示含义。

---

## 十四、CPU、core、processor、multiprocessor、multicore

- [ ] 能解释 core：CPU 中的基本计算单元。
- [ ] 能说明一个 core 可以运行一个 program context。
- [ ] 能说明如果支持 hardware threads / hyper-threading，一个 core 也可以运行多个 program contexts。
- [ ] 能解释 CPU：可以有一个或多个 cores。
- [ ] 能说明 OS 会把 software processes 和 threads 调度到 CPU / core 上运行。
- [ ] 能写出 PPT 公式：`X = number of cores × number of hardware threads per core`。
- [ ] 能解释 `X`：OS 可调度的硬件执行上下文数量。
- [ ] 能说明一个 system 包含 1 个或多个 CPUs。
- [ ] 能说明一个 CPU 包含 1 个或多个 cores。
- [ ] 能说明每个 core 能执行 1 个或多个 threads，取决于是否支持 hyper-threading。
- [ ] 能解释 processor：泛称，可以描述任何 CPU，不管 core 数量。
- [ ] 能解释 multiprocessor system：包含多于一个 CPU，多个 CPU 可并行工作。
- [ ] 能说明 SMP = Symmetric Multi-Processing。
- [ ] 能解释 multicore CPU：一个 CPU 内部有多个 cores。
- [ ] 能区分 Multi-processor、Single-core CPU with Hyper-Threading、Multi-Core CPU。

---

## 十五、单进程、单线程与多核

- [ ] 能回答：Can a single process run in multiple cores? 答案是 Yes。
- [ ] 能解释原因：一个进程可以包含多个线程，不同线程可被 OS 调度到不同 core 上运行。
- [ ] 能回答：Can a single thread run in multiple cores? 答案是不能同时运行在多个 core 上。
- [ ] 能说明不存在一个 single thread 同时运行在多个 core 上的情况。
- [ ] 能解释 thread migration：线程可以先在 core A 上运行，之后被 OS 迁移到 core B 上运行。
- [ ] 能说明 thread migration 不是“同一时刻在多个 core 上运行”。
- [ ] 能说明单线程内部仍可通过 instruction pipelining 和 out-of-order execution 实现指令级并行。

---

## 十六、concurrent vs parallel

- [ ] 能定义 concurrent system：支持两个或多个 actions 在同一时间段内处于进行状态。
- [ ] 能记住 concurrent 的关键词：in progress at the same time。
- [ ] 能说明 concurrent 强调时间段重叠，不要求同一物理瞬间执行。
- [ ] 能定义 parallel system：支持两个或多个 actions 同时执行。
- [ ] 能记住 parallel 的关键词：executing simultaneously。
- [ ] 能说明 parallel 强调同一物理瞬间执行。
- [ ] 能用咖啡机类比解释 concurrent：two queues and one coffee machine。
- [ ] 能用咖啡机类比解释 parallel：two queues and two coffee machines。
- [ ] 能说明 one-core single processor 上不可能实现真正 parallel computing。
- [ ] 能说明一个 core 上也可以通过 time-sharing slices 交错执行多个 concurrent processes。
- [ ] 能根据图示区分：concurrent 是交错推进，parallel 是不同执行资源上同时推进。

---

## 十七、易混概念对照

- [ ] 能区分 process 和 thread：process 有独立地址空间和 OS 资源，thread 是进程内执行流。
- [ ] 能区分 multitasking 和 parallelism：multitasking 可由时间片制造错觉，parallelism 要求真正同时执行。
- [ ] 能区分 concurrency 和 parallelism：concurrency 是时间段重叠，parallelism 是同一物理瞬间执行。
- [ ] 能区分 cache miss 和 page fault：cache miss 通常访问下层 cache / main memory，page fault 可能访问 disk / backing store。
- [ ] 能区分 write-through 和 write-back。
- [ ] 能区分 write-allocate 和 write-around。
- [ ] 能区分 pipelining 和 multiple issue：前者拆阶段提高吞吐，后者复制 functional units 同时发射多条指令。
- [ ] 能区分 hardware multithreading 和 multicore：前者一个 core 跟踪多个线程状态，后者一个 CPU 有多个 cores。
- [ ] 能区分 CPU、core、processor、multiprocessor、multicore。

---

## 十八、本讲小结必须会背

- [ ] CPU 与 memory 分离带来了 von Neumann bottleneck。
- [ ] Cache 通过利用 locality 减少慢速主存访问。
- [ ] Virtual memory 让每个进程看到私有、连续的虚拟地址空间，并把它映射到 RAM 和二级存储。
- [ ] TLB 是 processor 里的地址翻译 cache。
- [ ] Pipelining 提高 throughput，不一定降低单条指令 latency。
- [ ] Multiple issue 通过多个 functional units 同时启动多条指令。
- [ ] Speculation 可以提前执行，但猜错要回退。
- [ ] Hardware multithreading 用多个线程状态隐藏 stall。
- [ ] 单进程可以利用多个 core，单线程不能同时运行在多个 core 上。
- [ ] Concurrent 是同一时间段都在推进，parallel 是同一物理瞬间同时执行。

---

## 十九、最容易遗漏的细节

- [ ] Cache 不是新的地址空间；它对程序基本透明。
- [ ] Cache line 是固定大小的数据搬运单位，PPT 提到常见 64B。
- [ ] Write-back 的 dirty line 只有在被替换时才写回。
- [ ] Store miss 时要区分 write-allocate 和 write-around。
- [ ] 2-way set associative 例子里，偶数 memory index 映射到 0 or 1，奇数映射到 2 or 3。
- [ ] C 语言二维数组按行连续存储，所以 `i` 外层、`j` 内层通常更 cache-friendly。
- [ ] Virtual memory 可以看作 main memory 对 secondary storage 的 cache。
- [ ] 32-bit 地址中低 12 位 offset 对应 4 KB page。
- [ ] TLB 典型大小是 16-512 entries。
- [ ] 流水线的 1006 ns 来自 `N + k - 1`，不是单个加法变成 1 ns。
- [ ] Dynamic multiple issue 又叫 superscalar。
- [ ] SMT 不保证总有并行机会。
- [ ] Thread migration 不是单线程同时跑在多个 core。
- [ ] Concurrent 和 parallel 在 PPT 中的关键词分别是 `in progress at the same time` 和 `executing simultaneously`。

---

## 二十、逐页核对

- [ ] 第 1 页：标题、Chap 2.1/2.2、教师。
- [ ] 第 2 页：本讲目录 6 条主线。
- [ ] 第 3 页：von Neumann architecture、计算与存储分离原因和优点。
- [ ] 第 4 页：CPU、control unit、ALU、register、program counter。
- [ ] 第 5 页：main memory、locations、address、contents。
- [ ] 第 6 页：interconnect、bandwidth、latency、shared/switched fabric。
- [ ] 第 7 页：Memory → CPU 的 fetch/read。
- [ ] 第 8 页：CPU → Memory 的 write/store。
- [ ] 第 9 页：von Neumann bottleneck 图示。
- [ ] 第 10 页：进入 processes, multitasking, and threads。
- [ ] 第 11 页：process 定义、组成、典型虚拟内存布局。
- [ ] 第 12 页：threading、线程属于进程、线程阻塞与继续运行。
- [ ] 第 13 页：multitasking、time slice、单处理器上的同时运行错觉。
- [ ] 第 14 页：一个进程两个线程、master thread、forking、joining。
- [ ] 第 15 页：进入 caching。
- [ ] 第 16 页：cache 基本定义。
- [ ] 第 17 页：cache 副本、cache line、64B、eviction、并行可扩展性。
- [ ] 第 18 页：spatial locality、temporal locality、数组求和例子。
- [ ] 第 19 页：L1/L2/L3 cache。
- [ ] 第 20 页：cache hit。
- [ ] 第 21 页：cache miss、L1 miss but L2 hit。
- [ ] 第 22 页：write-through、write-back、dirty line。
- [ ] 第 23 页：store miss、write-allocate、write-around。
- [ ] 第 24 页：fully associative、direct mapped、n-way set associative。
- [ ] 第 25 页：n-way set associative、replacement、LRU。
- [ ] 第 26 页：16-line main memory 到 4-line cache 的映射表。
- [ ] 第 27 页：循环顺序与 cache 性能例子。
- [ ] 第 28 页：进入 virtual memory。
- [ ] 第 29 页：virtual memory 定义和动机。
- [ ] 第 30 页：virtual memory 利用 locality。
- [ ] 第 31 页：swap space、pages、page size 4-16 KB。
- [ ] 第 32 页：program A/B/C 页映射到 main memory。
- [ ] 第 33 页：virtual address、VPN 到 physical address、page table。
- [ ] 第 34 页：Virtual Page Number 与 Byte Offset 位划分。
- [ ] 第 35 页：TLB、16-512 entries、page fault。
- [ ] 第 36 页：进入 instruction-level parallelism。
- [ ] 第 37 页：ILP 定义。
- [ ] 第 38 页：pipelining 与 multiple issue。
- [ ] 第 39 页：pipelining 类比图。
- [ ] 第 40 页：浮点加法 7 阶段例子。
- [ ] 第 41 页：`z[i] = x[i] + y[i]`，非流水约 7000 ns。
- [ ] 第 42 页：7 个 functional units。
- [ ] 第 43 页：Pipelined Addition 表，填充、推进、排空。
- [ ] 第 44 页：单个加法 7 ns，1000 个加法 1006 ns。
- [ ] 第 45 页：multiple issue，多个 adder 同时处理不同 `z[i]`。
- [ ] 第 46 页：static multiple issue、dynamic multiple issue、superscalar。
- [ ] 第 47 页：speculation 定义。
- [ ] 第 48 页：分支推测例子与回退。
- [ ] 第 49 页：进入 hardware multithreading。
- [ ] 第 50 页：hardware multithreading 定义与隐藏 stall。
- [ ] 第 51 页：fine-grained multithreading。
- [ ] 第 52 页：coarse-grained multithreading。
- [ ] 第 53 页：SMT。
- [ ] 第 54 页：Conventional / CMT / FMT / SMT 图示。
- [ ] 第 55 页：Q&A 结束页。
- [ ] 第 56 页：CPU vs Core、`X = cores × hardware threads/core`。
- [ ] 第 57 页：system / CPU / core / thread 层次、hyper-threading。
- [ ] 第 58 页：processor、multiprocessor system、SMP、multicore CPU。
- [ ] 第 59 页：Multi-processor、Single-core CPU、Multi-Core CPU 对比图。
- [ ] 第 60 页：单进程能否运行在多个 core。
- [ ] 第 61 页：单线程能否运行在多个 core、thread migration、ILP。
- [ ] 第 62 页：concurrent vs parallel 定义。
- [ ] 第 63 页：咖啡机类比。
- [ ] 第 64 页：parallel computing vs concurrent computing。
- [ ] 第 65 页：交错执行 vs 同时执行图示。
- [ ] 第 66 页：空白/页码页，无新增知识点。
