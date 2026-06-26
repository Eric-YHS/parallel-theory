# 05 - CUDA 内存结构复习清单

对应笔记：[`notes/05-cuda-memory.md`](../notes/05-cuda-memory.md)

这份清单用于快速检查 `CUDA-4.pdf` 是否复习到位。

---

## 一、本讲主线

- [ ] 能说出本讲主题：CUDA 内存结构 / CUDA Memory Hierarchy。
- [ ] 能说出本讲完整提纲：线程组织与内存结构、CUDA 内存模型、全局内存、常量内存、只读/纹理内存、共享内存。
- [ ] 能把本讲主线串起来：线程如何组织 → 数据如何组织 → 不同内存空间如何被访问 → 根据访问模式选择合适内存。
- [ ] 能回顾上一讲 CUDA 的关键词：异构、SIMD/SPMD、大量超轻量级线程、高吞吐量。
- [ ] 能回顾 CUDA 函数修饰符：`__host__`、`__global__` kernel、`__device__`。
- [ ] 能回顾 CUDA 线程组织：grid 由 block 组成，block 由 thread 组成。
- [ ] 能记住本讲最终原则：**内存选择取决于程序对数据的访问模式**。
- [ ] 能说明逻辑数据组织和线程组织可以互相独立。
- [ ] 能说明二维矩阵不一定要用二维指针，二维 grid/block 也不一定最高效。

---

## 二、线程组织与矩阵相加

- [ ] 能写出二维矩阵相加中的全局列坐标：`x = blockDim.x * blockIdx.x + threadIdx.x`。
- [ ] 能写出二维矩阵相加中的全局行坐标：`y = blockDim.y * blockIdx.y + threadIdx.y`。
- [ ] 能解释 `C[y][x] = A[y][x] + B[y][x]`：每个线程负责一个矩阵位置。
- [ ] 能写出二维 block/grid 配置：`dim3 block(w, h, 1)` 与 `dim3 grid(divup(m, w), divup(n, h), 1)`。
- [ ] 能说明二维 kernel 需要边界判断：`if (y < n && x < m)`。
- [ ] 能说明 `int **A` 二维数组通常需要 `int *A_data` 和 `int **A` 两套结构。
- [ ] 能说明 CPU 端可以令 `A[i] = &A_data[i*m]` 来构造二维访问方式。
- [ ] 能说明 GPU 端如果构造 `int **A`，还需要额外 kernel 初始化行指针。
- [ ] 能说明 `int **A` 只是访问方式，真实数据通常仍是一维连续的 `A_data`。
- [ ] 能说明 `A[y][x]` 会比 `A[y*m+x]` 增加一次指针读取。
- [ ] 能写出一维连续数组访问矩阵元素：`C[y*m+x] = A[y*m+x] + B[y*m+x]`。
- [ ] 能说明二维 block 的第一个效率问题：block 内线程访问内存可能不连续，局部性差。
- [ ] 能说明二维 block 的第二个效率问题：`x`、`y` 两个方向都有边界余数，线程利用率可能下降。
- [ ] 能写出一维 grid/block 版本的线程编号：`tid = blockDim.x * blockIdx.x + threadIdx.x`。
- [ ] 能写出一维矩阵加法的核心判断：`if (tid < n*m) C[tid] = A[tid] + B[tid]`。
- [ ] 能说明一维版本本质上等价于 `vector_add(A, B, C, n*m)`。
- [ ] 能说明相同组织方式更直观，但效率不一定最优，效率由硬件结构决定。

---

## 三、内存层次结构与局部性

- [ ] 能解释时间局部性：某个数据在较短时间内很可能被重复访问。
- [ ] 能解释空间局部性：某个位置附近的数据很可能也被访问。
- [ ] 能说明多级内存层次结构的目的：优化性能、降低访问延迟。
- [ ] 能说明越靠上层的存储空间更小、速度更快、每字节价格更高。
- [ ] 能说明越靠下层的存储空间更大、速度更慢、每字节价格更低。
- [ ] 能说出典型层次：register / L1 cache / L2 cache / main memory / local secondary storage。
- [ ] 能区分可编程存储器：程序员能显式控制哪些数据放进去，例如 shared memory。
- [ ] 能区分不可编程存储器：程序员通常不能直接指定具体数据放进去，例如 L1/L2 cache。

