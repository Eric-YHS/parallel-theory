# 02 并行硬件和并行软件（Chap 2.1, 2.2）

> 来源：`2_parallel_hw_sw_part1(1).pdf`，题名为“并行硬件和并行软件 (Chap 2.1, 2.2)”，第 1-66 页。  
> 主线：从经典 von Neumann 模型出发，理解 CPU、内存、互连、进程、线程、缓存、虚拟内存、指令级并行和硬件多线程等机制如何缓解“处理器-内存分离”带来的瓶颈，并区分并发与并行。

---

## 0. PPT 总目录与学习主线

PPT 围绕 von Neumann model 的若干修改与扩展展开：

1. The von Neumann architecture
2. Processes, multitasking, and threads
3. Caching
4. Virtual memory
5. Instruction-level parallelism
6. Hardware multithreading
7. CPU / Core / Processor 的关系
8. Concurrent vs. Parallel

核心思想：**CPU 与内存物理分离，带来了数据搬运瓶颈；现代系统通过 OS 抽象、缓存层次、虚拟内存、流水线、多发射、推测执行、硬件多线程、多核/多处理器等机制来提高吞吐、隐藏延迟和支持并行。**

---

## 1. The von Neumann architecture

### 1.1 基本结构

von Neumann architecture 中，处理器通过互连/总线读写主存：

- 处理器：CPU / core / processor。
- 互连：interconnect / bus。
- 主存：main memory。
- CPU 通过总线向内存发起读取和写入。

这种模型把“计算”和“存储”分开。CPU 负责执行指令，内存负责保存指令和数据，二者之间通过互连通信。

### 1.2 为什么计算与存储要分离？

PPT 给出的原因是：**compute vs. storage want different physics**。计算部件和存储部件在物理实现、成本、容量、速度等方面有不同需求。

分离的优点：

- **Cost & capacity**：内存可以用较低成本提供更大容量；CPU 专注高速计算。
- **Modularity & flexibility**：CPU、内存、设备可以相对独立升级和组合。
- **Scalability across many cores / devices**：多核、多处理器和多设备系统中，分离结构更容易扩展。

### 1.3 CPU 的组成

CPU 在 PPT 中被分为两部分：

- **Control Unit（控制单元，the boss）**：负责决定程序中的哪条指令应该被执行。
- **Arithmetic and Logic Unit, ALU（算术逻辑单元，the worker）**：负责真正执行算术和逻辑运算，例如加法、比较、逻辑与/或等。

关键术语：

- **Register（寄存器）**：CPU 内部的极快存储单元。
- **Program Counter, PC（程序计数器）**：保存下一条待执行指令的地址。

### 1.4 Main Memory

主存是许多 memory locations 的集合，每个位置都可以存储：

- instructions
- data

每个内存位置包含两部分：

- **Address（地址）**：用于访问该位置。
- **Contents（内容）**：该地址处实际保存的数据或指令。

### 1.5 Interconnect

Interconnect 是连接 CPU 和 memory 的 wires and hardware。它传输三类信息：

- Address signals
- Data signals
- Control signals

关键性能指标：

- **Bandwidth（带宽）**：单位时间能传多少数据。
- **Latency（延迟）**：一次访问从发起到得到结果需要多久。

互连结构可以是：

- **Shared fabric / shared bus**：多个部件共享一条或一组通信资源。
- **Switched fabric**：通过交换结构连接多个部件，更适合复杂多核/多处理器场景。

在多核、多处理器系统中，互连非常关键，因为多个核心可能同时访问内存或彼此通信。

### 1.6 fetch/read 与 write/store

PPT 用两张图强调 CPU 与 memory 的双向数据流：

- **fetch / read**：CPU 从内存读取指令或数据。
- **write / store**：CPU 把计算结果写回内存。

### 1.7 von Neumann bottleneck

**von Neumann bottleneck** 指的是：CPU 和内存分离后，CPU 执行速度可能远快于内存供应数据的速度，导致 CPU 等待数据，整体性能受限于 CPU-memory 之间的数据移动。

可以理解成：工厂生产很快，但仓库和工厂之间的运输通道太窄、太慢，货物送不过来，生产能力就发挥不出来。

---

