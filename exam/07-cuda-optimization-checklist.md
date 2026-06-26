# 07 - CUDA 性能优化复习清单

对应笔记：[`notes/07-cuda-optimization.md`](../notes/07-cuda-optimization.md)

这份清单用于快速检查 `CUDA-7.pdf` 是否复习到位。

---

## 一、本讲主线与优化心态

- [ ] 本讲主题：CUDA 性能优化。
- [ ] 本讲提纲：引言、优化全局内存访问、其他优化方法、优化实例。
- [ ] 能说明 CUDA 优化不是盲目套技巧，而是先定位瓶颈，再针对性优化。
- [ ] 能解释现实优化曲线：前期收益低，中间找到瓶颈后快速提升，后期接近平台期。
- [ ] 能说出 CUDA 优化的正确入手点：先用 Visual Profiler 定位瓶颈。
- [ ] 能说出 Visual Profiler 可帮助观察 kernel 时间线、host-device copy、grid/block size、registers/thread、shared memory/block 等信息。
- [ ] 能列出 CUDA 常见瓶颈：CPU-GPU transfer、coalescence、cache inefficiency、register spilling、divergent access、occupancy、instruction、divergence、compute intensity。
- [ ] 能说明优化目标选择：compute-bound 看 GFLOP/s，memory-bound 看 bandwidth，辅助指令多则看 instruction overhead。

---

## 二、性能相关知识回顾

- [ ] 能说明 CUDA 是异构计算：CPU 和 GPU 适合不同任务。
- [ ] 能说明 CPU 适合控制流复杂、少线程、快速串行执行的任务。
- [ ] 能说明 GPU 适合控制流简单、大量线程、高带宽并发访问的任务。
- [ ] 能说明为什么要避免频繁 CPU/GPU 切换和大量 host-device 拷贝。
- [ ] 能说明全局内存包括动态/静态全局内存和统一内存寻址。
- [ ] 能说明全局内存访问经过 L2/L1 缓存，有时重复计算优于访存。
- [ ] 能说明常量内存有片上常量缓存，适合统一读取和广播访问。
- [ ] 能说明只读内存有片上缓存，适合分散读取。
- [ ] 能说明共享内存是片上、可编程内存，适合分散读取，但要注意 bank conflict。
- [ ] 能解释 SIMD/SIMT 中分支分化会导致同一 warp 内不同分支串行执行。
- [ ] 能说明判断语句不一定导致分支分化，关键是同一 warp 内线程是否走不同分支。
- [ ] 能说出减少分支分化的方法：减少判断语句、减少基于 `threadIdx` 的判断、平衡分支执行时间。
- [ ] 能说明原子操作优化思路：避免大量线程原子更新同一地址。
- [ ] 能说明两级原子操作：先在线程块内处理，再更新全局数据。

---

## 三、CPU cache line、连续访问与对齐

- [ ] 能定义 cache line：CPU 每次从内存缓存的一段连续数据。
- [ ] 能记住常见 CPU cache line 大小：64B。
- [ ] 能说明 cache line 从 64B 的倍数地址开始。
- [ ] 能说明访问某地址会加载包含该地址的整个 cache line。
- [ ] 能说明 C/C++ 二维数组是 row-major，每行连续。
- [ ] 能记住按行访问例子运行时间：`5.414s`。
- [ ] 能记住按列访问例子运行时间：`35.708s`。
- [ ] 能解释为什么 `mat[i][j]` 通常比 `mat[j][i]` 快。
- [ ] 能说明矩阵乘法常见 `i-j-k` 写法会让 `B[k][j]` 按列访问。
- [ ] 能记住 PPT 中 `i-j-k` 版本运行时间：`231.348s`。
- [ ] 能记住 PPT 中 `i-k-j` 版本运行时间：`72.557s`。
- [ ] 能解释为什么调换 `j` 和 `k` 循环能明显提升矩阵乘法性能。
- [ ] 能说明非对齐存储可能导致读取一个数据要载入两个 cache lines。
- [ ] 能说明 `__align__(n)` 可强制对齐。
- [ ] 能记住 `__align__(n)` 中 `n` 必须是 2 的幂。

---

## 四、全局内存读取缓存路径

