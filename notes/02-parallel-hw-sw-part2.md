# 02 并行硬件和并行软件（Ch 2.3）

> 来源：`3_parallel_hw_sw_part2.pdf`，题名为“并行硬件和并行软件 (Ch 2.3)”，第 1-113 页。  
> 主线：从 Flynn 分类法出发，先区分 SISD / SIMD / MISD / MIMD，再把 MIMD 按内存组织方式细分为共享式内存与分布式内存；随后学习互连网络的拓扑、带宽、延迟和等分宽度，最后理解多核系统中的 cache coherence 与 false sharing。

---

## 0. PPT 总目录与复习主线

本 PPT 覆盖三个大模块：

1. **Classification of parallel systems**：并行系统分类，核心是 Flynn taxonomy，以及 MIMD 下的共享内存 / 分布式内存细分。
2. **Interconnection networks**：互连网络，理解共享内存系统和分布式内存系统如何连接处理器、内存和节点。
3. **Cache coherence**：缓存一致性，理解多个私有 cache 保存同一变量时为什么会出现不可预测结果，以及硬件协议如何协调。

考试复习时建议先建立层次树：

```text
计算机体系结构
├── SISD：传统冯·诺依曼串行机
├── SIMD：单指令多数据
│   ├── 阵列计算机
│   └── 向量计算机
├── MISD：多指令单数据，极少使用/存在争议
└── MIMD：多指令多数据，现代并行系统主流
    ├── 共享式内存
    │   ├── UMA / SMP / CSM
    │   └── NUMA / DSM
    │       ├── ncNUMA
    │       └── ccNUMA
    └── 分布式内存
        ├── MPP
        └── COW / WSC
```

---

## 1. 传统分类方法与 Flynn 分类法

### 1.1 传统计算机分类方法及缺陷

传统计算机可以按以下维度分类：

- **根据尺寸**：微型机、小型机、中型机、大型机、巨型机。
- **根据类型**：模拟计算机、数字计算机、混合计算机。
- **根据用途**：专用计算机、通用计算机。

PPT 举例包括 VAX 11 小型机、IBM System/3 中型机、IBM Z9 大型机。

传统分类方法的问题：

- 随着硬件技术发展，按尺寸等标准划分会随时间变化。
- 这种分类不能反映机器的**系统结构特征**。

为了解决这些问题，Michael J. Flynn 在 1972 年提出基于**指令流**和**数据流**的分类方法。

### 1.2 Flynn 分类法的概念

- **指令流（Instruction stream）**：机器执行的指令序列，即把一系列数据送入数据处理单元进行修改的命令。
- **数据流（Data stream）**：由指令流调用的数据序列，包括输入数据和中间结果，但不包括输出数据。
- **多倍性（Multiple）**：系统性能瓶颈部件上处于同一执行阶段的指令或数据的最大可能个数。

Flynn 分类使用 instruction 和 data 两个维度：

| 分类 | 指令流 | 数据流 | PPT 例子 |
| --- | --- | --- | --- |
| **SISD** | 1 个 | 1 个 | 传统冯·诺依曼计算机 |
| **SIMD** | 1 个 | 多个 | 向量计算机、阵列计算机 |
| **MISD** | 多个 | 1 个 | 很少用 / 存在争议 |
| **MIMD** | 多个 | 多个 | 多处理机、多计算机系统 |

其中 I 表示 instruction stream，D 表示 data stream；S 表示 single，M 表示 multiple。

---

## 2. SISD / SIMD / MISD / MIMD

### 2.1 SISD：单指令单数据

SISD 是传统串行计算机：

- 硬件上不支持并行化计算。
- 所有指令串行执行。
- CPU 在一个时钟周期内只能执行一条数据流。
- 早期计算机多为 SISD，例如早期 IBM PC、早期巨型机等。

### 2.2 SIMD：单指令多数据

SIMD 可以实现**数据级并行**：对多个不同数据流并行执行相同的数据处理操作。

适用场景：

- 使用向量和矩阵的复杂科学计算。
- 大规模工程计算。
- 数字信号处理、图像处理等领域。

PPT 示例：

```c
for (i = 0; i < n; i++)
    x[i] += y[i];
```

理想情况下，控制单元给多个 ALU 发同一条指令，多个 ALU 同时处理 `x[1]`、`x[2]`、...、`x[n]` 等数据项。

如果没有和数据项一样多的 ALU，就把任务切分成多个 round 分批处理。例如 4 个 ALU 处理 `X[0]` 到 `X[14]` 时，最后一轮只有 3 个元素，ALU4 空闲。

SIMD 在 PPT 中继续分为：

- 阵列计算机。
- 向量计算机。

### 2.3 SIMD：阵列计算机

阵列计算机的基本思想：用一个**单一控制单元**提供信号，驱动多个处理单元同时运行。

特点：

- 每个处理器单元由 CPU 或功能增强版计算单元和本地内存组成。
- 所有处理器单元都由同一个控制单元发出的指令流控制。
- 每个处理单元可以选择执行或不执行控制器发出的指令流。
- 处理单元之间通过互连网络连接。

PPT 例子：美国 ILLIAC-IV 阵列计算机，1960 年代建造完成，1981 年停用。PPT 还给出 ILLIAC-IV 的 8×8 处理器/存储器组结构图。

PPT 结论：目前阵列计算机的发展没有取得较大成功，发展前景不明朗。

### 2.4 SIMD：向量计算机

向量计算机是专门对**向量**进行处理的计算机：

- 主要以流水线结构为主。
- 以向量作为基本操作单元。
- 操作数和结果都以向量形式存在。

PPT 例子：

