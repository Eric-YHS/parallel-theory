# 05 CUDA 内存结构：GPU Programming with CUDA

> 来源：`CUDA-4.pdf`，GPU Programming with CUDA，主题为 **CUDA 内存结构**，任课教师王桢。
>
> 本笔记严格按 PPT 覆盖。页码采用 PPT 原页码，覆盖第 1-77 页。核心原则是：不把教材或网上资料扩展成额外范围，但会把 PPT 中代码、图示、表格背后的考点解释清楚。

## 1. PPT 定位

本讲是 CUDA 部分中专门讲 **线程组织与内存结构 / CUDA Memory Hierarchy** 的一讲。它不是单纯列举几种内存，而是围绕一个主线展开：

```text
线程如何组织  ->  数据如何组织  ->  不同内存空间如何被访问  ->  根据访问模式选择合适内存
```

PPT 的课程提纲反复出现，完整包括：

1. 线程组织与内存结构。
2. CUDA 内存模型。
3. 全局内存。
4. 常量内存。
5. 只读 / 纹理内存。
6. 共享内存。

上一讲回顾内容也要连起来：CUDA 架构具有异构、SIMD/SPMD、大量超轻量级线程、高吞吐量等特征；CUDA 编程结构包括 `__host__`、`__global__` kernel、`__device__`，以及 grid 和 block；例子是向量相加。

---

## 2. 线程组织与内存结构：矩阵相加例子

### 2.1 从一维 grid/block 扩展到二维

二维矩阵相加的最直观做法，是把一维的 grid 和 block 扩展成二维：

```c
int x = blockDim.x * blockIdx.x + threadIdx.x;
int y = blockDim.y * blockIdx.y + threadIdx.y;
C[y][x] = A[y][x] + B[y][x];
```

对应 kernel 形态为：

```c
__global__ void matrix_add(int **A, int **B, int **C, int n, int m){
    int x = blockDim.x * blockIdx.x + threadIdx.x;
    int y = blockDim.y * blockIdx.y + threadIdx.y;
    if (y<n && x<m ){
        C[y][x] = A[y][x] + B[y][x];
    }
}

dim3 block(w, h, 1);
dim3 grid(divup(m, w), divup(n, h), 1);
matrix_add<<< grid, block >>>(A, B, C, n, m);
```

这里每个线程负责矩阵中的一个位置，`x`、`y` 分别是线程在全局矩阵中的列坐标和行坐标。

### 2.2 二级指针创建二维数组的问题

如果直接使用 `int **A` 这种形式，需要创建二级指针结构。

CPU 端可以这样构造：

```c
int *A_data = new int[n*m];
int **A = new int*[n];
for (int i=0; i<n; ++i)
    A[i] = &A_data[i*m];
```

GPU 端也要额外初始化行指针：

```c
__global__ void init_matrix(int **A, int *A_data, int n, int m){
    int tid = blockDim.x * blockIdx.x + threadIdx.x;
    if (tid<n){
        A[tid] = &A_data[tid*m];
    }
}

int *A_data, **A;
cudaMalloc((void*)&A_data, sizeof(int)*n*m);
cudaMalloc((void*)&A, sizeof(int*)*n);
```

问题的本质是：真正的数据本来就是一维连续的 `A_data`，`int **A` 只是多提供了一层二维访问方式，`A[y][x]` 会增加内存访问次数。

### 2.3 用一维数组存放矩阵

更好的方式是直接用一维数组存放矩阵，用 `y*m+x` 访问元素：

```c
__global__ void matrix_add(int *A, int *B, int *C, int n, int m){
    int x = blockDim.x * blockIdx.x + threadIdx.x;
    int y = blockDim.y * blockIdx.y + threadIdx.y;
    if (y<n && x<m ){
        C[y*m+x] = A[y*m+x] + B[y*m+x];
    }
}

dim3 block(w, h, 1);
dim3 grid(divup(m, w), divup(n, h), 1);
matrix_add<<< grid, block >>>(A, B, C , n , m);
```

这一步的考点是：二维逻辑结构不要求内存中也必须以二级指针存在。二维矩阵常常仍然以一维连续数组存储。

### 2.4 二维 block 仍可能导致内存访问不连续

二维 grid/block 直观，但可能带来两个效率问题：

1. 一个 block 中线程访问的内存空间可能不连续，导致内存访问局部性差。
2. 在 `x`、`y` 两个维度上都可能出现余数，边缘 block 中有线程越界不用，线程利用率低。

因此，矩阵相加这种本质上逐元素独立的操作，可以直接退化为一维 vector add：

```c
__global__ void matrix_add(int *A, int *B, int *C, int n, int m){
    int tid = blockDim.x * blockIdx.x + threadIdx.x;
    if ( tid<n*m ){
        C[tid] = A[tid] + B[tid];
    }
}

matrix_add<<< divup(n*m, block_size), block_size >>>(A, B, C);
```

它与 `vector_add(A, B, C, n*m)` 等价。

### 2.5 线程组织方式与数据组织方式可以独立

PPT 明确强调：

- 线程组织方式和内存中数据的组织方式可以互相独立。
- 二维 grid/block 也可以用于一维数据，反之亦然。
- 相同的组织方式在编程中更直观，但效率不一定最优。
- 效率最终由硬件结构决定。

复习时要避免把“逻辑上的二维矩阵”和“内存中二维指针结构”混为一谈。

---

## 3. 内存层次结构与 CUDA 内存模型

### 3.1 局部性原则

应用程序往往遵循局部性原则：访问数据/代码的模式并不是完全任意的。

- **时间局部性**：某个数据在较短时间内很可能被重复访问。
- **空间局部性**：某个位置附近的数据很可能也被访问。

多级内存层次结构的目的：

- 优化性能。
- 降低访问延迟。
- 在容量、速度、每字节价格之间折中。

