# 07 CUDA 性能优化：GPU Programming with CUDA

> 来源：`CUDA-7.pdf`，GPU Programming with CUDA，主题为 **CUDA 性能优化**，任课教师王桢。
>
> 本笔记严格按 PPT 覆盖。页码采用 PPT 原页码，覆盖第 1-85 页。整理原则是：不把教材或网上资料擅自扩展成额外考试范围；但会把 PPT 中图示、代码、性能表和优化思路背后的考点解释清楚。

## 1. PPT 定位

本讲是 CUDA 部分的性能优化篇，承接前面 CUDA 内存结构、线程束执行模式、原子操作等内容。主线如下：

```text
先用 profiler 找瓶颈
    -> 优化全局内存访问：对齐、合并、缓存路径、AoS/SoA
    -> 其他优化：occupancy、线程块大小、分支、循环展开
    -> 优化实例：矩阵转置、并行归约
```

课程提纲：

1. 引言。
2. 优化全局内存访问。
3. 其他优化方法。
4. 优化实例。

本讲最核心的结论：CUDA 优化不是盲目套技巧，而是先判断程序瓶颈属于 memory-bound、compute-bound 还是 instruction-overhead-bound，再针对内存访问、分支分化、bank conflict、occupancy、循环开销等因素逐步优化。

---

## 2. 引言：优化心态与一般瓶颈

### 2.1 优化过程中的心态

PPT 用三类曲线说明优化心态：

- 理想曲线：性能随时间投入线性上升，逐渐接近 peak performance。
- 不现实曲线：几乎一开始就达到 peak performance，这种期望不现实。
- 现实曲线：前期常常几乎没有性能提升；中间找到关键瓶颈后性能快速上升；后期接近平台期，继续投入收益很小。

因此优化时应做到：

- 减少前期无效摸索时间。
- 尽快通过工具找到真实瓶颈，进入实际提升曲线。
- 后期接近平台期后不要浪费过多时间。
- 先 profiling，再改代码。

### 2.2 CUDA 程序的一般性能瓶颈

PPT 饼图列出的瓶颈包括：

- CPU <-> GPU Transfer。
- Coalescence。
- Cache Inefficiency。
- Register Spilling。
- Divergent Access。
- Occupancy。
- Instruction。
- Divergence。
- Compute Intensity。

这些瓶颈会相互影响。例如：寄存器使用过多可能降低 occupancy；强行提高 occupancy 又可能减少寄存器或共享内存，导致缓存效率下降；非合并访问会拖累带宽，使程序表现为 memory-bound。

### 2.3 从哪儿入手：Visual Profiler

PPT 明确给出入手点：**Visual Profiler**。Profiler 截图中展示了 kernel 时间线、host-device memory copy、grid/block size、registers/thread、shared memory/block、global load/store efficiency、DRAM utilization、branch divergence overhead、instruction replay overhead、memory replay overhead 等信息。

考试化回答：CUDA 性能优化应从 profiler 定位瓶颈开始，而不是凭感觉直接使用 shared memory、循环展开或调 block size。

---

## 3. 性能相关知识回顾

### 3.1 CUDA 是异构计算

CPU 与 GPU 适合不同任务：

- CPU 使用单个或少数线程完成控制流复杂的任务。
  - 快速串行执行。
  - 大缓存掩盖存储器延迟。
- GPU 使用大量线程完成控制流简单的任务。
  - 线程高度轻量级，创建和切换开销低。
  - 单个线程速度较 CPU 慢。
  - 高带宽存储用于大量并发访问。

因此要避免过于频繁地在 CPU 与 GPU 之间切换，尤其要避免大量 CPU-GPU 内存拷贝。

### 3.2 选择合适内存

PPT 回顾了前面 CUDA 内存结构中的选择原则：

- 全局内存：动态/静态全局内存、统一内存寻址，二级/一级缓存；有时重复计算优于访存。
- 常量内存：片上常量缓存，适合统一读取，例如广播访问。
- 只读内存：片上缓存，适合分散读取。
- 共享内存：片上、可编程，适合分散读取，但要注意存储体冲突。

### 3.3 线程束执行模式与分支

- SIMD/SIMT 中，控制流出现分支分化时，不同分支会串行执行。
- 减少分支分化的方式：
  - 减少判断语句，尤其减少基于 `threadIdx` 的判断。
  - 判断语句不必然导致分支分化；如果同一 warp 内所有线程走同一分支，就不会分化。
  - 使用条件语句替代条件赋值不总是更优。
  - 平衡分支执行时间，避免某个分支特别长。

### 3.4 原子操作

- 避免大量线程同时使用原子操作更新同一地址。
- 可使用两级原子操作：先在线程块内处理，再更新全局数据。

---

## 4. 优化全局内存访问：CPU 对齐与连续访问