- 第一台向量计算机 Cray-1，由 Cray Research 公司 1975 年推出，曾在科学计算领域占据统治地位。
- 我国自主研发的第一台大型向量计算机“757”于 1983 年交付使用，1985 年获国家科技进步一等奖。

向量处理器与传统 CPU 的区别：

- **向量处理器**：能够对数组或数据向量进行操作。
- **传统 CPU**：对单独的数据元素或标量进行操作。

向量处理器主要部件：

1. **向量寄存器**：存储由多个操作数组成的向量，长度为 4-128 个 64 位元素不等。
2. **向量化和流水化的功能部件**：对向量中每个元素执行同样操作。
3. **向量指令**：对向量进行操作，而不是对标量进行操作。
4. **交叉/交错存储器（interleaved memory）**：
   - 内存系统由多个内存体（banks）组成。
   - 每个 bank 能够独立同时访问。
   - 它主要提升 throughput，不一定降低一次访问的 latency。
   - 访问一个 bank 后，再次访问同一 bank 要等待；但访问不同 bank 可以更快。
   - 如果太多请求映射到同一 bank，就会发生访问冲突。
5. **步长式/跨步式存储器访问（strided memory access）**：访问向量中固定间隔的元素，例如第 1、5、9 个元素。
6. **硬件散射/聚集（hardware scatter/gather）**：
   - gather：读取无固定间隔的数据。
   - scatter：写入无固定间隔的数据。

向量处理器优点：

- 速度快。
- 容易使用。
- 向量编译器擅长识别可向量化代码。
- 编译器能指出不能向量化的循环及原因，帮助用户决定是否重写代码。
- 内存带宽高。
- 能充分利用高速缓存中的每个元素。

向量处理器缺点：

- 不能很好处理不规则数据结构和其他并行结构。
- 可扩展性受限；可扩展性指处理更大问题的能力。
- 新一代系统更多通过增加向量处理器数量，而不是增加向量长度来扩展。
- 支持长向量需要定制，成本昂贵。

### 2.5 MISD：多指令单数据

MISD 中，每个处理器按照不同指令流的要求，对同一个数据流进行不同处理。

PPT 强调：

- 该类型本身存在争议。
- 有人认为这种计算机至今未出现。
- 也有人认为某些结构类似 MISD，例如共享内存多处理器系统和计算机流水线结构。

考试中通常只需记住：MISD = 多个指令流 + 一个数据流，实际很少使用。

### 2.6 MIMD：多指令多数据

MIMD 中：

- 每个处理器都有自己的指令流。
- 也可以和其他处理器共享指令流。
- 每个处理器处理自己的数据。

PPT 结论：MIMD 是**最广泛应用的并行体系结构形式**。现代流行并行处理结构基本都可以划分为 MIMD，包括：

- 超算。
- 计算机集群。
- 分布式系统。
- 多处理器计算机。
- 多核计算机。

---

## 3. SIMT 与 GPU

### 3.1 SIMT 体系结构

随着 GPU 发展，出现了基于 SIMD 的新架构 **SIMT**。

SIMT = **Single Instruction stream, Multiple Threads stream**，即单指令流多线程流。

PPT 定义：SIMT 是并行计算中使用的一种模型，主要把 SIMD 与多线程结合在一起，广泛应用于 GPU 计算单元中。

GPU 图示包含：

- 多个 SIMT 核心集群。
- 每个集群包含 SIMT 核。
- 核心集群通过互连网络连接到 memory partitions。
- memory partitions 再连接到 GDDR3/5。

### 3.2 SIMT vs SIMD

SIMT 比 SIMD 更灵活：

- SIMT 允许一条指令的多个数据分开寻址。
- SIMD 的多个数据通常必须是连续在一起的片段。

SIMD 中：

- 向量元素之间可以自由通信。
- SIMD 向量存在于相同地址空间，例如都在 CPU 的同一个寄存器中。

SIMT 中：

- 每个线程的寄存器是私有的。
- 线程之间只能通过共享内存和同步机制通信。

### 3.3 GPU 与图形处理流水线

实时图形应用编程接口使用：

- 点。
- 线。
- 三角形。

来表示物体表面，并用图形处理流水线把物体表面的内部表示转换为像素数组，像素数组可以显示到屏幕上。

流水线的许多阶段是可编程的，通过 **shader（着色函数）**说明。

GPU 与 SIMD / SIMT 的关系：

- GPU 使用 SIMD 并行优化性能。
- 对邻近元素使用相同的 shader，相当于使用相同控制流。
- GPU 严重依赖硬件多线程以避免内存访问延迟。
- GPU 不是纯粹 SIMD 系统：
  - 在一个给定核上，ALU 使用 SIMD 并行。
  - GPU 有很多核，每个核都能独立执行指令流。

---

## 4. Flynn 分类法的局限性与扩展

Flynn 分类法局限性：

- 分类对象主要是控制驱动方式下的串行处理和并行处理计算机，不适合非控制驱动方式计算机。
- 把两个不同等级的功能并列对待，导致 MISD 计算机不存在或难以对应现实机器。
- 分类太粗，对流水线处理机划分不明确：例如标量流水线为 SISD，向量流水线为 SIMD。

其他分类方法：

- 冯氏分类法：冯泽云 1972 年提出，按最大并行度定量描述计算机系统。
- D. J. Kuck：1978 年按控制流和执行流分类。
- Wolfagan Handler：1977 年根据并行度和流水线分类。

Flynn 扩展分类主线：

- SISD：冯·诺依曼机。
- SIMD：向量计算机、阵列计算机。
- MIMD：
  - 共享式内存：UMA、NUMA，其中 NUMA 可分 ccNUMA、ncNUMA。
  - 分布式内存：MPP、COW。

---

