# 02 - 并行硬件和并行软件 Part 2 复习清单

对应笔记：[`notes/02-parallel-hw-sw-part2.md`](../notes/02-parallel-hw-sw-part2.md)

这份清单用于快速检查 `3_parallel_hw_sw_part2.pdf` 中 Ch 2.3 是否已经复习到位。

---

## 一、PPT 主线与总层次

- [ ] 能说明本 PPT 的三条主线：并行系统分类、互连网络、cache coherence。
- [ ] 能说明并行系统分类的核心是 Flynn taxonomy。
- [ ] 能说明 Flynn 分类之后，要重点看 MIMD 如何继续按内存组织细分。
- [ ] 能说明互连网络用于连接处理器、内存、节点和网络设备。
- [ ] 能说明 cache coherence 解决的是多个私有 cache 中同一变量副本不一致的问题。
- [ ] 能画出总层次：SISD、SIMD、MISD、MIMD。
- [ ] 能继续细分 SIMD：阵列计算机、向量计算机。
- [ ] 能继续细分 MIMD：共享式内存、分布式内存。
- [ ] 能继续细分共享式内存：CSM/SMP/UMA 与 DSM/NUMA。
- [ ] 能继续细分 NUMA：ncNUMA 与 ccNUMA。
- [ ] 能继续细分分布式内存：MPP 与 COW/WSC。
- [ ] 能说明本讲后半部分的逻辑：系统分类 → 互连网络 → cache coherence → false sharing。

---

## 二、传统分类方法与 Flynn 分类法

- [ ] 能说出传统计算机分类的三个维度：尺寸、类型、用途。
- [ ] 能举出按尺寸分类：微型机、小型机、中型机、大型机、巨型机。
- [ ] 能举出按类型分类：模拟计算机、数字计算机、混合计算机。
- [ ] 能举出按用途分类：专用计算机、通用计算机。
- [ ] 能记住 PPT 例子：VAX 11、IBM System/3、IBM Z9。
- [ ] 能说明传统分类方法的缺陷：随硬件发展而变化，不能反映系统结构特征。
- [ ] 能记住 Flynn 在 1972 年提出基于 instruction stream 和 data stream 的分类。
- [ ] 能定义 Instruction stream：机器执行的指令序列。
- [ ] 能定义 Data stream：由指令流调用的数据序列，包括输入数据和中间结果，不包括输出数据。
- [ ] 能定义 Multiple：系统性能瓶颈部件上处于同一执行阶段的指令或数据的最大可能个数。
- [ ] 能写出 Flynn 的 2×2 分类：SISD、SIMD、MISD、MIMD。
- [ ] 能说明 `S` 表示 single，`M` 表示 multiple，`I` 表示 instruction stream，`D` 表示 data stream。

---

## 三、SISD / SIMD / MISD / MIMD 四类系统

- [ ] 能写出 `SISD = Single Instruction stream + Single Data stream`。
- [ ] 能说明 SISD 是传统串行计算机。
- [ ] 能说明 SISD 硬件上不支持并行化计算。
- [ ] 能说明 SISD 所有指令串行执行。
- [ ] 能写出 `SIMD = Single Instruction stream + Multiple Data streams`。
- [ ] 能说明 SIMD 是对多个数据流执行同一条指令。
- [ ] 能说明 SIMD 实现的是 data-level parallelism。
- [ ] 能举出 SIMD 适用场景：向量、矩阵、科学计算、工程计算、信号处理、图像处理。
- [ ] 能写出 SIMD 示例：`for (i = 0; i < n; i++) x[i] += y[i];`。
- [ ] 能说明 SIMD 中一个控制单元向多个 ALU 发同一条指令。
- [ ] 能说明如果 ALU 数少于数据项，就要分多轮处理，最后可能有 ALU idle。
- [ ] 能写出 `MISD = Multiple Instruction streams + Single Data stream`。
- [ ] 能说明 MISD 存在争议，实际很少使用。
- [ ] 能说明有些人认为共享内存多处理器系统或流水线结构类似 MISD。
- [ ] 能写出 `MIMD = Multiple Instruction streams + Multiple Data streams`。
- [ ] 能说明 MIMD 中每个处理器可以有自己的指令流并处理自己的数据。
- [ ] 能说明 MIMD 是现代并行系统最主流的体系结构。
- [ ] 能举出 MIMD 例子：超算、计算机集群、分布式系统、多处理器计算机、多核计算机。

---

## 四、SIMD 的两类典型机器：阵列计算机与向量计算机

