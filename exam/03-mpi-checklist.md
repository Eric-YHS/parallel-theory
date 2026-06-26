# 03 - MPI 分布式内存编程复习清单

对应笔记：[`notes/03-mpi.md`](../notes/03-mpi.md)

这份清单用于快速检查 `03-MPI.pdf` 是否复习到位。

---

## 一、MPI 与内存模型

- [ ] 能说明 distributed-memory system：每个 CPU/进程有自己的私有 memory。
- [ ] 能说明 distributed-memory system 中进程之间通过 interconnect 通信。
- [ ] 能说明一个进程不能直接读写另一个进程的 memory。
- [ ] 能说明 distributed-memory programming 必须显式发送 message。
- [ ] 能说明 shared-memory system：多个 CPU/core 访问同一块 memory。
- [ ] 能区分 MPI 更贴近 distributed-memory programming，而 OpenMP/Pthreads 更贴近 shared-memory programming。
- [ ] 能说明 MPI 虽然可以在单机多核运行，但抽象仍然是多个独立进程通过消息通信。
- [ ] 能说出 MPI 全称：Message-Passing Interface。
- [ ] 能说明 MPI 是 C/C++/Fortran 可调用的函数库，而不是一门新语言。
- [ ] 能说明本讲主线：first MPI program、common functions、trapezoidal rule、collectives、derived datatypes、performance、parallel sorting、safety。

---

## 二、第一个 MPI 程序必须会背

- [ ] 能定义 rank：进程在 communicator 中的编号。
- [ ] 能说明若共有 `p` 个进程，rank 范围是 `0` 到 `p-1`。
- [ ] 能说明 rank 0 常用于读输入、汇总结果、打印输出。
- [ ] 能定义 communicator：一组可以相互发送消息的进程。
- [ ] 能说明 `MPI_COMM_WORLD` 是 `MPI_Init` 后默认包含所有启动进程的 communicator。
- [ ] 能定义 SPMD：Single-Program Multiple-Data。
- [ ] 能说明 SPMD 是所有进程运行同一份程序，但根据 rank 和数据走不同分支。
- [ ] 能说明 Hello World 程序中非 0 号进程向 0 号进程发送 greeting。
- [ ] 能说明 Hello World 程序中 0 号进程接收并打印其他进程的 greeting。
- [ ] 能解释为什么多进程直接输出时顺序可能不可预测。
- [ ] 能写出编译命令：`mpicc -g -Wall -o mpi_hello mpi_hello.c`。
- [ ] 能解释 `mpicc` 是 MPI 的 C wrapper compiler。
- [ ] 能解释 `-g` 产生调试信息，`-Wall` 打开常见 warning。
- [ ] 能写出运行命令：`mpiexec -n <number of processes> <executable>`。
- [ ] 能说明 `mpiexec -n 4 ./mpi_hello` 会启动 4 个 MPI 进程。

---

## 三、MPI 程序基本结构

- [ ] 能说明 MPI 程序仍然有普通 C 语言的 `main` 函数。
- [ ] 能说明 MPI 程序需要 `#include <mpi.h>`。
- [ ] 能说明 MPI 定义的函数、类型、常量通常以 `MPI_` 开头。
- [ ] 能写出程序骨架：`MPI_Init` → MPI 主体 → `MPI_Finalize`。
- [ ] 能写出 `MPI_Init(&argc, &argv)`。
- [ ] 能写出简化初始化：`MPI_Init(NULL, NULL)`。
- [ ] 能说明 `MPI_Init` 用于初始化 MPI。
- [ ] 能说明普通 MPI 调用必须放在 `MPI_Init` 之后。
- [ ] 能写出 `MPI_Finalize()`。
- [ ] 能说明 `MPI_Finalize` 用于结束 MPI 并清理资源。
- [ ] 能说明 `MPI_Finalize` 之后不要再调用普通 MPI 函数。
- [ ] 能写出 `MPI_Comm_size(MPI_COMM_WORLD, &comm_sz)`。
- [ ] 能说明 `MPI_Comm_size` 得到 communicator 中进程总数。
- [ ] 能写出 `MPI_Comm_rank(MPI_COMM_WORLD, &my_rank)`。
- [ ] 能说明 `MPI_Comm_rank` 得到当前进程的 rank。

---

## 四、点对点通信

