# 01 - 为什么要并行计算？

对应 PPT/PDF：`1_why_parallel (1).pdf`

这份 PPT 解释并行计算出现的动机：一方面现实问题和模型规模持续变大，另一方面串行程序与单核处理器性能提升已经遇到物理和体系结构瓶颈，所以必须使用并行系统，并且必须由程序员显式写出能够利用并行系统的程序。

---

## 一、本讲主线

PPT 的目录反复出现，完整主线如下：

1. Why we need ever-increasing performance.
2. Why we are building parallel systems.
3. Why we need to write parallel programs.
4. How do we write parallel programs?
5. What we will be doing.
6. Concurrent, parallel, distributed!

对应中文复习框架：

1. 为什么需要越来越高的计算性能：大规模计算有价值。
2. 为什么需要并行系统：串行计算已经触及天花板。
3. 为什么程序员必须写并行程序：串行程序通常不能自动吃满多核性能。
4. 并行程序怎么写：需要重新设计程序和算法，尤其要注意数据并行、任务并行和协调。
5. 本课程会学什么：C/C++ 加 MPI、OpenMP、Pthreads、CUDA。
6. 关键术语：concurrent、parallel、distributed。

---

## 二、大规模计算的价值

### 1. 计算能力和计算需求同时增长

PPT 的核心判断是：

- Computational power is increasing.
- But computation problems and needs are also increasing.

也就是说，计算机越来越强，并不意味着计算资源一定够用，因为人类要解决的问题也在同步变大、变复杂。

### 2. 更大的数据

PPT 给出两个数据增长来源：

- 自然界通过新技术获得的大数据，例如 **High-throughput genotyping**（高通量基因分型/基因测序相关数据）。
- 社会通过互联网生成的大数据，例如互联网平台每天、每分钟持续产生大量数据。

第 4 页图示包含两个例子：

- 左图：DNA 测序成本随时间快速下降，说明测序变便宜后，相关数据量会大幅增加。
- 右图：互联网服务每分钟产生大量数据，说明社会活动也在制造海量计算需求。

复习要点：大数据本身就是并行计算的重要驱动力，因为数据量太大时，串行处理会很慢。

### 3. 更大的模型

PPT 给出两个模型规模增大的例子：

- **Climate modeling**：气候建模。
- **LLMs**：大语言模型。

PPT 明确写到：

- Large models exhibit unprecedented performance.
- Performance improves with increased model scale and computational budget.

也就是：大模型的效果会随着模型规模和计算预算增加而提升，这会直接推动对更强计算能力的需求。

### 4. 更多问题等待计算方法求解

PPT 给出两个还需要计算方法解决的重要问题：

- **Protein folding**：蛋白质折叠。
- **Energy research**：能源研究。

复习要点：并行计算不只是为了“程序跑得快”，也是为了让以前算不动的问题变得可计算。

---

## 三、串行程序性能为什么触及天花板

### 1. 串行程序性能恒等式

PPT 给出性能恒等式：

```text
Execution time
= Instructions / Program
  × Cycles / Instruction
  × Time / Cycle
```

其中：

- `Instructions / Program`：程序需要执行多少条指令。
- `Cycles / Instruction`：每条指令平均需要多少个时钟周期，即 CPI。
- `Time / Cycle`：每个时钟周期的时间。
- `Clock Rate = 1 / Time per Cycle`。

PPT 进一步写到：

```text
Performance ∝ Clock Rate / CPI
```

因此，过去提升串行程序性能的两条核心路线是：

1. 提高 clock rate（时钟频率）。
2. 降低 CPI（每条指令平均周期数）。

### 2. 过去处理器性能如何提升

PPT 回顾了处理器性能提升的几个方向。

#### 2.1 更高的时钟频率

例子：

```text
10 MHz → 200 MHz → 3 GHz
```

含义：单位时间内能执行更多周期。

#### 2.2 更宽的数据通路

例子：

```text
4 bit → 8 bit → 16 bit → 32 bit → 64 bit
```