典型层次从上到下为：

```text
register / L1 cache / L2 cache / main memory / local secondary storage
```

越靠上：空间更小、速度更快、每字节价格更高。越靠下：空间更大、速度更慢、每字节价格更低。

PPT 还强调一个分类：

- 可编程的存储器：程序员可以显式控制哪些数据放进去。
- 不可编程的存储器：如 L1、L2 cache，程序员通常不能直接指定具体数据放入。

### 3.2 CUDA 内存模型总览

CUDA 中不同作用范围对应不同内存空间：

| 对象范围 | 内存空间 |
|---|---|
| 每个线程 | 寄存器、本地内存 |
| 每个线程块 | 共享内存 |
| 所有线程 | 全局内存、常量内存、纹理内存 |

直观理解：

- **register**：每个线程私有，最快。
- **local memory**：每个线程私有，但物理上在全局内存区域，慢。
- **shared memory**：一个 block 内共享，片上，快，可编程。
- **global memory**：所有线程可访问，GPU DRAM，慢。
- **constant memory**：所有线程可读，适合广播式读取。
- **read-only / texture memory**：只读，适合有空间局部性的读取。

### 3.3 CUDA 变量与类型修饰符

变量声明、存储器、作用域、生存周期：

| 变量声明 | 存储器 | 作用域 | 生存周期 |
|---|---|---|---|
| `int var;` | 寄存器 | 线程 | 线程 |
| `int array_var[100];` | 寄存器 / 本地 | 线程 | 线程 |
| `__shared__ int shared_var;` | 共享内存 | 线程块 | 线程块 |
| `__device__ int global_var;` | 全局内存 | 全局 | 应用程序 |
| `__constant__ int constant_var;` | 常量内存 | 全局 | 应用程序 |

重要细节：

- 没有修饰符的普通变量一般放在寄存器。
- 如果超过寄存器限制，会被放到本地内存，程序效率会显著下降。
- 没有修饰符的数组可能在寄存器，也可能在本地内存。

存储位置与访问开销：

| 变量声明 | 存储器 | 片上 / 片外 | 缓存 | 访问开销 |
|---|---|---|---|---|
| `int var;` | 寄存器 | 片上 | NA | 1 |
| `int array_var[100];` | 本地 | 片外 | 是，计算能力 2.0 设备上缓存 | L1 命中约 1；否则约 200-800 |
| `__shared__ int shared_var;` | 共享 | 片上 | NA | 约 1 |
| `__device__ int global_var;` | 全局 | 片外 | 是，计算能力 2.0 设备上缓存 | 约 200-800 |
| `__constant__ int constant_var;` | 常量 | 片外 | 是 | 缓存命中约 1 |

### 3.4 本地内存 local memory

本地内存的特点：

- 每个线程独立读写。
- 并非物理上独立存在。
- 它与全局内存在同一块存储区域。
- 计算能力 2.0 以上的 GPU 中，本地内存数据可存储在 SM 的一级缓存以及设备的二级缓存中。

可能被放到本地内存的变量：

1. 编译时使用未知索引引用的本地数组。
2. 可能占用大量寄存器空间的本地数组。
3. 不满足寄存器限制的变量。

PPT 代码例子：

```c
__global__ void local_memory(int *input)
{
    int a;
    int b;
    int index;
    int array1[4];
    int array2[4];
    int array3[100];
    index = input[threadIdx.x];
    a = array1[0];
    b = array2[index];
}
```

其中 `array2[index]` 的索引在编译时未知，`array3[100]` 可能太大，这些都可能触发本地内存。

### 3.5 GPU DRAM 访问路径

PPT 给出三类 GPU DRAM 访问模式：

- 全局内存：通过二级缓存或配置共享内存访问。
- 常量内存：通过二级缓存或线程块的常量缓存访问，Kepler 以后的设备支持相关缓存路径。
- 只读 / 纹理内存：通过二级缓存或线程块的只读缓存访问，Kepler 以后的设备支持。

### 3.6 了解你的硬件

不同 GPU 系列的参数与设计可能变化。PPT 给出例子：

- Fermi 与 Kepler 中，共享内存与一级缓存共用同一块存储区域。
- Maxwell 与 Pascal 中，共享内存使用独立缓存，而只读 / 纹理缓存与一级缓存共用同一块存储区域。

应使用 `cudaGetDeviceProperties` 查询硬件属性，例如 `prop.sharedMemPerBlock`：

```c
int nDevices;
cudaGetDeviceCount(&nDevices);
for (int i = 0; i < nDevices; i++) {
    cudaDeviceProp prop;
    cudaGetDeviceProperties(&prop, i);
    printf(" Device Number: %d\n", i);
    ...
}
```

考试中如果问“为什么同一优化在不同 GPU 上效果不同”，答案应指向硬件缓存/共享内存组织差异。

---

## 4. 全局内存 global memory

### 4.1 动态全局内存与静态全局内存

动态全局内存管理使用：

- `cudaMalloc()`。
- `cudaMemcpy()`。
- `cudaFree()`。

静态全局内存使用：

- `__device__` 修饰符声明。
- `cudaMemcpyToSymbol()` 和 `cudaMemcpyFromSymbol()` 在主机端与设备端之间拷贝。

静态全局内存例子：

```c
#define N 1024
__device__ int d_a[N];

__global__ void kernel(){
    int tid = ...
    d_a[tid] ...
}

int main(){
    int size = sizeof(int)*N;
    int *h_a = (int*)malloc(size);
    init_data(h_a);
    cudaMemcpyToSymbol(d_a, h_a, size);
    kernel<<<...>>>();
    cudaMemcpyFromSymbol(h_a, d_a, size);
    free(h_a);
}
```

动态全局内存例子：