## 5. MIMD 的内存组织：共享式内存与分布式内存

### 5.1 MIMD 细化分类

按照不同 CPU 如何组织和共享内存，MIMD 机器分为两类：

1. **共享式内存（Shared Memory）**。
2. **分布式内存（Distributed Memory）**。

有些资料把基于分布式内存的 MIMD 计算机称为基于 **Message-Passing（消息传递 / 消息驱动）** 的计算机。

### 5.2 共享式内存系统

共享式内存系统中，处理器之间共享内存，并通过共享内存通信。

特点：

- 所有处理器通过软件或硬件方式连接到一个“全局可用”的存储器。
- 线程之间通过共享内存地址通信。
- “共享内存”指把所有存储器抽象成一个整体存储地址。

共享式内存系统分为：

| 类型 | 英文 | 别名 |
| --- | --- | --- |
| 集中共享内存系统 | Centralized Shared Memory, CSM | SMP / UMA |
| 分布式共享内存系统 | Distributed Shared Memory, DSM | NUMA |

### 5.3 集中共享式内存：CSM / SMP / UMA

集中共享式内存又叫：

- Centralized Shared Memory。
- Symmetric Multiprocessors（SMP，对称多处理器）。
- Uniform Memory Access（UMA，一致存储访问系统）。

特点：

- 处理器数目较少，可以共享一个集中式存储器。
- 所有处理器能平等访问存储器，因此称为“对称”。
- 每个处理器访问存储器的延迟相同，因此称为“统一 / 一致存储访问”。
- 所有处理器均匀共享一个存储器。
- 每个处理器可以拥有私有内存或高速缓存。

PPT 图示包括两种情形：

- **基于多核芯片的集中共享内存系统**：多个 core、各自多级缓存、共享缓存、共享存储器和 I/O。
- **基于多个芯片的集中共享内存系统**：每个芯片可看作一个处理器，经总线或互连网络连接到同一个存储器；每个处理器有自己的私有内存和共享内存。

### 5.4 分布式共享内存：DSM / NUMA

分布式共享内存又叫：

- Distributed Shared Memory（DSM）。
- Non-Uniform Memory Access（NUMA，非一致存储访问系统）。

特点：

- 每个处理器拥有自己的存储器。
- 每个处理器也可以访问其他节点的存储器。
- 访问本地内存与访问远程内存的延迟不同，因此称为 NUMA。
- 所有处理器能访问一个单一地址空间。
- 可以使用 `LOAD` 和 `STORE` 指令访问远程内存。
- 访问远程内存比访问本地内存延迟更高。
- 每个处理器可以使用高速缓存。

PPT 给出的类型：

- **NC-NUMA / ncNUMA**：Non Cache NUMA，不带缓存的分布式共享内存系统。
- **CC-NUMA / ccNUMA**：Cache Coherence NUMA，带缓存一致性的分布式共享内存系统。

二者共同点：

- 共享存储器在物理上分布在不同处理器的本地存储器之上。
- 它们通过总线或互连网络连接。
- 系统把这些本地存储抽象成全局存储器，允许任何处理器访问。

### 5.5 分布式内存系统

分布式内存系统中：

- 处理器之间不共享内存。
- 处理器通过消息驱动 / 消息传递通信。
- 要共享的数据必须作为消息从一个处理器传到另一个处理器。
- 如果两个处理器之间没有运行软件协议辅助，一个处理器无法访问另一个处理器存储器的数据。

体系结构特点：

- 每台计算机通过消息机制连接，例如以太网。
- 每台计算机有自己的处理器。
- 每个处理器有自己的私有内存。
- 私有内存只供本处理器访问。
- 其他计算机不能直接访问。
- 每台计算机有自己独立的物理地址空间。

分布式内存系统分为：

1. **MPP：大规模并行处理器系统**。
2. **COW：工作站机群系统**。

### 5.6 MPP：Massively Parallel Processors

MPP = Massively Parallel Processors，大规模并行处理器系统。

特点：

- 由成百上千台计算机组成的大规模并行计算机系统。
- 主要应用于科学技术、工程模拟等以计算为主的科研工作。
- 通常开发困难、价格高、市场有限。
- 是国家和公司综合实力的象征。

MPP 基本架构：

- 每个节点通常可看作一个没有硬盘的计算机。
- MPP 节点一般只驻留操作系统内核。
- 多个节点由一条 I/O 总线连接到同一个硬盘。
- MPP 网络一般不是普通高速以太网，而是制造商专有的定制高速通信网络。

### 5.7 COW / WSC：Cluster Of Workstations / Warehouse-Scale Computer

COW = Cluster Of Workstations，工作站机群系统，也叫 Workstations Cluster / WSC（仓库级计算机）。

特点：

- 由大量家用计算机或工作站通过商用网络连接而成。
- 很多大公司数据中心是典型例子。
- 随着云计算发展，COW 越来越重要。
- 过去 COW 更多为科学家和工程师提供高性能计算；现在已成为全世界信息技术基础设施。

COW 基本架构：

- 每个节点都是独立计算机。
- 每个节点有自己的硬盘、CPU、存储器等。
- 节点在商用网络协作下组成工作站机群系统。

COW 交换机层次结构：

- COW 通常由多个服务器阵列排列而成。
- **机架**：容纳服务器和交换机的外壳框架，一个机架上往往有多个服务器。
- 服务器之间通过**机架交换机**通信。
- **服务器阵列**：由多个机架排列而成，阵列内部机架之间通过**阵列交换机**通信。

COW 成本：

- 成本极高。
- 包含机房、配电、制冷基础设施、服务器和联网设备。
- 一般一个 COW 可容纳上万台服务器。

PPT 例子：腾讯云计算数据中心机房、Microsoft 水下数据中心。