- [ ] 能说明阵列计算机的基本思想：一个单一控制单元驱动多个处理单元。
- [ ] 能说明阵列计算机中每个处理单元可以有 CPU/功能单元和本地内存。
- [ ] 能说明所有处理单元由同一个控制单元发出的指令流控制。
- [ ] 能说明每个处理单元可以选择执行或不执行控制器发出的指令。
- [ ] 能说明处理单元之间通过互连网络连接。
- [ ] 能记住阵列计算机例子：ILLIAC-IV。
- [ ] 能记住 ILLIAC-IV 图示是 8×8 处理器/存储器组结构。
- [ ] 能说明 PPT 对阵列计算机的判断：发展没有取得较大成功，前景不明朗。
- [ ] 能定义向量计算机：以向量作为基本操作单元的计算机。
- [ ] 能说明向量计算机主要以流水线结构为主。
- [ ] 能说明向量处理器对数组或数据向量进行操作，传统 CPU 对单独标量进行操作。
- [ ] 能记住向量计算机例子：Cray-1，1975 年推出。
- [ ] 能记住我国“757”大型向量计算机：1983 年交付使用，1985 年获国家科技进步一等奖。
- [ ] 能说出向量处理器的主要部件：向量寄存器、向量化/流水化功能部件、向量指令、interleaved memory、strided access、scatter/gather。
- [ ] 能记住向量寄存器长度：4-128 个 64 位元素不等。
- [ ] 能解释 interleaved memory：内存由多个 banks 组成，不同 bank 可独立同时访问。
- [ ] 能说明 interleaved memory 主要提升 throughput，不一定降低单次访问 latency。
- [ ] 能解释 bank conflict：太多请求映射到同一个 bank，导致访问冲突。
- [ ] 能解释 strided memory access：按固定间隔访问元素，例如第 1、5、9 个元素。
- [ ] 能解释 gather：读取无固定间隔的数据。
- [ ] 能解释 scatter：写入无固定间隔的数据。
- [ ] 能说明向量处理器优点：速度快、容易使用、编译器擅长识别可向量化代码、内存带宽高。
- [ ] 能说明向量处理器缺点：不擅长不规则数据结构，可扩展性受限，支持长向量成本高。

---

## 五、SIMT 与 GPU

- [ ] 能写出 SIMT 全称：Single Instruction stream, Multiple Threads stream。
- [ ] 能说明 SIMT 把 SIMD 与多线程结合起来。
- [ ] 能说明 SIMT 广泛用于 GPU 计算单元。
- [ ] 能说明 GPU 图示包含多个 SIMT 核心集群。
- [ ] 能说明每个 SIMT 核心集群通过互连网络连接到 memory partitions。
- [ ] 能说明 memory partitions 再连接到 GDDR3/5。
- [ ] 能说明 SIMT 比 SIMD 更灵活。
- [ ] 能说明 SIMT 允许一条指令的多个数据分开寻址。
- [ ] 能说明 SIMD 的多个数据通常必须是连续片段。
- [ ] 能说明 SIMD 中向量元素存在于相同地址空间，向量元素之间可自由通信。
- [ ] 能说明 SIMT 中每个线程的寄存器是私有的。
- [ ] 能说明 SIMT 线程之间只能通过共享内存和同步机制通信。
- [ ] 能说明实时图形 API 用点、线、三角形表示物体表面。
- [ ] 能说明图形处理流水线把内部表示转换为像素数组。
- [ ] 能解释 shader：图形流水线中可编程阶段的着色函数。
- [ ] 能说明 GPU 使用 SIMD 并行优化性能。
- [ ] 能说明 GPU 依赖硬件多线程隐藏内存访问延迟。
- [ ] 能说明 GPU 不是纯 SIMD：单个核内 ALU 使用 SIMD，但 GPU 有很多核，每个核可独立执行指令流。

---

## 六、Flynn 分类法的局限性与扩展

- [ ] 能说明 Flynn 分类法主要适合控制驱动方式下的串行处理和并行处理计算机。
- [ ] 能说明 Flynn 分类法不适合非控制驱动方式计算机。
- [ ] 能说明 Flynn 把不同等级的功能并列处理，导致 MISD 难以对应现实机器。
- [ ] 能说明 Flynn 分类太粗，对流水线处理机划分不明确。
- [ ] 能记住例子：标量流水线可看作 SISD，向量流水线可看作 SIMD。
- [ ] 能知道其他分类方法：冯氏分类法、D. J. Kuck 分类法、Handler 分类法。
- [ ] 能写出 Flynn 扩展分类主线：SISD、SIMD、MIMD。
- [ ] 能说明扩展分类中 SIMD 包括向量计算机和阵列计算机。
- [ ] 能说明扩展分类中 MIMD 继续分为共享式内存和分布式内存。
- [ ] 能说明共享式内存继续分为 UMA 与 NUMA。
- [ ] 能说明 NUMA 可分为 ccNUMA 与 ncNUMA。
- [ ] 能说明分布式内存继续分为 MPP 与 COW。

---

## 七、MIMD 的内存组织总分法