```c
int *h_a = (int*)malloc(size);
init_data(h_a);
int *d_a;
cudaMalloc((void*)&d_a, size);
cudaMemcpy(d_a, h_a, size, cudaMemcpyHostToDevice);
kernel<<<...>>>(d_a);
cudaMemcpy(h_a, d_a, size, cudaMemcpyDeviceToHost);
cudaFree(d_a);
free(h_a);
```

它们与 C 中静态数组和动态数组关系类似：

```c
int a[N];
int *a = (int*)malloc(sizeof(int)*N);
```

### 4.2 统一内存寻址 unified memory

统一内存寻址的目标：使用相同的内存地址或指针在主机和设备上访问。

PPT 对 unified memory 的描述：

- 统一内存中创建托管内存池。
- 底层系统在统一内存空间中自动在主机和设备之间传输数据。
- 简化程序员视角中的内存管理。
- 需要 CUDA 6.0+ 与计算能力 3.0+，即 Kepler 及以上架构。

来自 NVIDIA 的例子：

```c
// C 源码
void sortfile(FILE* fp, int N){
    char* data;
    data = (char*)malloc(N);
    fread(data, 1, N, fp);
    qsort(data, N, 1, compare);
    use_data(data);
    free(data);
}

// CUDA 源码
void sortfile(FILE* fp, int N){
    char* data;
    cudaMallocManaged(&data, N);
    fread(data, 1, N, fp);
    qsort<<<...>>>(data, N, 1, compare);
    cudaDeviceSynchronize();
    use_data(data);
    cudaFree(data);
}
```

统一内存的优点：

- 更容易将 C 代码移植到 CUDA。
- 更方便数据管理。
- 不需要显式控制主机与设备之间的数据传输。
- 与操作系统管理虚拟内存的方式相似。

统一内存的缺点：

- 内存只是“虚拟统一”。GPU 上内存依然独立于主机内存外。
- 仍然需要通过 PCIe 或 NVLINK 传输数据。
- 需要适当的页面调度和同步，才能保证内存中数据正确。
- 与显式控制内存相比，效率往往更低。

PPT 的明确结论：课程中依然手动管理内存。

### 4.3 深度拷贝 deep copy

复杂数据结构需要多次拷贝。PPT 用结构体说明：

```c
struct dataELem {
    int prop_0;
    int prop_1;
    char* name;
}
```

这种结构体里含指针 `name`，不能只拷贝结构体本身，因为指针指向的数组数据也要拷贝。PPT 总结为：需要两次拷贝，一次拷贝结构体成员变量，一次拷贝数组 `name`，并且还需要动态分配内存。

统一内存可以通过管理类简化：

```c
class Managed {
public:
    void *operator new(size_t len) {
        void *ptr;
        cudaMallocManaged(&ptr, len);
        cudaDeviceSynchronize();
        return ptr;
    }
    void operator delete(void *ptr) {
        cudaDeviceSynchronize();
        cudaFree(ptr);
    }
};
```

PPT 还给出一种个人习惯：结构体中不使用指针，而使用 index 表明数据位置。

```c
struct dataElem{
    int prop_0;
    int prop_1;
    int name_pos, name_len;
}
char* all_names;
```

这样传输一个 `dataElem` 数组时只需：

1. 拷贝 `dataElem` 数组。
2. 拷贝连续的 `all_names` 数据。

优点是 `name` 数据在内存空间中连续。相反，如果使用统一内存管理多个内存对象，它们不一定连续，可能需要多次传输。

### 4.4 合并访问 coalesced access

全局内存是 DRAM。PPT 给出 DRAM burst 的概念：每次访问一个 DRAM 位置时，会访问包含请求位置的一段连续地址。

最有利的访问模式：一个 warp 中所有线程访问连续的全局内存地址。

PPT 的图示强调：

- 当束内线程 `k` 和矩阵宽度 `Width` 对应，使线程访问同一行中的相邻元素时，访问可以合并。
- 如果按列优先访问，线程之间访问地址相隔 `Width`，就无法合并。

复习口径：

```text
warp 内线程访问连续 global memory -> coalesced -> 高效
warp 内线程跨列/大步长访问 global memory -> non-coalesced -> 低效
```

---

## 5. 常量内存 constant memory

### 5.1 常量内存的基本性质

常量内存：

- 存储在 GPU DRAM 中，与全局内存一样在片外。
- 每个 SM 上有专用的片上常量缓存。
- 从常量缓存读取的延迟比从常量内存读取低得多。
- 在运行时设置。

使用方式：

- 使用 `__constant__` 修饰词定义变量。
- 使用 `cudaMemcpyToSymbol()` 拷贝值，与静态全局变量一致。
- 适用于少量只读数据。

访问行为：

- 如果线程束中线程访问不同地址，则访问需要串行。
- 常量内存读取成本与线程束中线程读取的唯一地址数量呈线性关系。

### 5.2 常量内存访问模式举例

例 1：基于 `blockIdx` 访问。

```c
__constant__ int const_var[16];
__global__ void kernel(){
    int i = blockIdx.x;
    int value = const_var[i%16];
}
```

例 2：基于 `threadIdx` 访问。

```c
__constant__ int const_var[16];
__global__ void kernel(){
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    int value = const_var[i%16];
}
```

哪种更有效率？PPT 给出结论：

- 最佳访问模式：基于 `blockIdx`，所有线程访问同一内存位置，即广播访问。
  - 无串行访问。
  - 只需要一次内存读取。
  - 线程块中其他线程所需数据也会命中缓存。
- 最差访问模式：基于 `threadIdx`，线程访问多个不同内存位置。
  - 需要串行访问。
  - 可能需要 16 次内存读取。
  - 线程块中其他线程所需数据可能不会命中缓存。

### 5.3 常量内存 vs 宏定义

宏定义由预处理器做文字替换：

- 不占用寄存器。
- 存在于指令空间中。

何时使用宏定义或常量内存：