Top500 例子：

- 2018 年 6 月全球超算 Top500 中，437 台采用 COW 架构，63 台采用 MPP 架构。
- 前十名中，6 台使用 MPP 架构。
- 中国神威太湖之光使用 MPP 架构。

### 5.8 COW vs HPC

PPT 对比：

- 部分 HPC 采用 COW 架构，但一般不采用商业互联网和商业芯片；HPC 通常使用定制芯片和通信网络。
- HPC 强调线程级并行或数据级并行。
- COW 强调请求级并行，即多个网络请求可能同时访问一台机器。
- HPC 常常满负载持续数周以完成大规模运行作业。
- COW 面向并发请求，通常不会长期满负载。

### 5.9 分类小结

并行计算机分类：

- Flynn 四类：SISD、SIMD、MISD、MIMD。
- 共享内存系统：
  - CSM / SMP / UMA。
  - DSM / NUMA。
- 分布式内存系统：
  - MPP。
  - COW / WSC。

---

## 6. 互连网络基础

### 6.1 为什么互连网络重要

互连网络对分布式内存系统和共享内存系统性能都有决定性作用。

**Interconnection Network, ICN**：一种可编程系统，用来在终端之间传输数据。

作用：

- 把并行机器各部分连接起来，是并行计算机体系结构的核心。
- 与 LAN / WAN 共享基本概念。
- 但因为时间尺度和需求不同，设计 trade-off 很不一样。

### 6.2 互连网络的四个领域

按设备数量和距离，互连网络分为四类：

| 类型 | 中文 | 典型范围 / 特点 |
| --- | --- | --- |
| WAN | Wide-Area Networks，广域网 | 跨全球，数百万设备，距离数千公里，需要 internetworking 支持 |
| LAN | Local-Area Networks，局域网 | 机器房、楼宇、校园，数百设备，几米到数十公里；例：Ethernet 10 Gbps over 40 km |
| SAN | System-Area Networks，系统区域网络 | 一台“机器”内部，例如多处理器系统或超算，数百到数千设备；天河二号 16K nodes；典型距离小数米到几十米，也可数百米；InfiniBand 120 Gbps over 300 m |
| On-Chip Network | 片上网络 | 单芯片内部，连接 cache、directory、processor core 等微体系结构元素；常见几十个设备，距离毫米级；例：IBM Cell、Intel multicores、Tile processors |

PPT 关注重点：**On-Chip Networks** 与 **System-Area Networks**。

### 6.3 为什么要研究互连

互连网络提供：

- 系统到外部世界的连接。
- 单个计算机系统内部多个层次的连接。

好的互连网络设计目标：

- 在最少时间内传输最大信息量。
- 同时考虑成本和功耗约束。
- 对应用而言，通信管理可能是性能关键。

发展趋势：

- 对通信带宽需求不断提高。
- 计算能力与存储容量增加。
- 交换网络正在取代总线，例如 Ethernet networks using switches 取代 using hubs。
- 计算机体系结构师 / 工程师必须理解互连问题和解决方案，才能有效设计和评估系统。

### 6.4 ICN 关心的通信特征

PPT 强调的 ICN 关注点：

- Latency 必须低。
- Bandwidth 必须高。
- 消息特征：
  - 许多小消息。
  - 消息大小有若干固定尺寸。
  - 最大消息通常是一个 cache block size，约 64 或 128 bytes。

由此带来的设计含义：

- 两层协议足够：link level 和 node level。
- 通信协议必须简单。
- 不需要 packet dropping，也不需要复杂 flow control。

---

## 7. Network topology：节点、链路、拓扑指标

### 7.1 Node 与 Link

一个 node 封装：

- 一个或多个处理器。
- communication controller / assist（CA）。
- router。

Router 之间通过 links 相连，link 可以是单向的，也可以是双向的。

### 7.2 Link、Channel、Flit、Packet

- **Link**：连接一对 node 的一组 wires，可以单向或双向。
- **Flit**：flow control protocol 决定的传输单位。
- Flit size 由 link latency 和可用 buffer 数量决定。
- **Channel = link + sender + receiver**。
- 一个 message 在 channel 上传输时会被拆成 packets。
- 一个 packet 包含 header、trailer、payload。

### 7.3 Network topology 指标

**Network topology** 是网络形状，决定一条消息从一个 node 到另一个 node 需要经过的距离，距离通常用 link 数或 network hops 表示。

重要特征：

- **Diameter**：最大距离。
- **Average distance**：平均距离。
- **Degree**：连接到一个 switch 的 link 数量。

PPT 例子：

- 所示网络的 diameter = 3，例如 node 1 到 node 6。
- 所有 15 对节点距离总和为 24。
- Average distance = 24 / 15 = 1.6。

距离清单：

```text
d(1,2)=1, d(1,3)=2, d(1,4)=1, d(1,5)=2, d(1,6)=3
d(2,3)=1, d(2,4)=2, d(2,5)=2, d(2,6)=2
d(3,4)=2, d(3,5)=1, d(3,6)=1
d(4,5)=1, d(4,6)=2
d(5,6)=1
```

---

## 8. Shared-memory interconnects

互连网络影响分布式内存系统和共享内存系统性能。PPT 分为两类：

- Shared memory interconnects。
- Distributed memory interconnects。

### 8.1 Bus interconnect

Bus interconnect 是：

- 一组并行通信 wires。
- 加上一些控制 bus 访问的硬件。

特点：

- 通信 wires 被连接到 bus 的设备共享。
- 随着连接到 bus 的设备数增加，对 bus 的竞争增加。
- 竞争增加会导致性能下降。

### 8.2 Switched interconnect 与 Crossbar