含义：一次处理的数据宽度变大。

#### 2.3 更高效的流水线

例子：

```text
3.5 CPI → 1.1 CPI
```

含义：通过流水线让平均每条指令花费的周期数下降。

#### 2.4 利用指令级并行 ILP

PPT 给出两种典型机制：

- **Superscalar**：超标量，例如一个周期最多发射 4 条指令。
- **Out-of-order**：乱序执行，从指令流中提取可并行执行的指令。

这些技术都可以降低 CPI，但都需要更多晶体管。

### 3. 性能提升放缓

PPT 的第 10 页标题写作：

- Slow down since 2023

图中展示了处理器性能随时间的提升趋势，早期增长很快，后期增长明显变慢。复习时应记住这一页的核心含义：单核/串行性能提升速度已经放缓，不能再简单依赖处理器换代获得持续大幅提速。

### 4. 频率提升结束：frequency scaling 终结

PPT 明确写到：

- End of frequency scaling.
- Processor clock rate stops increasing.

含义：过去靠不断提高 CPU 频率提升性能的路走不通了。

### 5. ILP 遇到程序依赖墙

PPT 明确写到：

- ILP hits program dependency wall.
- Most real programs expose only about 3-5 independent instructions.
- No further benefit from ILP.

含义：程序中的指令有数据依赖、控制依赖等限制，不可能无限制地从一条串行指令流中挖出并行性。因此，靠超标量、乱序执行等机制继续降低 CPI 的收益有限。

### 6. Moore's Law 与晶体管密度缩放结束

PPT 对 Moore's Law 的表述：

- Gordon Moore 在 1965 年提出：每块芯片上的晶体管数量每年翻倍。
- 这一趋势持续了约 50 年。
- 但现在 no longer holds。

PPT 进一步指出：

- End of CPI decreasing due to the end of transistor density scaling.

含义：过去降低 CPI 依赖更多晶体管支持更复杂的流水线、乱序执行、缓存、预测等结构；晶体管密度继续提升变难后，CPI 下降也遇到瓶颈。

### 7. 为什么难以继续提升晶体管密度

PPT 从器件演化开始说明：

```text
电子管 → 晶体管 → 集成电路 → 大规模集成电路
```

关键概念是 **Dennard scaling**。

PPT 对 Dennard scaling 的定义：

> Power density was constant for a given area of silicon even as you increased the number of transistors because of smaller dimensions of each transistor.

中文理解：随着晶体管尺寸缩小，单位面积内晶体管数量增加，但功率密度仍能保持大致恒定。

PPT 给出的理想结果：

```text
higher transistor density → smaller CPI with constant power density
```

但是 Dennard scaling 大约在 2004 年结束。

其后果是：

```text
More transistors
→ increased power consumption
→ increased heat
→ unreliable processors
```

### 8. Power Density Wall 与 Thermal Wall

第 14 页图示说明：Intel hit the Power Density Wall。

图中的功率密度被拿来和 hot plate、nuclear reactor、rocket nozzle、sun's surface 比较，强调芯片继续提升频率/晶体管密度会带来严重散热问题。

第 15 页进一步写到：

- Intel publicly acknowledged that it had hit a "thermal wall" on its microprocessor line.

结论：传统单核性能提升路线受到功耗、散热和可靠性约束。

---

## 四、路在何方：并行系统

### 1. 从单核走向多核

PPT 明确写到：

- Move away from single-core systems to multicore processors.
- core = central processing unit (CPU).

含义：既然单个核心无法继续靠频率和复杂 ILP 大幅提升，就把更多核心放在同一系统中，让多个核心共同工作。

### 2. 芯片级并行系统例子

PPT 给出 Intel Skylake 例子：

- Intel Skylake (2015)，也叫 6th generation Core i7。
- Quad-core CPU + multi-core GPU integrated on one chip。
- 图中展示 4 个 CPU core 和一个 integrated GPU。

PPT 给出 Intel Xeon Phi 7120A 例子：