- 宏定义适合编译后不再修改的值，因为这些值成为应用程序的一部分。
- 常量内存适合执行中可能更改的值，但在 GPU 代码执行过程中保持不变。

### 5.4 常量内存适用场景：卷积

PPT 用卷积说明常量内存适用场景：

- 滤波器尺寸小。
- 束内线程访问相同位置。
- 卷积核 / filter 在一次 kernel 执行中只读且不变。

图示中每个输出元素使用相同的小滤波器窗口，warp 内多个线程会反复读取同一个 filter 系数，因此将 filter 放到常量内存可以利用广播访问和常量缓存。

---

## 6. 只读内存与纹理内存

### 6.1 只读内存与纹理内存的关系

PPT 给出架构关系：

- Kepler 架构中，只读内存与纹理内存相互独立。
- 此后架构中，它们占用同一块内存空间，即 GPU DRAM。

共同特点：

- 数据均为只读。
- 不能在设备端代码中修改。
- 满足空间局部性的读取更有效率，来源是图形学代码访问纹理的特性。

使用方式：

- 通过绑定到底层内存的纹理引用读取。
- 通过修饰词指示编译器使用只读内存。

### 6.2 只读缓存：`__ldg()`

`__ldg()` 用于代替标准指针解引用，并强制通过只读数据缓存加载：

```c
__global__ void kernel(int *buffer) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    int x = __ldg(&buffer[i]);
}

int main() {
    int *buffer;
    cudaMalloc(&buffer, sizeof(int)*N);
    kernel <<<grid, block >>>(buffer);
    cudaFree(buffer);
}
```

### 6.3 只读缓存：`const __restrict__`

也可以使用全局内存的限定指针：

```c
__global__ void kernel(const int* __restrict__ buffer){
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    int x = buffer[i];
}

int main() {
    int *buffer;
    cudaMalloc(&buffer, sizeof(int)*N);
    kernel <<<grid, block >>>(buffer);
    cudaFree(buffer);
}
```

`const __restrict__` 表明数据应该通过只读缓存被访问。

### 6.4 常量缓存 vs 只读缓存

相同点：

- 常量缓存和只读缓存都是只读。
- 二者在 SM 上是相互独立的硬件。

差异：

| 缓存 | 更适合的访问模式 |
|---|---|
| 常量缓存 | 统一读取：线程束中每个线程访问相同地址 |
| 只读缓存 | 分散读取：线程束中每个线程访问不同地址 |

简化记忆：

```text
同一个地址 -> 常量缓存
不同但只读、具局部性 -> 只读缓存
```

### 6.5 纹理内存特性

纹理内存：

- Kepler 以后与只读内存共享物理空间。
- 每个 SM 具有数个 texture fetch units。
- 支持高维纹理。
- 物理内存仍是一维连续的。
- 缓存数据方式具有高维空间局部性。
- 最初为图形应用程序设计。

适合的计算模型：线程束访问内存的模式具有空间局部性。例如：

- 矩阵加法。
- 二维热传导模拟。

### 6.6 绑定纹理内存使用

声明全局纹理引用：

```c
texture<Datatype, Type, ReadMode> tex;
```

调用过程：

```text
分配内存空间 -> 绑定纹理 -> 核函数调用 -> 解除绑定 -> 释放内存
```

相关 API：

- `cudaBindTexture()`。
- `cudaBindTexture2D()`。
- `cudaUnbindTexture()`。

与全局内存对比：

```text
全局内存：分配内存空间 -> 核函数调用 -> 释放内存
纹理内存：分配 -> 绑定 -> kernel -> 解除绑定 -> 释放
```

PPT 用 CPU 二维数组作类比：`int **A` 为 `int *A_data` 提供二维引用；纹理绑定也可以理解为给底层线性内存提供纹理访问方式。

### 6.7 一维纹理使用例子

```c
#define N 1024
texture<float, 1, cudaReadModeElementType> tex;

__global__ void kernel() {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    float x = tex1Dfetch(tex, i);
}

int main() {
    float *buffer;
    cudaMalloc(&buffer, N*sizeof(float));
    cudaBindTexture(0, tex, buffer, N*sizeof(float));
    kernel <<<grid, block >>>();
    cudaUnbindTexture(tex);
    cudaFree(buffer);
}
```

`Datatype` 可选：

- `char`、`short`、`int`、`long`、`longlong`。
- `float`、`double`。
- 以及向量形式，如 `uchar4`、`float3` 等。

`Type` 可选：

- `cudaTextureType1D`。
- `cudaTextureType2D`。
- `cudaTextureType3D`。
- `cudaTextureType1DLayered`。
- `cudaTextureType2DLayered`。
- `cudaTextureTypeCubemap`。
- `cudaTextureTypeCubemapLayered`。

`ReadMode` 可选：

- `cudaReadModeElementType`。
- `cudaReadModeNormalizedFloat`。

### 6.8 二维纹理使用例子与 pitch

```c
texture<float, 2, cudaReadModeElementType> tex;

__global__ void kernel() {
    int x = blockIdx.x * blockDim.x + threadIdx.x;
    int y = blockIdx.y * blockDim.y + threadIdx.y;
    float v = tex2D(tex, x, y);
}

int main() {
    float *buffer;
    cudaMalloc(&buffer, W*H*sizeof(float));
    cudaChannelFormatDesc desc = cudaCreateChannelDesc<float>();
    cudaBindTexture2D(0, tex, buffer,
                      desc, w, h,
                      w*sizeof(float));
    kernel <<<grid, block >>>();
    cudaUnbindTexture(tex);
    cudaFree(buffer);
}
```

注意：`cudaBindTexture2D` 最后一个参数是 **pitch**，不是分配空间大小。

PPT 对 pitch 的解释：

- pitch 指明内存对齐方式。
- 目的是避免存储体冲突。