## 2. Processes, multitasking, and threads

### 2.1 OS process 的定义

一个 **process（进程）** 是一个正在执行的计算机程序实例：

> An instance of a computer program that is being executed.

进程不是单纯的代码文件，而是“代码 + 运行状态 + 操作系统资源”的组合。

### 2.2 进程的组成

PPT 列出的进程组成包括：

1. **Executable machine language program**：可执行机器语言程序，即程序代码本身。
2. **Address space**：每个进程有独立地址空间，不同进程的地址空间相互隔离，防止一个进程随意访问或破坏另一个进程的数据。
3. **Descriptors of resources allocated by OS**：操作系统分配给进程的资源描述符，例如打开的文件、I/O 资源等。
4. **Security information**：权限、用户身份、访问控制等安全信息。
5. **Information about the state of the process**：进程状态信息，例如寄存器状态、调度状态等。

典型进程虚拟内存布局：

- Text：代码段。
- Data：已初始化数据。
- BSS：未初始化数据。
- Heap：堆，通常向高地址增长。
- Stack：栈，通常向低地址增长。

### 2.3 Threading

**Thread（线程）** 存在于进程内部：

- Threads are contained within processes.
- 线程允许程序员把一个程序分成若干相对独立的任务。
- 当一个线程因为等待资源而阻塞时，另一个线程可能仍有工作可做，因此可以继续运行。

核心直觉：线程是进程内部的执行流。一个进程可以有多个线程，多个线程共享同一个进程的地址空间和部分资源。

### 2.4 Multitasking

**Multitasking（多任务）** 的作用是：让单处理器系统看起来像是在同时运行多个程序。

机制：

- 每个进程轮流运行。
- 每个进程获得一个 **time slice（时间片）**。
- 时间片用完后，当前进程等待下一轮调度。

因此，在单核系统上，多任务通常是“快速切换造成的同时运行错觉”，而不是物理意义上的同时执行。

### 2.5 Forking 与 Joining

PPT 图示了一个进程和两个线程：

- 原始线程称为 **master thread**。
- 启动一个线程称为 **forking**。
- 线程结束并回收/等待其完成称为 **joining**。

注意：在 POSIX 语境里，`fork` 常常特指创建进程；本 PPT 在这里用 forking 表示启动线程，复习时按课程 PPT 表述掌握。

---

## 3. Caching

### 3.1 Cache 的基本定义

Cache 是一组可以比某些其他内存位置更快访问的 memory locations。

CPU cache 通常位于：

- 与 CPU 相同的芯片上，或
- 可以比 ordinary memory 更快访问的位置。

本质：cache 用更小、更快、更贵的存储保存近期可能再次使用的数据副本，从而减少访问慢速主存的次数。

### 3.2 Cache 的基本工作机制

PPT 强调以下机制：

- Cache 保存最近使用过的主存数据的副本。
- Cache 不是新的地址空间；它基本上对程序透明。
- 数据以固定大小的 **cache line（缓存行）** 为单位在层次之间传输。
- 当前 CPU 常见 cache line 大小约为 64B。
- 64B cache line 的意义与 **spatial locality（空间局部性）** 有关：如果访问了某个地址，附近地址很可能也马上会被访问。
- Cache 容量有限，所以旧 cache line 可能会被替换/驱逐，称为 eviction / replacement。
- 对并行程序而言，cache 行为会强烈影响可扩展性，因为多个核心会竞争 cache、共享 cache line、触发一致性流量等。

### 3.3 Principle of locality

Cache 能有效工作的原因是程序访问通常具有局部性。

#### Spatial locality（空间局部性）

如果程序访问了某个地址，它很可能很快访问附近地址。

PPT 例子：

```c
float z[1000];
...
sum = 0.0;
for (i = 0; i < 1000; i++)
    sum += z[i];
```

数组 `z[i]` 是连续访问的，访问 `z[i]` 后很可能访问 `z[i+1]`，因此适合用 cache line 一次性取一段连续数据。

#### Temporal locality（时间局部性）

如果程序访问了某个位置，它很可能在不久后再次访问同一位置。

### 3.4 Cache levels

PPT 给出常见 cache 层次：

