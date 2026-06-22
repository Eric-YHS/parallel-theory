# 01 - 为什么要并行计算复习清单

对应笔记：[`notes/01-why-parallel.md`](../notes/01-why-parallel.md)

这份清单用于快速检查 `1_why_parallel (1).pdf` 是否复习到位。

---

## 一、大规模计算为什么重要

- [ ] 能说明计算能力在增长，但计算问题和需求也在增长。
- [ ] 能举出更大数据的两个来源：自然界新技术采集的数据、互联网社会活动产生的数据。
- [ ] 能举出 PPT 的更大数据例子：High-throughput genotyping、互联网每分钟数据。
- [ ] 能举出 PPT 的更大模型例子：Climate modeling、LLMs。
- [ ] 能说明大模型性能会随模型规模和计算预算增加而提升。
- [ ] 能举出更多待计算方法求解的问题：Protein folding、Energy research。

---

## 二、串行程序性能公式

- [ ] 能写出 `Execution time = Instructions/Program × Cycles/Instruction × Time/Cycle`。
- [ ] 能解释 `Instructions/Program` 的含义。
- [ ] 能解释 `Cycles/Instruction` 即 CPI。
- [ ] 能解释 `Time/Cycle`。
- [ ] 能写出 `Performance ∝ Clock Rate / CPI`。
- [ ] 能说明过去提升串行性能主要依赖提高 clock rate 和降低 CPI。

---

## 三、处理器性能提升路线与瓶颈

- [ ] 能说出过去处理器性能提升方式：更高时钟频率。
- [ ] 能记住例子：`10 MHz → 200 MHz → 3 GHz`。
- [ ] 能说出过去处理器性能提升方式：更宽数据通路。
- [ ] 能记住例子：`4 bit → 8 bit → 16 bit → 32 bit → 64 bit`。
- [ ] 能说出过去处理器性能提升方式：更高效流水线。
- [ ] 能记住例子：`3.5 CPI → 1.1 CPI`。
- [ ] 能解释 ILP，即 instruction-level parallelism。
- [ ] 能解释 superscalar：一个周期发射多条指令，例如最多 4 条。
- [ ] 能解释 out-of-order：从指令流中提取可并行执行的指令。
- [ ] 能说明这些技术降低 CPI，但需要更多晶体管。
- [ ] 能说明处理器性能提升已经放缓。
- [ ] 能说明 frequency scaling 结束，clock rate stops increasing。
- [ ] 能说明 ILP 遇到 program dependency wall。
- [ ] 能记住真实程序通常只暴露约 3-5 条独立指令。
- [ ] 能说明 Moore's Law 的 PPT 表述：每块芯片晶体管数量每年翻倍。
- [ ] 能说明 Moore's Law 约持续 50 年但不再成立。
- [ ] 能说明晶体管密度缩放结束导致 CPI 继续下降困难。

---

## 四、Dennard scaling、功耗墙与热墙

- [ ] 能说出器件发展链条：电子管 → 晶体管 → 集成电路 → 大规模集成电路。
- [ ] 能用中文解释 Dennard scaling：晶体管缩小、数量增加时，给定面积上的功率密度仍可保持恒定。
- [ ] 能说明 Dennard scaling 理想效果：higher transistor density → smaller CPI with constant power density。
- [ ] 能记住 Dennard scaling 大约在 2004 年结束。
- [ ] 能写出后果链条：More transistors → increased power consumption → increased heat → unreliable processors。
- [ ] 能解释 Power Density Wall。
- [ ] 能解释 Thermal Wall。
- [ ] 能说明 Intel 承认微处理器产品线 hit a thermal wall。

---

## 五、为什么转向并行系统

- [ ] 能说明转向：single-core systems → multicore processors。
- [ ] 能说明 `core = central processing unit (CPU)`。
- [ ] 能记住 Intel Skylake 例子：4 个 CPU core + integrated multi-core GPU。
- [ ] 能记住 Intel Xeon Phi 7120A：61 个 simple x86 cores，1.3 GHz，supercomputing accelerator。
- [ ] 能记住 Apple 例子：Mac Pro 8 Xeon E5 cores。
- [ ] 能记住 Apple 例子：MacBook Pro Retina 15" 6 Intel Core i9 cores。
- [ ] 能记住 Apple 例子：iPhone XR 4 CPU cores、6 GPU cores。
- [ ] 能记住 Apple 例子：iMac Pro 18 Intel Xeon W cores。
- [ ] 能记住 NVIDIA GV100 Volta GPU：2017，80 major processing blocks。
- [ ] 能记住 Summit 超算：4,608 nodes，每节点 two 22-core CPUs + 6 GPUs。