### 6.9 无绑定纹理 texture object

使用无绑定纹理的流程：

1. 分配内存。
2. 描述通道信息。
3. 描述纹理信息。
4. 创建纹理对象。
5. 核函数调用。
6. 销毁纹理对象。
7. 释放内存。

PPT 代码：

```c
float *buffer;
cudaMalloc(&buffer, N*sizeof(float));

cudaResourceDesc resDesc;
memset(&resDesc, 0, sizeof(resDesc));
resDesc.resType = cudaResourceTypeLinear;
resDesc.res.linear.devPtr = buffer;
resDesc.res.linear.desc.f = cudaChannelFormatKindFloat;
resDesc.res.linear.desc.x = 32;
resDesc.res.linear.sizeInBytes = N*sizeof(float);

cudaTextureDesc texDesc;
memset(&texDesc, 0, sizeof(texDesc));
texDesc.readMode = cudaReadModeElementType;

cudaTextureObject_t tex;
cudaCreateTextureObject(&tex, &resDesc, &texDesc, NULL);
kernel <<<grid, block >>>(tex);
cudaDestroyTextureObject(tex);
cudaFree(buffer);
```

### 6.10 address mode 与 filter mode

**address mode** 指明坐标越界时如何处理：

| 模式 | 含义 |
|---|---|
| `cudaAddressModeClamp` | 越界时等于对应边界上的值；`tex[k]=tex[0]` if `k<0`，`tex[k]=tex[n-1]` if `k>=n` |
| `cudaAddressModeBorder` | 越界时值为常数；`tex[k]=0` if `k<0` or `k>=n` |
| `cudaAddressModeWrap` | 以 `n` 为周期重复；`tex[k]=tex[k%n]` if `k<0` or `k>=n` |
| `cudaAddressModeMirror` | 沿边界镜像，以 `2n-2` 为周期重复；`tex[l]=tex[k]` if `(l+k)%(2n-2)==0` |

**filter mode** 指明插值方式：

| 模式 | 含义 |
|---|---|
| `cudaFilterModeLinear` | 返回相邻格点的线性插值 |
| `cudaFilterModePoint` | 返回所处格点的值 |

指定方式包括绑定纹理和非绑定纹理两类。PPT 代码片段：

```c
cudaTextureObject_t tex;
cudaCreateTextureObject(&tex, &resDesc, &texDesc, NULL);
tex.addressMode = cudaAddressModeClamp;
tex.filterMode = cudaFilterModeLinear;
```

```c
texture<float, 1, cudaReadModeElementType> tex;
tex.addressMode = cudaAddressModeClamp;
tex.filterMode = cudaFilterModeLinear;
```

---

## 7. 共享内存 shared memory

### 7.1 共享内存是可编程缓存

共享内存的定位：可编程的缓存。

特点：

- 可以显式控制数据载入。
- 可以显式同步数据。
- 片上存储。
- 读写速度非常快，PPT 给出带宽 `> 1 TB/s`。
- 基于线程块。
- 允许同一个线程块中的线程共享部分数据。
- 无法同步不同线程块中的线程。

### 7.2 基于线程块的共享内存读写模型

线程块通常只需要全局数据的一部分。共享内存使用流程：

```text
1. 将全局数据切分成小块。
2. 在核函数中将线程块所需的一个小块数据载入共享内存。
3. 运行核函数进行计算。
4. 核函数结束前将数据拷贝至全局内存。
```

PPT 还从三种视角解释“传输 -> 执行 -> 传输”：

| 视角 | 传输 | 执行 | 再传输 |
|---|---|---|---|
| 主机视角 | 主机内存 -> 显存 | kernel | 显存 -> 主机内存 |
| 设备视角 | 设备内存 -> 寄存器 | 指令 | 寄存器 -> 设备内存 |
| 程序块/共享内存视角 | 共享内存 -> 寄存器 | 指令 | 寄存器 -> 共享内存 |

### 7.3 估计一阶偏导：六阶中心差分公式

PPT 给出六阶中心差分公式：

```math
f'(x) \approx c_0(f(x+3h)-f(x-3h)) + c_1(f(x+2h)-f(x-2h)) + c_2(f(x+h)-f(x-h))
```

计算输出 `f'(x)` 所需数据，是输入 `f(x)` 中以 `x` 为中心的 7 个数。

朴素版本代码：

```c
#define RADIUS 3
__constant__ float c[RADIUS+1];

__global__ void stencil(float *in, float *out){
    int tid = blockIdx.x*blockDim.x + threadIdx.x;

    float tmp = 0.0f;
    for(int i = 1; i <=RADIUS; ++i){
        tmp += c[i]*(in[tid+i]-in[tid-i]);
    }
    out[tid] = tmp;
}
```

这里 `c` 用常量内存，因为差分系数小、只读、对许多线程重复使用。

PPT 提出两个思考问题：

- 是否能使用只读内存？输入 `in` 只读，理论上可以通过只读缓存加载；但只读缓存不能完全消除相邻线程之间的大量重复 global memory 读取。
- 是否能使用 `out[tid]`？`out[tid]` 是导数输出，不是原始输入 `f(x)`，不能替代 `in[tid±i]`。

### 7.4 stencil 中重复全局内存访问问题

朴素 stencil 的问题：大量重复全局内存访问。

对于一个大小为 `BDIM` 的 block：

- 每个线程读取 `6` 个邻居输入。
- 全局内存访问次数为 `BDIM*6`。
- 实际所需不同输入数据个数只有 `BDIM+6`。

原因是相邻线程的 7 点窗口高度重叠。

解决方案：一次性将全局内存读入共享内存。

### 7.5 stencil 共享内存版本