### 4.1 CPU cache line

- cache line 是 CPU 每次从内存中缓存的数据大小。
- 通常为 64B。
- 从 64B 的倍数地址开始。
- 每次访问内存时，会加载包含该地址的整个 cache line。
- 后续对同一 cache line 的访问通过缓存完成。

这说明连续访问内存非常重要。

### 4.2 Row-major 与访问顺序

C/C++ 数组为 row-major，即每行在内存中连续。PPT 比较两段代码：

```c
#define N 50000
int mat[N][N];
for(int i=0; i<N; ++i){
    for (int j=0; j<N; ++j){
        sum += mat[i][j];
    }
}
```

运行时间：`5.414` 秒。

```c
#define N 50000
int mat[N][N];
for(int i=0; i<N; ++i){
    for (int j=0; j<N; ++j){
        sum += mat[j][i];
    }
}
```

运行时间：`35.708` 秒。

计算量一样，但访问顺序不同，cache line 利用率不同，性能差距很大。

### 4.3 矩阵乘法中的访问模式

常见矩阵乘法写法容易让 `B[k][j]` 按列访问：

```c
for(int i=0; i<N; ++i)
    for(int j = 0; j<N; ++j)
        for(int k = 0; k < N; ++k)
            C[i][j] += A[i][k]*B[k][j];
```

PPT 给出运行时间：`231.348` 秒。

调换循环顺序：

```c
for(int i=0; i<N; ++i)
    for(int k = 0; k<N; ++k)
        for(int j = 0; j<N; ++j)
            C[i][j] += A[i][k]*B[k][j];
```

PPT 给出运行时间：`72.557` 秒。

核心原因：`j` 放在内层时，`B[k][j]` 和 `C[i][j]` 更接近连续访问。

### 4.4 非对齐存储

非对齐存储可能导致读取一个数据需要载入两个 cache lines。PPT 给出的处理方式：

- 使用 `__align__(n)` 强制对齐。
- `n` 必须为 2 的幂次方。

---

## 5. 全局内存读取：缓存路径与合并访问

### 5.1 三种缓存路径

全局内存读取有三种路径：

1. 一级和二级缓存。
2. 常量缓存。
3. 只读缓存。

默认是一级和二级缓存。是否通过 L1 加载取决于设备计算能力和编译器选项。常量缓存和只读缓存需要显式说明，例如：

- `__constant__`
- `__ldg()`
- `const __restrict__`

### 5.2 L1 与 L2

一级缓存：

- cache line 宽度 128B。
- 通常用于缓存寄存器溢出到本地内存中的数据。
- 可用于全局内存加载，例如只读缓存。
- 某些硬件上可启用 L1 用于所有全局内存加载，但仍需要先经过 L2，并要确认设备支持。

二级缓存：

- cache line 宽度 32B。
- 所有全局内存访问都需要通过 L2。

### 5.3 通过 L2 的合并访问

warp 或 half-warp 对全局内存的访问会被合并为内存事务。

利用率公式：

```text
利用率 = 请求的全局内存加载吞吐量 / 所需的全局内存加载吞吐量
```

几种情况：

1. 对齐且连续：每线程 4B，32 个线程合计 128B，需要 4 个 32B transaction，总线利用率 100%。
2. 对齐但不连续：只要引用地址都落在同一 128B 段内，并且无重复、跨过 32B 段边界，仍需 4 个 32B transaction，总线利用率 100%。
3. 非对齐但连续：地址落在 5 个 32B 段，需要 5 个 32B transaction，总线利用率 80%。
4. 固定步长访问：`stride=4` 时需要 16 次 transaction，总线利用率为 `1/4`；最差需要 32 次 transaction。

固定步长访问示例：

```c
__global__ void kernel(int* data){
    int tid = blockIdx.x * blockDim.x + threadIdx.x;
    do_something(data[tid*stride]);
}
```

### 5.4 AoS 与 SoA

AoS：Array of Structures，数组中每个元素是一个结构体。

```c
typedef struct {
    float x, y, z;
} point;

__global__ void kernel(point* data) {
    int tid = blockIdx.x*blockDim.x+threadIdx.x;
    float x = data[tid].x;
    float y = data[tid].y;
    float z = data[tid].z;
    do_something(x, y, z);
}
```

PPT 指出：AoS 等价于 stride=3 的固定步长访问。单个元素占 12B，容易导致非对齐访问。可改为：

```c
typedef struct __align__(16) {
    float x, y, z;
} point;
```

SoA：Structure of Arrays，结构体的每个成员是一个数组。

```c
typedef struct {
    float x[N], y[N], z[N];
} points;

__global__ void kernel(points data){
    int tid = blockIdx.x*blockDim.x+threadIdx.x;
    float x = data.x[tid];
    float y = data.y[tid];
    float z = data.z[tid];
    do_something(x, y, z);
}
```

