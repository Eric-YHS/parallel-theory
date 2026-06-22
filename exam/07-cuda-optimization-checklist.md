# 07 CUDA 性能优化 - 期末复习清单

> 对应笔记：[`notes/07-cuda-optimization.md`](../notes/07-cuda-optimization.md)  
> 对应 PPT：`CUDA-7.pdf`，第 1-85 页。  
> 目标：把本讲可能以概念题、填空题、代码阅读题、访问模式分析题、性能表排序题、优化步骤题出现的内容压缩成考前 checklist。

---

## 1. 必须能口头解释的主线

- [ ] 本讲主题：CUDA 性能优化。
- [ ] 本讲提纲：引言、优化全局内存访问、其他优化方法、优化实例。
- [ ] 能解释优化心态：现实优化通常前期收益低，中间找到瓶颈后快速提升，后期接近平台期。
- [ ] 能说出 CUDA 优化的正确入手点：先用 Visual Profiler 定位瓶颈，再针对性优化。
- [ ] 能说出常见瓶颈：CPU-GPU transfer、coalescence、cache inefficiency、register spilling、divergent access、occupancy、instruction、divergence、compute intensity。
- [ ] 能解释优化目标选择：compute-bound 看 GFLOP/s，memory-bound 看 bandwidth，辅助指令多则看 instruction overhead。

---

## 2. 回顾类考点

- [ ] CUDA 是异构计算：CPU 适合控制流复杂、少线程、快速串行；GPU 适合控制流简单、大量线程、高带宽并发访问。
- [ ] 能说明为什么要避免频繁 CPU/GPU 切换和大量 host-device 拷贝。
- [ ] 全局内存：动态/静态/统一内存寻址，L2/L1 缓存，重复计算有时优于访存。
- [ ] 常量内存：片上常量缓存，适合统一读取和广播访问。
- [ ] 只读内存：片上缓存，适合分散读取。
- [ ] 共享内存：片上、可编程，适合分散读取，但要注意 bank conflict。
- [ ] SIMD/SIMT 分支分化：同一 warp 内不同分支串行执行。
- [ ] 判断语句不必然导致分支分化；关键是 warp 内线程是否走不同分支。
- [ ] 减少分支分化的方法：减少判断语句、减少基于 `threadIdx` 的判断、平衡分支执行时间。
- [ ] 原子操作优化：避免大量线程原子更新同一地址，可用线程块级 -> 全局级的两级原子操作。

---

## 3. CPU cache line 与连续访问

- [ ] cache line 是 CPU 每次从内存缓存的数据大小，通常为 64B。
- [ ] cache line 从 64B 的倍数地址开始。
- [ ] 访问某地址会加载包含该地址的整个 cache line。
- [ ] C/C++ 二维数组是 row-major，每行连续。
- [ ] 按行访问例子运行时间：`5.414` 秒。
- [ ] 按列访问例子运行时间：`35.708` 秒。
- [ ] 能解释为什么 `mat[i][j]` 比 `mat[j][i]` 快。
- [ ] 矩阵乘法常见 `i-j-k` 写法会让 `B[k][j]` 按列访问。
- [ ] PPT 中 `i-j-k` 版本运行时间：`231.348` 秒。
- [ ] PPT 中 `i-k-j` 版本运行时间：`72.557` 秒。
- [ ] 非对齐存储可能导致读取一个数据要载入两个 cache lines。
- [ ] `__align__(n)` 可强制对齐，`n` 必须是 2 的幂。

---

## 4. 全局内存读取缓存路径

- [ ] 三种缓存路径：一级/二级缓存、常量缓存、只读缓存。
- [ ] 默认路径是一级/二级缓存，但是否经过 L1 取决于计算能力和编译器选项。
- [ ] 常量缓存/只读缓存需要显式说明：`__constant__`、`__ldg()`、`const __restrict__`。
- [ ] L1 cache line 宽度：128B。
- [ ] L2 cache line 宽度：32B。
- [ ] 所有全局内存访问都需要经过 L2。
- [ ] L1 通常缓存寄存器溢出到本地内存的数据，也可用于全局内存加载。
- [ ] 启用 L1 全局加载编译 flag：`-Xptxas -dlcm=ca`。
- [ ] 禁用 L1 全局加载编译 flag：`-Xptxas -dlcm=cg`。
- [ ] 可用 `globalL1CacheSupported` 和 `localL1CacheSupported` 判断设备支持情况。

---

## 5. L2 合并访问必须会算