- [ ] 能定义 point-to-point communication：两个进程之间通信。
- [ ] 能说出点对点通信代表函数：`MPI_Send` 和 `MPI_Recv`。
- [ ] 能写出 `MPI_Send(buf, count, datatype, dest, tag, comm)` 的 6 个核心参数。
- [ ] 能解释 `MPI_Send` 中 `buf` 是发送缓冲区起始地址。
- [ ] 能解释 `MPI_Send` 中 `count` 是发送元素个数，不是字节数。
- [ ] 能解释 `MPI_Send` 中 `datatype` 是每个元素的 MPI 类型。
- [ ] 能解释 `MPI_Send` 中 `dest` 是目标进程 rank。
- [ ] 能解释 `MPI_Send` 中 `tag` 用于区分消息。
- [ ] 能解释 `MPI_Send` 中 `comm` 是通信所在 communicator。
- [ ] 能写出 `MPI_Recv(buf, count, datatype, source, tag, comm, status)` 的 7 个核心参数。
- [ ] 能解释 `MPI_Recv` 中 `source` 是期望发送方 rank。
- [ ] 能解释 `MPI_Recv` 中 `status` 可返回实际来源、tag、错误等信息。
- [ ] 能说明 `MPI_Recv` 一定阻塞，直到收到匹配消息。
- [ ] 能说明 `MPI_Send` 的阻塞行为取决于 MPI 实现、消息大小和 buffer 策略。
- [ ] 能解释 message matching 至少要匹配 communicator、source/destination、tag、datatype/count 兼容。
- [ ] 能说明 tag 只用于点对点通信匹配。
- [ ] 能说明接收方可以先不知道消息数据量、发送方或 tag。
- [ ] 能说明可通过 `MPI_Status` 查看 `MPI_SOURCE` 和 `MPI_TAG`。
- [ ] 能写出不关心状态时使用 `MPI_STATUS_IGNORE`。
- [ ] 能说明 `MPI_Get_count(&status, datatype, &count)` 用于查询实际收到多少个元素。
- [ ] 能记住关键句：Know your implementation; don’t make assumptions!

---

## 五、MPI 数据类型必须认识

- [ ] 能配对 `MPI_CHAR` 与 `signed char`。
- [ ] 能配对 `MPI_SHORT` 与 `signed short int`。
- [ ] 能配对 `MPI_INT` 与 `signed int`。
- [ ] 能配对 `MPI_LONG` 与 `signed long int`。
- [ ] 能配对 `MPI_LONG_LONG` 与 `signed long long int`。
- [ ] 能配对 `MPI_UNSIGNED_CHAR` 与 `unsigned char`。
- [ ] 能配对 `MPI_UNSIGNED_SHORT` 与 `unsigned short int`。
- [ ] 能配对 `MPI_UNSIGNED` 与 `unsigned int`。
- [ ] 能配对 `MPI_UNSIGNED_LONG` 与 `unsigned long int`。
- [ ] 能配对 `MPI_FLOAT` 与 `float`。
- [ ] 能配对 `MPI_DOUBLE` 与 `double`。
- [ ] 能配对 `MPI_LONG_DOUBLE` 与 `long double`。
- [ ] 能说明 `MPI_BYTE` 表示原始字节。
- [ ] 能说明 `MPI_PACKED` 表示打包数据。
- [ ] 能记住高频易错点：`count` 是 datatype 的元素个数，不是字节数。

---

## 六、梯形积分法的 MPI 并行化

- [ ] 能说明梯形法目标：近似计算 `∫_a^b f(x) dx`。
- [ ] 能写出步长公式：`h = (b-a)/n`。
- [ ] 能写出分点公式：`x_i = a + i*h`。
- [ ] 能写出单个梯形面积：`Area_i = h/2 * [f(x_i) + f(x_{i+1})]`。
- [ ] 能写出总公式：`h * [f(x_0)/2 + f(x_1) + ... + f(x_{n-1}) + f(x_n)/2]`。
- [ ] 能说明串行梯形法内部循环从 `i=1` 到 `n-1`。
- [ ] 能解释为什么端点 `a` 和 `b` 是半权重。
- [ ] 能说出并行化四步：partition、communication、aggregate、map。
- [ ] 能说明梯形法中的 task 是计算各个小梯形面积。
- [ ] 能说明梯形法中的 communication 是把各进程局部积分结果汇总。
- [ ] 能说明梯形法中的 aggregate 是把连续小梯形分给一个进程。
- [ ] 能说明梯形法中的 map 是每个进程负责一个子区间。
- [ ] 能写出 `local_n = n/comm_sz`。
- [ ] 能写出 `local_a = a + my_rank*local_n*h`。
- [ ] 能写出 `local_b = local_a + local_n*h`。
- [ ] 能说明简单版本默认 `n` 可以被 `comm_sz` 整除。
- [ ] 能说明非 0 号进程把 `local_int` 发送给 0 号进程。
- [ ] 能说明 0 号进程接收每个 `local_int` 并累加成 `total_int`。
- [ ] 能写出手动汇总中的核心调用：`MPI_Send(&local_int, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD)`。
- [ ] 能写出手动汇总中的核心调用：`MPI_Recv(&local_int, 1, MPI_DOUBLE, source, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE)`。
- [ ] 能说明多数 MPI 实现只允许 `MPI_COMM_WORLD` 中 0 号进程访问 `stdin`。
- [ ] 能说明输入通常由 0 号进程读取，再发送或广播给其他进程。
- [ ] 能说明输出若要有序，通常由 0 号进程汇总后打印。

---

## 七、集合通信

