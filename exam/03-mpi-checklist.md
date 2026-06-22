# 03 MPI 分布式内存编程 - 期末复习清单

> 对应笔记：[`notes/03-mpi.md`](../notes/03-mpi.md)  
> 对应 PPT：`03-MPI.pdf`，第 1-126 页。  
> 目标：把本讲可能以概念题、填空题、代码阅读题、伪代码题、计算题出现的内容压缩成考前 checklist。

---

## 1. 必须能口头解释的概念

- [ ] 分布式内存系统：每个 CPU/进程有私有 memory，通过 interconnect 通信。
- [ ] 共享内存系统：多个 CPU/core 访问同一块 memory。
- [ ] MPI 更贴近 distributed-memory programming，需要显式消息传递。
- [ ] rank：进程在 communicator 中的编号，范围 `0` 到 `p-1`。
- [ ] communicator：可以相互发送消息的一组进程。
- [ ] `MPI_COMM_WORLD`：`MPI_Init` 后默认包含所有启动进程的 communicator。
- [ ] SPMD：Single-Program Multiple-Data，同一份程序根据 rank 和数据执行不同分支。
- [ ] point-to-point communication：两个进程之间通信，例如 `MPI_Send`、`MPI_Recv`。
- [ ] collective communication：communicator 中所有进程参与的通信，例如 `MPI_Reduce`。
- [ ] tag：点对点通信中用于区分消息的标签。
- [ ] message matching：点对点通信按 source/dest、tag、communicator 等匹配。
- [ ] collective matching：集合通信不使用 tag，按 communicator 和调用顺序匹配。
- [ ] deterministic：相同输入得到相同输出；并行程序常常不完全 deterministic。
- [ ] unsafe MPI program：正确性依赖 `MPI_Send` buffering 的程序。
- [ ] scalability：随进程数增加可以扩大问题规模且效率不下降。
- [ ] strong scalability：不增加问题规模也保持效率。
- [ ] weak scalability：问题规模与进程数同比增加时保持效率。

---

## 2. 必须记住的 MPI 函数

### 2.1 程序生命周期

- [ ] `MPI_Init(&argc, &argv)` / `MPI_Init(NULL, NULL)`：初始化 MPI。
- [ ] `MPI_Finalize()`：结束 MPI 并清理。
- [ ] `MPI_Init` 前不要调用普通 MPI 函数。
- [ ] `MPI_Finalize` 后不要调用普通 MPI 函数。

### 2.2 communicator 信息

- [ ] `MPI_Comm_size(MPI_COMM_WORLD, &comm_sz)`：得到进程总数。
- [ ] `MPI_Comm_rank(MPI_COMM_WORLD, &my_rank)`：得到当前进程 rank。

### 2.3 点对点通信

- [ ] `MPI_Send(buf, count, datatype, dest, tag, comm)`：发送。
- [ ] `MPI_Recv(buf, count, datatype, source, tag, comm, status)`：接收。
- [ ] `MPI_Recv` 一定阻塞直到收到匹配消息。
- [ ] `MPI_Send` 是否阻塞取决于 MPI 实现、消息大小、buffer 策略。
- [ ] `MPI_STATUS_IGNORE`：不关心状态时使用。
- [ ] `MPI_Get_count(&status, datatype, &count)`：查询实际收到多少个元素。

### 2.4 集合通信

- [ ] `MPI_Reduce(input, output, count, datatype, op, root, comm)`：归约到 root。
- [ ] `MPI_Allreduce(input, output, count, datatype, op, comm)`：归约结果给所有进程。
- [ ] `MPI_Bcast(data, count, datatype, root, comm)`：root 广播给所有进程。
- [ ] `MPI_Scatter(sendbuf, sendcount, sendtype, recvbuf, recvcount, recvtype, root, comm)`：root 分发数据块。
- [ ] `MPI_Gather(sendbuf, sendcount, sendtype, recvbuf, recvcount, recvtype, root, comm)`：收集到 root。
- [ ] `MPI_Allgather(sendbuf, sendcount, sendtype, recvbuf, recvcount, recvtype, comm)`：收集到所有进程；没有 root/destination 参数。
- [ ] collective function 必须由 communicator 中所有进程调用。
- [ ] collective 的参数必须 compatible。

### 2.5 派生数据类型

- [ ] `MPI_Type_create_struct(...)`：构建结构型派生类型。
- [ ] `MPI_Get_address(location, &addr)`：取地址。
- [ ] `MPI_Aint`：足以保存地址的整数类型。
- [ ] `MPI_Type_commit(&type)`：提交类型，之后才能通信。
- [ ] `MPI_Type_free(&type)`：释放类型。

### 2.6 计时与同步