- [ ] 能说明 MIMD 按 CPU 如何组织和共享内存，分为 shared memory 与 distributed memory。
- [ ] 能说明 shared memory system 中处理器之间共享内存。
- [ ] 能说明 shared memory system 中线程通过共享内存地址通信。
- [ ] 能说明“共享内存”是把所有存储器抽象成一个整体存储地址。
- [ ] 能说明 distributed memory system 中处理器之间不共享内存。
- [ ] 能说明 distributed memory system 中处理器通过消息传递通信。
- [ ] 能说明 distributed memory 又可称为 message-passing / 消息驱动系统。
- [ ] 能对比 shared memory 与 distributed memory：前者通过共享地址空间通信，后者通过 messages 通信。
- [ ] 能说明 shared memory 更像“大家看同一本共享账本”。
- [ ] 能说明 distributed memory 更像“每个人有自己的本子，要靠传纸条交换信息”。

---

## 八、共享式内存系统：CSM / SMP / UMA 与 DSM / NUMA

- [ ] 能说明共享式内存系统分为 CSM/SMP/UMA 与 DSM/NUMA。
- [ ] 能写出 CSM：Centralized Shared Memory。
- [ ] 能写出 SMP：Symmetric Multiprocessors。
- [ ] 能写出 UMA：Uniform Memory Access。
- [ ] 能说明 CSM/SMP/UMA 的核心：处理器数目较少，共享一个集中式存储器。
- [ ] 能说明 SMP 中“对称”的含义：所有处理器能平等访问存储器。
- [ ] 能说明 UMA 中“统一/一致”的含义：每个处理器访问存储器的延迟相同。
- [ ] 能说明 CSM 图示包括多核芯片集中共享内存系统。
- [ ] 能说明多核芯片集中共享内存系统包括多个 core、各自 cache、共享 cache、共享存储器和 I/O。
- [ ] 能说明 CSM 图示还包括多个芯片通过总线或互连网络访问同一存储器。
- [ ] 能写出 DSM：Distributed Shared Memory。
- [ ] 能写出 NUMA：Non-Uniform Memory Access。
- [ ] 能说明 DSM/NUMA 中每个处理器拥有自己的存储器。
- [ ] 能说明 NUMA 中处理器也可以访问其他节点的存储器。
- [ ] 能说明 NUMA 的核心：访问本地内存与访问远程内存的延迟不同。
- [ ] 能说明 NUMA 仍然给程序员提供单一地址空间。
- [ ] 能说明 NUMA 可以用 `LOAD` 和 `STORE` 访问远程内存。
- [ ] 能说明访问远程内存比访问本地内存延迟更高。
- [ ] 能写出 ncNUMA：Non Cache NUMA，不带缓存的分布式共享内存系统。
- [ ] 能写出 ccNUMA：Cache Coherence NUMA，带缓存一致性的分布式共享内存系统。
- [ ] 能说明 ncNUMA 与 ccNUMA 的共同点：物理上分布，逻辑上全局。

---

## 九、分布式内存系统：MPP 与 COW / WSC

- [ ] 能说明分布式内存系统中每台计算机通过消息机制连接，例如以太网。
- [ ] 能说明每台计算机有自己的处理器。
- [ ] 能说明每个处理器有自己的私有内存。
- [ ] 能说明私有内存只供本处理器访问。
- [ ] 能说明其他计算机不能直接访问该处理器内存。
- [ ] 能说明每台计算机有自己独立的物理地址空间。
- [ ] 能写出 MPP：Massively Parallel Processors。
- [ ] 能说明 MPP 是由成百上千台计算机组成的大规模并行计算机系统。
- [ ] 能说明 MPP 主要用于科学技术、工程模拟等计算密集型科研工作。
- [ ] 能说明 MPP 通常开发困难、价格高、市场有限。
- [ ] 能说明 MPP 常是国家和公司综合实力的象征。
- [ ] 能说明 MPP 节点通常可看作没有硬盘的计算机。
- [ ] 能说明 MPP 节点一般只驻留 OS kernel。
- [ ] 能说明 MPP 多个节点可由一条 I/O 总线连接到同一个硬盘。
- [ ] 能说明 MPP 网络通常是制造商专有的定制高速通信网络。
- [ ] 能写出 COW：Cluster Of Workstations。
- [ ] 能写出 WSC：Warehouse-Scale Computer。
- [ ] 能说明 COW 由大量家用计算机或工作站通过商用网络连接而成。
- [ ] 能说明大型数据中心可以看作 COW / WSC 的典型例子。
- [ ] 能说明 COW 随云计算发展变得越来越重要。
- [ ] 能说明 COW 中每个节点都是独立计算机，有硬盘、CPU、存储器。
- [ ] 能说明 COW 通常由机架、机架交换机、服务器阵列、阵列交换机构成。
- [ ] 能记住 PPT 例子：腾讯云计算数据中心机房、Microsoft 水下数据中心。
- [ ] 能记住 2018 年 6 月 Top500 中：437 台 COW，63 台 MPP。
- [ ] 能记住前十名中 6 台使用 MPP。
- [ ] 能记住中国神威太湖之光使用 MPP 架构。
- [ ] 能区分 COW vs HPC：HPC 常用定制芯片和通信网络，COW 更常用商用网络和数据中心结构。
- [ ] 能区分并行粒度：HPC 强调线程级/数据级并行，COW 强调请求级并行。
- [ ] 能区分负载模式：HPC 可满负载持续数周，COW 面向并发请求，通常不会长期满负载。

