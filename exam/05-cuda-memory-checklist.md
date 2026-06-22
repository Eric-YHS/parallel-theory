# 05 CUDA 内存结构 - 期末复习清单

> 对应笔记：[`notes/05-cuda-memory.md`](../notes/05-cuda-memory.md)  
> 对应 PPT：`CUDA-4.pdf`，第 1-77 页。  
> 目标：把本讲可能以概念题、填空题、代码阅读题、优化判断题、访问模式分析题出现的内容压缩成考前 checklist。

---

## 1. 必须能口头解释的主线

- [ ] 本讲主题：CUDA 内存结构。
- [ ] 本讲提纲：线程组织与内存结构、CUDA 内存模型、全局内存、常量内存、只读/纹理内存、共享内存。
- [ ] CUDA 上周回顾：异构、SIMD/SPMD、大量超轻量级线程、高吞吐量。
- [ ] CUDA 函数修饰符：`__host__`、`__global__` kernel、`__device__`。
- [ ] CUDA 线程组织：grid 与 block。
- [ ] 本讲的核心判断原则：**内存选择取决于程序对数据的访问模式**。
- [ ] 逻辑数据组织与线程组织可以独立：二维矩阵不一定用二维指针，二维 grid/block 也不一定最高效。

---

## 2. 线程组织与矩阵相加

- [ ] 能写出二维矩阵相加的全局坐标：

```c
int x = blockDim.x * blockIdx.x + threadIdx.x;
int y = blockDim.y * blockIdx.y + threadIdx.y;
```

- [ ] 能解释二维 kernel 中 `C[y][x] = A[y][x] + B[y][x]` 的含义：每个线程负责一个位置。
- [ ] 能写出二维 `dim3` 配置：

```c
dim3 block(w, h, 1);
dim3 grid(divup(m, w), divup(n, h), 1);
```

- [ ] 知道二级指针二维数组的问题：需要 `int **A` 和 `int *A_data` 两套结构。
- [ ] 知道 GPU 端如果构造 `int **A`，还需要 kernel 初始化行指针：`A[tid] = &A_data[tid*m]`。
- [ ] 知道 `int **A` 只是访问方式，真实数据通常仍然是一维连续的。
- [ ] 知道 `A[y][x]` 会比 `A[y*m+x]` 增加内存访问次数。
- [ ] 能写出一维连续数组访问：

```c
C[y*m+x] = A[y*m+x] + B[y*m+x];
```

- [ ] 知道二维 block 的效率问题：block 中线程访问内存可能不连续，局部性差。
- [ ] 知道二维切分的边缘问题：`x`、`y` 两个方向都可能有余数，线程利用率低。
- [ ] 能写出一维 grid/block 版本矩阵相加：

```c
int tid = blockDim.x * blockIdx.x + threadIdx.x;
if (tid < n*m) {
    C[tid] = A[tid] + B[tid];
}
```

- [ ] 能说明它与 `vector_add(A, B, C, n*m)` 等价。
- [ ] 能解释：相同组织方式更直观，但效率不一定最优，效率由硬件结构决定。

---

## 3. 内存层次结构与局部性

- [ ] 时间局部性：数据在较短时间内很可能被重复访问。
- [ ] 空间局部性：临近位置很可能被访问。
- [ ] 多级内存层次结构目的：优化性能、降低延迟。
- [ ] 越靠上层：空间更小、速度更快、每字节价格更高。
- [ ] 越靠下层：空间更大、速度更慢、每字节价格更低。
- [ ] 可编程存储器：程序员能显式控制哪些数据放进去，如 shared memory。
- [ ] 不可编程存储器：程序员不能直接指定数据放入，如 L1、L2 cache。

---

## 4. CUDA 内存模型总览

- [ ] 每个线程私有：寄存器、本地内存。
- [ ] 每个线程块共享：共享内存。
- [ ] 所有线程可访问：全局内存、常量内存、纹理内存。
- [ ] 能填写变量修饰符表：