- [ ] 能定义 collective communication：communicator 中所有进程共同参与的通信。
- [ ] 能说明集合通信代表函数：`MPI_Reduce`、`MPI_Allreduce`、`MPI_Bcast`、`MPI_Scatter`、`MPI_Gather`、`MPI_Allgather`。
- [ ] 能说明 collective function 必须由 communicator 中所有进程调用。
- [ ] 能说明 collective 的各进程参数必须 compatible。
- [ ] 能说明不能用一个进程的 `MPI_Reduce` 去匹配另一个进程的 `MPI_Recv`。
- [ ] 能说明点对点通信按 tag 和 communicator 匹配。
- [ ] 能说明集合通信不使用 tag，而按 communicator 和调用顺序匹配。
- [ ] 能写出梯形法用 `MPI_Reduce` 替代手动汇总：`MPI_Reduce(&local_int, &total_int, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD)`。
- [ ] 能说明 `MPI_Reduce` 把结果归约到 root。
- [ ] 能说明 `MPI_Reduce` 的 `output_data_p` 只在 root 上真正有意义。
- [ ] 能说明非 root 进程仍然要传入 `output_data_p` 实参，可以是 `NULL`。
- [ ] 能说明多次 `MPI_Reduce` 按调用顺序匹配，不按变量名匹配。
- [ ] 能记住 PPT 例子中直觉误判是 `b=3, d=6`。
- [ ] 能记住 PPT 例子中正确结果是 `b=4, d=5`。
- [ ] 能说明 `MPI_Allreduce` 等价于“归约 + 把结果给所有进程”。
- [ ] 能说明 `MPI_Bcast` 是 root 把数据广播给所有进程。
- [ ] 能说明 `MPI_Bcast` 不是只有 root 调用，而是所有进程都调用。
- [ ] 能写出用 `MPI_Bcast` 读输入的三句：广播 `a_p`、`b_p`、`n_p`。
- [ ] 能说明 tree-structured global sum 可以减少 root 汇总压力。
- [ ] 能说明 tree-structured broadcast 可以按树形扩散，而不是 root 逐个发送。

---

## 八、Reduction operators 必背

- [ ] 能说明 `MPI_MAX` 是 maximum。
- [ ] 能说明 `MPI_MIN` 是 minimum。
- [ ] 能说明 `MPI_SUM` 是 sum。
- [ ] 能说明 `MPI_PROD` 是 product。
- [ ] 能说明 `MPI_LAND` 是 logical and。
- [ ] 能说明 `MPI_BAND` 是 bitwise and。
- [ ] 能说明 `MPI_LOR` 是 logical or。
- [ ] 能说明 `MPI_BOR` 是 bitwise or。
- [ ] 能说明 `MPI_LXOR` 是 logical exclusive or。
- [ ] 能说明 `MPI_BXOR` 是 bitwise exclusive or。
- [ ] 能说明 `MPI_MAXLOC` 是 maximum and location of maximum。
- [ ] 能说明 `MPI_MINLOC` 是 minimum and location of minimum。

---

## 九、数据分布、向量加法与矩阵向量乘法

- [ ] 能说明并行程序首先要决定数据如何分给进程。
- [ ] 能定义 block partitioning：连续数据块分给同一进程。
- [ ] 能定义 cyclic partitioning：元素按 round-robin 分给进程。
- [ ] 能定义 block-cyclic partitioning：以块为单位做 cyclic distribution。
- [ ] 能说明 block partitioning 简单，适合负载均匀且访问连续的场景。
- [ ] 能说明 cyclic/block-cyclic 更适合元素或块工作量不均匀的场景。
- [ ] 能写出串行向量加法：`z[i] = x[i] + y[i]`。
- [ ] 能说明并行向量加法中每个进程只保存 `local_x`、`local_y`、`local_z`。
- [ ] 能说明 `MPI_Scatter` 是 root 把完整数组分发成各进程局部块。
- [ ] 能说明 `MPI_Scatter` 中非 root 进程的发送缓冲区不真正使用，但仍要调用函数。
- [ ] 能说明 `MPI_Gather` 是各进程把局部块收集到 root。
- [ ] 能说明 `MPI_Gather` 按 rank 顺序拼接到 root 的接收缓冲区。
- [ ] 能说明打印分布式向量时可先 `MPI_Gather` 到 0 号进程再打印。
- [ ] 能说明 `MPI_Allgather` 会把所有进程局部数据拼接后放到每个进程。
- [ ] 能说明 `MPI_Allgather` 没有 destination process 参数。
- [ ] 能写出矩阵向量乘法目标：`y = A x`。
- [ ] 能说明 `y_i` 是矩阵 `A` 第 `i` 行与向量 `x` 的 dot product。
- [ ] 能说明 C style arrays 是 row-major layout。
- [ ] 能写出一维数组模拟矩阵索引：`A[i][j]` 等价于 `A[i*n+j]`。
- [ ] 能说明 MPI 矩阵向量乘法中每个进程保存局部矩阵 `local_A` 和局部向量段 `local_x`。
- [ ] 能说明计算任意一行 `A` 与 `x` 的点积需要完整 `x`。
- [ ] 能说明 MPI 矩阵向量乘法先用 `MPI_Allgather` 得到完整 `x`，再计算局部 `local_y`。