---

## 十、互连网络 ICN 基础

- [ ] 能写出 ICN：Interconnection Network。
- [ ] 能定义 ICN：一种可编程系统，用来在终端之间传输数据。
- [ ] 能说明 ICN 把并行机器各部分连接起来，是并行计算机体系结构的核心。
- [ ] 能说明 ICN 与 LAN/WAN 共享基本概念，但设计 trade-off 不同。
- [ ] 能说明 ICN 对 shared memory system 和 distributed memory system 的性能都有决定性作用。
- [ ] 能说出互连网络四类：WAN、LAN、SAN、On-Chip Network。
- [ ] 能说明 WAN：广域网，全球范围，数百万设备，距离数千公里，需要 internetworking。
- [ ] 能说明 LAN：局域网，机房/楼宇/校园，数百设备，几米到数十公里。
- [ ] 能记住 LAN 例子：Ethernet 10 Gbps over 40 km。
- [ ] 能说明 SAN：System-Area Network，一台机器内部，例如多处理器系统或超算。
- [ ] 能记住 SAN 例子：天河二号 16K nodes，InfiniBand 120 Gbps over 300 m。
- [ ] 能说明 On-Chip Network：单芯片内部，连接 cache、directory、processor core 等。
- [ ] 能记住 On-Chip Network 例子：IBM Cell、Intel multicores、Tile processors。
- [ ] 能说明 PPT 重点关注 On-Chip Networks 与 System-Area Networks。
- [ ] 能说明研究互连的目标：在最少时间内传输最大信息量，同时考虑成本和功耗。
- [ ] 能说明发展趋势：交换网络正在取代总线。
- [ ] 能记住例子：Ethernet networks using switches 取代 using hubs。
- [ ] 能说明 ICN 关注点：低 latency、高 bandwidth、小消息、简单协议。
- [ ] 能记住最大消息通常是一个 cache block size，约 64 或 128 bytes。
- [ ] 能说明 ICN 通信协议通常只需 link level 和 node level 两层。

---

## 十一、Network topology：节点、链路与拓扑指标

- [ ] 能说明一个 node 封装一个或多个 processors、communication controller/assist、router。
- [ ] 能说明 router 之间通过 links 相连。
- [ ] 能说明 link 可以是单向的，也可以是双向的。
- [ ] 能定义 Link：连接一对 node 的一组 wires。
- [ ] 能定义 Flit：flow control protocol 决定的传输单位。
- [ ] 能说明 flit size 由 link latency 和可用 buffer 数量决定。
- [ ] 能写出 `Channel = link + sender + receiver`。
- [ ] 能说明 message 在 channel 上传输时会被拆成 packets。
- [ ] 能说明 packet 包含 header、trailer、payload。
- [ ] 能定义 Network topology：网络形状，决定消息从一个 node 到另一个 node 的距离。
- [ ] 能说明距离通常用 link 数或 network hops 表示。
- [ ] 能定义 Diameter：网络中任意两点最大距离。
- [ ] 能定义 Average distance：所有节点对距离的平均值。
- [ ] 能定义 Degree：连接到一个 switch 的 link 数量。
- [ ] 能记住 PPT 例题：diameter = 3。
- [ ] 能记住 PPT 例题：15 对节点距离总和为 24。
- [ ] 能算出 PPT 例题：average distance = 24/15 = 1.6。

---

## 十二、共享内存互连：Bus 与 Crossbar

- [ ] 能说明互连网络可分为 shared memory interconnects 与 distributed memory interconnects。
- [ ] 能定义 Bus interconnect：一组并行通信 wires，加上控制 bus 访问的硬件。
- [ ] 能说明 bus 上的通信 wires 被所有连接设备共享。
- [ ] 能说明连接到 bus 的设备越多，对 bus 的竞争越强。
- [ ] 能说明 bus 竞争增加会导致性能下降。
- [ ] 能定义 Switched interconnect：使用 switches 控制连接设备之间的数据路由。
- [ ] 能说明 Crossbar 是 switched interconnect 的典型例子。
- [ ] 能说明 Crossbar 允许不同设备之间同时通信。
- [ ] 能说明 Crossbar 通常比 bus 更快。
- [ ] 能说明 Crossbar 的缺点是 switch 和 link 成本较高。
- [ ] 能记住 PPT 图示：4 个处理器 `Pi` 与 4 个内存模块 `Mj` 的 crossbar switch。
- [ ] 能说明 crossbar 内部开关配置决定哪些处理器可同时访问哪些内存模块。