Switched interconnect 使用 switches 控制连接设备之间的数据路由。

典型例子：**Crossbar（交叉开关矩阵）**。

Crossbar 特点：

- 允许不同设备之间同时通信。
- 比 bus 更快。
- 但 switch 和 link 成本较高。

PPT 图示包括：

- 4 个处理器 `Pi` 与 4 个内存模块 `Mj` 的 crossbar switch。
- crossbar 内部开关配置。
- 多个处理器同时访问内存的情形。

---

## 9. Distributed-memory interconnects

分布式内存互连分为两组：

1. **Direct interconnect**。
2. **Indirect interconnect**。

### 9.1 Direct interconnect

Direct interconnect 中：

- 每个 switch 直接连接到一个 processor-memory pair。
- switch 之间再互相连接。

PPT 图示直接互连例子：

- **Ring**。
- **Toroidal mesh（二维环面网格）**。

### 9.2 Bisection width

**Bisection width（等分宽度）**用于衡量：

- 同时通信数量。
- 网络 connectivity。

直观问题：把网络分成两个相等部分后，跨越分割线的 simultaneous communications 可以有多少？

PPT 图示包括：

- ring 的两种 bisection。
- toroidal mesh 上计算 bisection width 的示意，重点是数跨越一半划分的 links。

### 9.3 Fully connected network

Fully connected network 中，每个 switch 都直接连接到每个其他 switch。

若节点数为 `p`，PPT 给出：

```text
bisection width = p^2 / 4
```

### 9.4 Hypercube

Hypercube（超立方体）是高度连接的 direct interconnect。

PPT 用归纳方式构造：

- 一维 hypercube 是有两个 processors 的 fully-connected system。
- 二维 hypercube 由两个一维 hypercube 通过连接“对应”switch 构成。
- 三维 hypercube 由两个二维 hypercube 通过连接“对应”switch 构成。

PPT 图示给出 one-dimensional、two-dimensional、three-dimensional hypercubes。

### 9.5 Bandwidth 与 Bisection bandwidth

- **Bandwidth**：一条 link 传输数据的速率，通常以 megabits/s 或 megabytes/s 表示。
- **Bisection bandwidth**：衡量网络质量。它不是只数连接两个 halves 的 link 数，而是把这些 links 的 bandwidth 加总。

### 9.6 Indirect interconnect

Indirect interconnect 通常用单向 links、处理器集合和 switching network 表示。

特点：

- 每个 processor 有 outgoing link 和 incoming link。
- 中间有 switching network。
- switches 不一定直接连接 processor。

简单例子：

- Crossbar。
- Omega network。

PPT 图示包括：

- generic indirect network。
- distributed memory 的 crossbar interconnect。
- omega network。
- omega network 中一个 2×2 switch 的示意：输入可直连输出，也可交叉到另一输出。

---

## 10. 通信延迟、带宽与消息传输时间

PPT 在互连网络末尾给出两个基本定义：

- **Latency**：源端开始传输数据到目的端开始接收第一个 byte 之间经过的时间。
- **Bandwidth**：目的端开始接收第一个 byte 后，接收数据的速率。

消息传输时间公式：

```text
Message transmission time = l + n / b
```

其中：

- `l` = latency，单位 seconds。
- `n` = length of message，单位 bytes。
- `b` = bandwidth，单位 bytes/second。

这个公式要能解释：短消息受 latency 影响大，长消息除了 latency 外还受 `n/b` 影响。

---

## 11. Cache coherence

### 11.1 问题背景

PPT 回顾：

- caches 由系统硬件管理。
- 程序员不能直接控制 cache。
- 这会带来不希望出现的后果。

PPT 示例：两个 core 分别有私有 cache，通过 interconnect 访问 memory。初始内存中 `x=2`，并有 `y0`、`y1`、`z1`。

执行顺序：

| Time | Core 0 | Core 1 |
| --- | --- | --- |
| 0 | `y0 = x;` | `y1 = 3*x;` |
| 1 | `x = 7;` | 不涉及 `x` 的语句 |
| 2 | 不涉及 `x` 的语句 | `z1 = 4*x;` |

问题：`z1` 会得到 `4*7=28` 还是 `4*2=8`？

PPT 结论：**Unpredictable**，无论 write-through 还是 write-back，都可能因为多个 cache 中对同一变量的副本不同步而导致不可预测。

### 11.2 Cache coherence problem

当多个处理器的 cache 存储同一个变量时，一个处理器更新该 cache 变量后，需要保证其他处理器 cache 中保存的该变量也被更新或失效。

这就是 **Cache Coherence Problem**。

### 11.3 Cache coherence protocol

Cache coherence protocol 规定 reads、writes、invalidations、updates 如何协调，使得一个 core 修改数据项后，其他 core 不会继续使用 stale copies。

特点：

- 按 cache line 工作。
- 每个 private cache 对每个 cached block 维护一个状态。
- 两类事件导致状态转换。

每个 cached block 的状态说明：

- 本地 block 是否 valid。
- 其他 cache 是否可能也有该 block。
- memory 是否 up to date。
- 如果其他 core 请求该 block，应由谁响应。

PPT 列出的常见状态：

- `I`：Invalid。
- `S`：Shared。
- `M`：Modified。
- `O`：Owned。
- `F`：Forward。

两类事件：

1. **Local processor actions on this core**：read hit、read miss、write hit、write miss、eviction 等。
2. **Remote coherence actions caused by other cores**：另一个 core 请求 shared copy、请求 exclusive write permission、发送 invalidations 等。

### 11.4 Snooping cache coherence

Snooping（监听）cache coherence 的图示含义：