SoA 更容易让相邻线程访问连续地址，因此更利于合并访问。

### 5.5 通过 L1 的合并访问

L1 有更长的 cache line，即 128B。

好处：可能合并相邻线程束的访问。

坏处：可能载入不必要信息，非合并访问的性能可能更差。

编译选项：

- 启用 L1 全局加载：`-Xptxas -dlcm=ca`
- 禁用 L1 全局加载：`-Xptxas -dlcm=cg`

设备属性：

- `globalL1CacheSupported`
- `localL1CacheSupported`

L1 理想情况：对齐连续时，一个 warp 每线程 4B，总共 128B，只需一个 128B transaction，利用率 100%。

但非对齐连续访问时：

- 通过 L2 访问效率是 80%，即 4/5。
- 通过 L1 访问效率可能只有 50%，即 1/2。

### 5.6 CPU L1 与 GPU L1 差异

- CPU L1 优化时间局部性和空间局部性。
- GPU L1 只优化空间局部性。
- 频繁访问 GPU L1 中某一内存位置，不会增加数据留在缓存中的概率。

### 5.7 全局内存写入

全局内存写入只能通过 L2：

- 在 32B 段粒度执行。
- transaction 可分为一段 32B、二段 64B 或四段 128B。
- 一个 64B transaction 优于两个 32B transaction。

---

## 6. 其他优化方法

### 6.1 Occupancy

Occupancy 表示 SM 的使用状况：

```text
占用率 = 活跃线程束数量 / 最大活跃线程束数量
```

影响因素：

- 寄存器数量。
- 共享内存使用量。
- block 中线程数限制。

提高 occupancy 的好处：

- 掩盖存储器延迟。
- 某 warp 等待全局内存时，可以切换到其他 warp 执行。

提高 occupancy 的代价：

- 为提高 occupancy 而减少共享内存或寄存器，可能导致缓存效率下降、寄存器溢出或更多访存。
- 应在 occupancy 和资源分配之间寻找平衡。

### 6.2 Occupancy 优化原则

- 每个 SM 至少有一个线程块可以执行。
- 更优是每个 SM 有多个线程块可以执行。
- 每个线程块占用 SM 资源不宜过高，最好一半以下。
- 允许多个线程块在 SM 上并发运行，可降低所有线程共同等待 `__syncthreads()` 的概率。
- 线程块内线程数应为 warp size 32 的整数倍，避免 under-populated warps。

### 6.3 计算 occupancy

PPT 介绍 NVIDIA occupancy calculator，输入包括：

- 计算能力。
- 共享内存大小。
- 全局内存缓存模式 L1/L2。
- 每个 block 的线程数。
- 每线程寄存器数。
- 每线程块共享内存大小。

图中示例参数：

- My Block Size = 128。
- My Register Count = 48。
- My Shared Memory = 4096。

### 6.4 自动决定线程块大小

CUDA 6.5 后可使用：

```c
__host__ cudaError_t cudaOccupancyMaxPotentialBlockSize(
    int* minGridSize,
    int* blockSize,
    T func,
    size_t dynamicSMemSize,
    int blockSizeLimit
);
```

含义：

- `minGridSize`：达到最优 occupancy 所需的最小 grid size。
- `blockSize`：达到最优 occupancy 的 block size。
- `func`：目标 kernel。
- `dynamicSMemSize`：动态共享内存大小。
- `blockSizeLimit`：kernel 能支持的最大 block size。

### 6.5 Waves and Tails

- Wave：设备上同时并行的线程块。
- Tail：处理不能整除工作量时剩余的线程块。

意义：

- 过大的线程块可能无法充分利用硬件资源。
- 过小的线程块可能限制利用率。
- SM 上同时活跃的线程块数量有限，PPT 给出 Kepler 为 16，Maxwell 为 32。

### 6.6 降低分支中的工作量

如果不同分支中完成相同任务，尝试把共同任务抽离出来。

原写法：

```c
if (ray_hit_triangle_1){
    do_something(q.p1, q.p2, q.p3);
} else {
    do_something(q.p2, q.p3, q.p4);
}
```

优化写法：

```c
point p;
if (ray_hit_triangle_1){
    p = q.p1;
} else {
    p = q.p4;
}
do_something(p, q.p2, q.p3);
```

这不是消除分支，而是减少分支内部重复工作。

### 6.7 循环展开

串行程序优化方法也可能适用于 CUDA。

- 编译器优化：`gcc -funroll-loops`。
- 某些编译器 `-O3` 也会展开循环。
- 也可以手动展开。

归约最后一个 warp 的手动展开示意：