---

## 十三、分布式内存互连：Direct / Indirect、等分宽度与典型拓扑

- [ ] 能说明 distributed-memory interconnects 分为 direct interconnect 与 indirect interconnect。
- [ ] 能定义 Direct interconnect：每个 switch 直接连接到一个 processor-memory pair，switch 之间再互相连接。
- [ ] 能举出 direct interconnect 例子：Ring、Toroidal mesh。
- [ ] 能定义 Bisection width：把网络分成两个相等部分后，跨越分割线的可并发通信/连接数量。
- [ ] 能说明 bisection width 衡量 simultaneous communications 和 network connectivity。
- [ ] 能说明计算 bisection width 的关键是数跨越一半划分的 links。
- [ ] 能定义 Fully connected network：每个 switch 都直接连接到每个其他 switch。
- [ ] 能写出 fully connected network 的公式：`bisection width = p^2 / 4`。
- [ ] 能定义 Hypercube：高度连接的 direct interconnect。
- [ ] 能说明一维 hypercube 是两个 processors 的 fully-connected system。
- [ ] 能说明二维 hypercube 由两个一维 hypercube 通过对应 switch 连接构成。
- [ ] 能说明三维 hypercube 由两个二维 hypercube 通过对应 switch 连接构成。
- [ ] 能定义 Bandwidth：一条 link 传输数据的速率。
- [ ] 能定义 Bisection bandwidth：把等分后跨越两半的 links 的 bandwidth 加总。
- [ ] 能区分 bisection width 与 bisection bandwidth：前者数连接数量，后者算总带宽。
- [ ] 能定义 Indirect interconnect：processor 通过 outgoing/incoming links 接入中间 switching network。
- [ ] 能说明 indirect interconnect 中 switches 不一定直接连接 processor。
- [ ] 能举出 indirect interconnect 例子：Crossbar、Omega network。
- [ ] 能说明 Omega network 中 2×2 switch 可以直连输出，也可以交叉到另一输出。

---

## 十四、Latency、Bandwidth 与消息传输时间

- [ ] 能定义 Latency：源端开始传输数据到目的端开始接收第一个 byte 之间经过的时间。
- [ ] 能定义 Bandwidth：目的端开始接收第一个 byte 后，接收数据的速率。
- [ ] 能写出消息传输时间公式：`Message transmission time = l + n / b`。
- [ ] 能解释 `l`：latency，单位 seconds。
- [ ] 能解释 `n`：length of message，单位 bytes。
- [ ] 能解释 `b`：bandwidth，单位 bytes/second。
- [ ] 能说明短消息受 latency 影响大。
- [ ] 能说明长消息除了 latency，还受 `n/b` 影响。
- [ ] 能说明提高 bandwidth 主要减少大消息的 `n/b` 部分。
- [ ] 能说明降低 latency 对大量小消息尤其重要。

---

## 十五、Cache coherence 问题

- [ ] 能说明 cache 由系统硬件管理。
- [ ] 能说明程序员不能直接控制 cache。
- [ ] 能说明多核系统中每个 core 可能有自己的 private cache。
- [ ] 能描述 PPT 初始例子：内存中 `x=2`，两个 core 都可能缓存 `x`。
- [ ] 能写出示例执行顺序：Core 0 先读 `x`，再写 `x=7`；Core 1 之后计算 `z1 = 4*x`。
- [ ] 能说明 `z1` 可能是 `4*7=28`，也可能是 `4*2=8`。
- [ ] 能说明 PPT 结论：结果 unpredictable。
- [ ] 能说明 write-through 和 write-back 都可能出现多个 cache 副本不同步的问题。
- [ ] 能定义 Cache Coherence Problem：一个处理器更新 cache 中变量后，需要保证其他处理器 cache 中该变量也被更新或失效。
- [ ] 能说明 cache coherence 的核心目标：避免其他 core 继续使用 stale copies。
- [ ] 能说明 cache coherence protocol 规定 reads、writes、invalidations、updates 如何协调。
- [ ] 能说明 cache coherence protocol 按 cache line 工作，而不是按单个变量工作。
- [ ] 能说明每个 private cache 对每个 cached block 维护一个状态。
- [ ] 能说明状态需要表达：本地 block 是否 valid、其他 cache 是否可能也有该 block、memory 是否 up to date、谁响应其他 core 的请求。
- [ ] 能记住常见状态：`I`、`S`、`M`、`O`、`F`。
- [ ] 能解释 `I`：Invalid。
- [ ] 能解释 `S`：Shared。
- [ ] 能解释 `M`：Modified。
- [ ] 能解释 `O`：Owned。
- [ ] 能解释 `F`：Forward。
- [ ] 能说明状态转换由两类事件触发：local processor actions 与 remote coherence actions。
- [ ] 能举出 local processor actions：read hit、read miss、write hit、write miss、eviction。
- [ ] 能举出 remote coherence actions：其他 core 请求 shared copy、请求 exclusive write permission、发送 invalidations。