- **L1 cache**：最小、最快，离核心最近。
- **L2 cache**：容量和速度介于 L1 与 L3 之间。
- **L3 cache**：最大、最慢，通常跨核心共享。

一般规律：越靠近 CPU，速度越快但容量越小；越靠近主存，容量越大但速度越慢。

### 3.5 Cache hit 与 Cache miss

- **Cache hit**：CPU 检查 cache 寻找某个信息，并且该信息已经在 cache 中。
- **Cache miss**：CPU 需要的信息不在当前 cache 中。

访问可能在多级 cache 中逐级查找。例如 CPU 访问某数据时可能出现 **L1 miss but L2 hit**：数据不在 L1，但在 L2，因此不需要访问更慢的 L3 或主存。

### 3.6 Cache 与主存的一致性：write-through 与 write-back

CPU 写 cache 后，cache 中的值可能与主存中的值不一致。PPT 给出两类处理方式。

#### Write-through cache

写入 cache 的同时，也立刻更新主存。

- 优点：主存总是比较新，一致性容易维护。
- 缺点：每次写都要向下层传播，写入开销更高。

#### Write-back cache

写入 cache 时不立刻写回主存，而是把该 cache line 标记为 **dirty**。

当这个 dirty line 被新的 cache line 替换时，才把它写回下一级存储/主存。

- 优点：减少重复写回，提高性能。
- 缺点：cache 和主存可能暂时不一致，需要 dirty bit 和替换时写回机制。

PPT 还指出，写回实际上会沿着存储层次逐级传播。

### 3.7 Store miss：write-allocate 与 write-around

当发生写操作且目标地址不在 cache 中，即 **store miss**，PPT 提到两种策略。

#### Write-allocate / fetch-on-write

步骤：

1. 从下一层取回包含目标地址 `[addr]` 的整个 cache line。
2. 在 cache 中执行写操作。
3. 把该 line 标记为 dirty。

适合写完之后很可能继续读/写同一 cache line 的场景。

#### Write-around / no-write-allocate

store 直接绕过当前 cache，写到下一层存储，不把该 line 放入当前 cache。

适合写完后短期内不再访问的场景，可避免污染 cache。

### 3.8 Cache mappings

Cache mapping 决定主存中的 cache line 可以放到 cache 的哪些位置。

- **Fully associative**：一个新的 line 可以放到 cache 中任意位置。冲突少，但硬件查找复杂。
- **Direct mapped**：每个主存 line 只能映射到 cache 中唯一位置。硬件简单，但容易冲突。
- **n-way set associative**：每个主存 line 可以放到某个 set 内的 n 个位置之一，是 fully associative 和 direct mapped 的折中。

### 3.9 16-line main memory 到 4-line cache 的映射例子

PPT 表 2.1 展示 16-line 主存映射到 4-line cache。

| Memory index | Fully associative | Direct mapped | 2-way set associative |
| --- | --- | --- | --- |
| 0 | 0,1,2,3 | 0 | 0 or 1 |
| 1 | 0,1,2,3 | 1 | 2 or 3 |
| 2 | 0,1,2,3 | 2 | 0 or 1 |
| 3 | 0,1,2,3 | 3 | 2 or 3 |
| 4 | 0,1,2,3 | 0 | 0 or 1 |
| 5 | 0,1,2,3 | 1 | 2 or 3 |
| 6 | 0,1,2,3 | 2 | 0 or 1 |
| 7 | 0,1,2,3 | 3 | 2 or 3 |
| 8 | 0,1,2,3 | 0 | 0 or 1 |
| 9 | 0,1,2,3 | 1 | 2 or 3 |
| 10 | 0,1,2,3 | 2 | 0 or 1 |
| 11 | 0,1,2,3 | 3 | 2 or 3 |
| 12 | 0,1,2,3 | 0 | 0 or 1 |
| 13 | 0,1,2,3 | 1 | 2 or 3 |
| 14 | 0,1,2,3 | 2 | 0 or 1 |
| 15 | 0,1,2,3 | 3 | 2 or 3 |

规律：

- Fully associative：所有主存 line 都可以放 0、1、2、3 任意位置。
- Direct mapped：位置 = memory index mod 4。
- 2-way：4-line cache 分成 2 个 set，每个 set 有 2 个位置；偶数 memory index 映射到 0/1，奇数 memory index 映射到 2/3。