- [ ] `MPI_Wtime()`：返回秒级 wall-clock time。
- [ ] `MPI_Barrier(comm)`：所有进程到达后才返回。
- [ ] 并行计时通常关注最慢进程时间，因此可用 `MPI_Reduce(..., MPI_MAX, ...)` 汇总 elapsed time。

### 2.7 安全通信

- [ ] `MPI_Ssend`：synchronous send，保证阻塞直到匹配 receive 开始。
- [ ] `MPI_Sendrecv`：一个调用中执行 blocking send 和 receive，由 MPI 安排避免死锁。
- [ ] `MPI_PROC_NULL`：无通信伙伴时可作为空进程，通信调用安全返回。

---

## 3. MPI 数据类型对照

- [ ] `MPI_CHAR` ↔ `signed char`
- [ ] `MPI_SHORT` ↔ `signed short int`
- [ ] `MPI_INT` ↔ `signed int`
- [ ] `MPI_LONG` ↔ `signed long int`
- [ ] `MPI_LONG_LONG` ↔ `signed long long int`
- [ ] `MPI_UNSIGNED_CHAR` ↔ `unsigned char`
- [ ] `MPI_UNSIGNED_SHORT` ↔ `unsigned short int`
- [ ] `MPI_UNSIGNED` ↔ `unsigned int`
- [ ] `MPI_UNSIGNED_LONG` ↔ `unsigned long int`
- [ ] `MPI_FLOAT` ↔ `float`
- [ ] `MPI_DOUBLE` ↔ `double`
- [ ] `MPI_LONG_DOUBLE` ↔ `long double`
- [ ] `MPI_BYTE`：原始字节
- [ ] `MPI_PACKED`：打包数据

高频易错：`count` 是这种 datatype 的元素个数，不是字节数。

---

## 4. Reduction operators 必背表

- [ ] `MPI_MAX`：maximum
- [ ] `MPI_MIN`：minimum
- [ ] `MPI_SUM`：sum
- [ ] `MPI_PROD`：product
- [ ] `MPI_LAND`：logical and
- [ ] `MPI_BAND`：bitwise and
- [ ] `MPI_LOR`：logical or
- [ ] `MPI_BOR`：bitwise or
- [ ] `MPI_LXOR`：logical exclusive or
- [ ] `MPI_BXOR`：bitwise exclusive or
- [ ] `MPI_MAXLOC`：maximum and location of maximum
- [ ] `MPI_MINLOC`：minimum and location of minimum

---

## 5. 必须会写/看懂的代码骨架

### 5.1 MPI 基本框架

```c
#include <mpi.h>

int main(int argc, char* argv[]) {
    MPI_Init(&argc, &argv);

    /* MPI code */

    MPI_Finalize();
    return 0;
}
```

### 5.2 rank 与 comm_sz

```c
int my_rank, comm_sz;
MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);
MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);
```

### 5.3 Hello World 主从式打印

```c
if (my_rank != 0) {
    MPI_Send(greeting, strlen(greeting)+1, MPI_CHAR, 0, 0, MPI_COMM_WORLD);
} else {
    for (int q = 1; q < comm_sz; q++)
        MPI_Recv(greeting, MAX_STRING, MPI_CHAR, q, 0,
                 MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
```

### 5.4 梯形法局部区间

```c
h = (b-a)/n;
local_n = n/comm_sz;
local_a = a + my_rank*local_n*h;
local_b = local_a + local_n*h;
local_int = Trap(local_a, local_b, local_n, h);
```

### 5.5 梯形法手动汇总

```c
if (my_rank != 0) {
    MPI_Send(&local_int, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD);
} else {
    total_int = local_int;
    for (source = 1; source < comm_sz; source++) {
        MPI_Recv(&local_int, 1, MPI_DOUBLE, source, 0,
                 MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        total_int += local_int;
    }
}
```

### 5.6 梯形法 `MPI_Reduce` 汇总

```c
MPI_Reduce(&local_int, &total_int, 1, MPI_DOUBLE, MPI_SUM, 0,
           MPI_COMM_WORLD);
```

### 5.7 用 `MPI_Bcast` 读输入

```c
if (my_rank == 0) {
    scanf("%lf %lf %d", a_p, b_p, n_p);
}
MPI_Bcast(a_p, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Bcast(b_p, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Bcast(n_p, 1, MPI_INT,    0, MPI_COMM_WORLD);
```

### 5.8 矩阵向量乘法中的 `MPI_Allgather`

```c
x = malloc(n * sizeof(double));
MPI_Allgather(local_x, local_n, MPI_DOUBLE,
              x,       local_n, MPI_DOUBLE, comm);

for (local_i = 0; local_i < local_m; local_i++) {
    local_y[local_i] = 0.0;
    for (j = 0; j < n; j++)
        local_y[local_i] += local_A[local_i*n + j] * x[j];
}
free(x);
```