| 声明 | 存储器 | 作用域 | 生存周期 |
|---|---|---|---|
| `int var;` | 寄存器 | 线程 | 线程 |
| `int array_var[100];` | 寄存器/本地 | 线程 | 线程 |
| `__shared__ int shared_var;` | 共享 | 线程块 | 线程块 |
| `__device__ int global_var;` | 全局 | 全局 | 应用程序 |
| `__constant__ int constant_var;` | 常量 | 全局 | 应用程序 |

- [ ] 普通变量没有修饰符时通常放寄存器。
- [ ] 超过寄存器限制的变量会放入本地内存，效率显著下降。
- [ ] 无修饰符数组可能放寄存器，也可能放本地内存。

---

## 5. 本地内存 local memory

- [ ] 本地内存每个线程独立读写。
- [ ] 本地内存不是片上专用空间，物理上与全局内存在同一块存储区域。
- [ ] 计算能力 2.0 以上设备中，本地内存可经过 SM L1 和设备 L2 缓存。
- [ ] 可能进入本地内存的变量：编译时未知索引访问的本地数组。
- [ ] 可能进入本地内存的变量：可能占用大量寄存器空间的本地数组。
- [ ] 可能进入本地内存的变量：不满足寄存器限制的变量。
- [ ] 能识别 `array2[index]` 中 `index` 运行时未知，可能触发本地内存。
- [ ] 能识别 `array3[100]` 这类大数组可能触发本地内存。
- [ ] 能记住访问开销：寄存器/共享内存约 1，本地/全局内存可能约 200-800；缓存命中时较低。

---

## 6. 了解硬件差异

- [ ] 知道全局内存通过 L2 cache 或配置共享内存访问。
- [ ] 知道常量内存通过 L2 或常量缓存访问。
- [ ] 知道只读/纹理内存通过 L2 或只读缓存访问。
- [ ] 知道不同 GPU 架构参数和设计会变化。
- [ ] Fermi/Kepler：共享内存与 L1 cache 共用同一块存储区域。
- [ ] Maxwell/Pascal：共享内存使用独立缓存，只读/纹理缓存与 L1 cache 共用。
- [ ] 能写出查询设备属性的 API：

```c
cudaGetDeviceCount(&nDevices);
cudaGetDeviceProperties(&prop, i);
```

- [ ] 知道例子属性：`prop.sharedMemPerBlock`。

---

## 7. 全局内存：动态、静态与统一内存

### 7.1 动态/静态全局内存

- [ ] 动态全局内存管理 API：`cudaMalloc()`、`cudaMemcpy()`、`cudaFree()`。
- [ ] 静态全局内存声明：`__device__ int d_a[N];`。
- [ ] 静态全局变量主机到设备：`cudaMemcpyToSymbol(d_a, h_a, size)`。
- [ ] 静态全局变量设备到主机：`cudaMemcpyFromSymbol(h_a, d_a, size)`。
- [ ] 能类比 C 中 `int a[N]` 和 `int *a = malloc(...)`。
- [ ] 能区分动态版 kernel 传指针参数，静态版 kernel 直接访问 `d_a`。

### 7.2 unified memory

- [ ] unified memory 使用相同指针在 host 和 device 访问。
- [ ] 使用 `cudaMallocManaged(&data, N)` 分配托管内存。
- [ ] 底层系统自动在主机和设备之间传输数据。
- [ ] 需要 CUDA 6.0+ 与计算能力 3.0+。
- [ ] 优点：更容易将 C 代码移植到 CUDA。
- [ ] 优点：不需要显式控制主机/设备传输。
- [ ] 缺点：只是虚拟统一，GPU 内存仍独立于主机内存。
- [ ] 缺点：仍需 PCIe 或 NVLINK 传输。
- [ ] 缺点：需要页面调度与同步保证正确。
- [ ] 缺点：通常比显式控制内存效率更低。
- [ ] PPT 结论：课程中依然手动管理内存。

### 7.3 deep copy

- [ ] 含指针结构体不能只拷贝结构体本身。
- [ ] `struct dataElem { int prop_0; int prop_1; char* name; }` 需要为 `name` 指向数据单独分配/拷贝。
- [ ] 统一内存可通过自定义 `Managed` 类重载 `new/delete` 简化管理。
- [ ] PPT 个人习惯：结构体中用 `name_pos`、`name_len` 代替指针。
- [ ] 使用连续 `char* all_names` 可让 name 数据连续存放。
- [ ] 拷贝 index 版结构体数组时通常只需拷贝 `dataElem` 数组和 `all_names`。