- Intel Xeon Phi 7120A coprocessor。
- 61 个 simple x86 cores。
- 主频 1.3 GHz。
- 面向 supercomputing applications 的 accelerator。

### 3. Apple 产品线例子

PPT 用 Apple 产品说明多核已经普及：

- Mac Pro：8 Intel Xeon E5 cores。
- MacBook Pro Retina 15”：6 Intel Core i9 cores。
- iPhone XR：4 CPU cores，6 GPU cores。
- iMac Pro：18 Intel Xeon W cores。

复习要点：并行系统不只存在于超算，普通电脑和手机中也有多核 CPU/GPU。

### 4. GPU 例子

PPT 给出 NVIDIA GV100 Volta GPU：

- 2017 年。
- 80 major processing blocks。
- PPT 特别说明：还有 much, much more parallelism available，后续 Chap6 会详细讲。

含义：GPU 是大规模并行处理器的代表。

### 5. 超算例子

PPT 给出 Summit 超算例子：

- Supercomputing today：clusters of multi-core CPUs + GPUs。
- Oak Ridge National Lab: Summit。
- 4,608 nodes。
- Each node has two 22-core CPUs + 6 GPUs。

复习要点：现代超算通常是“多节点 + 多核 CPU + GPU”的层级并行系统。

---

## 五、为什么必须写并行程序

### 1. 2004 年前后的性能提升答案不同

PPT 给出一个对比：

Before 2004：

```text
Just wait 6 months, and buy a new machine!
```

After 2004：

```text
You need to write parallel software.
```

含义：以前新机器单核性能提升明显，串行程序不改也能变快；现在硬件增加的是核心数，程序不并行就很难自动变快。

### 2. 程序员必须知道并使用多处理器

PPT 写到：

- Adding more processors does not help much if programmers are not aware of them.
- It also does not help if programmers do not know how to use them.
- Serial programs do not benefit from parallel system in most cases.

复习要点：硬件并行性不会自动等于程序性能提升，软件必须显式利用。

### 3. 跑多个串行程序实例通常没用

PPT 用游戏举例：

- Running multiple instances of a serial program often is not very useful.
- Think of running multiple instances of your favorite game.
- What you really want is for it to run faster.

含义：我们通常不是要同时运行多个相同程序，而是要让同一个计算任务更快完成。

---

## 六、能不能自动把串行程序翻译成并行程序

### 1. 两种思路

PPT 提到两种方法：

1. Rewrite serial programs so that they are parallel.
2. Write translation programs that automatically convert serial programs into parallel programs.

### 2. 自动并行化很难

PPT 明确写到：

- This is very difficult to do.
- Success has been limited.

### 3. 自动转换结果可能效率很低

PPT 进一步说明：

- Some coding constructs can be recognized by an automatic program generator and converted to a parallel construct.
- However, it is likely that the result will be a very inefficient program.

### 4. 最好的并行解法可能需要新算法

PPT 最重要的一句话：

- Sometimes the best parallel solution is to step back and devise an entirely new algorithm.

复习要点：并行程序设计不是简单把串行代码加几个线程；很多时候要重新思考算法结构。

---

## 七、例子：求 n 个值之和

这一部分展示了从串行求和到并行归约的思想，是本讲最重要的算法例子。

### 1. 串行求和

问题：

```text
Compute n values and add them together.
```

串行伪代码：

```c
sum = 0;
for (i = 0; i < n; i++) {
    x = Compute_next_value(...);
    sum += x;
}
```

含义：一个核心按顺序计算每个值并累加。

### 2. 用 p 个核心做局部求和

PPT 假设：

- 有 `p` 个 cores。
- `p` much smaller than `n`。
- 每个核心执行大约 `n / p` 个值的 partial sum。

每个核心使用自己的私有变量：

```c
my_sum = 0;
my_first_i = ...;
my_last_i = ...;
for (my_i = my_first_i; my_i < my_last_i; my_i++) {
    my_x = Compute_next_value(...);
    my_sum += my_x;
}
```

PPT 强调：