### 5.9 派生类型构建流程

```c
int array_of_blocklengths[3] = {1, 1, 1};
MPI_Datatype array_of_types[3] = {MPI_DOUBLE, MPI_DOUBLE, MPI_INT};
MPI_Aint a_addr, b_addr, n_addr;
MPI_Aint array_of_displacements[3] = {0};

MPI_Get_address(a_p, &a_addr);
MPI_Get_address(b_p, &b_addr);
MPI_Get_address(n_p, &n_addr);

array_of_displacements[1] = b_addr - a_addr;
array_of_displacements[2] = n_addr - a_addr;

MPI_Type_create_struct(3, array_of_blocklengths,
                       array_of_displacements, array_of_types,
                       input_mpi_t_p);
MPI_Type_commit(input_mpi_t_p);
```

### 5.10 Odd-even sort partner

```c
if (phase % 2 == 0) {              /* Even phase */
    if (my_rank % 2 != 0)          /* Odd rank */
        partner = my_rank - 1;
    else                           /* Even rank */
        partner = my_rank + 1;
} else {                           /* Odd phase */
    if (my_rank % 2 != 0)          /* Odd rank */
        partner = my_rank + 1;
    else                           /* Even rank */
        partner = my_rank - 1;
}

if (partner == -1 || partner == comm_sz)
    partner = MPI_PROC_NULL;
```

---

## 6. 必须会算的公式

### 6.1 梯形法

- [ ] `h = (b-a)/n`
- [ ] `x_i = a + i*h`
- [ ] 单个梯形：`Area_i = h/2 * [f(x_i) + f(x_{i+1})]`
- [ ] 总公式：`h * [f(x_0)/2 + f(x_1) + ... + f(x_{n-1}) + f(x_n)/2]`
- [ ] 串行循环：`i=1` 到 `n-1`。

### 6.2 矩阵向量乘法

- [ ] `y_i =` 矩阵 `A` 第 `i` 行与向量 `x` 的 dot product。
- [ ] C row-major 一维数组索引：`A[i][j]` 等价于 `A[i*n+j]`。

### 6.3 性能指标

- [ ] Speedup：`S(n,p) = T_serial(n) / T_parallel(n,p)`。
- [ ] Efficiency：`E(n,p) = S(n,p) / p = T_serial(n) / [p*T_parallel(n,p)]`。
- [ ] 并行总时间看最慢进程。

---

## 7. 集合通信易错判断题

- [ ] 一个进程调用 `MPI_Reduce`，另一个进程调用 `MPI_Recv` 可以匹配。错误。
- [ ] collective communication 也用 tag 匹配。错误。
- [ ] collective communication 按 communicator 和调用顺序匹配。正确。
- [ ] `MPI_Reduce` 的输出缓冲区只在 root 上有意义。正确。
- [ ] 非 root 进程可以完全省略 `output_data_p` 这个参数。错误；仍需传入实参，可为 `NULL`。
- [ ] `MPI_Allgather` 需要指定 destination process。错误。
- [ ] `MPI_Bcast` 只需要 root 调用。错误；所有进程都要调用。
- [ ] 多次 `MPI_Reduce` 按变量名匹配。错误；按调用顺序匹配。

---

## 8. 通信安全易错判断题

- [ ] `MPI_Recv` 会一直阻塞直到收到匹配消息。正确。
- [ ] `MPI_Send` 总是会立即返回。错误。
- [ ] 小消息可能被 MPI buffer，大消息可能阻塞。正确。
- [ ] 程序只要在当前机器上能跑，就一定是 safe。错误。
- [ ] 依赖 `MPI_Send` buffering 才能正确执行的程序是 unsafe。正确。
- [ ] 所有进程先同步阻塞 send、再 receive，可能死锁。正确。
- [ ] `MPI_Ssend` 可以帮助暴露潜在死锁。正确。
- [ ] `MPI_Sendrecv` 由 MPI 调度 send/receive，适合相邻交换。正确。

---

## 9. 数据分布与并行排序易错点

- [ ] block partitioning：连续数据块分给同一进程。
- [ ] cyclic partitioning：元素按 round-robin 分配。
- [ ] block-cyclic partitioning：以块为单位做 cyclic distribution。
- [ ] 并行排序结束后，不仅每个进程内部要有序，进程之间也要全局有序。
- [ ] odd-even transposition sort 有 even phase 和 odd phase。
- [ ] even phase 比较 `(0,1),(2,3),...`。
- [ ] odd phase 比较 `(1,2),(3,4),...`。
- [ ] 并行 odd-even sort 中，rank 小的进程保留较小 keys，rank 大的进程保留较大 keys。
- [ ] 边界进程 partner 越界时设为 `MPI_PROC_NULL`。