- [ ] 能说出全局内存读取的三种缓存路径：一级/二级缓存、常量缓存、只读缓存。
- [ ] 能说明默认路径是一级/二级缓存。
- [ ] 能说明是否经过 L1 取决于计算能力和编译器选项。
- [ ] 能说明常量缓存和只读缓存需要显式说明。
- [ ] 能写出常量缓存相关关键字：`__constant__`。
- [ ] 能写出只读缓存相关写法：`__ldg()`、`const __restrict__`。
- [ ] 能记住 L1 cache line 宽度：128B。
- [ ] 能记住 L2 cache line 宽度：32B。
- [ ] 能说明所有全局内存访问都需要经过 L2。
- [ ] 能说明 L1 通常缓存寄存器溢出到本地内存的数据，也可用于全局内存加载。
- [ ] 能记住启用 L1 全局加载编译 flag：`-Xptxas -dlcm=ca`。
- [ ] 能记住禁用 L1 全局加载编译 flag：`-Xptxas -dlcm=cg`。
- [ ] 能说明可用 `globalL1CacheSupported` 和 `localL1CacheSupported` 判断设备支持情况。

---

## 五、L2 合并访问必须会算

- [ ] 能说明 warp/half-warp 对全局内存访问会被合并成内存事务。
- [ ] 能记住每线程 4B 时，32 线程共请求 128B。
- [ ] 能说明 L2 理想对齐连续访问：4 个 32B transaction，总线利用率 100%。
- [ ] 能写出利用率公式：请求的全局内存加载吞吐量 / 所需的全局内存加载吞吐量。
- [ ] 能说明对齐但不连续时，只要地址落在同一 128B 段且无重复、覆盖 32B 段边界，仍可 4 个 32B transaction，利用率 100%。
- [ ] 能说明非对齐但连续访问可能落在 5 个 32B 段，需要 5 个 transaction，利用率 80%。
- [ ] 能看懂固定步长访问代码：`data[tid*stride]`。
- [ ] 能说明 `stride=4` 时需要 16 次 transaction，利用率 `1/4`。
- [ ] 能说明最差情况需要 32 次 transaction。

---

## 六、AoS、SoA 与 L1 合并访问

- [ ] 能解释 AoS：Array of Structures，数组中每个元素是结构体。
- [ ] 能写出三维点 AoS 结构：`struct { float x, y, z; } point; point* data;`。
- [ ] 能说明 AoS 访问 `data[tid].x` 等价于 stride=3 固定步长访问。
- [ ] 能说明 AoS 单元素 12B，容易导致非对齐访问。
- [ ] 能写出 AoS 对齐写法：`typedef struct __align__(16) { float x, y, z; } point;`。
- [ ] 能解释 SoA：Structure of Arrays，结构体里每个成员是数组。
- [ ] 能写出三维点 SoA 结构：`float x[N], y[N], z[N];`。
- [ ] 能说明 SoA 更容易让相邻线程访问连续内存，因此通常更利于 coalescing。
- [ ] 能说明 L1 cache line 为 128B，比 L2 的 32B 更长。
- [ ] 能说明 L1 的好处：可能合并相邻 warp 的访问。
- [ ] 能说明 L1 的坏处：可能载入不必要信息，非合并访问可能更差。
- [ ] 能说明 L1 理想对齐连续访问：1 个 128B transaction，利用率 100%。
- [ ] 能说明非对齐连续访问时，L2 效率可能是 80%，L1 可能只有 50%。
- [ ] 能说明 CPU L1 优化时间局部性和空间局部性。
- [ ] 能说明 GPU L1 只优化空间局部性。
- [ ] 能说明频繁访问 GPU L1 中同一位置，不会增加数据留在缓存中的概率。
- [ ] 能说明全局内存写入只能通过 L2。
- [ ] 能说明全局写入在 32B 段粒度执行，可为 32B、64B、128B transaction。
- [ ] 能说明一个 64B transaction 优于两个 32B transaction。

---

## 七、Occupancy 与线程块大小