- Each core uses its own private variables.
- Each core executes this block independently of the other cores.

复习要点：局部求和阶段是数据并行；每个核心处理不同的数据块，但执行相同操作。

### 3. p = 8, n = 24 的例子

PPT 给出的 24 个返回值是：

```text
1, 4, 3,
9, 2, 8,
5, 1, 1,
5, 2, 7,
2, 5, 0,
4, 1, 8,
6, 5, 1,
2, 3, 9
```

若 8 个核心各处理 3 个值，则每个核心的 `my_sum` 为：

| Core | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| my_sum | 8 | 19 | 7 | 15 | 7 | 13 | 12 | 14 |

全局和为：

```text
8 + 19 + 7 + 15 + 7 + 13 + 12 + 14 = 95
```

### 4. 朴素 master 汇总方法

PPT 首先给出一种直接方法：

- 所有核心完成自己的 `my_sum` 后，把结果发送给指定的 master core。
- master core 接收所有结果并完成最终加法。

伪代码逻辑：

```c
if (I'm the master core) {
    sum = my_x;              // 实际含义是从自己的局部和开始
    for each core other than myself {
        receive value from core;
        sum += value;
    }
} else {
    send my_x to the master; // 实际含义是发送自己的局部和
}
```

PPT 图示结果：最终 `sum = 95` 存在 core 0，其他核心仍保持自己的局部和。

局限：master core 做了全部汇总工作，其他核心在汇总阶段基本闲置。

### 5. 更好的并行算法：树形归约

PPT 提出：

- Do not make the master core do all the work.
- Share it among the other cores.

算法步骤：

1. 把核心两两配对。
2. Core 0 加上 core 1 的结果。
3. Core 2 加上 core 3 的结果。
4. Core 4 加上 core 5 的结果。
5. Core 6 加上 core 7 的结果。
6. 接着只保留偶数编号核心继续。
7. Core 0 加上 core 2 的结果。
8. Core 4 加上 core 6 的结果。
9. 接着只保留编号能被 4 整除的核心继续。
10. Core 0 加上 core 4 的结果。
11. 最终 core 0 得到全局和。

对 `p=8` 的例子，PPT 第 34 页图示的树形过程是：

第一轮：

```text
core 0: 8  + 19 = 27
core 2: 7  + 15 = 22
core 4: 7  + 13 = 20
core 6: 12 + 14 = 26
```

第二轮：

```text
core 0: 27 + 22 = 49
core 4: 20 + 26 = 46
```

第三轮：

```text
core 0: 49 + 46 = 95
```

这就是 reduction / tree reduction 的基本思想。

### 6. 两种全局求和方法的复杂度对比

#### 6.1 p = 8 时

PPT 分析：

- 第一种 master 汇总法：master core 执行 7 次 receive 和 7 次 addition。
- 第二种树形归约法：master core 执行 3 次 receive 和 3 次 addition。
- 改进超过 2 倍。

#### 6.2 p = 1000 时

PPT 分析：

- 第一种方法：master 需要 999 次 receive 和 999 次 addition。
- 第二种方法：master 只需要 10 次 receive 和 10 次 addition。
- 改进接近 100 倍。

#### 6.3 渐近复杂度

PPT 给出核心对比：

```text
O(p) vs O(ln p)
```

原因：

- 朴素 master 汇总需要线性收集 `p - 1` 个结果，所以是 `O(p)`。
- 树形归约每一轮活跃核心数约减半，需要的轮数等于完全二叉树深度，所以是 `O(ln p)`。

PPT 写到：

```text
p 个节点的完全二叉树的深度 O(ln p)
```

复习要点：并行算法设计的关键不只是“把局部计算分给多个核心”，还包括“如何高效合并结果”。

---

## 八、并行的基本类型

### 1. Task parallelism：任务并行

PPT 定义：

- Partition various tasks carried out solving the problem among the cores.

中文理解：把解决问题所需的不同任务分配给不同核心。

特点：

- 不同核心可能执行不同种类的工作。
- 任务之间可能有生产者-消费者关系、流水关系或依赖关系。