- 多个 CPU/cache controller 连接到 shared bus。
- 当某个 cache controller 发出 block access request，其他 cache controller 在 shared bus 上监听（snooping）。
- 通过监听总线事务，cache 可以发现其他 core 对自己缓存 block 的读写请求，从而执行更新或失效等一致性动作。

### 11.5 Directory-based cache coherence

Directory-based cache coherence 使用一个 directory 数据结构存储每条 cache line 的状态。

特点：

- Directory 存储每条 cache line 的 status。
- 也支持 distributed-memory。
- Directory 以分布式方式维护。

PPT 图示：full bit vector directory format。

例子：

- P1 cache 中 line A 为 M。
- P2 cache 中 line B 为 S。
- P3 cache 中 line B 为 S。
- Directory 表：
  - A：nodes = `100`，state = `EM`。
  - B：nodes = `011`，state = `S`。
  - C：nodes = `000`，state = `U`。
  - D：nodes = `000`，state = `U`。

状态含义：

- `E` = Exclusive。
- `S` = Shared。
- `M` = Modified。
- `U` = Uncached。

Directory-based 方案优缺点：

- 缺点：directory 需要大量额外存储。
- 优点：当一个 cache 变量更新时，只需要联系存储该变量的 cores。

### 11.6 False sharing

**False Sharing（伪共享）**：多个 core 看似访问不同变量或数组元素，但这些变量/元素落在同一个 cache line 中，导致系统表现得像这些数据被多个 core 共享，从而产生不必要的一致性通信和性能下降。

PPT 示例代码结构：

```c
/* Private variables */
int i, j, iter_count;

/* Shared variables initialized by one core */
int m, n, core_count;
double y[m];

iter_count = m / core_count;

/* Core 0 does this */
for (i = 0; i < iter_count; i++)
    for (j = 0; j < n; j++)
        y[i] += f(i, j);

/* Core 1 does this */
for (i = iter_count; i < 2*iter_count; i++)
    for (j = 0; j < n; j++)
        y[i] += f(i, j);
```

假设：

- `m = 8`。
- `core_count = 2`。
- 每条 cache line 是 64 bytes。

由于 `double` 通常是 8 bytes，`y[0]` 到 `y[7]` 可能正好落在同一条 64-byte cache line 中。虽然 Core 0 更新 `y[0..3]`，Core 1 更新 `y[4..7]`，逻辑上没有共享同一元素，但硬件以 cache line 为单位维护一致性，因此系统表现得好像 `y` 的元素被两个 core 共享。

---

## 12. 术语表

| 术语 | 含义 |
| --- | --- |
| Instruction stream | 指令流，机器执行的指令序列 |
| Data stream | 数据流，由指令调用的数据序列，包括输入和中间结果 |
| SISD | Single Instruction Single Data，传统串行机 |
| SIMD | Single Instruction Multiple Data，单指令多数据，数据级并行 |
| MISD | Multiple Instruction Single Data，多指令单数据，极少使用/存在争议 |
| MIMD | Multiple Instruction Multiple Data，多指令多数据，现代并行主流 |
| SIMT | Single Instruction Multiple Threads，单指令多线程，GPU 常用模型 |
| Array computer | 阵列计算机，单控制单元驱动多个处理单元 |
| Vector computer | 向量计算机，以向量为基本操作单元 |
| Interleaved memory | 交错存储器，由多个可独立访问的 banks 组成 |
| Strided access | 跨步访问，访问固定间隔元素 |
| Scatter/Gather | 对不连续数据写入/读取 |
| UMA | Uniform Memory Access，一致存储访问 |
| SMP | Symmetric Multiprocessor，对称多处理器 |
| NUMA | Non-Uniform Memory Access，非一致存储访问 |
| MPP | Massively Parallel Processors，大规模并行处理器系统 |
| COW / WSC | Cluster of Workstations / Warehouse-Scale Computer，工作站机群/仓库级计算机 |
| ICN | Interconnection Network，互连网络 |
| WAN/LAN/SAN/On-Chip Network | 广域网/局域网/系统区域网络/片上网络 |
| Node | 节点，封装处理器、CA、router |
| Link | 节点间 wires，可单向或双向 |
| Channel | link + sender + receiver |
| Flit | flow control 决定的传输单位 |
| Packet | message 拆分后的包，含 header、trailer、payload |
| Diameter | 网络中任意两点最大距离 |
| Average distance | 所有节点对距离平均值 |
| Degree | 一个 switch 连接的 link 数 |
| Bisection width | 把网络等分后跨越分割的可并发通信/连接数量 |
| Bandwidth | 链路传输数据速率 |
| Bisection bandwidth | 等分后跨越连接的总带宽 |
| Latency | 从源端开始发送到目的端开始收到第一个 byte 的时间 |
| Crossbar | 交叉开关矩阵，允许多对设备同时通信 |
| Omega network | 一种间接互连网络 |
| Cache coherence | 缓存一致性，避免多个 cache 副本不一致 |
| Snooping | 监听式一致性，通过监听 shared bus 协调 |
| Directory-based coherence | 基于目录的一致性，用 directory 记录 cache line 状态 |
| False sharing | 伪共享，不同数据落在同一 cache line 导致不必要一致性开销 |

---

## 13. 容易漏掉的细节