### 3.10 Eviction 与 LRU

当多个主存 line 可以映射到 cache 中若干位置时，需要决定驱逐哪个旧 line。

PPT 提到：**Least Recently Used, LRU** 原则。LRU 的思想是优先替换最近最少使用的 cache line。它利用时间局部性：最近用过的数据更可能马上再用，最久没用的数据更可能暂时不用。

### 3.11 Caches and programs：循环顺序影响 cache 性能

PPT 给出矩阵向量乘风格的两个循环版本：

```c
double A[MAX][MAX], x[MAX], y[MAX];
...
/* Initialize A and x, assign y = 0 */

/* First pair of loops */
for (i = 0; i < MAX; i++)
    for (j = 0; j < MAX; j++)
        y[i] += A[i][j] * x[j];

/* Assign y = 0 */

/* Second pair of loops */
for (j = 0; j < MAX; j++)
    for (i = 0; i < MAX; i++)
        y[i] += A[i][j] * x[j];
```

PPT 图中假设 cache line 对矩阵 `A` 的元素按行存储，例如：

| Cache line | Elements of A |
| --- | --- |
| 0 | A[0][0], A[0][1], A[0][2], A[0][3] |
| 1 | A[1][0], A[1][1], A[1][2], A[1][3] |
| 2 | A[2][0], A[2][1], A[2][2], A[2][3] |
| 3 | A[3][0], A[3][1], A[3][2], A[3][3] |

复习要点：

- 在 C 语言的 row-major 存储中，`A[i][j]` 随着 `j` 增加是连续访问同一行，空间局部性好。
- 第一种循环 `i` 外层、`j` 内层，按行扫描 `A[i][j]`，更符合 cache line 布局。
- 第二种循环 `j` 外层、`i` 内层，按列访问 `A[i][j]`，通常跨行跳跃，空间局部性较差。
- 仅改变循环顺序，就可能显著改变 cache miss 数量和性能。

---

## 4. Virtual memory

### 4.1 基本定义

Virtual memory 是一种机制，使每个进程“以为”自己拥有一个大的、连续的、私有的内存空间，即 **virtual address space**。

实际上，OS + hardware 会把虚拟地址空间映射到：

- physical RAM：快。
- secondary storage，例如 SSD/HDD：慢，作为 backing store。

### 4.2 Virtual memory 的动机

PPT 列出三个动机：

1. **Memory management**：让操作系统更方便地管理多个进程的内存。
2. **Virtual memory functions as a cache for secondary storage**：虚拟内存可以看作“主存对磁盘/SSD 的缓存”。
3. **Memory protection**：通过独立虚拟地址空间和页表权限，防止进程越界访问其他进程或内核的数据。

### 4.3 局部性与虚拟内存

Virtual memory 利用空间局部性和时间局部性。它只把运行程序的 active parts 保持在主存中；暂时不用的部分可以放在二级存储中。

### 4.4 Swap space 与 pages

- **Swap space**：程序中暂时 idle 的部分可以保存在二级存储的一块区域中。
- **Pages（页）**：数据和指令以 page 为单位在虚拟内存和物理内存之间管理。

PPT 指出：page 通常相对较大，多数系统有固定 page size，当前范围通常为 **4 KB 到 16 KB**。

### 4.5 多程序与主存映射

PPT 图示 program A、program B、program C 的部分页面被映射到 main memory 中。

要点：

- 每个程序都有自己的虚拟地址空间。
- 主存中只放各程序当前活跃的页。
- 不同程序的虚拟页可以映射到物理内存的不同位置。

### 4.6 Virtual address、VPN 与 byte offset

程序使用 **virtual addresses（虚拟地址）**。虚拟地址隐含两个部分：

- **Virtual Page Number, VPN（虚拟页号）**
- **Byte Offset（页内偏移）**

PPT 表 2.2 展示一个 32-bit 虚拟地址划分：

| 位范围 | 含义 |
| --- | --- |
| 31 ... 12 | Virtual Page Number |
| 11 ... 0 | Byte Offset |

若低 12 位是 offset，则 page size 为 `2^12` bytes，即 4 KB。

