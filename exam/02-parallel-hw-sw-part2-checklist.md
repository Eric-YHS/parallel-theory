# 02 并行硬件和并行软件（Ch 2.3）：逐页覆盖表与复习清单

> 用途：确认 `3_parallel_hw_sw_part2.pdf` 中 1-113 页内容均已整理。  
> 主笔记：[`../notes/02-parallel-hw-sw-part2.md`](../notes/02-parallel-hw-sw-part2.md)

---

## 逐页覆盖表

| 页码 | PPT 内容 | 已整理到主笔记的位置 |
| --- | --- | --- |
| 1 | 标题：并行硬件和并行软件；Ch 2.3；教师王桢 | 来源说明 |
| 2 | 目录：并行系统分类、Flynn taxonomy、SIMD、MIMD、共享/分布式内存、互连网络、cache coherence | 0 总目录 |
| 3 | 传统分类：按尺寸、类型、用途 | 1.1 |
| 4 | 传统分类例子：VAX 11、IBM System/3、IBM Z9 | 1.1 |
| 5 | 传统分类缺陷；Flynn 1972 年基于数据流和指令流分类 | 1.1 |
| 6 | Flynn 简介；Eckert-Mauchley 奖；IEEE/ACM Fellow | 1.1 |
| 7 | 指令流、数据流、多倍性定义 | 1.2 |
| 8 | Flynn 2×2 表：SISD、SIMD、MISD、MIMD | 1.2 |
| 9 | 四类指令流/数据流数量与例子；SIMT 名称 | 1.2、3.1 |
| 10 | SISD 体系结构和串行特征 | 2.1 |
| 11 | SIMD 数据级并行、适用场景、阵列/向量 | 2.2 |
| 12 | SIMD `x[i] += y[i]` 示例；控制单元、多 ALU、多数据项 | 2.2 |
| 13 | ALU 不足时分批处理；idle | 2.2 |
| 14 | 阵列计算机思想、组成、控制、互连；ILLIAC-IV | 2.3 |
| 15 | ILLIAC-IV 基本结构 | 2.3 |
| 16 | 向量计算机定义；Cray-1 | 2.4 |
| 17 | 我国“757”大型向量计算机 | 2.4 |
| 18 | 高庆狮院士引文 | 2.4 背景 |
| 19 | 向量处理器 vs 传统 CPU | 2.4 |
| 20 | 向量寄存器、向量化/流水化功能部件、向量指令 | 2.4 |
| 21 | Interleaved memory；banks；throughput；bank conflict | 2.4 |
| 22 | Strided memory access；hardware scatter/gather | 2.4 |
| 23 | 向量处理器优点 | 2.4 |
| 24 | 向量处理器缺点 | 2.4 |
| 25 | MISD 定义、争议、类似例子 | 2.5 |
| 26 | MIMD 定义；现代并行系统主流 | 2.6 |
| 27 | SISD/MISD/SIMD/MIMD 图示对比 | 1.2、2 |
| 28 | SIMT 体系结构；GPU 核心集群、互连、memory partitions | 3.1 |
| 29 | SIMT vs SIMD：寻址、连续性、寄存器私有、通信 | 3.2 |
| 30 | GPU 图形 API；点线三角形；pipeline；shader | 3.3 |
| 31 | GPU 使用 SIMD；硬件多线程；不是纯 SIMD | 3.3 |
| 32 | Flynn 局限性；其他分类方法 | 4 |
| 33 | MIMD 分 shared memory 与 distributed memory；message passing | 5.1 |
| 34 | 共享式内存系统定义 | 5.2 |
| 35 | 分布式内存系统定义 | 5.5 |
| 36 | Flynn 扩展树：UMA/NUMA/MPP/COW/ccNUMA/ncNUMA | 4、5 |
| 37 | 章节页：共享式内存系统 | 5.2 |
| 38 | CSM/SMP/UMA 与 DSM/NUMA | 5.2 |
| 39 | UMA 与 NUMA 图示 | 5.3、5.4 |
| 40 | CSM/SMP/UMA 定义；对称与一致访问 | 5.3 |
| 41 | CSM 特点；多核芯片集中共享内存结构 | 5.3 |
| 42 | 多芯片集中共享内存；总线；私有/共享内存 | 5.3 |
| 43 | DSM/NUMA 定义；本地/远程延迟不同 | 5.4 |
| 44 | DSM 特点：单一地址空间、LOAD/STORE、远程延迟、cache | 5.4 |
| 45 | NC-NUMA | 5.4 |
| 46 | CC-NUMA；物理分布、逻辑全局 | 5.4 |
| 47 | 章节页：分布式内存系统 | 5.5 |
| 48 | MPP/COW；消息机制；私有内存；独立物理地址空间 | 5.5 |
| 49 | MPP 定义、应用、成本 | 5.6 |
| 50 | MPP 基本架构：无盘节点、OS kernel、I/O 总线、定制网络 | 5.6 |
| 51 | COW 定义、数据中心、云计算 | 5.7 |
| 52 | COW 节点是独立计算机 | 5.7 |
| 53 | COW 机架、机架交换机、服务器阵列、阵列交换机 | 5.7 |
| 54 | 腾讯云计算数据中心机房 | 5.7 |
| 55 | Microsoft 水下数据中心；COW 成本和规模 | 5.7 |
| 56 | 2018 Top500 COW/MPP 数量；神威太湖之光 | 5.7 |
| 57 | COW vs HPC | 5.8 |
| 58 | 分类小结 | 5.9 |
| 59 | 目录：互连网络、cache coherence | 6 |
| 60 | 互连网络性能重要性 | 6.1 |
| 61 | ICN 定义 | 6.1 |
| 62 | WAN/LAN/SAN/On-Chip 四类 | 6.2 |
| 63 | WAN | 6.2 |
| 64 | LAN | 6.2 |
| 65 | SAN | 6.2 |
| 66 | On-Chip Networks；关注 On-Chip 和 SAN | 6.2 |
| 67 | 为什么研究互连 | 6.3 |
| 68 | 带宽需求趋势；switched networks 替代 buses | 6.3 |
| 69 | ICN 关注：latency、bandwidth、小消息、简单协议 | 6.4 |
| 70 | 章节页：Network Topology | 7 |
| 71 | Node、CA、router、link | 7.1 |
| 72 | Link、flit、channel、packet | 7.2 |
| 73 | Topology；diameter、average distance、degree | 7.3 |
| 74 | Diameter 和 average distance 例题 | 7.3 |
| 75 | Shared Memory System 回顾图 | 5.2、8 |
| 76 | Distributed Memory System 回顾图 | 5.5、9 |
| 77 | Interconnection networks 两类 | 8、9 |
| 78 | 章节页：Shared memory interconnects | 8 |
| 79 | Bus interconnect | 8.1 |
| 80 | Switched interconnect；crossbar | 8.2 |
| 81 | Crossbar 图示 | 8.2 |
| 82 | 章节页：Distributed memory interconnects | 9 |
| 83 | Direct / indirect interconnect | 9 |
| 84 | 章节页：Direct interconnect | 9.1 |
| 85 | Ring 与 toroidal mesh | 9.1 |
| 86 | Bisection width 定义 | 9.2 |
| 87 | Ring 的两种 bisection | 9.2 |
| 88 | Computing bisection width | 9.2 |
| 89 | Fully connected network；`p^2/4` | 9.3 |
| 90 | Hypercube 归纳构造 | 9.4 |
| 91 | 一维/二维/三维 hypercube | 9.4 |
| 92 | Bandwidth 与 bisection bandwidth | 9.5 |
| 93 | 章节页：Indirect interconnect | 9.6 |
| 94 | Indirect interconnect；crossbar；omega network | 9.6 |
| 95 | Generic indirect network | 9.6 |
| 96 | Distributed-memory crossbar | 9.6 |
| 97 | Omega network | 9.6 |
| 98 | Omega switch | 9.6 |
| 99 | Latency 与 bandwidth 定义 | 10 |
| 100 | `Message transmission time = l + n/b` | 10 |
| 101 | 目录：cache coherence | 11 |
| 102 | Cache 硬件管理；程序员不能直接控制 | 11.1 |
| 103 | Cache coherence 示例初始结构 | 11.1 |
| 104 | 两 core 执行时序；`z1` 不可预测 | 11.1 |
| 105 | Cache coherence problem | 11.2 |
| 106 | Cache coherence protocol | 11.3 |
| 107 | I/S/M/O/F；local/remote events | 11.3 |
| 108 | Snooping cache coherence | 11.4 |
| 109 | Directory-based coherence | 11.5 |
| 110 | Full bit vector directory；E/S/M/U | 11.5 |
| 111 | Directory-based coherence 优缺点 | 11.5 |
| 112 | False sharing 示例 | 11.6 |
| 113 | Q&A | 已覆盖 |