---

## 十六、Snooping 与 Directory-based coherence

- [ ] 能说明 Snooping cache coherence 通常基于 shared bus。
- [ ] 能说明多个 CPU/cache controller 连接到 shared bus。
- [ ] 能说明某个 cache controller 发出 block access request 时，其他 cache controller 在 shared bus 上监听。
- [ ] 能说明 snooping 通过监听总线事务发现其他 core 对自己缓存 block 的读写请求。
- [ ] 能说明 snooping 之后 cache 可以执行更新或失效等一致性动作。
- [ ] 能说明 Directory-based coherence 使用 directory 数据结构存储每条 cache line 的状态。
- [ ] 能说明 directory 存储每条 cache line 的 status。
- [ ] 能说明 directory-based coherence 也支持 distributed-memory。
- [ ] 能说明 directory 可以以分布式方式维护。
- [ ] 能理解 full bit vector directory：用 bit vector 记录哪些节点持有某条 cache line。
- [ ] 能记住 directory 状态含义：`E = Exclusive`，`S = Shared`，`M = Modified`，`U = Uncached`。
- [ ] 能说明 directory-based 的优点：变量更新时只需要联系存储该变量的 cores。
- [ ] 能说明 directory-based 的缺点：directory 需要大量额外存储。
- [ ] 能区分 snooping 与 directory-based：前者靠总线监听，后者靠目录记录共享者。

---

## 十七、False sharing

- [ ] 能定义 False sharing：多个 core 访问不同变量或数组元素，但它们落在同一个 cache line 中。
- [ ] 能说明 false sharing 会导致系统把这些不同变量当作共享 cache line 协调。
- [ ] 能说明 false sharing 会产生不必要的一致性通信和性能下降。
- [ ] 能记住 PPT 示例变量：`double y[m]`。
- [ ] 能记住 PPT 示例条件：`m = 8`，`core_count = 2`，cache line = 64 bytes。
- [ ] 能说明 `double` 通常是 8 bytes。
- [ ] 能算出 `y[0]` 到 `y[7]` 可能正好落在同一条 64-byte cache line 中。
- [ ] 能说明 Core 0 更新 `y[0..3]`，Core 1 更新 `y[4..7]`。
- [ ] 能说明逻辑上两个 core 没有共享同一个数组元素。
- [ ] 能说明硬件以 cache line 为单位维护一致性，所以仍会产生伪共享。
- [ ] 能把 false sharing 和 cache coherence protocol 按 cache line 工作联系起来。

---

## 十八、容易漏掉的细节

- [ ] Flynn 分类不是按“处理器数量”直接分，而是按指令流数量和数据流数量分。
- [ ] SIMD 是同一条指令作用于多个数据；SIMT 是同一指令流下多个线程。
- [ ] SIMT 中线程寄存器私有，通信要靠共享内存和同步。
- [ ] GPU 不是纯 SIMD：单个核内部有 SIMD，但多个核可独立执行。
- [ ] 向量处理器的 interleaved memory 主要提升 throughput，不一定降低单次访问 latency。
- [ ] MIMD 是现代并行系统主流，但还要继续按内存组织区分 shared memory 和 distributed memory。
- [ ] UMA 重点是访问共享内存 latency 相同。
- [ ] NUMA 重点是本地/远程内存 latency 不同。
- [ ] Distributed memory 中，一个处理器不能直接访问另一个处理器的内存，必须通过消息或软件协议。
- [ ] MPP 和 COW 都属于分布式内存。
- [ ] MPP 常用定制高速网络，面向科学工程计算。
- [ ] COW 更接近数据中心，强调请求级并行。
- [ ] 互连网络核心指标包括 latency、bandwidth、diameter、average distance、degree、bisection width、bisection bandwidth。
- [ ] `Message transmission time = l + n/b` 中，`l` 是固定启动延迟，`n/b` 是由消息长度和带宽决定的传输时间。
- [ ] Cache coherence 按 cache line 工作，不是按单个变量工作。
- [ ] Directory-based coherence 的优点是只联系相关 cores，缺点是需要额外存储。
- [ ] False sharing 的根源是不同变量落在同一个 cache line。

---

## 十九、本讲必须会背的对比关系