### 2. Data parallelism：数据并行

PPT 定义：

- Partition the data used in solving the problem among the cores.
- Each core carries out similar operations on its part of the data.

中文理解：把数据分块，每个核心对自己的数据块执行相同或相似操作。

特点：

- 操作相同，数据不同。
- 常见于数组、矩阵、图遍历、批量计算、求和归约等任务。

### 3. 批改试卷例子

PPT 给出一个教学例子：

- 15 questions。
- 300 exams。
- 3 个 TA：TA#1、TA#2、TA#3。

#### 3.1 数据并行批改

PPT 第 41 页：

- TA#1 批改 100 exams。
- TA#2 批改 100 exams。
- TA#3 批改 100 exams。

含义：每个 TA 都批完整试卷，但处理不同学生的数据。

#### 3.2 任务并行批改

PPT 第 42 页：

- TA#1 批改 Questions 1-5。
- TA#2 批改 Questions 6-10。
- TA#3 批改 Questions 11-15。

含义：每个 TA 负责不同问题/任务。

### 4. 求和例子中的数据并行与任务并行

PPT 第 43 页把串行循环放在“数据并行”标题下，含义是：

- 求 `n` 个值时，可以把不同区间的数据分给不同核心。
- 每个核心都执行 `Compute_next_value` 和累加。
- 这是数据不同、操作相似。

PPT 第 44 页把 master 汇总伪代码放在“任务并行”标题下，并列出 tasks：

1. Sending。
2. Receiving + Addition。

含义：在汇总阶段，不同核心承担不同任务：有的核心发送局部和，有的核心接收并加和。

---

## 九、并行程序中的协调 Coordination

PPT 明确写到：

- Cores usually need to coordinate their work.

需要协调的三个核心方面：

### 1. Communication：通信

PPT 定义：

- One or more cores send their current partial sums to another core.

中文理解：核心之间需要传递数据，例如把局部和发送给另一个核心。

### 2. Load balancing：负载均衡

PPT 定义：

- Share the work evenly among the cores so that one is not heavily loaded.

中文理解：尽量让每个核心工作量相近，避免某个核心特别忙、其他核心等待。

### 3. Synchronization：同步

PPT 定义：

- Because each core works at its own pace, make sure cores do not get too far ahead of the rest.

中文理解：不同核心执行速度不同，需要同步机制保证程序顺序和数据依赖正确。

复习要点：并行程序复杂的根源很大程度来自通信、负载均衡和同步，而不是单个核心上的计算。

---

## 十、本课程会做什么

PPT 第 47 页写到：

- Learning to write programs that are explicitly parallel.
- Using the C and CPP language.
- Using three different extensions to C/CPP.

具体框架包括：

| 框架 | 面向系统类型 | PPT 说明 |
|---|---|---|
| MPI | distributed-memory system | Message-Passing Interface for distributed-memory system |
| OpenMP | shared-memory system | OpenMP for shared-memory system |
| Pthreads | shared-memory system | Posix Threads for shared-memory system |
| CUDA | hybrid system | CUDA for hybrid system |

注意：PPT 文字中写“three different extensions to C/CPP”，但后面列出了 MPI、OpenMP、Pthreads、CUDA 四项。复习时以 PPT 列出的四个框架为准。

---

## 十一、并行系统类型

### 1. Shared-memory system：共享内存系统

PPT 定义：

- The cores can share access to the computer's memory.
- Coordinate the cores by having them examine and update shared memory locations.

中文理解：多个核心可以访问同一块内存，通过读写共享内存位置协调工作。

图示含义：

- 多个 core 连接到同一个 memory。
- 核心间通信可以通过共享变量、共享数组等内存位置实现。

对应课程框架：

- OpenMP。
- Pthreads。

### 2. Distributed-memory system：分布式内存系统

PPT 定义：

- Each core has its own, private memory.
- The cores must communicate explicitly by sending messages across a network.

中文理解：每个核心/节点有自己的私有内存，不能直接读写别人的内存，必须通过网络显式发送消息。