---

## 必背层次结构

- [ ] Flynn 分类法：SISD / SIMD / MISD / MIMD。
- [ ] SIMD 细分：阵列计算机、向量计算机。
- [ ] MIMD 细分：共享式内存、分布式内存。
- [ ] 共享式内存细分：CSM/SMP/UMA 与 DSM/NUMA。
- [ ] NUMA 细分：ncNUMA 与 ccNUMA。
- [ ] 分布式内存细分：MPP 与 COW/WSC。
- [ ] 互连网络按范围分：WAN、LAN、SAN、On-Chip Network。
- [ ] 分布式内存互连分：direct interconnect 与 indirect interconnect。
- [ ] Cache coherence 方法：snooping 与 directory-based。

## 必背概念题

- [ ] 指令流、数据流、多倍性的定义。
- [ ] 为什么传统计算机分类方法有缺陷。
- [ ] SISD、SIMD、MISD、MIMD 分别对应几个指令流和几个数据流。
- [ ] SIMD 为什么适合向量、矩阵、图像、信号处理。
- [ ] ALU 少于数据项时 SIMD 如何分批处理。
- [ ] 阵列计算机为什么由单一控制单元驱动多个处理单元。
- [ ] 向量处理器和传统 CPU 的区别。
- [ ] 向量寄存器、向量指令、interleaved memory、strided access、scatter/gather 的含义。
- [ ] 向量处理器的优点和缺点。
- [ ] MISD 为什么存在争议。
- [ ] MIMD 为什么是现代并行系统主流。
- [ ] SIMT 为什么比 SIMD 更灵活。
- [ ] GPU 为什么不是纯 SIMD 系统。
- [ ] Flynn 分类法的局限性。
- [ ] UMA 与 NUMA 的本质区别。
- [ ] Shared memory 与 distributed memory 的通信方式差异。
- [ ] MPP 与 COW 的差异。
- [ ] COW vs HPC 的差异。
- [ ] ICN 为什么对性能关键。
- [ ] WAN / LAN / SAN / On-Chip Network 的距离和设备数量差异。
- [ ] Node、link、channel、flit、packet 的定义。
- [ ] Diameter、average distance、degree 的定义。
- [ ] Bus interconnect 的瓶颈。
- [ ] Crossbar 为什么快、为什么贵。
- [ ] Bisection width 与 bisection bandwidth 的区别。
- [ ] Hypercube 的归纳构造。
- [ ] Latency 与 bandwidth 的定义。
- [ ] `l + n/b` 公式中 `l`、`n`、`b` 分别是什么。
- [ ] Cache coherence problem 是什么。
- [ ] Cache coherence protocol 为什么按 cache line 工作。
- [ ] I / S / M / O / F 状态大概含义。
- [ ] Local processor actions 与 remote coherence actions 的例子。
- [ ] Snooping coherence 的基本思想。
- [ ] Directory-based coherence 的基本思想、优缺点。
- [ ] False sharing 的原因：不同变量/元素落在同一 cache line。