- [ ] SISD vs SIMD：一个数据流 vs 多个数据流。
- [ ] SIMD vs MIMD：单一指令流 vs 多个指令流。
- [ ] SIMD vs SIMT：连续向量元素 vs 私有寄存器线程。
- [ ] Array computer vs Vector computer：多个处理单元阵列 vs 向量流水线处理。
- [ ] UMA vs NUMA：访问内存延迟相同 vs 本地/远程延迟不同。
- [ ] ncNUMA vs ccNUMA：无缓存一致性 vs 有缓存一致性。
- [ ] Shared memory vs Distributed memory：共享地址空间通信 vs 消息传递通信。
- [ ] MPP vs COW：定制 HPC 系统 vs 商用网络/数据中心机群。
- [ ] Bus vs Crossbar：共享总线竞争强 vs 可多对同时通信但成本高。
- [ ] Direct interconnect vs Indirect interconnect：switch 直接连 processor-memory pair vs processor 接入中间 switching network。
- [ ] Bisection width vs Bisection bandwidth：跨割边数量 vs 跨割边总带宽。
- [ ] Latency vs Bandwidth：开始收到第一个 byte 的等待时间 vs 收到数据后的传输速率。
- [ ] Snooping vs Directory-based：监听 shared bus vs 用 directory 记录 cache line 状态。
- [ ] Cache coherence problem vs False sharing：真共享副本不一致 vs 不同变量因同一 cache line 产生伪共享。

---

## 二十、逐页核对