---

## 8. 全局内存合并访问 coalesced access

- [ ] 全局内存是 DRAM。
- [ ] DRAM burst：访问一个位置时，会访问包含该位置的一段连续地址。
- [ ] 最有利模式：warp 内所有线程访问连续 global memory locations。
- [ ] 行优先/连续地址访问可形成合并访问。
- [ ] 列优先访问通常地址间隔为矩阵宽度，无法合并。
- [ ] 能用一句话回答：coalescing 关注的是同一 warp 内线程的全局内存地址是否连续。

---

## 9. 常量内存 constant memory

- [ ] 常量内存位于 GPU DRAM，与全局内存一样在片外。
- [ ] 每个 SM 有专用片上常量缓存。
- [ ] 常量缓存读取延迟比常量内存低得多。
- [ ] 变量用 `__constant__` 定义。
- [ ] 值用 `cudaMemcpyToSymbol()` 拷贝。
- [ ] 常量内存用于少量只读数据。
- [ ] 如果 warp 内线程访问不同地址，则常量内存访问串行化。
- [ ] 常量内存读取成本与 warp 中唯一地址数量线性相关。
- [ ] 最佳访问模式：基于 `blockIdx`，warp/block 内线程访问同一地址，广播访问。
- [ ] 最佳模式只需一次内存读取，其他线程命中缓存。
- [ ] 最差访问模式：基于 `threadIdx`，线程访问多个不同地址。
- [ ] 最差模式可能需要多次串行读取，如 PPT 中 16 次读取。
- [ ] 宏定义由预处理器文字替换，不占寄存器，存在于指令空间。
- [ ] 编译后不再改变的常数适合宏定义。
- [ ] 执行中可能被 host 设置、但 kernel 执行中不变的值适合常量内存。
- [ ] 卷积适合常量内存的原因：滤波器尺寸小，束内线程访问相同 filter 位置。

---

## 10. 只读内存 / 只读缓存

- [ ] 只读内存和纹理内存在 Kepler 中相互独立。
- [ ] Kepler 之后二者占用同一块 GPU DRAM 空间。
- [ ] 数据只读，不能在设备端代码中修改。
- [ ] 空间局部性好的读取更高效。
- [ ] 使用 `__ldg()` 强制通过只读数据缓存加载：

```c
int x = __ldg(&buffer[i]);
```

- [ ] 使用 `const int* __restrict__ buffer` 指示通过只读缓存访问。
- [ ] 常量缓存和只读缓存都是只读，但在 SM 上是相互独立的硬件。
- [ ] 常量缓存适合统一读取：warp 中每个线程访问相同地址。
- [ ] 只读缓存适合分散读取：warp 中每个线程访问不同地址。

---

## 11. 纹理内存 texture memory

### 11.1 特性与适用场景

- [ ] 纹理内存 Kepler 以后与只读内存共享物理空间。
- [ ] 每个 SM 有若干 texture fetch units。
- [ ] 支持高维纹理。
- [ ] 物理内存仍是一维连续。
- [ ] 缓存方式具有高维空间局部性。
- [ ] 为图形应用程序设计。
- [ ] 适合 warp 访问具有空间局部性的模式。
- [ ] 二维纹理例子：矩阵加法、二维热传导模拟。

### 11.2 绑定纹理

- [ ] 声明格式：

```c
texture<Datatype, Type, ReadMode> tex;
```