```c
if (tid<32){
    volatile int* vdata = sdata;
    vdata[tid] += vdata[tid+32];
    vdata[tid] += vdata[tid+16];
    vdata[tid] += vdata[tid+8];
    vdata[tid] += vdata[tid+4];
    vdata[tid] += vdata[tid+2];
    vdata[tid] += vdata[tid+1];
}
```

---

## 7. 优化实例一：矩阵转置

### 7.1 问题定义

把输入矩阵第 `i` 行、第 `j` 列的元素放到输出矩阵第 `j` 行、第 `i` 列。

CPU 代码：

```c
void transpose(int* out, int* in, int n, int m){
    for(int y = 0; y < n; ++y){
        for(int x = 0; x < m; x++){
            out[x*n+y] = in[y*m+x];
        }
    }
}
```

这里 `in[y*m+x]` 是连续读取，而 `out[x*n+y]` 是不连续写入。PPT 强调：无法通过简单交换内外层循环同时优化读和写。

### 7.2 直接 GPU 转置

```c
__global__ void transpose(int * out, int* in, int n, int m){
    int x = blockIdx.x*blockDim.x+threadIdx.x;
    int y = blockIdx.y*blockDim.y+threadIdx.y;
    out[x*n+y] = in[y*m+x];
}
```

问题：存在非合并存储，且无法简单通过交换 `x`、`y` 解决。

### 7.3 使用共享内存 tile

思路：

1. 将矩阵划分为数据块。
2. 每个线程块处理一个数据块的转置。
3. 从全局内存读入第 `(i,j)` 个数据块至共享内存。
4. 在共享内存中完成块内部转置。
5. 从共享内存写出到第 `(j,i)` 个数据块。

效果：

- 全局内存读取是合并访问。
- 全局内存写入也是合并访问。
- 共享内存内部访问不受 global coalescing 限制，但需要注意 bank conflict。

PPT 代码：

```c
__global__ void transpose(int* out, int* in, int n, int m){
    __shared__ int smem[BDIM*BDIM];
    int bx = blockIdx.x*blockDim.x;
    int by = blockIdx.y*blockDim.y;
    int tx = threadIdx.x;
    int ty = threadIdx.y;
    smem[ty*BDIM+tx] = in[(by+ty)*m+bx+tx];
    __syncthreads();
    out[(bx+ty)*n+by+tx]=smem[tx*BDIM+ty];
}
```

### 7.4 Bank conflict 与 padding

PPT 指出：

- 从全局内存拷贝到共享内存时无 bank conflict。
- 从共享内存拷贝到全局内存时有 bank conflict。
- 出现 16-way conflicts：所有线程只对两个 bank 操作。

解决方法：

- 给共享内存多分配一列空白数据。
- 把 stride 从 16 改为 17。
- `stride=17` 时无 bank conflict。

---

## 8. 优化实例二：并行归约

### 8.1 背景与目标

PPT 基于 Mark Harris 的 Optimizing Parallel Reduction in CUDA：

- 对 4M 个元素进行归约。
- 使用 7 个版本代码。
- 展示每一步带来的性能提升。

首先要设定正确性能目标：

- `GFLOP/s` 适合 compute-bound 应用，例如矩阵分解、卷积。
- 带宽适合 memory-bound 应用，例如数据库、图遍历。
- 归约计算密度低，每个元素只参与一次运算。
- 因此归约的主要目标应是峰值带宽。
- 实验使用 G80 GPU，峰值带宽 `86.4 GB/s`。

### 8.2 版本 1：interleaved addressing with divergent branching

代码核心：

```c
for(unsigned int s=1; s < blockDim.x; s *= 2) {
    if (tid % (2*s) == 0) {
        sdata[tid] += sdata[tid + s];
    }
    __syncthreads();
}
```

问题：

- 高度分化的控制流。
- 求模 `%` 运算慢。

性能：`8.054 ms`，`2.083 GB/s`。PPT 标注所有测试 block size 为 128 threads。

### 8.3 版本 2：去除分支分化，但出现 bank conflict

代码核心：

```c
for (unsigned int s=1; s < blockDim.x; s *= 2) {
    int index = 2 * s * tid;
    if (index < blockDim.x) {
        sdata[index] += sdata[index + s];
    }
    __syncthreads();
}
```

优化点：

- 去除内层判断中的分支分化。
- 增加访问内存时的步长。

新问题：存储体冲突。

性能：`3.456 ms`，`4.854 GB/s`，单步 `2.33x`，累计 `2.33x`。

### 8.4 版本 3：sequential addressing

代码核心：

```c
for (unsigned int s=blockDim.x/2; s>0; s>>=1) {
    if (tid < s) {
        sdata[tid] += sdata[tid + s];
    }
    __syncthreads();
}
```

优化点：

- 消除 bank conflict。
- 基于线程编号读取数据。

新问题：空闲线程多，第一次循环时一半线程空闲。