- [ ] 能写出 Occupancy 公式：活跃线程束数量 / 最大活跃线程束数量。
- [ ] 能说明 Occupancy 受寄存器数、共享内存使用量、block 线程数限制。
- [ ] 能说明增加 occupancy 的好处：用其他 warp 掩盖全局内存等待延迟。
- [ ] 能说明增加 occupancy 的坏处：减少寄存器/共享内存可能导致缓存效率下降或寄存器溢出。
- [ ] 能说明 Occupancy 需要与资源分配平衡，不是越高越好。
- [ ] 能记住基本原则：每个 SM 至少有一个 block 可执行。
- [ ] 能记住更优原则：每个 SM 有多个 block 可执行。
- [ ] 能说明每个 block 占用 SM 资源最好在一半以下，以允许 block 并发。
- [ ] 能说明多个 block 并发可减少所有线程共同等待 `__syncthreads()` 的概率。
- [ ] 能说明 block 内线程数应为 warp size 32 的整数倍，避免 under-populated warps。
- [ ] 能说出 occupancy calculator 输入：计算能力、共享内存、L1/L2 cache mode、block 线程数、每线程寄存器数、每 block 共享内存。
- [ ] 能记住 PPT 示例参数：block size 128、register count 48、shared memory 4096。
- [ ] 能说明 `cudaOccupancyMaxPotentialBlockSize` 可自动给出 `minGridSize` 和 `blockSize`。
- [ ] 能解释 `minGridSize`：达到最优 occupancy 所需最小 grid size。
- [ ] 能解释 `blockSize`：达到最优 occupancy 的 block size。
- [ ] 能解释 Wave：设备上同时并行的线程块。
- [ ] 能解释 Tail：处理不能整除工作量时剩余的线程块。
- [ ] 能说明过大 block 可能无法充分利用资源，过小 block 也可能限制利用率。
- [ ] 能记住 SM 上 active block 数有限：PPT 给出 Kepler 16、Maxwell 32。

---

## 八、分支优化与循环展开

- [ ] 能说明分支优化思路：如果两个分支有共同任务，尽量把共同部分提取到分支外。
- [ ] 能记住 PPT 例子中 `do_something(q.p1,q.p2,q.p3)` 与 `do_something(q.p2,q.p3,q.p4)` 的共同部分是 `q.p2`、`q.p3`。
- [ ] 能说明优化后只在分支中选择 `p=q.p1` 或 `p=q.p4`，再统一调用 `do_something(p,q.p2,q.p3)`。
- [ ] 能说明串行程序优化也可能适用于 CUDA。
- [ ] 能说明 loop unrolling 可用编译器优化，如 `gcc -funroll-loops` 或部分 `-O3`。
- [ ] 能说明 loop unrolling 也可手动展开。
- [ ] 能说明循环展开可以减少循环、同步和辅助指令开销。
- [ ] 能说明并行归约最后 warp 可手动展开 6 次迭代。

---

## 九、矩阵转置实例

- [ ] 能说明矩阵转置问题：输入 `(i,j)` 元素输出到 `(j,i)`。
- [ ] 能写出 CPU 代码核心：`out[x*n+y] = in[y*m+x];`。
- [ ] 能说明 `in[y*m+x]` 是连续读，`out[x*n+y]` 是不连续写。
- [ ] 能说明无法简单交换 CPU 内外层循环同时优化读写。
- [ ] 能说明直接 GPU kernel 同样存在非合并写入。
- [ ] 能写出直接 GPU kernel 核心：`out[x*n+y] = in[y*m+x];`。
- [ ] 能说明 shared memory tile 转置步骤：读 `(i,j)` tile 到 shared memory，再写到 `(j,i)` tile。
- [ ] 能说明 shared memory tile 让全局读和全局写都可以合并访问。
- [ ] 能说明 tile 内元素转置：`(i,j) -> (j,i)`。
- [ ] 能说明线程块宽度为 16 倍数时全局读写均可合并。
- [ ] 能说明共享内存访问不受 global coalescing 影响，但受 bank conflict 影响。
- [ ] 能说明从 global 到 shared 的拷贝无 bank conflict。
- [ ] 能说明从 shared 到 global 的拷贝有 bank conflict。
- [ ] 能记住 PPT 给出 16-way conflicts：所有线程只对两个 bank 操作。
- [ ] 能说明解决方法：给 shared memory 多分配一列空白数据。
- [ ] 能说明 stride 从 16 变为 17 后无 bank conflict。

---

## 十、并行归约的总体背景