---

## 四、CUDA 内存模型总览

- [ ] 能说明每个线程私有的内存：寄存器、本地内存。
- [ ] 能说明每个线程块共享的内存：共享内存。
- [ ] 能说明所有线程都可访问的内存：全局内存、常量内存、纹理内存。
- [ ] 能解释 register：每个线程私有，速度最快，数量有限。
- [ ] 能解释 local memory：逻辑上每个线程私有，但物理上在全局内存区域，速度慢。
- [ ] 能解释 shared memory：一个 block 内共享，片上，快，可编程。
- [ ] 能解释 global memory：所有线程可访问，位于 GPU DRAM，容量大但慢。
- [ ] 能解释 constant memory：所有线程可读，适合少量只读、广播式读取的数据。
- [ ] 能解释 read-only / texture memory：只读，适合具有空间局部性或分散只读访问的数据。
- [ ] 能记住 `int var;` 通常位于寄存器，作用域为线程，生存周期为线程。
- [ ] 能记住 `int array_var[100];` 可能位于寄存器或本地内存，作用域为线程，生存周期为线程。
- [ ] 能记住 `__shared__ int shared_var;` 位于共享内存，作用域为线程块，生存周期为线程块。
- [ ] 能记住 `__device__ int global_var;` 位于全局内存，作用域为全局，生存周期为应用程序。
- [ ] 能记住 `__constant__ int constant_var;` 位于常量内存，作用域为全局，生存周期为应用程序。
- [ ] 能说明普通变量没有修饰符时通常放在寄存器。
- [ ] 能说明超过寄存器限制的变量会放入本地内存，效率显著下降。
- [ ] 能说明无修饰符数组可能放寄存器，也可能放本地内存。

---

## 五、本地内存 local memory

- [ ] 能说明本地内存每个线程独立读写。
- [ ] 能说明本地内存并不是片上专用空间。
- [ ] 能说明本地内存物理上与全局内存在同一块存储区域。
- [ ] 能说明计算能力 2.0 以上设备中，本地内存可经过 SM L1 和设备 L2 缓存。
- [ ] 能说出可能进入本地内存的第一类变量：编译时未知索引访问的本地数组。
- [ ] 能说出可能进入本地内存的第二类变量：可能占用大量寄存器空间的本地数组。
- [ ] 能说出可能进入本地内存的第三类变量：不满足寄存器限制的变量。
- [ ] 能识别 `array2[index]` 中 `index` 运行时未知，可能触发本地内存。
- [ ] 能识别 `array3[100]` 这类大数组可能触发本地内存。
- [ ] 能记住访问开销量级：寄存器/共享内存约 1，本地/全局内存未命中时可能约 200-800。
- [ ] 能说明缓存命中时本地/全局内存访问开销会降低。

---

## 六、GPU DRAM 访问路径与硬件差异

- [ ] 能说明全局内存可通过 L2 cache 或配置共享内存访问。
- [ ] 能说明常量内存可通过 L2 cache 或常量缓存访问。
- [ ] 能说明只读/纹理内存可通过 L2 cache 或只读缓存访问。
- [ ] 能说明不同 GPU 架构的缓存和共享内存组织会变化。
- [ ] 能记住 Fermi/Kepler 中共享内存与 L1 cache 共用同一块存储区域。
- [ ] 能记住 Maxwell/Pascal 中共享内存使用独立缓存，只读/纹理缓存与 L1 cache 共用。
- [ ] 能说明同一优化在不同 GPU 上效果不同，可能来自硬件缓存/共享内存组织差异。
- [ ] 能写出查询设备数量的 API：`cudaGetDeviceCount(&nDevices)`。
- [ ] 能写出查询设备属性的 API：`cudaGetDeviceProperties(&prop, i)`。
- [ ] 能记住示例属性：`prop.sharedMemPerBlock`。

---

## 七、全局内存 global memory