### 4.7 Page table

程序运行时，系统会创建一个表，将虚拟页号映射到物理地址/物理页框。

- **Page table（页表）** 用于把 virtual address 翻译成 physical address。
- 没有页表，CPU 无法知道一个虚拟地址对应真实内存中的哪个物理位置。

### 4.8 Translation-lookaside buffer, TLB

使用页表可能显著增加程序整体运行时间，因为每次访存都需要地址翻译。

为减少开销，处理器中有专门的地址翻译缓存：**TLB**。

TLB 特点：

- 是 processor 中的 special address translation cache。
- 缓存页表中的少量 entries。
- PPT 给出的典型大小是 **16-512 entries**。
- 位于非常快的存储中。

### 4.9 Page fault

PPT 对 page fault 的描述：尝试访问页表中有效物理地址对应的页，但该页当前只存储在磁盘上。

理解：

- 访问的虚拟页是合法的。
- 但对应数据不在 RAM，而在 backing store / disk。
- 操作系统需要把该页加载回内存，可能还要驱逐其他页。
- page fault 相比普通 cache miss 代价高很多，因为可能涉及磁盘/SSD I/O 和 OS 处理。

---

## 5. Instruction-Level Parallelism, ILP

### 5.1 ILP 的定义

**Instruction-Level Parallelism（指令级并行）** 试图通过让多个处理器组件或 functional units 同时执行指令来提高处理器性能。

ILP 发生在单个线程/单个指令流内部，不一定需要程序员显式创建多线程。

### 5.2 PPT 中的两种 ILP 机制

PPT 列出：

1. **Pipelining（流水线）**：functional units 被组织成多个 stages。
2. **Multiple issue（多发射）**：多条指令可以同时被启动执行。

---

## 6. Pipelining

### 6.1 流水线直觉

PPT 用修车/生产线类比流水线：把一个复杂任务拆成多个阶段，不同任务可以处在不同阶段上并行推进。

关键点：

- 单个任务的总延迟不一定下降。
- 但任务流的吞吐量可以显著提高。

### 6.2 浮点加法的 7 阶段例子

PPT 以浮点数加法为例：计算 `9.87 × 10^4 + 6.54 × 10^3`。

7 个阶段如下：

| Time | Operation | Operand 1 | Operand 2 | Result |
| --- | --- | --- | --- | --- |
| 1 | Fetch operands | 9.87×10^4 | 6.54×10^3 |  |
| 2 | Compare exponents | 9.87×10^4 | 6.54×10^3 |  |
| 3 | Shift one operand | 9.87×10^4 | 0.654×10^4 |  |
| 4 | Add | 9.87×10^4 | 0.654×10^4 | 10.524×10^4 |
| 5 | Normalize result | 9.87×10^4 | 0.654×10^4 | 1.0524×10^5 |
| 6 | Round result | 9.87×10^4 | 0.654×10^4 | 1.05×10^5 |
| 7 | Store result | 9.87×10^4 | 0.654×10^4 | 1.05×10^5 |

### 6.3 没有流水线时的耗时

PPT 给出循环：

```c
float x[1000], y[1000], z[1000];
...
for (i = 0; i < 1000; i++)
    z[i] = x[i] + y[i];
```

假设每个 stage 花 1 ns，单次浮点加法 7 个 stage，因此：

- 1 次加法约 7 ns。
- 1000 次加法约 7000 ns。

### 6.4 有流水线时的耗时

把浮点加法器拆成 7 个独立硬件/functional units：

1. 第一个单元取两个操作数。
2. 第二个单元比较指数。
3. 后续单元继续 shift、add、normalize、round、store。
4. 前一阶段输出作为后一阶段输入。

PPT 表 2.3 表示：第 0 个数据进入 Fetch 后，后续每个时间步都有新数据进入流水线；流水线填满后，每个时间步都能产出一个结果。

PPT 结论：

- 单个 floating point addition 仍然需要 7 ns。
- 但 1000 次 floating point additions 现在只需要 1006 ns。

一般公式：若流水线有 `k` 个阶段，连续处理 `N` 个独立任务，每阶段 1 个时间单位，则总时间约为：

```text
N + k - 1
```