- [ ] 调用流程：分配内存 -> 绑定纹理 -> kernel -> 解除绑定 -> 释放内存。
- [ ] API：`cudaBindTexture()`、`cudaBindTexture2D()`、`cudaUnbindTexture()`。
- [ ] 一维读取函数：`tex1Dfetch(tex, i)`。
- [ ] 二维读取函数：`tex2D(tex, x, y)`。
- [ ] Datatype 包括 `char`、`short`、`int`、`long`、`longlong`、`float`、`double` 及向量类型如 `uchar4`、`float3`。
- [ ] Type 包括 1D、2D、3D、1DLayered、2DLayered、Cubemap、CubemapLayered。
- [ ] ReadMode 包括 `cudaReadModeElementType` 和 `cudaReadModeNormalizedFloat`。
- [ ] 二维绑定时最后一个参数是 pitch，不是分配空间大小。
- [ ] pitch 指明内存对齐方式，目的是避免存储体冲突。

### 11.3 无绑定纹理对象

- [ ] 无绑定纹理流程：分配内存、描述通道、描述纹理、创建对象、kernel、销毁对象、释放内存。
- [ ] 关键类型：`cudaResourceDesc`、`cudaTextureDesc`、`cudaTextureObject_t`。
- [ ] 创建：`cudaCreateTextureObject(&tex, &resDesc, &texDesc, NULL)`。
- [ ] 销毁：`cudaDestroyTextureObject(tex)`。

### 11.4 address mode 与 filter mode

- [ ] `cudaAddressModeClamp`：越界取边界值。
- [ ] `cudaAddressModeBorder`：越界取常数，PPT 中为 0。
- [ ] `cudaAddressModeWrap`：以 `n` 为周期重复。
- [ ] `cudaAddressModeMirror`：沿边界镜像，以 `2n-2` 为周期重复。
- [ ] `cudaFilterModeLinear`：相邻格点线性插值。
- [ ] `cudaFilterModePoint`：返回所处格点的值。
- [ ] 绑定纹理和非绑定纹理都可设置 address/filter mode。

---

## 12. 共享内存 shared memory

### 12.1 基本性质

- [ ] 共享内存是可编程缓存。
- [ ] 可显式控制载入和同步。
- [ ] 片上存储。
- [ ] 读写很快，PPT 给出带宽 `> 1 TB/s`。
- [ ] 基于线程块。
- [ ] 同一 block 内线程可共享部分数据。
- [ ] 不同 block 的线程无法用共享内存同步。
- [ ] 使用基本流程：全局数据切小块 -> block 所需数据载入 shared -> 计算 -> 写回 global。
- [ ] 主机视角：host memory -> GPU memory -> host memory。
- [ ] 设备视角：device memory -> registers -> device memory。
- [ ] 共享内存视角：shared memory -> registers -> shared memory。

### 12.2 stencil 一阶偏导

- [ ] 能写出六阶中心差分依赖：`x±h`、`x±2h`、`x±3h`。
- [ ] 计算一个 `f'(x)` 需要输入 `f(x)` 中以 `x` 为中心的 7 个数。
- [ ] 差分系数 `c` 用 `__constant__ float c[RADIUS+1];`。
- [ ] 朴素 stencil 每个线程读 `in[tid+i]` 和 `in[tid-i]`。
- [ ] `in` 是只读，理论上可用只读缓存，但不能消除大量重复读取。
- [ ] `out[tid]` 是导数输出，不可替代输入 `in`。
- [ ] 朴素版本每个 block 全局内存访问次数为 `BDIM*6`。
- [ ] 实际需要不同输入数据只有 `BDIM+6`。
- [ ] 解决方案：一次性把 global memory 读入 shared memory。

### 12.3 stencil 共享内存代码考点

- [ ] 共享内存大小：

```c
__shared__ float smem[BDIM+2*RADIUS];
```

- [ ] global index：

```c
int tid = blockIdx.x*blockDim.x + threadIdx.x;
```

- [ ] shared index：

```c
int sid = threadIdx.x + RADIUS;
```

- [ ] 每个线程加载主体：

```c
smem[sid] = in[tid];
```

- [ ] 前 `RADIUS` 个线程加载左右 halo：

```c
if (threadIdx.x < RADIUS) {
    smem[sid-RADIUS] = in[tid-RADIUS];
    smem[sid+BDIM] = in[tid+BDIM];
}
```

- [ ] 计算前必须同步：

```c
__syncthreads();
```

- [ ] 之后从 `smem[sid+i]` 和 `smem[sid-i]` 读取邻居。