- [ ] warp/half-warp 对全局内存访问会被合并成内存事务。
- [ ] 每线程 4B，32 线程共请求 128B。
- [ ] L2 理想对齐连续访问：4 个 32B transaction，总线利用率 100%。
- [ ] 利用率公式：请求的全局内存加载吞吐量 / 所需的全局内存加载吞吐量。
- [ ] 对齐但不连续：只要地址落在同一 128B 段且无重复、覆盖 32B 段边界，仍可 4 个 32B transaction，100%。
- [ ] 非对齐但连续：可能落在 5 个 32B 段，需要 5 个 transaction，利用率 80%。
- [ ] 固定步长访问代码：`data[tid*stride]`。
- [ ] `stride=4` 时需要 16 次 transaction，利用率 `1/4`。
- [ ] 最差情况需要 32 次 transaction。

---

## 6. AoS 与 SoA

- [ ] AoS：Array of Structures，数组中每个元素是结构体。
- [ ] 三维点 AoS：`struct { float x, y, z; } point; point* data;`。
- [ ] AoS 访问 `data[tid].x` 等价于 stride=3 固定步长访问。
- [ ] AoS 单元素 12B，容易导致非对齐访问。
- [ ] 可使用：`typedef struct __align__(16) { float x, y, z; } point;`。
- [ ] SoA：Structure of Arrays，结构体里每个成员是数组。
- [ ] 三维点 SoA：`float x[N], y[N], z[N];`。
- [ ] SoA 更容易让相邻线程访问连续内存，因此通常更利于 coalescing。

---

## 7. L1 合并访问与写入

- [ ] L1 cache line 为 128B，比 L2 的 32B 更长。
- [ ] L1 好处：可能合并相邻 warp 的访问。
- [ ] L1 坏处：可能载入不必要信息，非合并访问可能更差。
- [ ] L1 理想对齐连续访问：1 个 128B transaction，100%。
- [ ] 非对齐连续访问：L2 效率 80%，L1 可能只有 50%。
- [ ] CPU L1 优化时间和空间局部性。
- [ ] GPU L1 只优化空间局部性。
- [ ] 频繁访问 GPU L1 中同一位置，不会增加数据留在缓存中的概率。
- [ ] 全局内存写入只能通过 L2。
- [ ] 全局写入在 32B 段粒度执行，可为 32B、64B、128B transaction。
- [ ] 一个 64B transaction 优于两个 32B transaction。

---

## 8. Occupancy 与线程块大小

- [ ] Occupancy 公式：活跃线程束数量 / 最大活跃线程束数量。
- [ ] Occupancy 受寄存器数、共享内存使用量、block 线程数限制。
- [ ] 增加 occupancy 的好处：用其他 warp 掩盖全局内存等待延迟。
- [ ] 增加 occupancy 的坏处：减少寄存器/共享内存可能导致缓存效率下降或寄存器溢出。
- [ ] Occupancy 需要与资源分配平衡，不是越高越好。
- [ ] 基本原则：每个 SM 至少有一个 block 可执行。
- [ ] 更优原则：每个 SM 有多个 block 可执行。
- [ ] 每个 block 占用 SM 资源最好在一半以下，以允许 block 并发。
- [ ] 多个 block 并发可减少所有线程共同等待 `__syncthreads()` 的概率。
- [ ] block 内线程数应为 warp size 32 的整数倍，避免 under-populated warps。
- [ ] occupancy calculator 输入：计算能力、共享内存、L1/L2 cache mode、block 线程数、每线程寄存器数、每 block 共享内存。
- [ ] PPT 示例参数：block size 128、register count 48、shared memory 4096。
- [ ] `cudaOccupancyMaxPotentialBlockSize` 可自动给出 `minGridSize` 和 `blockSize`。
- [ ] `minGridSize`：达到最优 occupancy 所需最小 grid size。
- [ ] `blockSize`：达到最优 occupancy 的 block size。
- [ ] Wave：设备上同时并行的线程块。
- [ ] Tail：处理不能整除工作量时剩余的线程块。
- [ ] 过大 block 可能无法充分利用资源，过小 block 也可能限制利用率。
- [ ] SM 上 active block 数有限：PPT 给出 Kepler 16、Maxwell 32。

---

## 9. 分支与循环展开

- [ ] 分支优化思路：如果两个分支有共同任务，尽量把共同部分提取到分支外。
- [ ] PPT 例子中 `do_something(q.p1,q.p2,q.p3)` 与 `do_something(q.p2,q.p3,q.p4)` 的共同部分是 `q.p2`、`q.p3`。
- [ ] 优化后只在分支中选择 `p=q.p1` 或 `p=q.p4`，再统一调用 `do_something(p,q.p2,q.p3)`。
- [ ] 串行程序优化也可能适用于 CUDA。
- [ ] loop unrolling 可用编译器优化，如 `gcc -funroll-loops` 或部分 `-O3`。
- [ ] loop unrolling 也可手动展开。
- [ ] 并行归约最后 warp 可手动展开 6 次迭代。