图示含义：

- Core 0 对应 Memory 0。
- Core 1 对应 Memory 1。
- 直到 Core p-1 对应 Memory p-1。
- 各核心通过 network 连接。

对应课程框架：

- MPI。

### 3. Hybrid system：混合/异构系统

PPT 第 47 页把 CUDA 对应到 hybrid system。

结合前面 CPU + GPU 例子理解：

- 系统可能同时有 CPU 和 GPU。
- CPU 与 GPU 协同工作。
- 后续 CUDA 部分会展开。

---

## 十二、关键术语：Concurrent、Parallel、Distributed

PPT 第 51 页给出三个定义。

### 1. Concurrent computing：并发计算

PPT 定义：

- A program is one in which multiple tasks can be in progress at any instant.

中文理解：一个程序中多个任务可以在某一时刻都处于“进行中”状态。并发强调任务进度重叠，不一定要求同一瞬间真的在不同处理器上同时执行。

### 2. Parallel computing：并行计算

PPT 定义：

- A program is one in which multiple tasks cooperate closely to solve a problem.

中文理解：多个任务紧密协作共同解决同一个问题。并行通常强调为了加速同一个计算任务而进行协作。

### 3. Distributed computing：分布式计算

PPT 定义：

- A program may need to cooperate with other programs to solve a problem.

中文理解：一个程序可能需要与其他程序合作来解决问题，往往涉及不同节点、不同内存空间和显式通信。

---

## 十三、本讲小结

PPT 第 52 页小结（1）：

1. The laws of physics have brought us to the doorstep of multicore technology.
2. Serial programs typically do not benefit from multiple cores.
3. Automatic parallel program generation from serial program code is not the most efficient approach to get high performance from multicore computers.

中文整理：

1. 物理规律和硬件发展瓶颈把我们带到了多核时代。
2. 串行程序通常不能自动从多核中获益。
3. 从串行代码自动生成并行程序不是获得多核高性能的最高效方法。

PPT 第 53 页小结（2）：

1. Learning to write parallel programs involves learning how to coordinate the cores.
2. Parallel programs are usually very complex and therefore require sound program techniques and development.

中文整理：

1. 学并行程序设计，本质上要学会如何协调多个核心。
2. 并行程序通常很复杂，因此需要可靠的程序设计技术和开发方法。

---

## 十四、术语表

| 术语 | 含义 |
|---|---|
| Execution time | 程序执行时间，等于指令数、CPI、周期时间三者乘积 |
| Clock Rate | 时钟频率，周期时间的倒数 |
| CPI | Cycles Per Instruction，每条指令平均需要的周期数 |
| ILP | Instruction-level Parallelism，指令级并行 |
| Superscalar | 超标量，一个周期内发射多条指令 |
| Out-of-order | 乱序执行，从指令流中挖掘可并行执行的部分 |
| Moore's Law | 晶体管数量长期增长趋势，PPT 表述为每年翻倍，已不再成立 |
| Dennard scaling | 晶体管缩小时功率密度保持恒定的缩放规律，约 2004 年结束 |
| Power Density Wall | 功率密度墙，继续提高密度/频率会遇到散热和功耗限制 |
| Thermal Wall | 热墙，微处理器因热问题无法继续沿旧路线提升 |
| Multicore processor | 多核处理器，一个芯片/系统中有多个 CPU core |
| GPU | 图形处理器，大规模并行处理器代表 |
| Supercomputing | 超级计算，现代常见形态是多核 CPU + GPU 集群 |
| Serial program | 串行程序，大多数情况下不能自动利用多核 |
| Parallel software | 并行软件，显式利用多个核心/处理器 |
| Task parallelism | 任务并行，不同核心执行不同任务 |
| Data parallelism | 数据并行，不同核心处理不同数据块但执行相似操作 |
| Communication | 通信，核心之间传递数据 |
| Load balancing | 负载均衡，让工作均匀分配到各核心 |
| Synchronization | 同步，控制核心间执行进度和依赖关系 |
| MPI | Message-Passing Interface，面向分布式内存系统 |
| OpenMP | 面向共享内存系统的并行编程框架 |
| Pthreads | POSIX Threads，面向共享内存系统的线程编程接口 |
| CUDA | 面向 GPU/异构系统的并行编程框架 |
| Shared-memory | 共享内存系统，多个核心共享访问同一内存 |
| Distributed-memory | 分布式内存系统，每个核心/节点有私有内存，通过网络消息通信 |
| Concurrent computing | 多个任务可以同时处于进行中状态 |
| Parallel computing | 多个任务紧密协作解决同一问题 |
| Distributed computing | 一个程序可能与其他程序合作解决问题 |
| Reduction / Tree reduction | 树形归约，把多个局部结果按树形结构合并，复杂度可从 O(p) 降到 O(ln p) |