性能：`1.722 ms`，`9.741 GB/s`，单步 `2.01x`，累计 `4.68x`。

### 8.5 版本 4：first add during global load

此前每线程载入一个数据；版本 4 每线程载入两个数据并先做一次加法：

```c
unsigned int i = blockIdx.x*(blockDim.x*2) + threadIdx.x;
sdata[tid] = g_idata[i] + g_idata[i+blockDim.x];
__syncthreads();
```

性能：`0.965 ms`，`17.377 GB/s`，单步 `1.78x`，累计 `8.34x`。

### 8.6 辅助指令开销与版本 5

PPT 指出：`17 GB/s` 仍远低于理论峰值 `86.4 GB/s`，当前仍存在大量辅助指令开销，包括地址运算、循环开销、非内存读写和非计算指令。

版本 5 展开最后一个 warp：

- 随着归约进行，活跃线程数逐渐减少。
- 当线程数少于 32 时，只剩第一个 warp 工作。
- warp 内指令自动同步。
- 不需要 `if (tid < s)`。
- 不需要 `__syncthreads()`。
- 展开最后一个 warp，对应从 `s=32` 开始的 6 次循环。

代码：

```c
if (tid<32)
    warpReduce(sdata, tid);

__device__ void warpReduce(volatile int* sdata, int tid) {
    sdata[tid] += sdata[tid + 32];
    sdata[tid] += sdata[tid + 16];
    sdata[tid] += sdata[tid + 8];
    sdata[tid] += sdata[tid + 4];
    sdata[tid] += sdata[tid + 2];
    sdata[tid] += sdata[tid + 1];
}
```

PPT 提问：可否去掉 `volatile`？复习时应记住 `volatile` 用于避免编译器把共享内存中间值缓存到寄存器或重排，保证连续 shared memory 更新可见。

性能：`0.536 ms`，`31.289 GB/s`，单步 `1.8x`，累计 `15.01x`。

### 8.7 版本 6：完全展开循环

如果编译时已知迭代次数，可以完全展开所有循环。CUDA 的 `__device__` 和 `__global__` 函数都支持 C++ 模板，因此可以让 block size 成为编译期参数。

```c
template <unsigned int blockSize>
__device__ void warpReduce(volatile int* sdata, int tid) {
    if (blockSize >= 64) sdata[tid] += sdata[tid + 32];
    if (blockSize >= 32) sdata[tid] += sdata[tid + 16];
    if (blockSize >= 16) sdata[tid] += sdata[tid + 8];
    if (blockSize >= 8) sdata[tid] += sdata[tid + 4];
    if (blockSize >= 4) sdata[tid] += sdata[tid + 2];
    if (blockSize >= 2) sdata[tid] += sdata[tid + 1];
}
```

主归约代码中类似 `if (blockSize >= 512)`、`if (blockSize >= 256)`、`if (blockSize >= 128)` 都是编译时判断，不是运行时分支。

Host 端通过 `switch (threads)` 选择 `reduce5<512>`、`reduce5<256>`、`reduce5<128>`、`reduce5<64>` 等模板实例。

性能：`0.381 ms`，`43.996 GB/s`，单步 `1.41x`，累计 `21.16x`。

### 8.8 Amdahl's Law 与 Brent's theorem

Amdahl's Law：程序效率受限于可并行比例和可用核数。PPT 曲线展示 `P=25%`、`P=50%`、`P=90%`、`P=95%` 时，加速比随核数增加而逐渐进入平台期。

Brent 定理：并行效率还受限于每步可并行的工作量。PPT 给出：

```text
t(n) = O(W(n)/p + T(n))
```

其中：

- `W(n)` 是并行算法总工作量。
- `T(n)` 是理论并行运行时间。
- `p` 是处理器或线程数。

PPT 推导核心：

```text
t(n) = sum ceil(W_i/p)
     <= sum (W_i/p + 1)
     <= W(n)/p + T(n)
```

对归约的指导意义：

- 并行归约理论运行时间为 `O(log n)`。
- 但最后几步同时工作的线程数远达不到 `p`。
- Brent 定理建议每线程处理 `O(log n)` 个数据。
- 对归约而言，就是每线程先对多个数据相加，再写入 shared memory。
- 这称为串行加并行，也可称 algorithm cascade。

### 8.9 版本 7：multiple elements per thread

版本 7 使用循环载入多个数据并先行求和：

```c
unsigned int tid = threadIdx.x;
unsigned int i = blockIdx.x*(blockSize*2) + threadIdx.x;
unsigned int gridSize = blockSize*2*gridDim.x;
sdata[tid] = 0;
while (i < n) {
    sdata[tid] += g_idata[i] + g_idata[i+blockSize];
    i += gridSize;
}
__syncthreads();
```