---

## 10. 表格数据需要认识的结论

### 10.1 Matrix-vector multiplication

从 PPT 运行时间、speedup、efficiency 表得到：

- [ ] `comm_sz` 增加时，运行时间通常下降。
- [ ] 问题规模越大，speedup 越接近进程数。
- [ ] 问题规模越大，efficiency 越高。
- [ ] 小问题在 16 个进程时 efficiency 很低，例如 order 1024 时只有 `0.15`。
- [ ] 大问题在 16 个进程时 efficiency 仍高，例如 order 16384 时约 `0.97`。

### 10.2 Parallel odd-even sort

从 PPT 运行时间表得到：

- [ ] processes 从 1 增加到 16，排序时间明显下降。
- [ ] 3200k keys 时，时间从 1800 ms 降到 130 ms。
- [ ] 大规模数据更能体现并行加速。

---

## 11. 一眼识别题型

### 11.1 代码填空

看到以下空格，大概率填：

- `MPI_Init(NULL, NULL);`
- `MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);`
- `MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);`
- `MPI_Finalize();`
- `MPI_Send(..., MPI_DOUBLE, 0, 0, MPI_COMM_WORLD);`
- `MPI_Recv(..., source, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);`
- `MPI_Reduce(&local_int, &total_int, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);`
- `MPI_Bcast(a_p, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);`
- `MPI_Allgather(local_x, local_n, MPI_DOUBLE, x, local_n, MPI_DOUBLE, comm);`

### 11.2 概念解释

高概率问法：

- [ ] 什么是 communicator？
- [ ] 什么是 rank？
- [ ] 什么是 SPMD？
- [ ] MPI 的点对点通信和集合通信有什么区别？
- [ ] 为什么并行程序输出可能不可预测？
- [ ] 为什么很多 MPI 实现只让 0 号进程读 `stdin`？
- [ ] 为什么 `MPI_Send` 的行为不能随便假设？
- [ ] 什么是 unsafe MPI program？
- [ ] strong scalability 和 weak scalability 的区别是什么？

### 11.3 伪代码题

高概率要求写出：

- [ ] 梯形法串行伪代码。
- [ ] 梯形法并行伪代码。
- [ ] tree-structured global sum 的步骤。
- [ ] 使用 `MPI_Bcast` 的 `Get_input`。
- [ ] 并行矩阵向量乘法的 Allgather + local rows 计算。
- [ ] odd-even transposition sort 的 phase 逻辑。
- [ ] `Compute_partner`。
- [ ] 用 `MPI_Sendrecv` 避免相邻交换死锁。

---

## 12. 最后 10 分钟速背版

1. MPI 是 Message-Passing Interface，是 C/C++/Fortran 可调用函数库。
2. 分布式内存中每个进程有私有内存，进程间显式消息传递。
3. `MPI_COMM_WORLD` 包含所有进程；`rank` 是进程编号。
4. 程序结构：`MPI_Init` → MPI 主体 → `MPI_Finalize`。
5. `MPI_Comm_size` 得进程数，`MPI_Comm_rank` 得当前 rank。
6. `MPI_Send` 参数：buf、count、datatype、dest、tag、comm。
7. `MPI_Recv` 参数：buf、count、datatype、source、tag、comm、status。
8. `MPI_Recv` 阻塞；`MPI_Send` 是否阻塞取决于实现与消息大小。
9. 点对点通信用 tag 匹配，集合通信不使用 tag。
10. 集合通信按 communicator 和调用顺序匹配，所有进程都要调用。
11. 梯形法：`h=(b-a)/n`，端点半权重，内部点从 `1` 到 `n-1`。
12. `MPI_Reduce` 做全局归约到 root，`MPI_Allreduce` 让所有进程得到结果。
13. `MPI_Bcast` 是 root 广播，`MPI_Scatter` 是 root 分发，`MPI_Gather` 是收集到 root，`MPI_Allgather` 是收集给所有进程。
14. 派生类型：`MPI_Type_create_struct`、`MPI_Get_address`、`MPI_Type_commit`、`MPI_Type_free`。
15. 性能：`Speedup = T_serial / T_parallel`，`Efficiency = Speedup / p`。
16. scalable：增加问题规模时效率不下降。
17. odd-even sort：even phase 比较 `(0,1),(2,3)`，odd phase 比较 `(1,2),(3,4)`。
18. unsafe 程序：依赖 `MPI_Send` buffering。
19. `MPI_Ssend` 同步发送，能暴露不安全通信。
20. `MPI_Sendrecv` 同时发送和接收，由 MPI 调度避免死锁。