---

## 六、为什么必须写并行程序

- [ ] 能说明 2004 年前提升性能的回答：等 6 个月买新机器。
- [ ] 能说明 2004 年后提升性能的回答：写并行软件。
- [ ] 能说明加更多处理器，如果程序员不知道或不会用，帮助不大。
- [ ] 能说明串行程序通常不能从并行系统受益。
- [ ] 能解释为什么跑多个串行游戏实例不是我们想要的。
- [ ] 能说明我们真正想要的是让同一个程序跑得更快。

---

## 七、自动并行化与重新设计算法

- [ ] 能说出两种思路：重写串行程序为并行程序；写自动翻译程序把串行转并行。
- [ ] 能说明自动并行化非常困难，成功有限。
- [ ] 能说明某些 coding constructs 能被自动识别和转换。
- [ ] 能说明自动转换结果可能非常低效。
- [ ] 能记住关键句：最好的并行解法有时需要退一步，设计一个全新的算法。

---

## 八、求 n 个值之和的并行例子

- [ ] 能写出串行求和伪代码：`sum=0; for (...) { x=Compute_next_value(...); sum += x; }`。
- [ ] 能说明有 `p` 个 cores，且 `p` much smaller than `n`。
- [ ] 能说明每个核心处理约 `n/p` 个值并计算 partial sum。
- [ ] 能说明每个核心使用 private variables。
- [ ] 能说明每个核心 independently 执行自己的代码块。
- [ ] 能记住例子条件：`p=8, n=24`。
- [ ] 能记住 24 个值：`1,4,3, 9,2,8, 5,1,1, 5,2,7, 2,5,0, 4,1,8, 6,5,1, 2,3,9`。
- [ ] 能算出各核心局部和：8、19、7、15、7、13、12、14。
- [ ] 能算出全局和：95。
- [ ] 能描述朴素 master 汇总：其他核心 send，master receive and add。
- [ ] 能说明朴素 master 汇总的缺点：master 做全部汇总工作。
- [ ] 能描述树形归约第一轮：27、22、20、26。
- [ ] 能描述树形归约第二轮：49、46。
- [ ] 能描述树形归约第三轮：95。
- [ ] 能说明 p=8 时 master 汇总需要 7 receive + 7 additions。
- [ ] 能说明树形归约中 master 只做 3 receive + 3 additions。
- [ ] 能说明 p=1000 时朴素方法 999 次，树形方法约 10 次。
- [ ] 能写出复杂度对比：`O(p) vs O(ln p)`。
- [ ] 能解释 `p` 个节点完全二叉树深度是 `O(ln p)`。

---

## 九、并行的基本类型

- [ ] 能定义 Task parallelism：把求解问题中的不同任务分配给不同核心。
- [ ] 能定义 Data parallelism：把数据分给不同核心，每个核心对自己的数据执行相似操作。
- [ ] 能记住批改例子条件：15 questions、300 exams、TA#1、TA#2、TA#3。
- [ ] 能解释数据并行批改：三个 TA 各批 100 exams。
- [ ] 能解释任务并行批改：三个 TA 分别负责 Questions 1-5、6-10、11-15。
- [ ] 能说明求和局部计算阶段是数据并行。
- [ ] 能说明汇总阶段可看作任务并行：Sending、Receiving+Addition。

---

## 十、并行程序的协调

- [ ] 能写出 Coordination 的核心句：Cores usually need to coordinate their work。
- [ ] 能解释 Communication：一个或多个核心把当前 partial sums 发送给另一个核心。
- [ ] 能解释 Load balancing：把工作均匀分给各核心，避免某个核心负载过重。
- [ ] 能解释 Synchronization：不同核心进度不同，需要确保一些核心不要超前太多。

---

## 十一、课程涉及的并行框架

- [ ] 能说明课程学习 explicitly parallel programs。
- [ ] 能说明课程使用 C 和 CPP。
- [ ] 能记住 MPI 全称 Message-Passing Interface。
- [ ] 能配对 MPI：distributed-memory system。
- [ ] 能配对 OpenMP：shared-memory system。
- [ ] 能配对 Posix Threads / Pthreads：shared-memory system。
- [ ] 能配对 CUDA：hybrid system。
- [ ] 能注意到 PPT 写 three different extensions，但列了 MPI、OpenMP、Pthreads、CUDA 四项。

---

## 十二、并行系统类型