---

## 十五、容易考的点

### 1. 性能公式

必须能写出并解释：

```text
Execution time
= Instructions / Program
  × Cycles / Instruction
  × Time / Cycle
```

以及：

```text
Performance ∝ Clock Rate / CPI
```

### 2. 串行性能提升为什么停滞

答题框架：

1. 提高 clock rate 遇到 frequency scaling 终结。
2. 降低 CPI 依赖 ILP 和更多晶体管。
3. ILP 遇到程序依赖墙，真实程序通常只有约 3-5 条独立指令可挖掘。
4. 晶体管密度缩放和 Dennard scaling 结束。
5. 功耗、散热、可靠性形成 power density wall / thermal wall。
6. 因而转向 multicore 和并行系统。

### 3. 为什么仅有并行硬件还不够

答题框架：

1. 串行程序通常不能自动受益于多核。
2. 多跑几个串行实例通常不是我们真正想要的。
3. 自动并行化很难，成功有限，结果可能低效。
4. 程序员需要显式写并行程序，甚至重新设计并行算法。

### 4. 求和例子

必须掌握：

1. 串行求和代码。
2. 每个 core 求 partial sum。
3. p=8, n=24 时局部和：8、19、7、15、7、13、12、14。
4. 全局和：95。
5. master 汇总方法复杂度：`O(p)`。
6. 树形归约方法复杂度：`O(ln p)`。
7. p=1000 时 master 从 999 次收发/加法降到 10 次。

### 5. 数据并行 vs 任务并行

必须能用试卷批改例子说明：

- 数据并行：3 个 TA 各批 100 份完整试卷。
- 任务并行：3 个 TA 分别负责 Questions 1-5、6-10、11-15。

也要能用求和例子说明：

- 局部求和阶段：数据并行。
- 汇总阶段：发送、接收+加法体现任务划分。

### 6. 三类协调

必须会列举并解释：

1. Communication。
2. Load balancing。
3. Synchronization。

### 7. 系统类型和框架对应

必须会配对：

- MPI：distributed-memory system。
- OpenMP：shared-memory system。
- Pthreads：shared-memory system。
- CUDA：hybrid system。

### 8. 三个术语定义

必须能区分：

- Concurrent computing。
- Parallel computing。
- Distributed computing。

---

## 十六、逐页覆盖表