- [ ] 能说明动态全局内存管理 API：`cudaMalloc()`、`cudaMemcpy()`、`cudaFree()`。
- [ ] 能说明静态全局内存声明方式：`__device__ int d_a[N];`。
- [ ] 能说明静态全局变量从 host 拷贝到 device 使用 `cudaMemcpyToSymbol(d_a, h_a, size)`。
- [ ] 能说明静态全局变量从 device 拷贝到 host 使用 `cudaMemcpyFromSymbol(h_a, d_a, size)`。
- [ ] 能类比 C 中静态数组 `int a[N]` 和动态数组 `int *a = malloc(...)`。
- [ ] 能区分动态版 kernel 通常传指针参数，静态版 kernel 可以直接访问 `d_a`。
- [ ] 能解释 unified memory：使用相同指针在 host 和 device 上访问数据。
- [ ] 能写出 unified memory 分配 API：`cudaMallocManaged(&data, N)`。
- [ ] 能说明 unified memory 底层系统会自动在主机和设备之间传输数据。
- [ ] 能记住 unified memory 需要 CUDA 6.0+ 与计算能力 3.0+。
- [ ] 能说明 unified memory 的优点：更容易把 C 代码移植到 CUDA。
- [ ] 能说明 unified memory 的优点：不需要显式控制主机/设备传输。
- [ ] 能说明 unified memory 的缺点：只是虚拟统一，GPU 内存仍独立于主机内存。
- [ ] 能说明 unified memory 的缺点：仍需 PCIe 或 NVLINK 传输。
- [ ] 能说明 unified memory 的缺点：需要页面调度与同步保证正确。
- [ ] 能说明 unified memory 通常比显式控制内存效率更低。
- [ ] 能记住 PPT 结论：课程中依然手动管理内存。

---

## 八、deep copy

- [ ] 能说明含指针结构体不能只拷贝结构体本身。
- [ ] 能说明 `struct dataElem { int prop_0; int prop_1; char* name; }` 中 `name` 指向的数据也要单独分配和拷贝。
- [ ] 能说明 deep copy 通常需要拷贝结构体成员变量，也需要拷贝指针指向的数组数据。
- [ ] 能说明 unified memory 可以通过自定义 `Managed` 类重载 `new/delete` 简化管理。
- [ ] 能记住 PPT 个人习惯：结构体中用 `name_pos`、`name_len` 代替指针。
- [ ] 能说明使用连续 `char* all_names` 可以让 name 数据连续存放。
- [ ] 能说明 index 版结构体数组通常只需拷贝 `dataElem` 数组和 `all_names`。
- [ ] 能说明使用多个统一内存对象时，它们不一定连续，可能需要多次传输。

---

## 九、全局内存合并访问 coalesced access

- [ ] 能说明全局内存是 DRAM。
- [ ] 能解释 DRAM burst：访问一个位置时，会访问包含该位置的一段连续地址。
- [ ] 能说出最有利模式：warp 内所有线程访问连续 global memory locations。
- [ ] 能说明行优先/连续地址访问更容易形成合并访问。
- [ ] 能说明列优先访问通常地址间隔为矩阵宽度，难以合并。
- [ ] 能用一句话回答：coalescing 关注的是同一 warp 内线程的全局内存地址是否连续。
- [ ] 能写出复习口径：warp 内线程连续访问 global memory → coalesced → 高效。
- [ ] 能写出复习口径：warp 内线程跨列或大步长访问 global memory → non-coalesced → 低效。

---

## 十、常量内存 constant memory

- [ ] 能说明常量内存位于 GPU DRAM，与全局内存一样在片外。
- [ ] 能说明每个 SM 有专用片上常量缓存。
- [ ] 能说明常量缓存读取延迟比常量内存低得多。
- [ ] 能说明常量内存变量用 `__constant__` 定义。
- [ ] 能说明常量内存值用 `cudaMemcpyToSymbol()` 从 host 拷贝。
- [ ] 能说明常量内存适用于少量只读数据。
- [ ] 能说明如果 warp 内线程访问不同地址，常量内存访问会串行化。
- [ ] 能说明常量内存读取成本与 warp 中唯一地址数量近似线性相关。
- [ ] 能判断最佳访问模式：基于 `blockIdx`，warp/block 内线程访问同一地址，广播访问。
- [ ] 能说明最佳模式只需一次内存读取，其他线程命中缓存。
- [ ] 能判断最差访问模式：基于 `threadIdx`，线程访问多个不同地址。
- [ ] 能说明最差模式可能需要多次串行读取，例如 PPT 中 16 次读取。
- [ ] 能说明宏定义由预处理器文字替换，不占寄存器，存在于指令空间。
- [ ] 能判断编译后不再改变的常数适合宏定义。
- [ ] 能判断执行中可能被 host 设置、但 kernel 执行中不变的值适合常量内存。
- [ ] 能说明卷积适合常量内存的原因：滤波器尺寸小，warp 内线程访问相同 filter 位置。
- [ ] 能说明差分系数这类小型只读系数表适合放在常量内存。