### 12.4 矩阵乘法共享内存

- [ ] 矩阵乘法中同一全局内存元素会被 block 内多个线程重复使用。
- [ ] 解决方案：把 `M` tile 和 `N` tile 读入 shared memory。
- [ ] 每个 block 计算输出矩阵 `P` 的一个 tile。
- [ ] 分 phase 处理：每一阶段载入一对 tile，同步，乘加累积，再进入下一阶段。
- [ ] PPT 结论：`Width * Width` blocks 的 global memory traffic 潜在减少量为 `Width`。

### 12.5 共享内存分配

- [ ] 静态分配：

```c
__shared__ int smem[N];
```

- [ ] 动态分配：

```c
extern __shared__ int smem[];
kernel<<<grid, block, smem_size>>>(in);
```

- [ ] `smem_size` 是 kernel launch 第三个配置参数。
- [ ] `__shared__ int *ptr` 是共享变量“指针”，不是共享内存空间本身。

---

## 13. 共享内存 bank conflict

- [ ] 共享内存分为 32 个同样大小的 bank。
- [ ] 不同 bank 可同时访问。
- [ ] 并行访问：多个地址访问多个存储体。
- [ ] 串行访问：多个地址访问同一存储体。
- [ ] 广播访问：单一地址读取单一存储体。
- [ ] bank conflict：多个地址访问同一个 bank，导致串行化。
- [ ] 广播访问不引发 bank conflict。
- [ ] bank conflict 只发生在同一个 warp 的线程中。
- [ ] 32 个 bank 对应 32 个线程理解。
- [ ] 步长为 1：int/float 访问，无冲突。
- [ ] 步长为 2：double 访问，2-way conflict。
- [ ] 步长为 3：如 12 字节结构体，无冲突。

### 13.1 char 例子

- [ ] 原始代码：

```c
__shared__ char smem[BDIM];
smem[threadIdx.x] = some_value;
__syncthreads();
```

- [ ] PPT 判断：步长为 0.25，有 bank conflict。
- [ ] 解决方案 1：增加步长。

```c
__shared__ char smem[BDIM*4];
smem[threadIdx.x*4] = some_value;
__syncthreads();
```

- [ ] 解决方案 1 的代价：消耗共享内存增加。
- [ ] 解决方案 2：设 `BDIM=64`，重新映射 index。

```c
__shared__ char smem[BDIM];
smem[(threadIdx.x%16)*4+threadIdx.x/16] = some_value;
__syncthreads();
```

- [ ] PPT 注：当前 CUDA 引入 multicast，步长小于 1 时已经不存在存储体冲突。

---

## 14. 必须背熟的对比表

### 14.1 内存选择表

| 内存 | 位置 | 适合场景 | 最重要访问模式 |
|---|---|---|---|
| 全局内存 | GPU DRAM | 大规模输入输出数据 | warp 连续地址合并访问 |
| 常量内存 | DRAM + 常量缓存 | 少量只读数据 | warp 读同一地址，广播 |
| 只读内存 | 只读缓存 | 只读但访问分散的数据 | 每线程可读不同地址 |
| 纹理内存 | 纹理/只读缓存 | 二维/三维空间局部访问 | 临近坐标访问、可处理越界/插值 |
| 共享内存 | 片上，可编程 | block 内重复使用数据 | 显式载入、同步、避免 bank conflict |
| 本地内存 | 片外，逻辑线程私有 | 寄存器放不下或未知索引数组 | 慢，尽量避免 |
| 寄存器 | 片上，线程私有 | 普通标量变量 | 最快，数量有限 |

### 14.2 常量缓存 vs 只读缓存

| 项目 | 常量缓存 | 只读缓存 |
|---|---|---|
| 是否只读 | 是 | 是 |
| SM 上硬件 | 专用常量缓存 | 只读缓存 |
| 最佳模式 | warp 内同一地址 | warp 内不同地址也可 |
| 典型用途 | 小 filter、系数表 | 只读输入数组 |
| 错误用法 | `threadIdx` 导致多地址串行 | 不是只读却强行声明 |

### 14.3 静态/动态/统一内存