这里 `N = 1000`，`k = 7`，所以总时间是 `1000 + 7 - 1 = 1006 ns`。

### 6.5 流水线最重要的复习点

- 流水线提高的是吞吐量 throughput，不一定降低单条指令 latency。
- 流水线需要任务之间相对独立，才能连续填入。
- 流水线存在填充和排空开销，因此短任务流收益不如长任务流明显。

---

## 7. Multiple issue 与 speculation

### 7.1 Multiple issue

**Multiple issue processors** 会复制 functional units，并尝试同时执行程序中的不同指令。

PPT 例子：

```c
for (i = 0; i < 1000; i++)
    z[i] = x[i] + y[i];
```

如果有多个 adder，例如 adder #1 和 adder #2，就可以让不同的 `z[i]` 加法同时进行。

### 7.2 Static multiple issue

**Static multiple issue**：functional units 在编译时由编译器安排。

优点：编译器有时间对程序进行更深入分析。

缺点：编译器不知道运行时状态，例如 cache miss、分支实际走向、运行时依赖等。

### 7.3 Dynamic multiple issue / Superscalar

**Dynamic multiple issue**：functional units 在运行时调度。

PPT 标注：dynamic multiple issue 与 **superscalar（超标量）** 相关。

特点：处理器在运行时检查哪些指令可以并行发射，能利用实际运行状态做决策。

### 7.4 Speculation

为了使用 multiple issue，系统必须找到可以同时执行的指令。很多时候系统无法提前完全确定某些指令是否真的需要执行，因此会使用 **speculation（推测执行）**。

PPT 定义：

- 编译器或处理器对某条指令/分支结果做出猜测。
- 基于这个猜测提前执行指令。

PPT 例子：

```c
z = x + y;
if (z > 0)
    w = x;
else
    w = y;
```

系统可能推测 `z` 会是正数，因此提前执行 `w = x`。如果推测错误，就必须回退错误结果，并重新计算正确路径，例如 `w = y`。

复习要点：speculation 可以提高吞吐和并行度，但错误推测会带来回滚代价。

---

## 8. Hardware multithreading

### 8.1 基本定义

**Hardware multithreading** 指一个物理 CPU core 能够在硬件中跟踪多个线程的 architectural state，例如：

- registers
- program counter
- 其他线程状态

因此，core 可以在硬件层面在线程之间切换。

### 8.2 目的：隐藏 stall

硬件多线程的作用是：当当前任务 stall 时，系统仍能继续做有用工作。

典型 stall：当前线程等待内存数据加载。

如果一个线程因 memory load 等原因停住，硬件可以切换到另一个可运行线程，从而减少执行单元空闲时间。

### 8.3 Fine-grained multithreading

**Fine-grained**：处理器在每条指令之后切换线程，并跳过 stalled threads。

优点：有机会避免因为 stall 造成的机器时间浪费。

缺点：如果某个线程已经 ready 并且有很长一串指令可执行，它仍可能每执行一条指令就要等其他线程轮转，单线程延迟可能变差。

### 8.4 Coarse-grained multithreading

**Coarse-grained**：只有当前线程因为耗时操作而 stall 时，处理器才切换到其他线程。

优点：切换不需要做到几乎瞬时，硬件要求相对低。

缺点：对短 stall 可能仍然会空闲；线程切换本身也会引入延迟。

### 8.5 Simultaneous multithreading, SMT

**SMT** 是 fine-grained multithreading 的一种变体。

特点：

- 允许多个线程同时使用处理器中的多个 functional units。
- 如果多个线程都有可发射的指令，SMT 可以在同一周期内从不同线程发射指令。

限制：

- 并不总是存在让不同线程同时执行的好机会。
- 多个线程可能争用同一执行资源、cache、带宽等。

### 8.6 PPT 第 54 页图的四类执行方式

PPT 图比较了四种方式：

1. **Conventional Processor**：线程 1 执行一段后，通过 interrupt / exception / OS call 进入 OS context switch code，再切换到线程 2。切换主要依赖 OS 上下文切换，代价较高。
2. **Coarse-grained Multithreaded, CMT**：线程运行到 cache miss 等长延迟事件后，硬件切换到另一个线程，例如 Thread 1 → Thread 2 → Thread 3。
3. **Fine-grained Multithreaded, FMT**：不同线程的指令细粒度交错执行，常见理解是每条指令或每个周期轮转，跳过 stall 的线程。
4. **Simultaneous Multithreaded, SMT**：同一时间可以把来自多个线程的指令同时发射到不同 functional units 中执行。