- [ ] 第 1 页：标题、并行硬件和并行软件、Ch 2.3、教师王桢。
- [ ] 第 2 页：目录，系统分类、Flynn taxonomy、SIMD、MIMD、互连网络、cache coherence。
- [ ] 第 3 页：传统计算机分类：尺寸、类型、用途。
- [ ] 第 4 页：传统分类例子：VAX 11、IBM System/3、IBM Z9。
- [ ] 第 5 页：传统分类缺陷，Flynn 1972 年提出基于数据流和指令流分类。
- [ ] 第 6 页：Michael J. Flynn 简介、Eckert-Mauchley 奖、IEEE/ACM Fellow。
- [ ] 第 7 页：Instruction stream、data stream、multiple 定义。
- [ ] 第 8 页：Flynn 2×2 表：SISD、SIMD、MISD、MIMD。
- [ ] 第 9 页：四类指令流/数据流数量和例子，SIMT 名称。
- [ ] 第 10 页：SISD 体系结构和串行特征。
- [ ] 第 11 页：SIMD 数据级并行、适用场景、阵列/向量。
- [ ] 第 12 页：SIMD `x[i] += y[i]` 示例，控制单元、多 ALU、多数据项。
- [ ] 第 13 页：ALU 不足时分批处理，最后可能 idle。
- [ ] 第 14 页：阵列计算机思想、组成、控制、互连、ILLIAC-IV。
- [ ] 第 15 页：ILLIAC-IV 基本结构。
- [ ] 第 16 页：向量计算机定义、Cray-1。
- [ ] 第 17 页：我国“757”大型向量计算机。
- [ ] 第 18 页：高庆狮院士引文。
- [ ] 第 19 页：向量处理器 vs 传统 CPU。
- [ ] 第 20 页：向量寄存器、向量化/流水化功能部件、向量指令。
- [ ] 第 21 页：Interleaved memory、banks、throughput、bank conflict。
- [ ] 第 22 页：Strided memory access、hardware scatter/gather。
- [ ] 第 23 页：向量处理器优点。
- [ ] 第 24 页：向量处理器缺点。
- [ ] 第 25 页：MISD 定义、争议、类似例子。
- [ ] 第 26 页：MIMD 定义，现代并行系统主流。
- [ ] 第 27 页：SISD/MISD/SIMD/MIMD 图示对比。
- [ ] 第 28 页：SIMT 体系结构，GPU 核心集群、互连、memory partitions。
- [ ] 第 29 页：SIMT vs SIMD：寻址、连续性、寄存器私有、通信。
- [ ] 第 30 页：GPU 图形 API、点线三角形、pipeline、shader。
- [ ] 第 31 页：GPU 使用 SIMD，硬件多线程，不是纯 SIMD。
- [ ] 第 32 页：Flynn 局限性与其他分类方法。
- [ ] 第 33 页：MIMD 分 shared memory 与 distributed memory，message passing。
- [ ] 第 34 页：共享式内存系统定义。
- [ ] 第 35 页：分布式内存系统定义。
- [ ] 第 36 页：Flynn 扩展树：UMA/NUMA/MPP/COW/ccNUMA/ncNUMA。
- [ ] 第 37 页：进入共享式内存系统。
- [ ] 第 38 页：CSM/SMP/UMA 与 DSM/NUMA。
- [ ] 第 39 页：UMA 与 NUMA 图示。
- [ ] 第 40 页：CSM/SMP/UMA 定义，对称与一致访问。
- [ ] 第 41 页：CSM 特点，多核芯片集中共享内存结构。
- [ ] 第 42 页：多芯片集中共享内存，总线，私有/共享内存。
- [ ] 第 43 页：DSM/NUMA 定义，本地/远程延迟不同。
- [ ] 第 44 页：DSM 特点：单一地址空间、LOAD/STORE、远程延迟、cache。
- [ ] 第 45 页：NC-NUMA。
- [ ] 第 46 页：CC-NUMA，物理分布、逻辑全局。
- [ ] 第 47 页：进入分布式内存系统。
- [ ] 第 48 页：MPP/COW，消息机制，私有内存，独立物理地址空间。
- [ ] 第 49 页：MPP 定义、应用、成本。
- [ ] 第 50 页：MPP 基本架构：无盘节点、OS kernel、I/O 总线、定制网络。
- [ ] 第 51 页：COW 定义、数据中心、云计算。
- [ ] 第 52 页：COW 节点是独立计算机。
- [ ] 第 53 页：COW 机架、机架交换机、服务器阵列、阵列交换机。
- [ ] 第 54 页：腾讯云计算数据中心机房。
- [ ] 第 55 页：Microsoft 水下数据中心，COW 成本和规模。
- [ ] 第 56 页：2018 Top500 COW/MPP 数量，神威太湖之光。
- [ ] 第 57 页：COW vs HPC。
- [ ] 第 58 页：分类小结。
- [ ] 第 59 页：目录，进入互连网络与 cache coherence。
- [ ] 第 60 页：互连网络性能重要性。
- [ ] 第 61 页：ICN 定义。
- [ ] 第 62 页：WAN、LAN、SAN、On-Chip 四类。
- [ ] 第 63 页：WAN。
- [ ] 第 64 页：LAN。
- [ ] 第 65 页：SAN。
- [ ] 第 66 页：On-Chip Networks，本讲关注 On-Chip 和 SAN。
- [ ] 第 67 页：为什么研究互连。
- [ ] 第 68 页：带宽需求趋势，switched networks 替代 buses。
- [ ] 第 69 页：ICN 关注 latency、bandwidth、小消息、简单协议。
- [ ] 第 70 页：进入 Network Topology。
- [ ] 第 71 页：Node、CA、router、link。
- [ ] 第 72 页：Link、flit、channel、packet。
- [ ] 第 73 页：Topology、diameter、average distance、degree。
- [ ] 第 74 页：Diameter 和 average distance 例题。
- [ ] 第 75 页：Shared Memory System 回顾图。
- [ ] 第 76 页：Distributed Memory System 回顾图。
- [ ] 第 77 页：Interconnection networks 两类。
- [ ] 第 78 页：进入 Shared memory interconnects。
- [ ] 第 79 页：Bus interconnect。
- [ ] 第 80 页：Switched interconnect，crossbar。
- [ ] 第 81 页：Crossbar 图示。
- [ ] 第 82 页：进入 Distributed memory interconnects。
- [ ] 第 83 页：Direct / indirect interconnect。
- [ ] 第 84 页：进入 Direct interconnect。
- [ ] 第 85 页：Ring 与 toroidal mesh。
- [ ] 第 86 页：Bisection width 定义。
- [ ] 第 87 页：Ring 的两种 bisection。
- [ ] 第 88 页：Computing bisection width。
- [ ] 第 89 页：Fully connected network，`p^2/4`。
- [ ] 第 90 页：Hypercube 归纳构造。
- [ ] 第 91 页：一维、二维、三维 hypercube。
- [ ] 第 92 页：Bandwidth 与 bisection bandwidth。
- [ ] 第 93 页：进入 Indirect interconnect。
- [ ] 第 94 页：Indirect interconnect，crossbar，omega network。
- [ ] 第 95 页：Generic indirect network。
- [ ] 第 96 页：Distributed-memory crossbar。
- [ ] 第 97 页：Omega network。
- [ ] 第 98 页：Omega switch。
- [ ] 第 99 页：Latency 与 bandwidth 定义。
- [ ] 第 100 页：`Message transmission time = l + n/b`。
- [ ] 第 101 页：目录，进入 cache coherence。
- [ ] 第 102 页：Cache 硬件管理，程序员不能直接控制。
- [ ] 第 103 页：Cache coherence 示例初始结构。
- [ ] 第 104 页：两 core 执行时序，`z1` 不可预测。
- [ ] 第 105 页：Cache coherence problem。
- [ ] 第 106 页：Cache coherence protocol。
- [ ] 第 107 页：`I/S/M/O/F`，local/remote events。
- [ ] 第 108 页：Snooping cache coherence。
- [ ] 第 109 页：Directory-based coherence。
- [ ] 第 110 页：Full bit vector directory，`E/S/M/U`。
- [ ] 第 111 页：Directory-based coherence 优缺点。
- [ ] 第 112 页：False sharing 示例。
- [ ] 第 113 页：Q&A。