```c
__global__ void stencil(float *in, float *out){
    __shared__ float smem[BDIM+2*RADIUS];

    // thread index to global memory
    int tid = blockIdx.x*blockDim.x + threadIdx.x;

    // index to shared memory
    int sid = threadIdx.x + RADIUS;

    // copy to shared memory
    smem[sid] = in[tid];
    if (threadIdx.x < RADIUS) {
        smem[sid-RADIUS] = in[tid-RADIUS];
        smem[sid+BDIM] = in[tid+BDIM];
    }

    __syncthreads();

    float tmp = 0.0f;
    for(int i = 1; i <=RADIUS; ++i){
        tmp += c[i]*(smem[sid+i]-smem[sid-i]);
    }
    out[tid] = tmp;
}
```

关键点：

- `smem` 大小为 `BDIM + 2*RADIUS`，包含中间主体与左右 halo。
- `sid = threadIdx.x + RADIUS`，使主体数据在共享内存中整体右移，前面留出左 halo。
- 所有线程先加载自己的主体元素。
- `threadIdx.x < RADIUS` 的少数线程额外加载左、右 halo。
- `__syncthreads()` 必须在计算前调用，保证共享内存数据全部载入。
- 之后每个线程从 `smem` 而不是 global memory 中读取邻居。

### 7.6 矩阵乘法中的共享内存

矩阵乘法同样存在大量重复全局内存访问。

PPT 给出的解决方案：一次性将全局内存读入共享内存。

图示说明：

- 每个 block 计算输出矩阵 `P` 的一个 tile。
- 计算某个 `P` tile 需要分阶段读取 `M` 的一块和 `N` 的一块。
- 每个 phase 中，线程协作把 `M` tile 和 `N` tile 读入共享内存。
- 同步后在共享内存中做乘加。
- 多个 phase 累加完成后写回 `P`。

PPT 结论：对于 `Width * Width` 的 blocks，潜在的 global memory traffic reduction 是 `Width`。

考试中常见问法可能是：为什么矩阵乘法适合共享内存？答案是同一块 `M` / `N` 数据会被 block 内多个线程反复使用，先读入 shared memory 可以把多次慢速 global memory 访问变成快速 shared memory 访问。

### 7.7 共享内存分配方式

静态分配：编译时指定大小，可以用常数或宏定义。

```c
__global__ void kernel(int *in){
    __shared__ int smem[N];
    ...
}
```

动态分配：运行时通过执行配置指定大小。

```c
__global__ void kernel(int *in){
    extern __shared__ int smem[];
    ...
}

kernel<<<grid, block, smem_size>>>(in);
```

注意：

```c
__shared__ int *ptr;
```

这是一个共享变量，即共享内存中的“指针变量”，不是分配了一片共享内存空间本身。

### 7.8 存储体 bank 与访问模式

共享内存被分为 32 个同样大小的存储体 bank。PPT 图示为了简化有时画成 16 个 bank，但规则按 32 个 bank 与 32 个线程理解。

访问模式：

| 访问模式 | 含义 |
|---|---|
| 并行访问 | 多个地址访问多个不同存储体 |
| 串行访问 | 多个地址访问同一个存储体 |
| 广播访问 | 单一地址读取单一存储体 |

存储体冲突 bank conflict：

- 多个地址访问同一个存储体时发生，需要串行。
- 广播访问不引发存储体冲突。
- 只发生在同一个线程束 warp 的线程中。

PPT 强调 32 个存储体与 32 个线程之间的关系。

### 7.9 规则访问下的存储体冲突

PPT 给出的规则访问例子：

- 步长为 1：访问整型或单精度浮点数，无冲突。
- 步长为 2：访问双精度浮点数，产生 2-way conflict。
- 步长为 3：例如 12 字节结构体，无冲突。

这里的核心是：不同线程访问的地址映射到 bank 的方式取决于访问步长。

### 7.10 消除存储体冲突：char 数组例子

原始代码：

```c
__shared__ char smem[BDIM];
smem[threadIdx.x] = some_value;
__syncthreads();
```

PPT 判断：步长为 `0.25`，有存储体冲突。原因是一个 `char` 只有 1 字节，而共享内存 bank 的基本粒度按 4 字节理解，多个相邻 `char` 可能落入同一个 bank。

一种解决方案是增大步长：

```c
__shared__ char smem[BDIM*4];
smem[threadIdx.x*4] = some_value;
__syncthreads();
```

这样可把步长增加到 1，减少冲突；代价是消耗更多共享内存。

进一步方案设 `BDIM=64`：

```c
__shared__ char smem[BDIM];
smem[(threadIdx.x%16)*4+threadIdx.x/16]
    = some_value;
__syncthreads();
```

PPT 注明：当前 CUDA 引入了 multicast，步长小于 1 的时候已经不存在存储体冲突。

复习时要同时记住旧规则和 PPT 最后补充：早期按 bank conflict 理解，当前 CUDA 的 multicast 可能使 stride < 1 不再冲突。

---

## 8. 期末复习总表：按访问模式选择内存

PPT 小结可以整理成下表：

| 内存 | 位置/缓存 | 典型用途 | 关键访问模式 |
|---|---|---|---|
| 全局内存 | GPU DRAM，二级缓存 | 大规模数据，动态/静态全局数组，统一内存也最终依赖它 | warp 内连续访问时合并访问最有效 |
| 常量内存 | GPU DRAM + 片上常量缓存 | 少量只读数据，如卷积滤波器、差分系数 | warp 内线程访问同一地址，广播读取 |
| 只读内存 | 片上只读缓存 | 只读但线程访问地址分散的数据 | 分散读取比常量缓存更适合 |
| 纹理内存 | 片上缓存，高维空间局部性 | 二维/三维空间局部访问，如图像、网格、二维热传导 | 临近位置访问、越界/插值模式有用 |
| 共享内存 | 片上，可编程 | block 内重复使用的数据 tile / halo | 显式载入、`__syncthreads()`、避免 bank conflict |