| 页码 | PPT 内容 | 本笔记覆盖位置 |
|---:|---|---|
| 1 | 标题：为什么要并行计算；教师王桢与邮箱 | 开头说明 |
| 2 | 目录：性能需求、并行系统、并行程序、并行类型、课程内容、术语 | 一、本讲主线 |
| 3 | 大规模计算的价值：计算能力增长，问题和需求也增长 | 二-1 |
| 4 | 更大的数据：高通量基因分型、互联网每分钟数据 | 二-2 |
| 5 | 更大的模型：气候建模、LLMs | 二-3 |
| 6 | 更多问题：蛋白质折叠、能源研究 | 二-4 |
| 7 | 目录：进入“串行已经触及天花板” | 三 |
| 8 | 串行性能恒等式，Performance 正比于 Clock Rate / CPI | 三-1 |
| 9 | 时钟频率、数据通路、流水线、ILP、超标量、乱序执行 | 三-2 |
| 10 | 处理器性能提升放缓 | 三-3 |
| 11 | 频率缩放结束、ILP 依赖墙、3-5 条独立指令 | 三-4、三-5 |
| 12 | Moore's Law、晶体管密度缩放结束、CPI 下降结束 | 三-6 |
| 13 | Dennard scaling、2004 年结束、功耗热可靠性链条 | 三-7 |
| 14 | Power Density Wall 图示 | 三-8 |
| 15 | Thermal wall、从单核走向多核、core=CPU | 三-8、四-1 |
| 16 | Intel Skylake、Xeon Phi 7120A | 四-2 |
| 17 | Apple 多核产品例子 | 四-3 |
| 18 | NVIDIA GV100 Volta GPU | 四-4 |
| 19 | Summit 超算：4608 nodes，每节点 2×22-core CPU + 6 GPU | 四-5 |
| 20 | 目录：进入“发挥并行系统优势” | 五 |
| 21 | 2004 前后程序性能提升方式变化 | 五-1 |
| 22 | 程序员必须知道/使用多处理器，串行程序通常不受益 | 五-2 |
| 23 | 多个串行实例通常没用，想让同一程序更快 | 五-3 |
| 24 | 串行程序改写或自动翻译为并行程序，困难且成功有限 | 六-1、六-2 |
| 25 | 自动转换可能低效，最好重新设计新算法 | 六-3、六-4 |
| 26 | 求 n 个值并相加，串行代码 | 七-1 |
| 27 | p 个核心，每个处理约 n/p，私有变量独立执行 | 七-2 |
| 28 | p=8,n=24 的 24 个值 | 七-3 |
| 29 | master 汇总法伪代码 | 七-4 |
| 30 | 局部和表格与全局和 95 | 七-3、七-4 |
| 31 | 更好的全局求和方法引入 | 七-5 |
| 32 | 不让 master 做全部工作，核心两两配对 | 七-5 |
| 33 | 偶数核心继续、能被 4 整除的核心继续直到 core 0 | 七-5 |
| 34 | 树形归约图：27/22/20/26 → 49/46 → 95 | 七-5 |
| 35 | p=8 时 master 7 次 vs 3 次，超过 2 倍提升 | 七-6.1 |
| 36 | p=1000 时 999 次 vs 10 次，接近 100 倍提升 | 七-6.2 |
| 37 | O(p) vs O(ln p)，完全二叉树深度 O(ln p) | 七-6.3 |
| 38 | 目录：进入并行基本类型 | 八 |
| 39 | Task parallelism 和 Data parallelism 定义 | 八-1、八-2 |
| 40 | 批改试卷例子：15 questions，300 exams，3 个 TA | 八-3 |
| 41 | 数据并行批改：每个 TA 100 份试卷 | 八-3.1 |
| 42 | 任务并行批改：按题号 1-5、6-10、11-15 分工 | 八-3.2 |
| 43 | 求和例子中的数据并行 | 八-4 |
| 44 | 求和汇总中的任务并行：Sending、Receiving+Addition | 八-4 |
| 45 | Coordination：Communication、Load balancing、Synchronization | 九 |
| 46 | 目录：进入课程涉及的并行框架 | 十 |
| 47 | C/C++，MPI、OpenMP、Pthreads、CUDA | 十 |
| 48 | Shared-memory 与 Distributed-memory 定义 | 十一-1、十一-2 |
| 49 | Shared-memory / Distributed-memory 图示 | 十一-1、十一-2 |
| 50 | 目录：进入关键术语含义 | 十二 |
| 51 | Concurrent、Parallel、Distributed 定义 | 十二 |
| 52 | 小结（1）：物理规律、多核、串行程序、自动生成不高效 | 十三 |
| 53 | 小结（2）：协调核心、并行程序复杂、需要可靠开发技术 | 十三 |
| 54 | 谢谢，Q&A | 逐页覆盖表 |