1. Flynn 分类不是按“处理器数量”直接分，而是按**指令流数量**和**数据流数量**分。
2. SIMD 是同一条指令作用于多个数据；SIMT 是同一指令流下多个线程，线程寄存器私有，通信要靠共享内存和同步。
3. 向量处理器的 interleaved memory 主要提升 throughput，不一定降低单次访问 latency。
4. MIMD 是现代并行系统主流，但还要继续按内存组织区分 shared memory 和 distributed memory。
5. UMA 重点是访问共享内存 latency 相同；NUMA 重点是本地/远程内存 latency 不同。
6. Distributed memory 中，一个处理器不能直接访问另一个处理器的内存，必须通过消息或软件协议。
7. MPP 和 COW 都属于分布式内存，但 MPP 常用定制高速网络和面向科学工程计算，COW 更接近数据中心和请求级并行。
8. 互连网络的核心指标包括 latency、bandwidth、diameter、average distance、degree、bisection width、bisection bandwidth。
9. `Message transmission time = l + n/b` 中，`l` 是 latency，`n/b` 是由消息长度和带宽决定的传输时间。
10. Cache coherence 按 cache line 工作，不是按单个变量工作；这也是 false sharing 的根源。
11. Directory-based coherence 的优点是只联系相关 cores，缺点是 directory 需要额外存储。
12. False sharing 中，core 访问的数组元素不同，但如果在同一个 cache line 上，硬件仍会把它们当作共享 cache line 来协调。

---

## 14. 逐页知识点覆盖