---

## 10. 矩阵转置实例

- [ ] 问题定义：输入 `(i,j)` 元素输出到 `(j,i)`。
- [ ] CPU 代码核心：`out[x*n+y] = in[y*m+x];`。
- [ ] `in[y*m+x]` 是连续读，`out[x*n+y]` 是不连续写。
- [ ] 无法简单交换 CPU 内外层循环同时优化读写。
- [ ] 直接 GPU kernel 同样有非合并写入。
- [ ] 直接 GPU kernel：`out[x*n+y] = in[y*m+x];`。
- [ ] shared memory tile 转置步骤：读 `(i,j)` tile 到 shared memory，再写到 `(j,i)` tile。
- [ ] shared memory tile 让全局读和全局写都可以合并访问。
- [ ] tile 内元素转置：`(i,j) -> (j,i)`。
- [ ] 线程块宽度为 16 倍数时全局读写均可合并。
- [ ] 共享内存访问不受 global coalescing 影响，但受 bank conflict 影响。
- [ ] 从 global 到 shared 的拷贝无 bank conflict。
- [ ] 从 shared 到 global 的拷贝有 bank conflict。
- [ ] PPT 给出 16-way conflicts：所有线程只对两个 bank 操作。
- [ ] 解决：给 shared memory 多分配一列空白数据。
- [ ] stride 从 16 变为 17 后无 bank conflict。

---

## 11. 并行归约：目标与版本顺序

- [ ] Mark Harris 归约优化案例：对 4M 个元素归约，用 7 个版本展示性能提升。
- [ ] 归约计算密度很低，每个元素只参与一次运算。
- [ ] 归约主要优化目标是带宽，而不是 GFLOP/s。
- [ ] PPT 实验使用 G80 GPU，带宽峰值 86.4 GB/s。
- [ ] 所有测试 block size 为 128 threads。

### 11.1 七个版本顺序

- [ ] Kernel 1：interleaved addressing with divergent branching。
- [ ] Kernel 2：interleaved addressing with bank conflicts。
- [ ] Kernel 3：sequential addressing。
- [ ] Kernel 4：first add during global load。
- [ ] Kernel 5：unroll last warp。
- [ ] Kernel 6：completely unrolled。
- [ ] Kernel 7：multiple elements per thread。

### 11.2 七个版本性能表

| Kernel | Time | Bandwidth | Step speedup | Cumulative speedup |
|---|---:|---:|---:|---:|
| 1 | 8.054 ms | 2.083 GB/s | - | 1.00x |
| 2 | 3.456 ms | 4.854 GB/s | 2.33x | 2.33x |
| 3 | 1.722 ms | 9.741 GB/s | 2.01x | 4.68x |
| 4 | 0.965 ms | 17.377 GB/s | 1.78x | 8.34x |
| 5 | 0.536 ms | 31.289 GB/s | 1.8x | 15.01x |
| 6 | 0.381 ms | 43.996 GB/s | 1.41x | 21.16x |
| 7 | 0.268 ms | 62.671 GB/s | 1.42x | 30.04x |

- [ ] 版本 7 在 32M elements 上达到约 73 GB/s。

---

## 12. 并行归约：逐版本考点

### 12.1 Kernel 1

- [ ] 使用 `sdata[tid] = g_idata[i]` 先把 global memory 加载到 shared memory。
- [ ] 循环 `for (s=1; s<blockDim.x; s*=2)`。
- [ ] 条件 `if (tid % (2*s) == 0)`。
- [ ] 问题 1：高度分化的控制流。
- [ ] 问题 2：求模 `%` 运算慢。

### 12.2 Kernel 2

- [ ] 用 `index = 2 * s * tid` 替代 `%` 判断。
- [ ] 条件变为 `if (index < blockDim.x)`。
- [ ] 优化点：去除内层判断中的分支分化。
- [ ] 新问题：访问步长增大，引入 shared memory bank conflict。

### 12.3 Kernel 3

- [ ] 改为 `for (s=blockDim.x/2; s>0; s>>=1)`。
- [ ] 条件变为 `if (tid < s)`。
- [ ] 读写 `sdata[tid] += sdata[tid+s]`。
- [ ] 优化点：sequential addressing，消除 bank conflict。
- [ ] 新问题：空闲线程多，第一次循环就有一半线程空闲。