PPT 提醒：`i += gridSize` 意味每个线程处理的内存并不连续，并提出问题：是否可以让每个线程处理一段连续内存？

性能：`0.268 ms`，`62.671 GB/s`，单步 `1.42x`，累计 `30.04x`。PPT 还给出：`Kernel 7 on 32M elements: 73 GB/s!`

### 8.10 七个归约版本总表

| Kernel | 优化步骤 | 主要解决的问题 | 剩余或新问题 | Time | Bandwidth | 累计加速 |
|---|---|---|---|---:|---:|---:|
| 1 | interleaved addressing with divergent branching | 基线 | 分支分化、求模慢 | 8.054 ms | 2.083 GB/s | 1.00x |
| 2 | interleaved addressing with bank conflicts | 减少分支分化、去掉 `%` | bank conflict | 3.456 ms | 4.854 GB/s | 2.33x |
| 3 | sequential addressing | 消除 bank conflict | 空闲线程多 | 1.722 ms | 9.741 GB/s | 4.68x |
| 4 | first add during global load | global load 时先做一次加法 | 辅助指令仍多 | 0.965 ms | 17.377 GB/s | 8.34x |
| 5 | unroll last warp | 减少最后 warp 循环与同步开销 | 仍有循环 | 0.536 ms | 31.289 GB/s | 15.01x |
| 6 | completely unrolled | 完全展开循环，编译时分支 | 每线程工作量仍有限 | 0.381 ms | 43.996 GB/s | 21.16x |
| 7 | multiple elements per thread | 增加每线程工作量 | 每线程访问不连续问题可继续思考 | 0.268 ms | 62.671 GB/s | 30.04x |

### 8.11 Performance Comparison 图

PPT 的 Performance Comparison 图以 elements 为横轴、time ms 为纵轴，比较 7 个版本。整体趋势：版本 1 最慢；每一步优化都使曲线下移；版本 7 最快，图例为 `Multiple elements per thread (max 64 blocks)`。

---

## 9. CUDA 性能优化小结

PPT 最后一页总结影响 CUDA 程序的关键因素：

1. 内存对齐与合并访问。
2. 分支分化。
3. 存储体冲突。
4. 掩盖延迟。

PPT 原文写作“掩盖演示”，结合上下文应理解为“掩盖延迟”。

优化策略：

1. 设定合适目标：内存、计算、指令开销。
2. 了解硬件：选用合适策略和参数。
3. 优化占用率。
4. 选择性应用串行程序的优化策略。

最终主线：

```text
判断目标 -> 用 profiler 找瓶颈 -> 根据瓶颈选择 coalescing、alignment、SoA、cache path、occupancy、padding、loop unrolling 等方法 -> 用实例数据验证优化是否有效
```

---

## 10. 术语表

| 术语 | 含义 | 本讲考点 |
|---|---|---|
| Visual Profiler | CUDA 性能分析工具 | 优化先 profiling |
| cache line | 一次缓存加载的数据粒度 | CPU 常见 64B，GPU L1 128B、L2 32B |
| row-major | C/C++ 数组每行连续存储 | 按行访问远快于按列访问 |
| coalesced access | warp 内访问合并成少数内存事务 | 全局内存优化核心 |
| memory transaction | 完成一组全局内存访问的事务 | L2 以 32B 段为粒度 |
| bus utilization | 请求吞吐量 / 所需吞吐量 | 非对齐和 stride 会降低利用率 |
| AoS | Array of Structures | 结构体数组可能导致 stride 访问 |
| SoA | Structure of Arrays | 更利于相邻线程连续访问 |
| `__align__(n)` | 强制对齐 | `n` 必须是 2 的幂 |
| occupancy | 活跃 warp 数 / 最大活跃 warp 数 | 影响延迟隐藏能力 |
| under-populated warp | warp 未填满 | block size 应为 32 的倍数 |
| wave | 设备上同时并行的 block 组 | block size 影响硬件填充 |
| tail | 无法整除时剩余的 block | tail 影响利用率 |
| branch divergence | warp 内线程走不同分支 | 分支串行执行 |
| loop unrolling | 循环展开 | 减少循环、同步和辅助指令开销 |
| bank conflict | shared memory 多地址落同一 bank | padding 可调整 stride |
| sequential addressing | 归约中的连续地址读取 | 消除 bank conflict |
| Amdahl's Law | 加速比受可并行比例限制 | 核数增加存在平台期 |
| Brent's theorem | `t(n)=O(W(n)/p+T(n))` | 指导每线程处理多个元素 |
| algorithm cascade | 串行局部处理 + 并行全局归约 | 归约版本 7 的依据 |

---

## 11. 复习清单