---

## 9. CPU vs. Core vs. Processor

### 9.1 Core

**Core** 通常是 CPU 中的基本计算单元。

一个 core 可以：

- 运行一个 program context。
- 如果支持 hardware threads / hyperthreading，也可以运行多个 program contexts。

### 9.2 CPU

一个 CPU 可以有一个或多个 cores。

OS 会把 software processes 和 threads 调度到 CPU/core 上运行。

PPT 给出一个计算式：

```text
X = number of cores × number of hardware threads per core
```

这里 `X` 可以理解为系统可同时暴露给 OS 调度的硬件执行上下文数量。

### 9.3 系统、CPU、Core、Thread 的层次关系

PPT 总结：

- 一个 system 包含 1 个或多个 CPUs。
- 一个 CPU 包含 1 个或多个 cores。
- 每个 core 能执行 1 个或多个 threads，取决于是否支持 hyper-threading 等技术。

### 9.4 Processor

**Processor** 是一个泛称，可以描述任何 CPU，不管它有多少 cores。

### 9.5 Multiprocessor, SMP, multicore

- **Multiprocessor system**：包含多于一个 CPU，多个 CPU 可以并行工作。
- 这种系统称为 **SMP, Symmetric Multi-Processing**。
- **Multicore CPU**：一个 CPU 内部有多个 cores。

### 9.6 PPT 第 59 页图的对比

第 59 页对比了三种硬件组织：

1. **Multi-processor**：多个物理 CPU/processor 在同一系统中协作。
2. **Single-core CPU with Hyper-Threading**：一个物理 core，但维护多个 architectural states，让 OS 看起来有多个硬件线程。
3. **Multi-Core CPU**：一个 CPU 芯片内包含多个 processor cores。

---

## 10. 单进程、单线程与多核

### 10.1 Can a single process run in multiple cores?

答案：**Yes**。

一个进程可以包含多个线程，而这些线程可以被 OS 调度到不同 core 上运行。因此，一个单独的进程可以利用多个 core。

### 10.2 Can a single thread run in multiple cores?

答案：**不能同时在多个 core 上运行同一个 single thread**。

PPT 强调：

- 不存在一个 single thread 同时运行在多个 core 上的情况。
- **Thread migration** 是可能的：线程可以先在 core A 上运行，之后被 OS 迁移到 core B 上运行。
- 迁移不等于“同一时刻在多个 core 上运行”。

同时，PPT 也指出：这并不意味着一个线程内部的指令完全不能并行。单线程内部仍可通过：

- instruction pipelining
- out-of-order execution

实现指令级的并行执行。

---

## 11. Concurrent vs. Parallel

### 11.1 Concurrent system

如果一个系统能够支持两个或多个 actions 在同一时间段内处于进行状态，则称为 concurrent：

> in progress at the same time

重点是“时间段重叠”，不要求物理同一瞬间真的同时执行。

### 11.2 Parallel system

如果一个系统能够支持两个或多个 actions 同时执行，则称为 parallel：

> executing simultaneously

重点是物理意义上的同一时刻执行。

### 11.3 咖啡机类比

PPT 类比：

- **Concurrent = Two queues and one coffee machine**：两个队列，一个咖啡机。两个队列都在推进，但咖啡机同一时刻只能服务一个人。
- **Parallel = Two queues and two coffee machines**：两个队列，两个咖啡机。两个队列可以同时被服务。

### 11.4 Parallel computing vs. Concurrent computing

#### Parallel computing

- 执行发生在同一个 physical instant。
- 在 one-core single processor 上不可能实现真正 parallel computing。

#### Concurrent computing

- 进程生命周期重叠，但执行不一定发生在同一瞬间。
- 在一个 core 上，也可以通过 time-sharing slices 交错执行多个 concurrent processes。

### 11.5 PPT 第 65 页图的含义