---

## 十、MPI 派生数据类型

- [ ] 能说明 MPI derived datatypes 用于表示内存中的任意数据项集合。
- [ ] 能说明派生类型记录每个数据项的 basic MPI datatype。
- [ ] 能说明派生类型记录每个数据项相对起始地址的 displacement。
- [ ] 能说明发送函数可根据派生类型从内存中收集不连续、不同类型的数据。
- [ ] 能说明接收函数可根据派生类型把数据放回正确位置。
- [ ] 能说明梯形法输入 `a,b,n` 中 `a` 和 `b` 是 `double`，`n` 是 `int`。
- [ ] 能说明 `a,b,n` 类型不同、内存位置不一定连续，因此适合用派生类型一次广播。
- [ ] 能说明 `MPI_Type_create_struct` 用于构建结构型派生类型。
- [ ] 能说明 `array_of_blocklengths` 表示每个块有几个元素。
- [ ] 能说明 `array_of_displacements` 表示每个块相对起始地址的位移。
- [ ] 能说明 `array_of_types` 表示每个块的 MPI 基本类型。
- [ ] 能说明 `MPI_Get_address(location, &addr)` 用于获取地址。
- [ ] 能说明 `MPI_Aint` 是足以保存地址的整数类型。
- [ ] 能说明 `MPI_Type_commit(&type)` 用于提交派生类型，之后才能通信。
- [ ] 能说明 `MPI_Type_free(&type)` 用于释放派生类型。
- [ ] 能写出构建 `a,b,n` 派生类型时 blocklengths 是 `{1,1,1}`。
- [ ] 能写出构建 `a,b,n` 派生类型时 types 是 `{MPI_DOUBLE, MPI_DOUBLE, MPI_INT}`。
- [ ] 能说明 displacement 可用 `b_addr - a_addr`、`n_addr - a_addr` 计算。
- [ ] 能说明用派生类型广播时起始地址是 `a_p`。

---

## 十一、性能评价与可扩展性

- [ ] 能说明 `MPI_Wtime()` 返回秒级 wall-clock time。
- [ ] 能说明并行程序计时通常关注 elapsed parallel time。
- [ ] 能说明并行程序总运行时间由最慢进程决定。
- [ ] 能说明常用 `MPI_Reduce(..., MPI_MAX, ...)` 汇总各进程 elapsed time。
- [ ] 能说明 `MPI_Barrier(comm)` 用于同步 communicator 中所有进程。
- [ ] 能说明 `MPI_Barrier` 可用于计时前同步进程。
- [ ] 能说明 `MPI_Barrier` 是同步工具，不是数据通信工具。
- [ ] 能写出 speedup：`S(n,p) = T_serial(n) / T_parallel(n,p)`。
- [ ] 能说明 speedup 表示并行程序相对串行程序快了多少倍。
- [ ] 能写出 efficiency：`E(n,p) = S(n,p) / p = T_serial(n) / [p*T_parallel(n,p)]`。
- [ ] 能说明 efficiency 表示每个进程平均贡献了多少理想加速能力。
- [ ] 能说明矩阵向量乘法表中问题规模越大，speedup 越接近进程数。
- [ ] 能说明矩阵向量乘法表中问题规模越大，efficiency 越高。
- [ ] 能记住 order 1024、16 进程时 efficiency 只有 `0.15`。
- [ ] 能记住 order 16384、16 进程时 efficiency 约 `0.97`。
- [ ] 能定义 scalability：随进程数增加而增加问题规模，同时效率不下降。
- [ ] 能定义 strong scalability：不增加问题规模也能维持常数效率。
- [ ] 能定义 weak scalability：问题规模随进程数同比增加时能维持常数效率。

---

## 十二、并行排序：Odd-even transposition sort

- [ ] 能说明并行排序问题中有 `n` 个 keys 和 `p=comm_sz` 个进程。
- [ ] 能说明每个进程通常分到 `n/p` 个 keys。
- [ ] 能说明并行排序结束后每个进程内部 keys 要递增有序。
- [ ] 能说明并行排序结束后进程之间也要全局有序。
- [ ] 能说明若 `0 <= q < r < p`，进程 `q` 中每个 key 都应小于等于进程 `r` 中每个 key。
- [ ] 能说明 odd-even transposition sort 的基础直觉来自相邻 compare-swap。
- [ ] 能说明 even phase 比较 `(0,1),(2,3),(4,5),...`。
- [ ] 能说明 odd phase 比较 `(1,2),(3,4),(5,6),...`。
- [ ] 能根据例子 `5,9,4,3` 解释奇偶 phase 如何逐步排序。
- [ ] 能说明并行奇偶排序中每个进程先 sort local keys。
- [ ] 能说明每个 phase 中进程根据 phase 奇偶和 rank 奇偶确定 partner。
- [ ] 能说明 rank 小的进程保留较小 keys，rank 大的进程保留较大 keys。
- [ ] 能说明边界进程 partner 越界时设为 `MPI_PROC_NULL`。
- [ ] 能写出 even phase 中 odd rank 的 partner 是 `my_rank - 1`。
- [ ] 能写出 even phase 中 even rank 的 partner 是 `my_rank + 1`。
- [ ] 能写出 odd phase 中 odd rank 的 partner 是 `my_rank + 1`。
- [ ] 能写出 odd phase 中 even rank 的 partner 是 `my_rank - 1`。
- [ ] 能说明 parallel odd-even sort 的运行时间表显示进程数增加时排序时间明显下降。
- [ ] 能记住 3200k keys 时，时间从约 1800 ms 降到约 130 ms。