- [ ] 能说出本讲四大提纲：引言、优化全局内存访问、其他优化方法、优化实例。
- [ ] 能解释优化心态：现实曲线前期慢、中期快、后期平台。
- [ ] 能列出 CUDA 常见瓶颈。
- [ ] 能说明优化应从 Visual Profiler 入手。
- [ ] 能解释 CPU 与 GPU 任务分工以及为什么要减少 host-device 拷贝。
- [ ] 能区分全局、常量、只读、共享内存的访问模式。
- [ ] 能解释 branch divergence 为什么会导致不同分支串行执行。
- [ ] 能说明两级原子操作思想。
- [ ] 能解释 cache line 与连续访问重要性。
- [ ] 能记住按行访问 `5.414s`，按列访问 `35.708s`。
- [ ] 能解释矩阵乘法 `i-j-k` 与 `i-k-j` 的性能差异。
- [ ] 能说明 `__align__(n)` 的作用和 `n` 的约束。
- [ ] 能说出全局内存读取三种缓存路径。
- [ ] 能记住 L1 128B、L2 32B。
- [ ] 能计算理想 L2 合并访问、非对齐访问、stride 访问事务数和利用率。
- [ ] 能区分 AoS 与 SoA。
- [ ] 能解释 L1 非对齐可能比 L2 更差。
- [ ] 能说明 GPU L1 只优化空间局部性。
- [ ] 能写出 occupancy 公式。
- [ ] 能说出 occupancy 受寄存器、共享内存、block 线程数影响。
- [ ] 能解释 occupancy 不是越高越好。
- [ ] 能说明 block size 应为 32 的倍数。
- [ ] 能解释 `cudaOccupancyMaxPotentialBlockSize` 的用途。
- [ ] 能解释 wave 和 tail。
- [ ] 能说明从分支中提取共同任务。
- [ ] 能解释循环展开减少什么开销。
- [ ] 能解释矩阵转置中直接写法为什么有非合并存储。
- [ ] 能解释 shared memory tile 转置如何让全局读写合并。
- [ ] 能说明 stride 16 有 16-way conflicts，stride 17 无冲突。
- [ ] 能说出归约优化目标是带宽而非 GFLOP/s。
- [ ] 能按顺序说出并行归约 7 个版本及每步解决的问题。
- [ ] 能解释 `volatile` 在 `warpReduce` 中的意义。
- [ ] 能解释模板 `blockSize` 让判断成为编译时判断。
- [ ] 能解释 Brent 定理为什么建议每线程处理多个数据。
- [ ] 能记住版本 7 达到 `62.671 GB/s`，32M 元素约 `73 GB/s`。
- [ ] 能说出最后一页总结的关键因素和优化策略。

---

## 12. 容易漏掉的细节

1. 判断语句不一定导致分支分化。
2. 使用条件语句替代条件赋值不总是更优。
3. 重复计算有时优于存储器访问。
4. L1 全局加载不是总更好，非对齐时可能比 L2 更差。
5. GPU L1 不像 CPU L1 那样优化时间局部性。
6. 全局内存写入只能通过 L2。
7. Occupancy 是手段，不是越高越好。
8. block size 既要考虑 32 的倍数，也要考虑 waves and tails。
9. 矩阵转置的 shared memory 是为了重排全局访问模式，不只是为了使用共享内存。
10. shared memory padding 是为了解决 bank conflict，不是解决 coalescing。
11. 归约版本 2 优化分支后引入了 bank conflict，说明优化可能转移瓶颈。
12. 归约版本 5 中最后 warp 不需要 `__syncthreads()`，原因是 warp 内自动同步。
13. `volatile` 约束编译器优化，避免共享内存中间结果被寄存器缓存或重排。
14. 版本 6 中模板参数使 `if (blockSize >= ...)` 是编译期判断。
15. Brent 定理解释了为什么每线程多做串行工作反而可能更快。
16. PPT 最后一页的“掩盖演示”应按上下文理解为“掩盖延迟”。

---

## 13. 逐页覆盖表