- [ ] 能说明 Mark Harris 归约优化案例：对 4M 个元素归约，用 7 个版本展示性能提升。
- [ ] 能说明归约计算密度很低，每个元素只参与一次运算。
- [ ] 能说明归约主要优化目标是带宽，而不是 GFLOP/s。
- [ ] 能记住 PPT 实验使用 G80 GPU，带宽峰值 `86.4 GB/s`。
- [ ] 能记住所有测试 block size 为 128 threads。
- [ ] 能按顺序说出 Kernel 1：interleaved addressing with divergent branching。
- [ ] 能按顺序说出 Kernel 2：interleaved addressing with bank conflicts。
- [ ] 能按顺序说出 Kernel 3：sequential addressing。
- [ ] 能按顺序说出 Kernel 4：first add during global load。
- [ ] 能按顺序说出 Kernel 5：unroll last warp。
- [ ] 能按顺序说出 Kernel 6：completely unrolled。
- [ ] 能按顺序说出 Kernel 7：multiple elements per thread。
- [ ] 能记住 Kernel 1 性能：`8.054ms`、`2.083GB/s`、累计 `1.00x`。
- [ ] 能记住 Kernel 2 性能：`3.456ms`、`4.854GB/s`、累计 `2.33x`。
- [ ] 能记住 Kernel 3 性能：`1.722ms`、`9.741GB/s`、累计 `4.68x`。
- [ ] 能记住 Kernel 4 性能：`0.965ms`、`17.377GB/s`、累计 `8.34x`。
- [ ] 能记住 Kernel 5 性能：`0.536ms`、`31.289GB/s`、累计 `15.01x`。
- [ ] 能记住 Kernel 6 性能：`0.381ms`、`43.996GB/s`、累计 `21.16x`。
- [ ] 能记住 Kernel 7 性能：`0.268ms`、`62.671GB/s`、累计 `30.04x`。
- [ ] 能记住版本 7 在 32M elements 上达到约 `73GB/s`。

---

## 十一、并行归约逐版本考点

- [ ] Kernel 1 能写出加载方式：`sdata[tid] = g_idata[i]`。
- [ ] Kernel 1 能写出循环：`for (s=1; s<blockDim.x; s*=2)`。
- [ ] Kernel 1 能写出条件：`if (tid % (2*s) == 0)`。
- [ ] Kernel 1 能说明问题 1：高度分化的控制流。
- [ ] Kernel 1 能说明问题 2：求模 `%` 运算慢。
- [ ] Kernel 2 能写出 `index = 2 * s * tid`。
- [ ] Kernel 2 能写出条件：`if (index < blockDim.x)`。
- [ ] Kernel 2 能说明优化点：去除内层判断中的分支分化。
- [ ] Kernel 2 能说明新问题：访问步长增大，引入 shared memory bank conflict。
- [ ] Kernel 3 能写出循环：`for (s=blockDim.x/2; s>0; s>>=1)`。
- [ ] Kernel 3 能写出条件：`if (tid < s)`。
- [ ] Kernel 3 能写出读写：`sdata[tid] += sdata[tid+s]`。
- [ ] Kernel 3 能说明优化点：sequential addressing，消除 bank conflict。
- [ ] Kernel 3 能说明新问题：空闲线程多，第一次循环就有一半线程空闲。
- [ ] Kernel 4 能说明每线程载入两个数据。
- [ ] Kernel 4 能写出 global load 阶段先加：`g_idata[i] + g_idata[i+blockDim.x]`。
- [ ] Kernel 4 能说明优化点：减少后续 shared memory reduction 工作量。
- [ ] Kernel 5 能说明当活跃线程少于 32 时，只剩第一个 warp 工作。
- [ ] Kernel 5 能说明 warp 内指令自动同步。
- [ ] Kernel 5 能说明最后一个 warp 中不需要 `if (tid < s)` 和 `__syncthreads()`。
- [ ] Kernel 5 能说明展开最后一个 warp，对应从 `s=32` 开始的 6 次循环。
- [ ] Kernel 5 能说明 `warpReduce` 参数使用 `volatile int* sdata`。
- [ ] Kernel 5 能解释 `volatile`：避免编译器把共享内存中间值缓存或重排，保证连续共享内存更新可见。
- [ ] Kernel 5 能记住 PPT 强调：这种写法减少所有线程束中的无用功，不只是最后一个 warp。
- [ ] Kernel 6 能说明如果编译时知道迭代次数，可以完全展开循环。
- [ ] Kernel 6 能说明 block 内线程数量通常取 2 的幂。
- [ ] Kernel 6 能说明 CUDA 的 `__device__` 和 `__global__` 函数支持 C++ 模板。
- [ ] Kernel 6 能说明 `template <unsigned int blockSize>` 可让 `if (blockSize >= ...)` 成为编译时判断。
- [ ] Kernel 6 能说明 host 端用 `switch(threads)` 选择 `reduce5<512>`、`reduce5<256>` 等模板实例。
- [ ] 能解释 Amdahl's Law：程序效率受限于可并行比例和可用核数。
- [ ] 能说明可并行比例越低，核数增加带来的加速越早进入平台期。
- [ ] 能写出 Brent 定理：`t(n)=O(W(n)/p + T(n))`。
- [ ] 能说明并行归约理论时间为 `O(log n)`，但最后几步可并行线程数远小于 `p`。
- [ ] 能说明 Brent 定理建议每线程处理 `O(log n)` 个数据。
- [ ] 能说明对归约而言，每线程先对多个数据相加，再写入 shared memory。
- [ ] 能说明这叫“串行加并行”或 algorithm cascade。
- [ ] Kernel 7 能说明每线程用循环加载多个数据并先行求和。
- [ ] Kernel 7 能写出 `gridSize = blockSize*2*gridDim.x`。
- [ ] Kernel 7 能写出循环中 `i += gridSize`。
- [ ] Kernel 7 能说明 `i += gridSize` 意味每个线程处理的内存不连续。
- [ ] Kernel 7 能回答 PPT 问题：是否可以每个线程处理一段连续内存？
- [ ] Kernel 7 能记住性能达到 `0.268ms`、`62.671GB/s`、累计 `30.04x`。