---

## 十一、只读内存 / 只读缓存

- [ ] 能说明只读内存和纹理内存在 Kepler 中相互独立。
- [ ] 能说明 Kepler 之后二者占用同一块 GPU DRAM 空间。
- [ ] 能说明只读数据不能在设备端代码中修改。
- [ ] 能说明空间局部性好的读取更高效。
- [ ] 能写出通过只读数据缓存加载的函数：`__ldg(&buffer[i])`。
- [ ] 能说明 `__ldg()` 用于代替普通指针解引用，并强制通过只读数据缓存加载。
- [ ] 能写出只读限定指针形式：`const int* __restrict__ buffer`。
- [ ] 能说明 `const __restrict__` 表明编译器可通过只读缓存访问数据。
- [ ] 能说明常量缓存和只读缓存都是只读。
- [ ] 能说明常量缓存和只读缓存在 SM 上是相互独立的硬件。
- [ ] 能区分常量缓存适合统一读取：warp 中每个线程访问相同地址。
- [ ] 能区分只读缓存适合分散读取：warp 中每个线程访问不同地址。
- [ ] 能记住简化判断：同一个地址 → 常量缓存；不同但只读且有局部性 → 只读缓存。

---

## 十二、纹理内存 texture memory

- [ ] 能说明纹理内存 Kepler 以后与只读内存共享物理空间。
- [ ] 能说明每个 SM 有若干 texture fetch units。
- [ ] 能说明纹理内存支持高维纹理。
- [ ] 能说明纹理内存的物理内存仍是一维连续的。
- [ ] 能说明纹理缓存方式具有高维空间局部性。
- [ ] 能说明纹理内存最初为图形应用程序设计。
- [ ] 能说明纹理内存适合 warp 访问具有空间局部性的模式。
- [ ] 能举出二维纹理例子：矩阵加法、二维热传导模拟。
- [ ] 能写出绑定纹理声明格式：`texture<Datatype, Type, ReadMode> tex;`。
- [ ] 能说出绑定纹理调用流程：分配内存 → 绑定纹理 → kernel → 解除绑定 → 释放内存。
- [ ] 能说出绑定纹理 API：`cudaBindTexture()`、`cudaBindTexture2D()`、`cudaUnbindTexture()`。
- [ ] 能说出一维纹理读取函数：`tex1Dfetch(tex, i)`。
- [ ] 能说出二维纹理读取函数：`tex2D(tex, x, y)`。
- [ ] 能记住 Datatype 包括 `char`、`short`、`int`、`long`、`longlong`、`float`、`double` 及向量类型如 `uchar4`、`float3`。
- [ ] 能记住 Type 包括 1D、2D、3D、1DLayered、2DLayered、Cubemap、CubemapLayered。
- [ ] 能记住 ReadMode 包括 `cudaReadModeElementType` 和 `cudaReadModeNormalizedFloat`。
- [ ] 能说明 `cudaBindTexture2D` 最后一个参数是 pitch，不是分配空间大小。
- [ ] 能说明 pitch 指明内存对齐方式，目的是避免存储体冲突。
- [ ] 能说出无绑定纹理流程：分配内存、描述通道、描述纹理、创建对象、kernel、销毁对象、释放内存。
- [ ] 能说出无绑定纹理关键类型：`cudaResourceDesc`、`cudaTextureDesc`、`cudaTextureObject_t`。
- [ ] 能写出创建纹理对象 API：`cudaCreateTextureObject(&tex, &resDesc, &texDesc, NULL)`。
- [ ] 能写出销毁纹理对象 API：`cudaDestroyTextureObject(tex)`。
- [ ] 能说明 `cudaAddressModeClamp`：越界取边界值。
- [ ] 能说明 `cudaAddressModeBorder`：越界取常数，PPT 中为 0。
- [ ] 能说明 `cudaAddressModeWrap`：以 `n` 为周期重复。
- [ ] 能说明 `cudaAddressModeMirror`：沿边界镜像，以 `2n-2` 为周期重复。
- [ ] 能说明 `cudaFilterModeLinear`：相邻格点线性插值。
- [ ] 能说明 `cudaFilterModePoint`：返回所处格点的值。
- [ ] 能说明绑定纹理和非绑定纹理都可设置 address/filter mode。