| 页码 | PPT 内容 | 已整理到 |
|---:|---|---|
| 1 | 标题：CUDA 性能优化 | PPT 定位 |
| 2 | 课程提纲 | PPT 定位 |
| 3 | 优化心态来源与理想曲线 | 优化心态 |
| 4 | 不现实的瞬间达到峰值曲线 | 优化心态 |
| 5 | 现实 S 形优化曲线 | 优化心态 |
| 6 | 减少前期时间、进入提升曲线、避免平台期浪费 | 优化心态 |
| 7 | CUDA 一般性能瓶颈饼图 | 一般瓶颈 |
| 8 | Visual Profiler | Profiler 入手 |
| 9 | 提纲过渡到全局内存访问 | 全局内存章节 |
| 10 | CPU+GPU 异构计算 | 性能回顾 |
| 11 | 选择合适内存 | 内存选择 |
| 12 | 分支分化与原子操作 | 分支与原子 |
| 13 | CPU cache line | cache line |
| 14 | row-major 代码对比 | 连续访问 |
| 15 | 5.414s 与 35.708s | 连续访问性能 |
| 16 | 矩阵乘法 column-major 式访问 | 矩阵乘法 |
| 17 | 231.348s 与 72.557s | 矩阵乘法 |
| 18 | `__align__(n)` | 对齐 |
| 19 | 三种缓存路径 | 缓存路径 |
| 20 | L1 128B，L2 32B | L1/L2 |
| 21 | L2 理想访问，4 个 32B transaction | L2 合并 |
| 22 | L2 对齐但不连续仍 100% | L2 合并 |
| 23 | L2 非对齐连续，5 transaction，80% | L2 合并 |
| 24 | stride 访问，stride=4，16 transaction | 固定步长 |
| 25 | AoS 三维点结构 | AoS |
| 26 | AoS stride=3 与 `__align__(16)` | AoS 对齐 |
| 27 | SoA 三维点结构 | SoA |
| 28 | L1 合并访问与 `-dlcm` | L1 |
| 29 | L1 理想访问，1 个 128B transaction | L1 |
| 30 | L1 非对齐 50%，L2 80% | L1 vs L2 |
| 31 | CPU/GPU L1 差异，全局写入 | GPU L1 与写入 |
| 32 | 提纲过渡到其他优化 | 其他优化 |
| 33 | Occupancy 公式与利弊 | Occupancy |
| 34 | Occupancy 优化原则 | Occupancy |
| 35 | Occupancy calculator | Occupancy 计算 |
| 36 | `cudaOccupancyMaxPotentialBlockSize` | 自动 block size |
| 37 | Waves and Tails | 线程块大小 |
| 38 | 分支共同任务原始写法 | 分支优化 |
| 39 | 抽取共同任务写法 | 分支优化 |
| 40 | loop unrolling | 循环展开 |
| 41 | 归约最后 6 次迭代展开 | 循环展开 |
| 42 | 串行优化参考 | 参考 |
| 43 | 提纲过渡到优化实例 | 优化实例 |
| 44 | 矩阵转置定义与 CPU 代码 | 矩阵转置 |
| 45 | 连续访问重要性回顾 | 矩阵转置 |
| 46 | CPU 转置无法简单交换循环 | 矩阵转置 |
| 47 | GPU 直接转置非合并存储 | 矩阵转置 |
| 48 | shared memory tile 转置步骤 | 矩阵转置 |
| 49 | tile 内部转置与 bank conflict 问题 | 矩阵转置 |
| 50 | shared memory 转置代码 | 矩阵转置代码 |
| 51 | 16-way bank conflicts | bank conflict |
| 52 | padding 一列，stride=17 | padding |
| 53 | Mark Harris 归约案例 | 归约背景 |
| 54 | 归约目标是带宽，G80 86.4GB/s | 归约目标 |
| 55 | 版本 1 代码 | Kernel 1 |
| 56 | 版本 1 图示 | Kernel 1 |
| 57 | 版本 1 问题 | Kernel 1 |
| 58 | 版本 1 性能 | Kernel 1 |
| 59 | 版本 2 代码 | Kernel 2 |
| 60 | 版本 2 图示 | Kernel 2 |
| 61 | 版本 2 性能 | Kernel 2 |
| 62 | 版本 2 bank conflict | Kernel 2 |
| 63 | 版本 3 代码 | Kernel 3 |
| 64 | 版本 3 图示 | Kernel 3 |
| 65 | 版本 3 性能 | Kernel 3 |
| 66 | 版本 3 空闲线程多 | Kernel 3 |
| 67 | 版本 4 代码 | Kernel 4 |
| 68 | 版本 4 性能 | Kernel 4 |
| 69 | 辅助指令开销 | Kernel 5 动机 |
| 70 | 版本 5 展开最后 warp | Kernel 5 |
| 71 | 版本 5 代码与 `volatile` | Kernel 5 |
| 72 | 版本 5 性能 | Kernel 5 |
| 73 | 版本 6 完全展开与模板 | Kernel 6 |
| 74 | 版本 6 模板代码 | Kernel 6 |
| 75 | 版本 6 switch 调用 | Kernel 6 |
| 76 | 版本 6 性能 | Kernel 6 |
| 77 | Amdahl's Law | Amdahl |
| 78 | Brent 定理公式 | Brent |
| 79 | Brent 定理指导意义 | Brent |
| 80 | 版本 7 代码 | Kernel 7 |
| 81 | `i += gridSize` 问题 | Kernel 7 |
| 82 | 版本 7 性能与 73GB/s | Kernel 7 |
| 83 | Performance Comparison 图 | 性能比较 |
| 84 | CUDA 性能优化小结 | 总结 |
| 85 | Questions | 结尾 |