- [ ] 能定义 shared-memory：cores can share access to the computer's memory。
- [ ] 能说明共享内存系统通过检查和更新 shared memory locations 协调核心。
- [ ] 能定义 distributed-memory：each core has its own private memory。
- [ ] 能说明分布式内存系统必须通过 network 显式发送 messages 通信。
- [ ] 能根据图示区分：共享内存是多个 core 连到同一 memory；分布式内存是 core 0/memory 0 到 core p-1/memory p-1 通过 network 连接。

---

## 十三、关键术语

- [ ] 能定义 Concurrent computing：multiple tasks can be in progress at any instant。
- [ ] 能定义 Parallel computing：multiple tasks cooperate closely to solve a problem。
- [ ] 能定义 Distributed computing：a program may need to cooperate with other programs to solve a problem。
- [ ] 能区分并发、并行、分布式，不把三者混为一谈。

---

## 十四、本讲小结必须会背

- [ ] 物理规律把我们带到 multicore technology 门口。
- [ ] 串行程序通常不能从 multiple cores 受益。
- [ ] 从串行程序自动生成并行程序不是在多核计算机上获得高性能的最高效方法。
- [ ] 学写并行程序涉及学习如何 coordinate the cores。
- [ ] 并行程序通常很复杂，需要 sound program techniques and development。

---

## 十五、逐页核对

- [ ] 第 1 页：标题、教师、邮箱。
- [ ] 第 2 页：目录 6 条主线。
- [ ] 第 3 页：大规模计算价值。
- [ ] 第 4 页：更大数据。
- [ ] 第 5 页：更大模型。
- [ ] 第 6 页：蛋白质折叠、能源研究。
- [ ] 第 7 页：进入串行天花板。
- [ ] 第 8 页：性能恒等式。
- [ ] 第 9 页：处理器性能发展方式。
- [ ] 第 10 页：性能提升放缓。
- [ ] 第 11 页：频率缩放结束与 ILP 依赖墙。
- [ ] 第 12 页：Moore's Law 与晶体管密度缩放结束。
- [ ] 第 13 页：Dennard scaling 与 2004 年结束。
- [ ] 第 14 页：Power Density Wall。
- [ ] 第 15 页：thermal wall 与 multicore processors。
- [ ] 第 16 页：Skylake 与 Xeon Phi。
- [ ] 第 17 页：Apple 多核例子。
- [ ] 第 18 页：NVIDIA GV100 Volta GPU。
- [ ] 第 19 页：Summit 超算。
- [ ] 第 20 页：进入为什么写并行程序。
- [ ] 第 21 页：2004 前后对比。
- [ ] 第 22 页：程序员必须开发并行程序。
- [ ] 第 23 页：多个串行实例通常没用。
- [ ] 第 24 页：自动翻译串行为并行很难。
- [ ] 第 25 页：自动转换可能低效，最好设计新算法。
- [ ] 第 26 页：串行求和。
- [ ] 第 27 页：p 核局部求和。
- [ ] 第 28 页：p=8,n=24 的数据。
- [ ] 第 29 页：master 汇总法。
- [ ] 第 30 页：局部和表和全局和 95。
- [ ] 第 31 页：引出更好全局求和。
- [ ] 第 32 页：两两配对。
- [ ] 第 33 页：偶数核心、4 的倍数核心继续。
- [ ] 第 34 页：树形归约图。
- [ ] 第 35 页：p=8 的 7 vs 3。
- [ ] 第 36 页：p=1000 的 999 vs 10。
- [ ] 第 37 页：O(p) vs O(ln p)。
- [ ] 第 38 页：进入并行基本类型。
- [ ] 第 39 页：任务并行与数据并行定义。
- [ ] 第 40 页：批改试卷例子。
- [ ] 第 41 页：数据并行批改。
- [ ] 第 42 页：任务并行批改。
- [ ] 第 43 页：求和中的数据并行。
- [ ] 第 44 页：求和汇总中的任务并行。
- [ ] 第 45 页：Coordination 三要素。
- [ ] 第 46 页：进入课程框架。
- [ ] 第 47 页：MPI、OpenMP、Pthreads、CUDA。
- [ ] 第 48 页：共享内存与分布式内存定义。
- [ ] 第 49 页：共享/分布式内存图示。
- [ ] 第 50 页：进入关键术语。
- [ ] 第 51 页：Concurrent、Parallel、Distributed。
- [ ] 第 52 页：小结（1）。
- [ ] 第 53 页：小结（2）。
- [ ] 第 54 页：Q&A。