---

## 十三、共享内存 shared memory

- [ ] 能说明共享内存是可编程缓存。
- [ ] 能说明共享内存可以显式控制数据载入。
- [ ] 能说明共享内存可以显式同步数据。
- [ ] 能说明共享内存是片上存储。
- [ ] 能记住 PPT 给出的共享内存带宽量级：`> 1 TB/s`。
- [ ] 能说明共享内存基于线程块。
- [ ] 能说明同一 block 内线程可共享部分数据。
- [ ] 能说明不同 block 的线程无法用共享内存同步。
- [ ] 能说出共享内存基本流程：全局数据切小块 → block 所需数据载入 shared → 计算 → 写回 global。
- [ ] 能从主机视角描述：host memory → GPU memory → host memory。
- [ ] 能从设备视角描述：device memory → registers → device memory。
- [ ] 能从共享内存视角描述：shared memory → registers → shared memory。

---

## 十四、stencil 与共享内存

- [ ] 能说明一阶偏导 stencil 例子使用六阶中心差分。
- [ ] 能写出六阶中心差分依赖：`x±h`、`x±2h`、`x±3h`。
- [ ] 能说明计算一个 `f'(x)` 需要输入 `f(x)` 中以 `x` 为中心的 7 个数。
- [ ] 能说明差分系数 `c` 可用 `__constant__ float c[RADIUS+1];`。
- [ ] 能说明朴素 stencil 每个线程读取 `in[tid+i]` 和 `in[tid-i]`。
- [ ] 能说明 `in` 是只读，理论上可用只读缓存，但不能消除相邻线程的大量重复 global memory 读取。
- [ ] 能说明 `out[tid]` 是导数输出，不可替代输入 `in[tid±i]`。
- [ ] 能说明朴素版本每个 block 全局内存访问次数为 `BDIM*6`。
- [ ] 能说明实际需要的不同输入数据只有 `BDIM+6`。
- [ ] 能说明解决方案：一次性把 global memory 读入 shared memory。
- [ ] 能写出共享内存大小：`__shared__ float smem[BDIM+2*RADIUS];`。
- [ ] 能写出 global index：`tid = blockIdx.x*blockDim.x + threadIdx.x`。
- [ ] 能写出 shared index：`sid = threadIdx.x + RADIUS`。
- [ ] 能说明每个线程加载主体数据：`smem[sid] = in[tid]`。
- [ ] 能说明前 `RADIUS` 个线程额外加载左右 halo。
- [ ] 能说明计算前必须调用 `__syncthreads()`。
- [ ] 能说明同步后每个线程从 `smem[sid+i]` 和 `smem[sid-i]` 读取邻居。

---

## 十五、矩阵乘法与共享内存分配

- [ ] 能说明矩阵乘法中同一全局内存元素会被 block 内多个线程重复使用。
- [ ] 能说明矩阵乘法适合共享内存的原因：把 `M` tile 和 `N` tile 读入 shared memory 后可重复使用。
- [ ] 能说明每个 block 计算输出矩阵 `P` 的一个 tile。
- [ ] 能说明矩阵乘法按 phase 处理：每阶段载入一对 tile，同步，乘加累积，再进入下一阶段。
- [ ] 能记住 PPT 结论：`Width * Width` blocks 的 global memory traffic 潜在减少量为 `Width`。
- [ ] 能写出静态共享内存分配形式：`__shared__ int smem[N];`。
- [ ] 能写出动态共享内存分配形式：`extern __shared__ int smem[];`。
- [ ] 能说明动态共享内存大小由 kernel launch 第三个配置参数指定：`kernel<<<grid, block, smem_size>>>(in)`。
- [ ] 能说明 `smem_size` 是 kernel launch 第三个配置参数。
- [ ] 能说明 `__shared__ int *ptr` 是共享内存中的“指针变量”，不是分配了一片共享内存空间本身。