最终选择原则：取决于程序对数据的访问模式。

---

## 9. 容易漏掉的细节

1. 二维矩阵逻辑不意味着必须用 `int **`。用一维连续数组通常更简单也更高效。
2. 二维 grid/block 与一维内存组织可以互相独立，直观写法不一定最高效。
3. 本地内存不是“片上本地”，物理上与全局内存同区域，只是每线程私有。
4. 无修饰符的数组可能落入本地内存，尤其是索引编译时未知或数组太大时。
5. `__device__` 静态全局变量用 `cudaMemcpyToSymbol/FromSymbol`，动态全局内存用 `cudaMalloc/cudaMemcpy/cudaFree`。
6. unified memory 简化编程，但不是物理统一，仍需 PCIe/NVLINK 传输，效率可能低于手动管理。
7. 深拷贝结构体时，结构体内指针指向的数据必须单独分配和拷贝。
8. coalesced access 关注的是 warp 内线程是否访问连续 global memory 地址。
9. 常量内存不是“所有只读数据都适合”，它特别适合同一个 warp 读同一个地址。
10. `threadIdx` 导致常量内存中每个线程访问不同地址时，会串行化。
11. 宏定义适合编译后不变的值，常量内存适合运行时设置但 kernel 执行中不变的值。
12. `__ldg()` 和 `const __restrict__` 都与只读缓存有关。
13. 纹理内存物理上仍然是一维连续存储，但缓存组织利用高维空间局部性。
14. `cudaBindTexture2D` 的最后一个参数是 pitch，不是总分配大小。
15. `extern __shared__ int smem[]` 的大小由 kernel launch 的第三个配置参数指定。
16. `__shared__ int *ptr` 是共享内存里的指针变量，不是共享数组空间。
17. 共享内存只能同步同一 block 内线程，不能同步不同 block。
18. `__syncthreads()` 在 shared memory tile/halo 载入后必须出现，否则可能读到未写完的数据。
19. bank conflict 只发生在同一个 warp 内，不是跨 block 的问题。
20. 广播访问不算 bank conflict。
21. 当前 CUDA 的 multicast 会影响 stride < 1 的 bank conflict 判断，PPT 最后一页相关例子要记住。
22. PPT 小结中提到零拷贝内存是扩展阅读，不是本讲主体展开内容。

---

## 10. 术语表

| 术语 | 含义 |
|---|---|
| grid | CUDA kernel 启动时的线程网格，由多个 block 构成 |
| block | 线程块，同一 block 内线程可共享 shared memory 并可用 `__syncthreads()` 同步 |
| warp / 线程束 | CUDA 中调度和内存合并访问的重要线程组；PPT 在常量内存、合并访问、bank conflict 中都以 warp 为单位讨论 |
| register | 每线程私有、片上、最快的存储空间 |
| local memory | 每线程私有，但位于全局内存区域，可能被 L1/L2 缓存 |
| shared memory | 每 block 共享的片上可编程存储器 |
| global memory | 所有线程可访问的 GPU DRAM |
| constant memory | 全局只读内存，有 SM 片上常量缓存，适合广播访问 |
| read-only cache | 只读缓存，适合只读数据的分散读取 |
| texture memory | 具有高维空间局部性缓存特征的只读访问方式 |
| unified memory | 统一内存寻址，用同一指针在 host/device 访问托管内存 |
| deep copy | 拷贝含指针等复杂结构时，不只拷贝外层对象，还要拷贝指针指向的数据 |
| coalesced access | warp 内线程访问连续 global memory 地址，形成高效合并访问 |
| DRAM burst | 访问一个 DRAM 地址时同时访问一段连续地址的特性 |
| pitch | 二维纹理绑定时的行跨度/对齐参数，不是总大小 |
| halo | stencil 中 block 主体数据两侧额外需要的邻域数据 |
| bank | 共享内存存储体，多个 bank 可并行访问 |
| bank conflict | 同一 warp 中多个地址映射到同一 bank 导致串行化 |
| broadcast | 多个线程读取同一地址，可广播，不引发 bank conflict |
| multicast | CUDA 中对部分共享内存访问模式的支持，可缓解 stride < 1 的冲突 |

---

## 11. 逐页覆盖表