---

## 十三、MPI 程序安全性

- [ ] 能说明 MPI 标准允许 `MPI_Send` 把消息复制到 buffer 后返回。
- [ ] 能说明 MPI 标准也允许 `MPI_Send` 阻塞到 matching receive 开始。
- [ ] 能说明小消息可能被 MPI buffer，大消息可能阻塞。
- [ ] 能说明不同实现、不同消息大小下，同样的 `MPI_Send` 可能表现不同。
- [ ] 能定义 deadlock：每个进程都阻塞，等待永远不会发生的事件。
- [ ] 能说明所有进程都先 blocking send、没有进程先 receive 时可能 deadlock。
- [ ] 能定义 unsafe MPI program：正确性依赖 MPI 提供 buffering 的程序。
- [ ] 能说明 unsafe 程序可能小输入能跑，大输入或换实现就 hang/crash。
- [ ] 能说明 `MPI_Ssend` 是 synchronous send。
- [ ] 能说明 `MPI_Ssend` 保证阻塞，直到匹配 receive 开始。
- [ ] 能说明把 `MPI_Send` 换成 `MPI_Ssend` 可帮助暴露潜在不安全通信。
- [ ] 能说明安全 ring communication 可让部分进程先 send、部分进程先 receive。
- [ ] 能说明奇偶 rank 采用相反顺序可以打破环形等待。
- [ ] 能说明 `MPI_Sendrecv` 在一个调用中执行 blocking send 和 receive。
- [ ] 能说明 `MPI_Sendrecv` 由 MPI 调度，可避免相邻交换或环形通信死锁。
- [ ] 能说明 `MPI_Sendrecv` 适合 parallel odd-even sort 中相邻进程交换 keys。

---

## 十四、常见判断题与易错点

- [ ] 一个进程调用 `MPI_Reduce`，另一个进程调用 `MPI_Recv` 可以匹配。错误。
- [ ] collective communication 也用 tag 匹配。错误。
- [ ] collective communication 按 communicator 和调用顺序匹配。正确。
- [ ] `MPI_Reduce` 的输出缓冲区只在 root 上有意义。正确。
- [ ] 非 root 进程可以完全省略 `output_data_p` 这个参数。错误。
- [ ] `MPI_Allgather` 需要指定 destination process。错误。
- [ ] `MPI_Bcast` 只需要 root 调用。错误。
- [ ] 多次 `MPI_Reduce` 按变量名匹配。错误。
- [ ] `MPI_Recv` 会一直阻塞直到收到匹配消息。正确。
- [ ] `MPI_Send` 总是会立即返回。错误。
- [ ] 小消息可能被 MPI buffer，大消息可能阻塞。正确。
- [ ] 程序只要在当前机器上能跑，就一定是 safe。错误。
- [ ] 依赖 `MPI_Send` buffering 才能正确执行的程序是 unsafe。正确。
- [ ] 所有进程先同步阻塞 send、再 receive，可能死锁。正确。
- [ ] `MPI_Ssend` 可以帮助暴露潜在死锁。正确。
- [ ] `MPI_Sendrecv` 由 MPI 调度 send/receive，适合相邻交换。正确。
- [ ] 多个进程直接 `printf` 时输出顺序一定固定。错误。
- [ ] 简单 `local_n=n/comm_sz` 默认不用考虑不能整除。错误。
- [ ] C 一维数组保存矩阵时 `A[i*n+j]` 对应第 `i` 行第 `j` 列。正确。
- [ ] 派生数据类型创建后不用 commit 就能通信。错误。

---

## 十五、一眼识别题型