---

## 十二、最后一页总结必须会背

- [ ] 影响 CUDA 程序性能的关键因素：内存对齐与合并访问。
- [ ] 影响 CUDA 程序性能的关键因素：分支分化。
- [ ] 影响 CUDA 程序性能的关键因素：存储体冲突。
- [ ] 影响 CUDA 程序性能的关键因素：掩盖延迟。
- [ ] 优化策略：设定合适目标，即内存、计算、指令开销。
- [ ] 优化策略：了解硬件，选用合适策略和参数。
- [ ] 优化策略：优化占用率。
- [ ] 优化策略：选择性应用串行程序优化策略。
- [ ] 能注意 PPT 原文最后写“掩盖演示”，按上下文应理解为“掩盖延迟”。

---

## 十三、容易漏掉的细节

- [ ] 判断语句不一定导致分支分化。
- [ ] 使用条件语句替代条件赋值不总是更优。
- [ ] 重复计算有时优于存储器访问。
- [ ] L1 全局加载不是总更好，非对齐时可能比 L2 更差。
- [ ] GPU L1 不像 CPU L1 那样优化时间局部性。
- [ ] 全局内存写入只能通过 L2。
- [ ] Occupancy 是手段，不是越高越好。
- [ ] block size 既要考虑 32 的倍数，也要考虑 waves and tails。
- [ ] 矩阵转置的 shared memory 是为了重排全局访问模式，不只是为了使用共享内存。
- [ ] shared memory padding 是为了解决 bank conflict，不是解决 coalescing。
- [ ] 归约版本 2 优化分支后引入了 bank conflict，说明优化可能转移瓶颈。
- [ ] 归约版本 5 中最后 warp 不需要 `__syncthreads()`，原因是 warp 内自动同步。
- [ ] `volatile` 约束编译器优化，避免共享内存中间结果被寄存器缓存或重排。
- [ ] 版本 6 中模板参数使 `if (blockSize >= ...)` 是编译期判断。
- [ ] Brent 定理解释了为什么每线程多做串行工作反而可能更快。
- [ ] PPT 最后一页的“掩盖演示”应按上下文理解为“掩盖延迟”。

---

## 十四、逐页核对