| 类型 | API/声明 | 特点 |
|---|---|---|
| 静态全局内存 | `__device__ int d_a[N]` | 符号拷贝 `cudaMemcpyToSymbol/FromSymbol` |
| 动态全局内存 | `cudaMalloc/cudaMemcpy/cudaFree` | 手动管理，课程主要使用 |
| 统一内存 | `cudaMallocManaged` | 编程简单，但只是虚拟统一，可能较慢 |

---

## 15. 代码阅读高频检查点

- [ ] 看到 `A[y][x]`，检查是否用了二级指针，是否有额外访问。
- [ ] 看到矩阵一维存储，能判断 `A[y*m+x]` 是否正确。
- [ ] 看到 `dim3 grid(divup(m,w), divup(n,h),1)`，能说明处理边界需要 `if (y<n && x<m)`。
- [ ] 看到 `int array[100]` 或 `array[index]`，想到可能进入 local memory。
- [ ] 看到 `__device__`，想到静态全局内存和 symbol copy。
- [ ] 看到 `cudaMallocManaged`，想到 unified memory 和 `cudaDeviceSynchronize()`。
- [ ] 看到结构体中 `char* name`，想到 deep copy。
- [ ] 看到 warp 连续读取 global memory，想到 coalescing。
- [ ] 看到 warp 中所有线程读同一个 `const_var[k]`，想到常量内存广播。
- [ ] 看到 warp 中线程读 `const_var[threadIdx.x]`，想到常量内存串行化。
- [ ] 看到 `__ldg(&buffer[i])`，想到只读缓存。
- [ ] 看到 `const __restrict__`，想到编译器可走只读缓存。
- [ ] 看到 `texture<float,2,...>`，想到二维空间局部性。
- [ ] 看到 `cudaBindTexture2D(..., pitch)`，提醒最后参数不是总 size。
- [ ] 看到 `extern __shared__`，想到 launch 第三个参数提供大小。
- [ ] 看到 shared memory tile 装载后没 `__syncthreads()`，想到 race/读未完成。
- [ ] 看到 shared memory 访问步长，判断 bank conflict。

---

## 16. 考前一页速记

```text
矩阵相加：二维逻辑可以一维内存；线程组织与数据组织独立。

CUDA 内存层级：
thread -> register/local
block  -> shared
all    -> global/constant/texture

local memory：线程私有但物理在 global 区域，慢。

global memory：大而慢；warp 连续访问 -> coalesced。

constant memory：少量只读；warp 同地址 -> 广播快；warp 多地址 -> 串行慢。

read-only memory：只读缓存；适合 warp 中不同地址的只读分散读取；`__ldg` / `const __restrict__`。

texture memory：只读，高维空间局部性；绑定/对象；address mode / filter mode；2D pitch 不是总大小。

shared memory：片上、可编程缓存；block 内共享；显式载入 + `__syncthreads()`；注意 bank conflict。

stencil：朴素 `BDIM*6` 次 global 读，实际只需 `BDIM+6` 个数据 -> shared memory + halo。

matmul：tile 到 shared memory，global traffic 潜在减少 Width。

最终原则：内存选择取决于访问模式。
```

---

## 17. 逐页自检

- [ ] 第 1-3 页：能说出本讲标题、回顾内容和课程提纲。
- [ ] 第 4-11 页：能完整解释矩阵相加从二维指针到一维数组，再到一维 grid/block 的优化逻辑。
- [ ] 第 12-20 页：能画出 CUDA 内存模型，填变量修饰符表，说明 local memory 和硬件差异。
- [ ] 第 21-32 页：能区分动态/静态全局内存、unified memory、deep copy、coalesced access。
- [ ] 第 33-40 页：能解释常量内存访问模式、常量内存 vs 宏定义、卷积适用场景。
- [ ] 第 41-55 页：能解释只读缓存、纹理内存、绑定/无绑定纹理、address/filter mode。
- [ ] 第 56-75 页：能解释 shared memory、stencil、矩阵乘法、分配方式、bank conflict 与消除方法。
- [ ] 第 76-77 页：能用一句话总结各类内存适用场景。