## 容易考的公式和数值

- [ ] Flynn 表：`SISD = 1I + 1D`，`SIMD = 1I + MD`，`MISD = MI + 1D`，`MIMD = MI + MD`。
- [ ] 向量寄存器长度：4-128 个 64 位元素不等。
- [ ] 常见最大互连小消息：一个 cache block size，即 64 或 128 bytes。
- [ ] 示例网络：diameter = 3，distance sum = 24，node pairs = 15，average distance = 24/15 = 1.6。
- [ ] Fully connected network：`bisection width = p^2 / 4`。
- [ ] 消息传输时间：`Message transmission time = l + n / b`。
- [ ] False sharing 示例：`m=8`，`core_count=2`，cache line = 64 bytes。

## 考前自测题

1. 为什么“按大型机/小型机/微型机”分类不能很好反映并行系统结构？
2. 用一张表写出 SISD、SIMD、MISD、MIMD 的指令流/数据流数量和例子。
3. SIMD 与 SIMT 的区别是什么？为什么 GPU 不是纯 SIMD？
4. 向量处理器为什么需要 interleaved memory？它主要改善 latency 还是 throughput？
5. UMA 与 NUMA 的访问延迟有什么差异？
6. ncNUMA 与 ccNUMA 的区别是什么？
7. Shared memory 与 distributed memory 的通信方式分别是什么？
8. MPP 与 COW 的典型应用场景有什么不同？
9. 为什么 HPC 强调线程级/数据级并行，而 COW 强调请求级并行？
10. WAN、LAN、SAN、On-Chip Network 分别对应什么范围？本 PPT 重点关注哪两类？
11. 什么是 network topology？diameter、average distance、degree 分别衡量什么？
12. Bus interconnect 为什么扩展性差？Crossbar 为什么更快但更贵？
13. Direct interconnect 和 indirect interconnect 的区别是什么？
14. 什么是 bisection width？它与 bisection bandwidth 的区别是什么？
15. Hypercube 如何从一维构造到二维、三维？
16. 写出并解释 `Message transmission time = l + n/b`。
17. 为什么 page 104 示例中 `z1` 的值可能不可预测？
18. Cache coherence protocol 的两个事件来源是什么？
19. Snooping 与 directory-based cache coherence 的核心差异是什么？
20. False sharing 为什么会发生？如何从 cache line 角度解释 PPT 中 `y[m]` 的例子？