- [ ] 看到 MPI 程序初始化空格，能填 `MPI_Init(NULL, NULL)` 或 `MPI_Init(&argc, &argv)`。
- [ ] 看到获取进程数空格，能填 `MPI_Comm_size(MPI_COMM_WORLD, &comm_sz)`。
- [ ] 看到获取当前进程编号空格，能填 `MPI_Comm_rank(MPI_COMM_WORLD, &my_rank)`。
- [ ] 看到 MPI 程序结束空格，能填 `MPI_Finalize()`。
- [ ] 看到非 0 号进程发 `local_int`，能填 `MPI_Send(..., MPI_DOUBLE, 0, 0, MPI_COMM_WORLD)`。
- [ ] 看到 0 号进程接收局部积分，能填 `MPI_Recv(..., source, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE)`。
- [ ] 看到全局求和到 0 号进程，能填 `MPI_Reduce(..., MPI_SUM, 0, MPI_COMM_WORLD)`。
- [ ] 看到 0 号进程读入 `a,b,n` 后发给所有进程，能想到 `MPI_Bcast`。
- [ ] 看到分发完整向量到局部向量，能想到 `MPI_Scatter`。
- [ ] 看到收集局部向量到 root，能想到 `MPI_Gather`。
- [ ] 看到每个进程都需要完整 `x`，能想到 `MPI_Allgather`。
- [ ] 看到 `a,b,n` 类型不同但要一次广播，能想到 MPI derived datatype。
- [ ] 看到并行计时取总时间，能想到 `MPI_Reduce(..., MPI_MAX, ...)`。
- [ ] 看到相邻进程交换可能死锁，能想到 `MPI_Sendrecv`。
- [ ] 看到 odd-even sort 边界进程无 partner，能想到 `MPI_PROC_NULL`。

---

## 十六、本讲小结必须会背

- [ ] MPI 是 Message-Passing Interface，是 C/C++/Fortran 可调用的函数库。
- [ ] 分布式内存中每个进程有私有内存，进程间必须显式消息传递。
- [ ] `MPI_COMM_WORLD` 包含所有启动进程，`rank` 是进程编号。
- [ ] MPI 程序结构是 `MPI_Init` → MPI 主体 → `MPI_Finalize`。
- [ ] `MPI_Comm_size` 得进程数，`MPI_Comm_rank` 得当前 rank。
- [ ] `MPI_Send` 参数包括 buf、count、datatype、dest、tag、comm。
- [ ] `MPI_Recv` 参数包括 buf、count、datatype、source、tag、comm、status。
- [ ] `MPI_Recv` 阻塞，`MPI_Send` 是否阻塞取决于实现与消息大小。
- [ ] 点对点通信用 tag 匹配，集合通信不使用 tag。
- [ ] 集合通信按 communicator 和调用顺序匹配，所有进程都要调用。
- [ ] 梯形法公式是 `h=(b-a)/n`，端点半权重，内部点从 `1` 到 `n-1`。
- [ ] `MPI_Reduce` 做全局归约到 root，`MPI_Allreduce` 让所有进程得到结果。
- [ ] `MPI_Bcast` 是 root 广播，`MPI_Scatter` 是 root 分发，`MPI_Gather` 是收集到 root，`MPI_Allgather` 是收集给所有进程。
- [ ] 派生类型常用 `MPI_Type_create_struct`、`MPI_Get_address`、`MPI_Type_commit`、`MPI_Type_free`。
- [ ] Speedup 是 `T_serial / T_parallel`，Efficiency 是 `Speedup / p`。
- [ ] Scalable 表示增加问题规模时效率不下降。
- [ ] Strong scalability 不增加问题规模也保持效率。
- [ ] Weak scalability 随进程数同比增加问题规模保持效率。
- [ ] Odd-even sort 的 even phase 比较 `(0,1),(2,3)`，odd phase 比较 `(1,2),(3,4)`。
- [ ] Unsafe MPI program 是正确性依赖 `MPI_Send` buffering 的程序。
- [ ] `MPI_Ssend` 是同步发送，能暴露不安全通信。
- [ ] `MPI_Sendrecv` 同时发送和接收，由 MPI 调度避免死锁。

---

## 十七、逐页核对