---

## 十六、共享内存 bank conflict

- [ ] 能说明共享内存分为 32 个同样大小的 bank。
- [ ] 能说明 PPT 图示有时画成 16 个 bank，但规则按 32 个 bank 与 32 个线程理解。
- [ ] 能解释并行访问：多个地址访问多个不同 bank。
- [ ] 能解释串行访问：多个地址访问同一个 bank。
- [ ] 能解释广播访问：单一地址读取单一 bank。
- [ ] 能定义 bank conflict：多个地址访问同一个 bank，导致串行化。
- [ ] 能说明广播访问不引发 bank conflict。
- [ ] 能说明 bank conflict 只发生在同一个 warp 的线程中。
- [ ] 能说明步长为 1 时，int/float 访问通常无冲突。
- [ ] 能说明步长为 2 时，double 访问可能产生 2-way conflict。
- [ ] 能说明步长为 3 时，例如 12 字节结构体，通常无冲突。
- [ ] 能识别 `__shared__ char smem[BDIM]; smem[threadIdx.x] = some_value;` 的旧规则判断：步长为 0.25，有 bank conflict。
- [ ] 能说明 char 例子冲突原因：一个 `char` 只有 1 字节，多个相邻 char 可能落入同一个 4 字节 bank 粒度。
- [ ] 能说出解决方案 1：使用 `__shared__ char smem[BDIM*4]` 和 `smem[threadIdx.x*4]` 增大步长。
- [ ] 能说明解决方案 1 的代价：消耗更多共享内存。
- [ ] 能说出解决方案 2：设 `BDIM=64`，使用 `(threadIdx.x%16)*4 + threadIdx.x/16` 重新映射 index。
- [ ] 能记住 PPT 注：当前 CUDA 引入 multicast，步长小于 1 时已经不存在存储体冲突。
- [ ] 能同时记住旧规则和 PPT 补充：早期按 bank conflict 理解，当前 CUDA 的 multicast 可能改变 stride < 1 的判断。

---

## 十七、必须背熟的对比关系

- [ ] 全局内存：位置是 GPU DRAM，适合大规模输入输出数据，最重要访问模式是 warp 连续地址合并访问。
- [ ] 常量内存：位置是 DRAM + 常量缓存，适合少量只读数据，最重要访问模式是 warp 读同一地址广播。
- [ ] 只读内存：使用只读缓存，适合只读但访问分散的数据，warp 中每线程可读不同地址。
- [ ] 纹理内存：使用纹理/只读缓存，适合二维/三维空间局部访问，可处理越界和插值。
- [ ] 共享内存：片上、可编程，适合 block 内重复使用数据，需要显式载入、同步并避免 bank conflict。
- [ ] 本地内存：逻辑线程私有但物理在片外，适合寄存器放不下或未知索引数组，但慢，尽量避免。
- [ ] 寄存器：片上、线程私有，适合普通标量变量，最快但数量有限。
- [ ] 常量缓存 vs 只读缓存：二者都只读，但常量缓存适合同一地址，读缓存适合不同地址。
- [ ] 静态全局内存：`__device__ int d_a[N]`，使用 `cudaMemcpyToSymbol/FromSymbol`。
- [ ] 动态全局内存：`cudaMalloc/cudaMemcpy/cudaFree`，课程主要使用。
- [ ] 统一内存：`cudaMallocManaged`，编程简单，但只是虚拟统一，可能较慢。

---

## 十八、代码阅读高频检查点