- Concurrent Computing：两个线程的执行片段在一条执行资源上交错出现，表现为时间段重叠，但不是同时执行。
- Parallel Computing：Thread 1 和 Thread 2 分别在不同执行资源上前进，表现为同一时刻同时执行。

---

## 12. 易混淆概念对照表

| 概念 | 核心含义 | 关键区别 |
| --- | --- | --- |
| Process | 正在执行的程序实例 | 有独立地址空间和 OS 资源 |
| Thread | 进程内执行流 | 同一进程内线程共享地址空间 |
| Multitasking | 多任务时间片轮转 | 单核上可制造“同时运行”的错觉 |
| Concurrency | 多个任务时间段重叠 | 不要求同一物理瞬间执行 |
| Parallelism | 多个任务同时执行 | 要求同一物理瞬间执行 |
| Core | CPU 内基本计算单元 | 可执行一个或多个硬件线程 |
| CPU | 一个处理器芯片/封装概念 | 可包含一个或多个 core |
| Processor | 泛称，可指 CPU | 不强调 core 数量 |
| Multiprocessor | 多 CPU 系统 | 多个物理 CPU 并行工作 |
| Multicore | 单 CPU 多 core | 一个 CPU 内集成多个 core |
| Pipelining | 把执行拆成阶段 | 提高吞吐，不一定降低单条延迟 |
| Multiple issue | 同时发射多条指令 | 依赖多个 functional units |
| SMT | 多线程同时用多个 functional units | 硬件多线程的一种 |

---

## 13. 期末复习高频问答

### Q1：为什么会有 von Neumann bottleneck？

因为 CPU 和 memory 分离，CPU 需要不断从内存取指令/数据并写回结果。如果互连带宽不够或内存延迟太高，CPU 会等待数据，整体性能受限于数据搬运。

### Q2：Cache 为什么能加速？

因为程序通常有 temporal locality 和 spatial locality。Cache 保存最近用过或附近的数据，命中时可以避免访问慢速主存。

### Q3：Write-through 和 write-back 的区别是什么？

- Write-through：写 cache 时同时写主存。
- Write-back：只写 cache，标记 dirty，替换时再写回。

### Q4：Write-allocate 和 write-around 的区别是什么？

- Write-allocate：store miss 时先把整条 cache line 拉进 cache，再写并标记 dirty。
- Write-around：store miss 时绕过 cache，直接写下一层。

### Q5：为什么循环顺序会影响性能？

因为内存布局和 cache line 决定了连续访问是否能利用空间局部性。C 的二维数组按行连续存储，按行访问通常比按列访问 cache 友好。

### Q6：虚拟内存和 cache 有什么相似点？

二者都利用局部性。Cache 可以看作 CPU 访问主存的缓存；virtual memory 可以看作主存对 secondary storage 的缓存。

### Q7：TLB 是什么？

TLB 是处理器里的地址翻译缓存，用于缓存少量页表项，减少每次访存都查页表的开销。

### Q8：Pipelining 为什么 1000 次加法从 7000 ns 变成 1006 ns？

7 阶段流水线中，单次加法仍需 7 ns，但流水线填满后每 1 ns 完成一个新结果。总时间为 `N + k - 1 = 1000 + 7 - 1 = 1006 ns`。

### Q9：Static multiple issue 和 dynamic multiple issue 有什么区别？

- Static：编译时调度，分析时间充足，但不知道运行时状态。
- Dynamic：运行时调度，也称 superscalar，更能利用实际运行信息。

### Q10：单进程能跑多个 core 吗？单线程能同时跑多个 core 吗？

- 单进程可以，因为它可以包含多个线程，不同线程可被调度到不同 core。
- 单线程不能同时运行在多个 core 上，但可以发生 thread migration，也可在单线程内部通过 ILP 并行执行部分指令。

### Q11：Concurrent 和 parallel 的一句话区别？

Concurrent 是“同一时间段都在推进”；parallel 是“同一物理瞬间同时执行”。

---

## 14. 全 PPT 覆盖确认

本笔记覆盖了 PPT 中的全部主题、定义、图示含义、表格例子和代码例子。逐页核对表见：

- [`../exam/02-parallel-hw-sw-part1-checklist.md`](../exam/02-parallel-hw-sw-part1-checklist.md)