- [ ] 第 1 页：主题是用 MPI 进行分布式内存编程。
- [ ] 第 2 页：参考资料是 Pacheco Chapter 3 Distributed-Memory Programming With MPI。
- [ ] 第 3 页：Roadmap 包括 first MPI program、common functions、trapezoidal rule、collectives、derived datatypes、performance、parallel sorting、safety。
- [ ] 第 4 页：Distributed memory system 图，每个 CPU 有私有 memory，通过 interconnect 通信。
- [ ] 第 5 页：Shared memory system 图，多个 CPU 通过 interconnect 访问共享 memory。
- [ ] 第 6 页：经典 Hello World 程序导入。
- [ ] 第 7 页：MPI 进程 rank 从 `0` 到 `p-1`。
- [ ] 第 8 页：第一个 MPI 程序包含 `MPI_Init`、`MPI_Comm_size`、`MPI_Comm_rank`、`MPI_Send`、`MPI_Recv`、`MPI_Finalize`。
- [ ] 第 9 页：编译命令 `mpicc -g -Wall -o mpi_hello mpi_hello.c`。
- [ ] 第 10 页：运行命令 `mpiexec -n`。
- [ ] 第 11 页：1 进程与 4 进程运行输出。
- [ ] 第 12 页：MPI 程序命名习惯、`mpi.h`、`MPI_` 前缀。
- [ ] 第 13 页：`MPI_Init` 与 `MPI_Finalize` 的作用。
- [ ] 第 14 页：MPI 程序基本框架，Init 前和 Finalize 后不做普通 MPI 调用。
- [ ] 第 15 页：Communicator 定义与 `MPI_COMM_WORLD`。
- [ ] 第 16 页：`MPI_Comm_size` 与 `MPI_Comm_rank`。
- [ ] 第 17 页：SPMD，单程序多数据，rank 0 可做不同工作。
- [ ] 第 18 页：`MPI_Send` 原型与 tag 作用。
- [ ] 第 19 页：MPI datatype 与 C datatype 对应表。
- [ ] 第 20 页：`MPI_Recv` 原型与接收缓冲区。
- [ ] 第 21 页：Message matching，source/dest、tag、communicator 匹配。
- [ ] 第 22 页：接收方可不知道数据量、发送方或 tag。
- [ ] 第 23 页：`MPI_Status`、`MPI_SOURCE`、`MPI_TAG`、`MPI_ERROR`。
- [ ] 第 24 页：`MPI_Get_count` 查询实际接收数量。
- [ ] 第 25 页：`MPI_Send` 行为实现相关，`MPI_Recv` 阻塞，不要假设实现。
- [ ] 第 26 页：梯形积分法主题页。
- [ ] 第 27 页：梯形法用多个梯形近似曲线下面积。
- [ ] 第 28 页：单个梯形的宽度 `h`，高度 `f(x_i)` 与 `f(x_{i+1})`。
- [ ] 第 29 页：梯形法公式 `h=(b-a)/n`，端点半权重。
- [ ] 第 30 页：串行梯形法伪代码，内部循环从 `i=1` 到 `n-1`。
- [ ] 第 31 页：并行化四步：partition、communication、aggregate、map。
- [ ] 第 32 页：并行梯形法伪代码：局部区间、局部积分、0 号汇总。
- [ ] 第 33 页：梯形法任务与通信：各任务计算梯形面积，最后求和。
- [ ] 第 34 页：第一版代码：初始化、局部区间与非 0 进程发送 `local_int`。
- [ ] 第 35 页：第一版代码：0 号进程接收并累加、打印结果、Finalize。
- [ ] 第 36 页：`Trap` 函数代码结构：端点半权重、内部点求和、乘以 `h`。
- [ ] 第 37 页：I/O：每个进程都打印会导致输出问题。
- [ ] 第 38 页：6 进程运行输出 unpredictable。
- [ ] 第 39 页：输入：多数 MPI 实现仅 0 号进程访问 `stdin`，0 号读后发送给其他进程。
- [ ] 第 40 页：用点对点通信实现 `Get_input`。
- [ ] 第 41 页：Collective communication 主题页。
- [ ] 第 42 页：Tree-structured communication 分阶段描述。
- [ ] 第 43 页：Tree-structured global sum 图。
- [ ] 第 44 页：Alternative tree-structured global sum 图。
- [ ] 第 45 页：Collective communication 与 point-to-point communication 定义。
- [ ] 第 46 页：`MPI_Reduce` 原型与局部积分/数组求和例子。
- [ ] 第 47 页：MPI 预定义归约操作表。
- [ ] 第 48 页：所有进程必须调用相同 collective，不能用 reduce 匹配 recv。
- [ ] 第 49 页：collective 参数必须 compatible，例如 root 不一致会出错。
- [ ] 第 50 页：`output_data_p` 只在 `dest_process` 使用，但所有进程要传实参。
- [ ] 第 51 页：点对点按 tag 和 communicator 匹配，collective 按 communicator 和调用顺序匹配。
- [ ] 第 52 页：多次 `MPI_Reduce` 示例导入。
- [ ] 第 53 页：直觉误判：以为 `b=3`、`d=6`。
- [ ] 第 54 页：正确结果：按调用顺序匹配，`b=4`、`d=5`。
- [ ] 第 55 页：`MPI_Allreduce`：所有进程都需要 global sum 时使用。
- [ ] 第 56 页：Global sum followed by distribution 图。
- [ ] 第 57 页：Butterfly-structured global sum 图。
- [ ] 第 58 页：Broadcast 定义：单个进程的数据发给 communicator 中所有进程。
- [ ] 第 59 页：Tree-structured broadcast 图。
- [ ] 第 60 页：使用 `MPI_Bcast` 的 `Get_input`。
- [ ] 第 61 页：Data distributions：计算 vector sum。
- [ ] 第 62 页：串行 vector addition。
- [ ] 第 63 页：12 分量向量在 3 个进程中的不同划分图。
- [ ] 第 64 页：Block、cyclic、block-cyclic partitioning 定义。
- [ ] 第 65 页：并行 vector addition。
- [ ] 第 66 页：`MPI_Scatter`：0 号读完整向量，只发送各进程所需部分。
- [ ] 第 67 页：Reading and distributing a vector：读入并 scatter。
- [ ] 第 68 页：`MPI_Gather`：把各进程向量块收集到 0 号进程。
- [ ] 第 69 页：Print a distributed vector 第 1 部分。
- [ ] 第 70 页：Print a distributed vector 第 2 部分。
- [ ] 第 71 页：`MPI_Allgather`：把各进程数据拼接后放到每个进程，无目标进程参数。
- [ ] 第 72 页：Matrix-vector multiplication：`y_i` 是 A 第 i 行与 x 的点积。
- [ ] 第 73 页：矩阵向量乘法的数据分布图。
- [ ] 第 74 页：串行矩阵向量乘法伪代码。
- [ ] 第 75 页：C style arrays 的行主序存储。
- [ ] 第 76 页：串行 matrix-vector multiplication 代码。
- [ ] 第 77 页：MPI matrix-vector multiplication function 第 1 部分：函数签名与变量。
- [ ] 第 78 页：MPI matrix-vector multiplication function 第 2 部分：`MPI_Allgather` 完整 x 后计算局部 y。
- [ ] 第 79 页：MPI derived datatypes 主题页。
- [ ] 第 80 页：派生类型用途：表示内存中不同类型、不同相对位置的数据集合。
- [ ] 第 81 页：派生类型形式化定义，梯形法输入例子。
- [ ] 第 82 页：`MPI_Type_create_struct` 构建不同基本类型元素组成的派生类型。
- [ ] 第 83 页：`MPI_Get_address` 与 `MPI_Aint`。
- [ ] 第 84 页：`MPI_Type_commit` 优化内部表示以用于通信。
- [ ] 第 85 页：`MPI_Type_free` 释放派生类型额外存储。
- [ ] 第 86 页：`Build_mpi_type` 第 1 部分：blocklengths、types、addresses、displacements。
- [ ] 第 87 页：`Build_mpi_type` 第 2 部分：计算 displacement，创建 struct type，commit。
- [ ] 第 88 页：用派生类型的 `Get_input`，一次 `MPI_Bcast` 广播 `a,b,n`。
- [ ] 第 89 页：Performance evaluation 主题页。
- [ ] 第 90 页：Elapsed parallel time，`MPI_Wtime` 返回秒数。
- [ ] 第 91 页：Elapsed serial time：无需 MPI 库，返回微秒级 elapsed time。
- [ ] 第 92 页：串行计时代码示意。
- [ ] 第 93 页：`MPI_Barrier` 定义：所有进程开始调用后才返回。
- [ ] 第 94 页：`MPI_Barrier` 代码/图示。
- [ ] 第 95 页：矩阵向量乘法串行/并行运行时间表。
- [ ] 第 96 页：Speedup 公式 `S(n,p)=T_serial(n)/T_parallel(n,p)`。
- [ ] 第 97 页：Efficiency 公式 `E(n,p)=S(n,p)/p`。
- [ ] 第 98 页：矩阵向量乘法 speedup 表。
- [ ] 第 99 页：矩阵向量乘法 efficiency 表。
- [ ] 第 100 页：Scalability 定义：增加问题规模保持效率。
- [ ] 第 101 页：Strong scalability 与 weak scalability 定义。
- [ ] 第 102 页：Parallel sorting algorithm 主题页。
- [ ] 第 103 页：并行排序问题定义：进程内有序，进程间全局有序。
- [ ] 第 104 页：串行 bubble sort。
- [ ] 第 105 页：Odd-even transposition sort：even phase 与 odd phase。
- [ ] 第 106 页：例子 `5,9,4,3` 经过多轮奇偶 phase 排序。
- [ ] 第 107 页：串行 odd-even transposition sort。
- [ ] 第 108 页：奇偶排序任务间通信图，任务按 `a[i]` 标号。
- [ ] 第 109 页：Parallel odd-even transposition sort。
- [ ] 第 110 页：并行奇偶排序伪代码：sort local keys、找 partner、交换、保留小/大一半。
- [ ] 第 111 页：`Compute_partner`：按 phase 奇偶和 rank 奇偶决定 partner，越界为 `MPI_PROC_NULL`。
- [ ] 第 112 页：MPI 标准允许 `MPI_Send` buffer 后返回或阻塞到 matching receive 开始。
- [ ] 第 113 页：MPI 实现可能按阈值从 buffering 切换到 blocking。
- [ ] 第 114 页：所有进程先 blocking send 会 deadlock。
- [ ] 第 115 页：依赖 MPI buffering 的程序是 unsafe。
- [ ] 第 116 页：`MPI_Ssend`：synchronous send，保证阻塞到 matching receive 开始。
- [ ] 第 117 页：重构 ring communication 以避免死锁。
- [ ] 第 118 页：5 进程安全通信图。
- [ ] 第 119 页：`MPI_Sendrecv`：一个调用中完成 blocking send 和 receive，由 MPI 调度避免 hang/crash。
- [ ] 第 120 页：`MPI_Sendrecv` 函数原型。
- [ ] 第 121 页：用安全通信实现 parallel odd-even transposition sort。
- [ ] 第 122 页：并行 odd-even sort 运行时间表。
- [ ] 第 123 页：总结：MPI 是 C/C++/Fortran 可调用库，communicator，SPMD。
- [ ] 第 124 页：总结：串行程序通常 deterministic，并行程序常不 deterministic，collective 涉及所有进程。
- [ ] 第 125 页：总结：wall clock time、speedup、efficiency。
- [ ] 第 126 页：总结：scalable 与 unsafe MPI program。