| 页码 | 覆盖内容 |
|---|---|
| 1 | 标题页：GPU Programming with CUDA，CUDA 内存结构，教师与单位信息 |
| 2 | 上周回顾：CUDA 架构特征、`__host__`/`__global__`/`__device__`、grid/block、向量相加 |
| 3 | 课程提纲：线程组织与内存结构、CUDA 内存模型、全局/常量/只读纹理/共享内存 |
| 4 | 矩阵相加：二维 grid/block，全局 `x`、`y` 坐标公式，`C[y][x]` |
| 5 | 二维矩阵相加 kernel 与 `dim3 block/grid` 调用 |
| 6 | 二级指针二维数组构造问题：CPU/GPU 端 `int **A` 和 `A_data` |
| 7 | 解决方案：一维数组存放矩阵，`y*m+x` 访问，避免 `A[y][x]` 额外访问 |
| 8 | 二维 block 中线程访问内存不连续，局部性差 |
| 9 | `x`、`y` 维度都有余数时，边缘线程利用率低 |
| 10 | 用一维 grid/block 做矩阵相加，与 `vector_add(A,B,C,n*m)` 等价 |
| 11 | 线程组织和数据组织相互独立；直观不等于最高效；效率由硬件决定 |
| 12 | 提纲切换到 CUDA 内存模型 |
| 13 | 内存层次结构、时间/空间局部性、可编程/不可编程存储器、L1/L2 |
| 14 | CUDA 内存模型总览：线程私有、block 共享、所有线程共享的内存空间 |
| 15 | CUDA 变量与类型修饰符；存储器、作用域、生存周期表 |
| 16 | 本地内存：每线程独立、物理在全局内存区域、触发条件与代码例子 |
| 17 | 变量存储位置、片上/片外、缓存与访问开销表 |
| 18 | GPU DRAM 访问模式：全局、常量、只读/纹理内存缓存路径 |
| 19 | 不同 GPU 架构缓存/共享内存设计差异：Fermi/Kepler、Maxwell/Pascal |
| 20 | 用 `cudaGetDeviceProperties` 查询硬件参数，如 `sharedMemPerBlock` |
| 21 | 提纲切换到全局内存 |
| 22 | 动态与静态全局内存；`cudaMalloc/cudaMemcpy/cudaFree` 与 `__device__` |
| 23 | 静态/动态全局内存与 C 静态/动态数组类比，完整代码对比 |
| 24 | unified memory 概念、托管内存池、自动传输、CUDA 6.0+/CC 3.0+ |
| 25 | `cudaMallocManaged` 例子：从 C `qsort` 到 CUDA kernel 排序 |
| 26 | unified memory 优缺点；虚拟统一、仍需 PCIe/NVLINK、课程手动管理内存 |
| 27 | 深度拷贝：含指针结构体需要多次拷贝和动态分配 |
| 28 | unified memory 中 `Managed` 类的 `new/delete` 示例 |
| 29 | 结构体中用 index 替代指针；`all_names` 连续存储；与统一内存多对象比较 |
| 30 | 全局内存合并访问：DRAM burst；warp 访问连续地址最优 |
| 31 | 行优先访问中，线程访问连续地址形成 coalesced access |
| 32 | 列优先访问无法合并；后续需要转换方式 |
| 33 | 提纲切换到常量内存 |
| 34 | 常量内存性质、`__constant__`、`cudaMemcpyToSymbol`、不同地址串行化 |
| 35 | 常量内存访问代码对比：`blockIdx` vs `threadIdx` |
| 36 | 常量内存最佳/最差访问模式：广播一次读取 vs 多地址串行读取 |
| 37 | 常量内存 vs 宏定义：预处理替换、是否运行时设置 |
| 38 | 常量内存适用场景：卷积的一维示意 |
| 39 | 常量内存适用场景：卷积的二维示意和 filter 重复访问 |
| 40 | 卷积代码与结论：滤波器尺寸小、束内线程访问相同位置 |
| 41 | 提纲切换到只读/纹理内存 |
| 42 | 只读内存与纹理内存关系、只读性质、空间局部性、使用方式 |
| 43 | `__ldg()` 强制通过只读数据缓存加载 |
| 44 | `const int* __restrict__` 指示通过只读缓存访问 |
| 45 | 常量缓存 vs 只读缓存：统一读取 vs 分散读取 |
| 46 | 纹理内存特性：texture fetch units、高维纹理、一维物理存储、高维局部性 |
| 47 | 纹理内存适合空间局部性计算模型：矩阵加法、二维热传导 |
| 48 | 绑定纹理使用流程；`texture<Datatype,Type,ReadMode>`；与全局内存/二维数组类比 |
| 49 | 一维纹理使用例子；`tex1Dfetch`；Datatype 列表 |
| 50 | 纹理 Type 列表：1D/2D/3D/layered/cubemap 等 |
| 51 | ReadMode：`cudaReadModeElementType`、`cudaReadModeNormalizedFloat` |
| 52 | 二维纹理例子；`tex2D`；`cudaBindTexture2D`；pitch 不是分配大小 |
| 53 | 无绑定纹理 texture object：resource desc、texture desc、创建/销毁对象 |
| 54 | address mode：Clamp、Border、Wrap、Mirror 及越界含义 |
| 55 | filter mode：Linear 与 Point；绑定/非绑定纹理中设置 address/filter mode |
| 56 | 提纲切换到共享内存 |
| 57 | 共享内存作为可编程缓存：显式载入/同步、片上、高带宽、block 内共享 |
| 58 | 基于线程块的共享内存读写流程：切块、载入、计算、写回 |
| 59 | 主机/设备/共享内存视角下的“传输 -> 执行 -> 传输” |
| 60 | 一阶偏导 stencil：六阶中心差分公式，7 点输入窗口 |
| 61 | 朴素 stencil 代码：常量系数 `c`，从 `in[tid±i]` 读 |
| 62 | stencil 思考：是否能用只读内存？是否能用 `out[tid]`？ |
| 63 | stencil 问题：重复 global memory 访问；`BDIM*6` vs `BDIM+6` |
| 64 | stencil 解决方案图示：一次性读入共享内存，`sid`、halo、`threadIdx.x<RADIUS` |
| 65 | 共享内存 stencil 完整代码：`smem[BDIM+2*RADIUS]`、`__syncthreads()` |
| 66 | 矩阵乘法共享内存：减少重复 global memory 访问，traffic reduction 为 `Width` |
| 67 | 矩阵乘法如何实现：分 phase/tile 载入 `M`、`N` 到共享内存并累加 |
| 68 | 共享内存分配：静态 `__shared__` 与动态 `extern __shared__`；指针误区 |
| 69 | shared memory bank 与访问模式；bank conflict、广播、同一 warp 内发生 |
| 70 | 存储体冲突规则访问：步长 1 无冲突，步长 2 有 2-way，步长 3 无冲突 |
| 71 | 消除 bank conflict 例子：`char smem[BDIM]`，判断步长 |
| 72 | `char` 访问步长 0.25，有 bank conflict |
| 73 | 增加步长：`smem[threadIdx.x*4]` |
| 74 | 增加步长代价：共享内存消耗增加 |
| 75 | `BDIM=64` 映射公式；当前 CUDA multicast 使步长小于 1 时已无冲突 |
| 76 | 小结：全局、常量、只读、纹理、共享内存；选择取决于访问模式 |
| 77 | Questions |