| 页码 | PPT 内容 | 本笔记位置 |
| --- | --- | --- |
| 1 | 标题：并行硬件和并行软件；Ch 2.3；教师王桢 | 来源说明 |
| 2 | 目录：并行系统分类、Flynn taxonomy、SIMD、MIMD、共享/分布式内存、互连网络、cache coherence | 0 |
| 3 | 传统计算机按尺寸、类型、用途分类 | 1.1 |
| 4 | VAX 11、IBM System/3、IBM Z9 示例 | 1.1 |
| 5 | 传统分类缺陷；Flynn 1972 年提出基于数据流和指令流的分类 | 1.1 |
| 6 | Michael J. Flynn 简介；Eckert-Mauchley 奖；IEEE/ACM Fellow | 1.1 |
| 7 | 指令流、数据流、多倍性定义 | 1.2 |
| 8 | Flynn 2×2 分类表：SISD/SIMD/MISD/MIMD | 1.2 |
| 9 | 四类指令流/数据流数量和例子；SIMT 名称 | 1.2、3.1 |
| 10 | SISD 体系结构与串行机特点 | 2.1 |
| 11 | SIMD 体系结构；数据级并行；适用领域；阵列/向量 | 2.2 |
| 12 | SIMD `x[i] += y[i]` 示例；控制单元、多个 ALU、多个 data items | 2.2 |
| 13 | ALU 数少于数据项时分批处理；最后可能 idle | 2.2 |
| 14 | 阵列计算机思想、组成、控制、互连；ILLIAC-IV；发展前景 | 2.3 |
| 15 | ILLIAC-IV 8×8 处理器/存储器组结构 | 2.3 |
| 16 | 向量计算机定义；流水线；向量基本操作单元；Cray-1 | 2.4 |
| 17 | 我国“757”大型向量计算机 | 2.4 |
| 18 | 高庆狮院士引文 | 2.4 背景备注 |
| 19 | 向量处理器 vs 传统 CPU | 2.4 |
| 20 | 向量寄存器、向量化/流水化功能部件、向量指令 | 2.4 |
| 21 | Interleaved memory；banks；throughput vs latency；bank conflict | 2.4 |
| 22 | Strided memory access；hardware scatter/gather | 2.4 |
| 23 | 向量处理器优点 | 2.4 |
| 24 | 向量处理器缺点 | 2.4 |
| 25 | MISD 定义、争议和类似例子 | 2.5 |
| 26 | MIMD 定义；现代并行系统主流；超算/集群/分布式/多核 | 2.6 |
| 27 | SISD/MISD/SIMD/MIMD 图示对比 | 1.2、2 |
| 28 | SIMT 体系结构；GPU 核心集群、互连、memory partitions、GDDR | 3.1 |
| 29 | SIMT vs SIMD：寻址、连续片段、寄存器私有、通信方式 | 3.2 |
| 30 | GPU 图形 API；点线三角形；图形处理流水线；shader | 3.3 |
| 31 | GPU 使用 SIMD；硬件多线程隐藏内存延迟；不是纯 SIMD | 3.3 |
| 32 | Flynn 局限性；冯氏、Kuck、Handler 分类法 | 4 |
| 33 | MIMD 按内存组织分 shared/distributed；message-passing 说法 | 5.1 |
| 34 | 共享式内存系统通过共享内存通信；全局可用存储器 | 5.2 |
| 35 | 分布式内存系统不共享内存；通过消息通信 | 5.5 |
| 36 | Flynn 分类扩展树：UMA/NUMA/MPP/COW/ccNUMA/ncNUMA | 4、5 |
| 37 | 章节页：共享式内存系统 | 5.2 |
| 38 | 共享式内存系统两类：CSM/SMP/UMA 与 DSM/NUMA | 5.2 |
| 39 | UMA 与 NUMA multicore system 图示 | 5.3、5.4 |
| 40 | CSM/SMP/UMA 定义；对称和一致访问原因 | 5.3 |
| 41 | CSM 特点；多核芯片集中共享内存结构 | 5.3 |
| 42 | 多芯片集中共享内存系统；总线；私有内存与共享内存 | 5.3 |
| 43 | DSM/NUMA 定义；本地/远程内存延迟不同 | 5.4 |
| 44 | DSM 特点；单一地址空间；LOAD/STORE 访问远程；远程延迟高；cache | 5.4 |
| 45 | NC-NUMA：不带缓存的分布式共享内存系统 | 5.4 |
| 46 | CC-NUMA：带缓存一致性；物理分布、逻辑全局 | 5.4 |
| 47 | 章节页：分布式内存系统 | 5.5 |
| 48 | 分布式内存系统分类 MPP/COW；消息机制；私有内存；独立物理地址空间 | 5.5 |
| 49 | MPP 定义、规模、应用、成本与象征意义 | 5.6 |
| 50 | MPP 基本架构：无盘节点、OS kernel、I/O 总线、定制高速网络 | 5.6 |
| 51 | COW 定义、数据中心例子、云计算重要性 | 5.7 |
| 52 | COW 节点是独立计算机，有硬盘/CPU/存储器 | 5.7 |
| 53 | COW 机架、机架交换机、服务器阵列、阵列交换机 | 5.7 |
| 54 | 腾讯云计算数据中心机房 | 5.7 |
| 55 | Microsoft 水下数据中心；COW 成本和规模 | 5.7 |
| 56 | 2018 Top500 中 COW/MPP 数量；神威太湖之光 MPP | 5.7 |
| 57 | COW vs HPC：网络/芯片、并行粒度、负载模式 | 5.8 |
| 58 | 并行计算机分类小结 | 5.9 |
| 59 | 目录：互连网络；分析共享内存与分布式内存互连；cache coherence | 6 |
| 60 | 互连网络对 shared/distributed memory 性能有决定性作用 | 6.1 |
| 61 | ICN 定义；连接并行机器；与 LAN/WAN 相似但 trade-off 不同 | 6.1 |
| 62 | ICN 四类：WAN、LAN、SAN、On-Chip | 6.2 |
| 63 | WAN：全球、internetworking、数百万设备、数千公里 | 6.2 |
| 64 | LAN：机房/楼宇/校园、数百设备、几米到数十公里、Ethernet | 6.2 |
| 65 | SAN：一台机器内部、多处理器/超算、天河二号、InfiniBand | 6.2 |
| 66 | On-Chip：单芯片内 cache/directory/core；毫米级；关注 On-Chip 和 SAN | 6.2 |
| 67 | 为什么研究互连：外部连接、系统内部多层连接、最大信息量最短时间 | 6.3 |
| 68 | 带宽需求趋势；交换网络取代总线；工程师需理解互连问题 | 6.3 |
| 69 | ICN 关注：低 latency、高 bandwidth、小消息、cache block 大小、简单协议 | 6.4 |
| 70 | 章节页：Network Topology | 7 |
| 71 | Node 封装 processor、CA、router；router 由 link 连接 | 7.1 |
| 72 | Link、flit、channel、packet、header/trailer/payload | 7.2 |
| 73 | Topology 定义；diameter、average distance、degree | 7.3 |
| 74 | 网络距离计算例：diameter=3，average=24/15 | 7.3 |
| 75 | Recall: Shared Memory System 图示 | 5.2、8 |
| 76 | Recall: Distributed Memory System 图示 | 5.5、9 |
| 77 | 互连网络影响性能；共享内存互连/分布式内存互连 | 8、9 |
| 78 | 章节页：Shared memory interconnects | 8 |
| 79 | Bus interconnect 定义；共享 wires；设备增加导致竞争和性能下降 | 8.1 |
| 80 | Switched interconnect；switch；crossbar；同时通信；成本高 | 8.2 |
| 81 | Crossbar 连接 4 个处理器和 4 个内存模块；内部开关与同时访问 | 8.2 |
| 82 | 章节页：Distributed memory interconnects | 9 |
| 83 | Direct / Indirect interconnect 定义 | 9 |
| 84 | 章节页：Direct interconnect | 9.1 |
| 85 | Direct interconnect 图示：ring、toroidal mesh | 9.1 |
| 86 | Bisection width 定义 | 9.2 |
| 87 | Ring 的两种 bisection 图示 | 9.2 |
| 88 | Computing bisection width 图示 | 9.2 |
| 89 | Fully connected network；bisection width = p^2/4 | 9.3 |
| 90 | Hypercube 定义与归纳构造 | 9.4 |
| 91 | 一维、二维、三维 hypercube 图示 | 9.4 |
| 92 | Bandwidth 与 bisection bandwidth 定义 | 9.5 |
| 93 | 章节页：Indirect interconnect | 9.6 |
| 94 | Indirect interconnect 定义；crossbar 与 omega network | 9.6 |
| 95 | Generic indirect network 图示 | 9.6 |
| 96 | Distributed memory 的 crossbar interconnect 图示 | 9.6 |
| 97 | Omega network 图示 | 9.6 |
| 98 | Omega network 中 switch 图示 | 9.6 |
| 99 | Latency 与 bandwidth 定义 | 10 |
| 100 | Message transmission time = l + n / b | 10 |
| 101 | 目录：Cache coherence；理解和运用基本机制 | 11 |
| 102 | Cache 硬件管理，程序员不能直接控制；潜在后果 | 11.1 |
| 103 | 两 core、两 cache、interconnect、memory 中 x/y0/y1/z1 图 | 11.1 |
| 104 | 执行时序表；z1 可能为 28 或 8；不可预测 | 11.1 |
| 105 | Cache coherence problem 定义 | 11.2 |
| 106 | Cache coherence protocol 定义；按 cache line；状态；两类事件 | 11.3 |
| 107 | cache block 状态含义；I/S/M/O/F；local 与 remote 事件例子 | 11.3 |
| 108 | Snooping cache coherence 图示 | 11.4 |
| 109 | Directory-based coherence：directory 存 cache line 状态；支持 distributed-memory；分布式维护 | 11.5 |
| 110 | Full bit vector directory format；E/S/M/U；A/B/C/D 示例 | 11.5 |
| 111 | Directory-based 缺点和优点 | 11.5 |
| 112 | False sharing 示例代码；m=8、2 cores、64-byte line；y 元素像被共享 | 11.6 |
| 113 | Q&A 结束页 | 已覆盖 |