- [ ] 第 1 页：标题，CUDA 性能优化。
- [ ] 第 2 页：课程提纲，四条主线。
- [ ] 第 3 页：优化心态来源与理想曲线。
- [ ] 第 4 页：不现实的瞬间达到峰值曲线。
- [ ] 第 5 页：现实 S 形优化曲线。
- [ ] 第 6 页：减少前期时间、进入提升曲线、避免平台期浪费。
- [ ] 第 7 页：CUDA 一般性能瓶颈饼图。
- [ ] 第 8 页：Visual Profiler。
- [ ] 第 9 页：提纲过渡到全局内存访问。
- [ ] 第 10 页：CPU+GPU 异构计算。
- [ ] 第 11 页：选择合适内存。
- [ ] 第 12 页：分支分化与原子操作。
- [ ] 第 13 页：CPU cache line。
- [ ] 第 14 页：row-major 代码对比。
- [ ] 第 15 页：按行访问 `5.414s` 与按列访问 `35.708s`。
- [ ] 第 16 页：矩阵乘法 column-major 式访问。
- [ ] 第 17 页：矩阵乘法 `231.348s` 与 `72.557s`。
- [ ] 第 18 页：`__align__(n)`。
- [ ] 第 19 页：三种缓存路径。
- [ ] 第 20 页：L1 128B，L2 32B。
- [ ] 第 21 页：L2 理想访问，4 个 32B transaction。
- [ ] 第 22 页：L2 对齐但不连续仍 100%。
- [ ] 第 23 页：L2 非对齐连续，5 transaction，80%。
- [ ] 第 24 页：stride 访问，stride=4，16 transaction。
- [ ] 第 25 页：AoS 三维点结构。
- [ ] 第 26 页：AoS stride=3 与 `__align__(16)`。
- [ ] 第 27 页：SoA 三维点结构。
- [ ] 第 28 页：L1 合并访问与 `-dlcm`。
- [ ] 第 29 页：L1 理想访问，1 个 128B transaction。
- [ ] 第 30 页：L1 非对齐 50%，L2 80%。
- [ ] 第 31 页：CPU/GPU L1 差异，全局写入。
- [ ] 第 32 页：提纲过渡到其他优化。
- [ ] 第 33 页：Occupancy 公式与利弊。
- [ ] 第 34 页：Occupancy 优化原则。
- [ ] 第 35 页：Occupancy calculator。
- [ ] 第 36 页：`cudaOccupancyMaxPotentialBlockSize`。
- [ ] 第 37 页：Waves and Tails。
- [ ] 第 38 页：分支共同任务原始写法。
- [ ] 第 39 页：抽取共同任务写法。
- [ ] 第 40 页：loop unrolling。
- [ ] 第 41 页：归约最后 6 次迭代展开。
- [ ] 第 42 页：串行优化参考。
- [ ] 第 43 页：提纲过渡到优化实例。
- [ ] 第 44 页：矩阵转置定义与 CPU 代码。
- [ ] 第 45 页：连续访问重要性回顾。
- [ ] 第 46 页：CPU 转置无法简单交换循环。
- [ ] 第 47 页：GPU 直接转置非合并存储。
- [ ] 第 48 页：shared memory tile 转置步骤。
- [ ] 第 49 页：tile 内部转置与 bank conflict 问题。
- [ ] 第 50 页：shared memory 转置代码。
- [ ] 第 51 页：16-way bank conflicts。
- [ ] 第 52 页：padding 一列，stride=17。
- [ ] 第 53 页：Mark Harris 归约案例。
- [ ] 第 54 页：归约目标是带宽，G80 86.4GB/s。
- [ ] 第 55 页：Kernel 1 代码。
- [ ] 第 56 页：Kernel 1 图示。
- [ ] 第 57 页：Kernel 1 问题。
- [ ] 第 58 页：Kernel 1 性能。
- [ ] 第 59 页：Kernel 2 代码。
- [ ] 第 60 页：Kernel 2 图示。
- [ ] 第 61 页：Kernel 2 性能。
- [ ] 第 62 页：Kernel 2 bank conflict。
- [ ] 第 63 页：Kernel 3 代码。
- [ ] 第 64 页：Kernel 3 图示。
- [ ] 第 65 页：Kernel 3 性能。
- [ ] 第 66 页：Kernel 3 空闲线程多。
- [ ] 第 67 页：Kernel 4 代码。
- [ ] 第 68 页：Kernel 4 性能。
- [ ] 第 69 页：辅助指令开销。
- [ ] 第 70 页：Kernel 5 展开最后 warp。
- [ ] 第 71 页：Kernel 5 代码与 `volatile`。
- [ ] 第 72 页：Kernel 5 性能。
- [ ] 第 73 页：Kernel 6 完全展开与模板。
- [ ] 第 74 页：Kernel 6 模板代码。
- [ ] 第 75 页：Kernel 6 switch 调用。
- [ ] 第 76 页：Kernel 6 性能。
- [ ] 第 77 页：Amdahl's Law。
- [ ] 第 78 页：Brent 定理公式。
- [ ] 第 79 页：Brent 定理指导意义。
- [ ] 第 80 页：Kernel 7 代码。
- [ ] 第 81 页：`i += gridSize` 问题。
- [ ] 第 82 页：Kernel 7 性能与 73GB/s。
- [ ] 第 83 页：Performance Comparison 图。
- [ ] 第 84 页：CUDA 性能优化小结。
- [ ] 第 85 页：Questions。