- [ ] 看到 `A[y][x]`，能检查是否用了二级指针，是否有额外访问。
- [ ] 看到矩阵一维存储，能判断 `A[y*m+x]` 是否正确。
- [ ] 看到 `dim3 grid(divup(m,w), divup(n,h),1)`，能说明处理边界需要 `if (y<n && x<m)`。
- [ ] 看到 `int array[100]` 或 `array[index]`，能想到可能进入 local memory。
- [ ] 看到 `__device__`，能想到静态全局内存和 symbol copy。
- [ ] 看到 `cudaMallocManaged`，能想到 unified memory 和 `cudaDeviceSynchronize()`。
- [ ] 看到结构体中 `char* name`，能想到 deep copy。
- [ ] 看到 warp 连续读取 global memory，能想到 coalescing。
- [ ] 看到 warp 中所有线程读同一个 `const_var[k]`，能想到常量内存广播。
- [ ] 看到 warp 中线程读 `const_var[threadIdx.x]`，能想到常量内存串行化。
- [ ] 看到 `__ldg(&buffer[i])`，能想到只读缓存。
- [ ] 看到 `const __restrict__`，能想到编译器可走只读缓存。
- [ ] 看到 `texture<float,2,...>`，能想到二维空间局部性。
- [ ] 看到 `cudaBindTexture2D(..., pitch)`，能提醒最后参数不是总 size。
- [ ] 看到 `extern __shared__`，能想到 launch 第三个参数提供大小。
- [ ] 看到 shared memory tile 装载后没有 `__syncthreads()`，能想到 race 或读未完成。
- [ ] 看到 shared memory 访问步长，能判断是否可能产生 bank conflict。

---

## 十九、考前一页速记

- [ ] 矩阵相加：二维逻辑可以一维内存；线程组织与数据组织独立。
- [ ] CUDA 内存层级：thread 对应 register/local；block 对应 shared；all threads 对应 global/constant/texture。
- [ ] local memory：线程私有但物理在 global 区域，慢。
- [ ] global memory：大而慢；warp 连续访问形成 coalesced access。
- [ ] constant memory：少量只读；warp 同地址广播快；warp 多地址串行慢。
- [ ] read-only memory：只读缓存；适合 warp 中不同地址的只读分散读取；相关写法是 `__ldg` / `const __restrict__`。
- [ ] texture memory：只读，高维空间局部性；关注绑定/对象、address mode、filter mode；2D pitch 不是总大小。
- [ ] shared memory：片上、可编程缓存；block 内共享；显式载入 + `__syncthreads()`；注意 bank conflict。
- [ ] stencil：朴素 `BDIM*6` 次 global 读，实际只需 `BDIM+6` 个数据，所以用 shared memory + halo。
- [ ] matmul：tile 到 shared memory，global traffic 潜在减少 `Width`。
- [ ] 最终原则：内存选择取决于访问模式。

---

## 二十、逐页核对

- [ ] 第 1-3 页：标题、上周 CUDA 回顾、本讲课程提纲。
- [ ] 第 4-11 页：矩阵相加、二维坐标、`int **` 二维指针、一维连续数组、一维 grid/block 优化。
- [ ] 第 12-20 页：局部性、内存层次结构、CUDA 内存模型、变量修饰符、本地内存、硬件差异。
- [ ] 第 21-25 页：动态全局内存、静态全局内存、`cudaMemcpyToSymbol/FromSymbol`。
- [ ] 第 26-28 页：unified memory 的用法、优点、缺点和课程结论。
- [ ] 第 29-30 页：deep copy、含指针结构体、连续 index 版结构体设计。
- [ ] 第 31-32 页：DRAM burst、coalesced access、行优先与列优先访问差异。
- [ ] 第 33-40 页：常量内存、常量缓存、访问模式、宏定义对比、卷积适用场景。
- [ ] 第 41-45 页：只读内存、只读缓存、`__ldg()`、`const __restrict__`、常量缓存 vs 只读缓存。
- [ ] 第 46-55 页：纹理内存、绑定纹理、二维纹理、pitch、无绑定纹理对象、address/filter mode。
- [ ] 第 56-60 页：共享内存基本性质、可编程缓存、基于 block 的数据载入与同步。
- [ ] 第 61-66 页：stencil 一阶偏导、重复 global memory 访问、shared memory + halo 写法。
- [ ] 第 67-69 页：矩阵乘法 shared memory tile、phase、global memory traffic reduction。
- [ ] 第 70-71 页：共享内存静态分配、动态分配、`extern __shared__` 与 launch 第三个参数。
- [ ] 第 72-75 页：bank、bank conflict、访问步长、char 例子、multicast 补充。
- [ ] 第 76-77 页：各类 CUDA 内存适用场景总表与最终总结。