### 12.4 Kernel 4

- [ ] 每线程载入两个数据。
- [ ] global load 阶段先做一次加法：`g_idata[i] + g_idata[i+blockDim.x]`。
- [ ] 优化点：减少后续 shared memory reduction 工作量。

### 12.5 Kernel 5

- [ ] 当活跃线程少于 32 时，只剩第一个 warp 工作。
- [ ] warp 内指令自动同步。
- [ ] 最后一个 warp 中不需要 `if (tid < s)` 和 `__syncthreads()`。
- [ ] 展开最后一个 warp，对应从 `s=32` 开始的 6 次循环。
- [ ] `warpReduce` 参数使用 `volatile int* sdata`。
- [ ] `volatile` 用于避免编译器把共享内存中间值缓存或重排，保证连续共享内存更新可见。
- [ ] PPT 强调：这种写法减少所有线程束中的无用功，不只是最后一个 warp。

### 12.6 Kernel 6

- [ ] 如果编译时知道迭代次数，可以完全展开循环。
- [ ] block 内线程数量通常取 2 的幂。
- [ ] CUDA 的 `__device__` 和 `__global__` 函数支持 C++ 模板。
- [ ] `template <unsigned int blockSize>` 可让 `if (blockSize >= ...)` 成为编译时判断。
- [ ] host 端用 `switch(threads)` 选择 `reduce5<512>`、`reduce5<256>` 等模板实例。

### 12.7 Amdahl 与 Brent

- [ ] Amdahl's Law：程序效率受限于可并行比例和可用核数。
- [ ] 可并行比例越低，核数增加带来的加速越早进入平台期。
- [ ] Brent 定理：`t(n)=O(W(n)/p + T(n))`。
- [ ] 并行归约理论时间为 `O(log n)`，但最后几步可并行线程数远小于 `p`。
- [ ] Brent 定理建议每线程处理 `O(log n)` 个数据。
- [ ] 对归约而言：每线程先对多个数据相加，再写入 shared memory。
- [ ] 这叫“串行加并行”或 algorithm cascade。

### 12.8 Kernel 7

- [ ] 每线程用循环加载多个数据并先行求和。
- [ ] 使用 `gridSize = blockSize*2*gridDim.x`。
- [ ] 循环中 `i += gridSize`。
- [ ] PPT 提醒：`i += gridSize` 意味每个线程处理的内存不连续。
- [ ] PPT 问题：是否可以每个线程处理一段连续内存？
- [ ] 性能达到 0.268 ms、62.671 GB/s、累计 30.04x。

---

## 13. 最后一页总结必须背

- [ ] 影响 CUDA 程序性能的关键因素：内存对齐与合并访问。
- [ ] 影响 CUDA 程序性能的关键因素：分支分化。
- [ ] 影响 CUDA 程序性能的关键因素：存储体冲突。
- [ ] 影响 CUDA 程序性能的关键因素：掩盖延迟。
- [ ] 优化策略：设定合适目标，即内存、计算、指令开销。
- [ ] 优化策略：了解硬件，选用合适策略和参数。
- [ ] 优化策略：优化占用率。
- [ ] 优化策略：选择性应用串行程序优化策略。
- [ ] PPT 原文最后写“掩盖演示”，按上下文应理解为“掩盖延迟”。

---

## 14. 临考自测题

1. 为什么 CUDA 优化不能一开始就手写复杂 shared memory 版本，而要先使用 profiler？
2. CPU cache line 与 GPU coalesced access 有什么共同点？
3. `mat[i][j]` 与 `mat[j][i]` 为什么性能差距大？
4. 为什么矩阵乘法调换 `j` 和 `k` 循环能明显提升性能？
5. L1 cache line 128B，L2 cache line 32B，这对非对齐访问有什么影响？
6. 为什么 AoS 可能等价于固定步长访问？SoA 为什么更好？
7. 为什么 occupancy 不是越高越好？
8. 为什么 block size 应该是 32 的倍数？
9. 矩阵转置为什么无法简单通过交换 `x`、`y` 解决非合并写入？
10. shared memory tile 转置为什么还会有 bank conflict？padding 一列为什么能解决？
11. 并行归约为什么是 memory-bound？
12. Kernel 1 到 Kernel 7 每一步分别解决什么问题，又引入或暴露什么问题？
13. 为什么 `warpReduce` 中要使用 `volatile`？
14. 为什么模板 `blockSize` 可以消除运行时判断？
15. Brent 定理如何解释“每线程多处理几个元素反而更快”？
