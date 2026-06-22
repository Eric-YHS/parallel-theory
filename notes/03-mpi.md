# 03 用 MPI 进行分布式内存编程

> 来源：`03-MPI.pdf`，题名为“用 MPI 进行分布式内存编程”，第 1-126 页。  
> 参考资料：Peter S. Pacheco，《并行程序设计导论》，Chapter 3 Distributed-Memory Programming With MPI。  
> 主线：本 PPT 从分布式内存模型出发，讲 MPI 程序的基本结构、点对点通信、梯形积分并行化、集合通信、数据分布、派生数据类型、性能评价、并行奇偶排序以及 MPI 程序安全性。

---

## 0. PPT 总目录与复习主线

PPT 的 Roadmap 明确列出 8 个模块：

1. Writing your first MPI program
2. Using the common MPI functions
3. The Trapezoidal Rule in MPI
4. Collective communication
5. MPI derived datatypes
6. Performance evaluation of MPI programs
7. Parallel sorting
8. Safety in MPI programs

一句话概括本讲：**MPI 是分布式内存并行程序的消息传递接口；每个进程有独立内存，通过 communicator、rank、tag、datatype、send/recv 或 collective 通信来协作。**

---

## 1. 分布式内存与共享内存

### 1.1 Distributed memory system

分布式内存系统中：

- 每个处理器/进程有自己的私有内存。
- 不同处理器之间通过 interconnect 通信。
- 一个进程不能直接读写另一个进程的内存。
- 进程间交换数据必须显式发送消息。

可以理解为：每个人各有一本草稿纸，想让别人知道自己的数据，必须把数据“发过去”。

### 1.2 Shared memory system

共享内存系统中：

- 多个 CPU/core 通过 interconnect 访问同一块 memory。
- 线程/处理器之间可以通过共享变量交换数据。
- 程序员仍然要考虑同步、互斥、数据竞争等问题，但通信形式不是显式消息传递。

### 1.3 MPI 对应的模型

本讲的 MPI 主要服务于 **distributed-memory programming**。虽然 MPI 也可以在单机多核上运行，但它的抽象仍然是“多个独立进程 + 消息传递”。

---

## 2. 第一个 MPI 程序

### 2.1 进程编号：rank

MPI 中通常用非负整数 rank 标识进程：

- 如果共有 `p` 个进程，则进程编号为 `0, 1, 2, ..., p-1`。
- rank 经常用于决定每个进程执行不同分支。
- rank 0 常被用作主进程：读输入、汇总结果、打印输出。

### 2.2 Hello World 程序结构

PPT 的第一个 MPI 程序大意如下：

```c
#include <stdio.h>
#include <string.h>   /* For strlen */
#include <mpi.h>      /* For MPI functions, etc. */

const int MAX_STRING = 100;

int main(void) {
    char greeting[MAX_STRING];
    int comm_sz;   /* Number of processes */
    int my_rank;   /* My process rank */

    MPI_Init(NULL, NULL);
    MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);
    MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);

    if (my_rank != 0) {
        sprintf(greeting, "Greetings from process %d of %d!", my_rank, comm_sz);
        MPI_Send(greeting, strlen(greeting)+1, MPI_CHAR, 0, 0, MPI_COMM_WORLD);
    } else {
        printf("Greetings from process %d of %d!\n", my_rank, comm_sz);
        for (int q = 1; q < comm_sz; q++) {
            MPI_Recv(greeting, MAX_STRING, MPI_CHAR, q, 0,
                     MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            printf("%s\n", greeting);
        }
    }

    MPI_Finalize();
    return 0;
}
```

核心逻辑：

- 所有进程运行同一份程序。
- 非 0 号进程把字符串发给 0 号进程。
- 0 号进程先打印自己的 greeting，再依次接收并打印其他进程的 greeting。

### 2.3 编译命令

```bash
mpicc -g -Wall -o mpi_hello mpi_hello.c
```

含义：

- `mpicc`：MPI 的 C 编译 wrapper script。
- `-g`：产生调试信息。
- `-Wall`：打开所有常见 warning。
- `-o mpi_hello`：指定可执行文件名，避免默认生成 `a.out`。
- `mpi_hello.c`：源文件。

### 2.4 运行命令

```bash
mpiexec -n <number of processes> <executable>
mpiexec -n 1 ./mpi_hello
mpiexec -n 4 ./mpi_hello
```

示例输出：

```text
mpiexec -n 1 ./mpi_hello
Greetings from process 0 of 1 !

mpiexec -n 4 ./mpi_hello
Greetings from process 0 of 4 !
Greetings from process 1 of 4 !
Greetings from process 2 of 4 !
Greetings from process 3 of 4 !
```

注意：多进程输出不一定天然有序。这个例子通过 0 号进程统一接收并打印，才得到有序输出。

---

## 3. MPI 程序的基本组成

### 3.1 MPI 程序的语言与命名习惯

PPT 强调：

- MPI 程序可以用 C 编写。
- 程序仍然有 `main`。
- 可以使用普通 C 头文件，例如 `stdio.h`、`string.h`。
- 必须加入 `#include <mpi.h>`。
- MPI 定义的标识符以 `MPI_` 开头。
- 下划线后第一个字母通常大写。
- 这种命名习惯用于函数名和 MPI 定义类型，目的是避免与用户代码混淆。

### 3.2 `MPI_Init`

作用：告诉 MPI 进行所有必要初始化。

```c
int MPI_Init(int* argc_p, char*** argv_p);
```

PPT 中也使用简化写法：

```c
MPI_Init(NULL, NULL);
```

规则：

- 所有 MPI 调用必须放在 `MPI_Init` 之后，除极少数特殊函数外。
- `MPI_Init` 之前不要调用普通 MPI 通信函数。

### 3.3 `MPI_Finalize`

作用：告诉 MPI 程序结束，清理本程序分配的 MPI 相关资源。

```c
int MPI_Finalize(void);
```

规则：

- `MPI_Finalize` 之后不要再调用普通 MPI 函数。
- 典型 MPI 程序骨架：

```c
#include <mpi.h>

int main(int argc, char* argv[]) {
    /* No MPI calls before this */
    MPI_Init(&argc, &argv);

    /* MPI program body */

    MPI_Finalize();
    /* No MPI calls after this */
    return 0;
}
```

### 3.4 Communicator

Communicator 是一组可以互相发送消息的进程集合。

PPT 中的关键点：

- `MPI_Init` 会定义一个包含程序启动时创建的所有进程的 communicator。
- 这个默认 communicator 叫 `MPI_COMM_WORLD`。
- 后续大多数例子都使用 `MPI_COMM_WORLD`。

### 3.5 `MPI_Comm_size`

作用：得到 communicator 中进程总数。

```c
int MPI_Comm_size(MPI_Comm comm, int* comm_sz_p);
```

常用写法：

```c
int comm_sz;
MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);
```

### 3.6 `MPI_Comm_rank`

作用：得到调用该函数的当前进程在 communicator 中的 rank。

```c
int MPI_Comm_rank(MPI_Comm comm, int* my_rank_p);
```

常用写法：

```c
int my_rank;
MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);
```

### 3.7 SPMD

SPMD = **Single-Program Multiple-Data**。

PPT 的解释：

- 我们只编译一份程序。
- 所有进程都运行这份程序。
- 通过 `if-else` 等分支，让不同 rank 做不同事情。
- 例如 Hello World 中，rank 0 负责接收和打印，其他进程负责发送。

SPMD 的关键不是“每个进程执行完全相同的语句”，而是“同一份程序根据 rank 和数据走不同路径”。

---

## 4. 点对点通信：`MPI_Send` 与 `MPI_Recv`

### 4.1 `MPI_Send`

PPT 给出的函数原型：

```c
int MPI_Send(
    void*        msg_buf_p,   /* in */
    int          msg_size,    /* in */
    MPI_Datatype msg_type,    /* in */
    int          dest,        /* in */
    int          tag,         /* in */
    MPI_Comm     communicator /* in */
);
```

参数含义：

- `msg_buf_p`：发送缓冲区起始地址。
- `msg_size`：发送多少个元素，不是字节数。
- `msg_type`：每个元素的 MPI 数据类型。
- `dest`：目标进程 rank。
- `tag`：消息标签，用于区分其他条件相同的消息。
- `communicator`：通信所在的进程集合。

### 4.2 `MPI_Recv`

PPT 给出的函数原型：

```c
int MPI_Recv(
    void*        msg_buf_p,   /* out */
    int          buf_size,    /* in */
    MPI_Datatype buf_type,    /* in */
    int          source,      /* in */
    int          tag,         /* in */
    MPI_Comm     communicator,/* in */
    MPI_Status*  status_p     /* out */
);
```

参数含义：

- `msg_buf_p`：接收缓冲区起始地址。
- `buf_size`：接收缓冲区最多能容纳多少个 `buf_type` 元素。
- `buf_type`：接收元素类型。
- `source`：期望的发送方 rank。
- `tag`：期望的消息标签。
- `communicator`：通信所在 communicator。
- `status_p`：返回消息状态，可查看实际来源、tag、错误等信息。

### 4.3 MPI 基本数据类型

PPT 表格列出的常见 MPI datatype 与 C datatype 对应关系：

| MPI datatype | C datatype |
|---|---|
| `MPI_CHAR` | `signed char` |
| `MPI_SHORT` | `signed short int` |
| `MPI_INT` | `signed int` |
| `MPI_LONG` | `signed long int` |
| `MPI_LONG_LONG` | `signed long long int` |
| `MPI_UNSIGNED_CHAR` | `unsigned char` |
| `MPI_UNSIGNED_SHORT` | `unsigned short int` |
| `MPI_UNSIGNED` | `unsigned int` |
| `MPI_UNSIGNED_LONG` | `unsigned long int` |
| `MPI_FLOAT` | `float` |
| `MPI_DOUBLE` | `double` |
| `MPI_LONG_DOUBLE` | `long double` |
| `MPI_BYTE` | 原始字节 |
| `MPI_PACKED` | 打包数据 |

易错点：`count` 是“元素个数”，类型由 `MPI_Datatype` 决定，不是手写 `sizeof` 后的字节数。

### 4.4 Message matching

一条发送消息和一个接收调用要匹配，至少要看：

- communicator 是否一致。
- 发送方/接收方是否对应。
- tag 是否一致。
- datatype 与 count 是否兼容。

PPT 图示中：

- 进程 `q` 调用 `MPI_Send(..., dest=r, send_tag, send_comm)`。
- 进程 `r` 调用 `MPI_Recv(..., source=q, recv_tag, recv_comm, ...)`。
- `send_comm` 与 `recv_comm` 要匹配。
- `send_tag` 与 `recv_tag` 要匹配。

`tag` 的作用：区分其他条件相同的消息。例如同一对进程之间发送两类不同数据，可以用不同 tag。

### 4.5 接收方不知道消息信息怎么办

PPT 指出，接收方可以在不知道以下信息时接收消息：

- 消息中有多少数据。
- 消息来自哪个发送方。
- 消息 tag 是多少。

相关机制：

- 接收后通过 `MPI_Status` 查看实际来源和 tag。
- 通过 `MPI_Get_count` 查看实际收到多少个元素。

### 4.6 `MPI_Status`

`MPI_Status` 中 PPT 强调的字段：

```c
MPI_Status status;
status.MPI_SOURCE;
status.MPI_TAG;
```

PPT 中还列出：

- `MPI_SOURCE`：实际发送方。
- `MPI_TAG`：实际 tag。
- `MPI_ERROR`：错误状态。

如果不需要状态，可用：

```c
MPI_STATUS_IGNORE
```

### 4.7 `MPI_Get_count`

作用：根据 `MPI_Recv` 返回的 status 和 datatype，得到实际接收元素个数。

```c
int MPI_Get_count(
    MPI_Status*  status_p,  /* in */
    MPI_Datatype type,      /* in */
    int*         count_p    /* out */
);
```

### 4.8 `MPI_Send` / `MPI_Recv` 的行为与风险

PPT 强调：

- `MPI_Send` 的精确行为由 MPI 实现决定。
- `MPI_Send` 可能因为 buffer size、cutoff、blocking 策略不同而表现不同。
- `MPI_Recv` 一定会阻塞，直到收到匹配消息。
- 不要假设所有 MPI 实现行为完全一样。
- 结论：**Know your implementation; don’t make assumptions!**

---

## 5. MPI 中的梯形积分法

### 5.1 梯形法数学公式

目标：近似计算定积分

```text
∫_a^b f(x) dx
```

把区间 `[a,b]` 分成 `n` 个小区间，每个宽度：

```text
h = (b - a) / n
```

分点：

```text
x_0 = a
x_1 = a + h
x_2 = a + 2h
...
x_{n-1} = a + (n-1)h
x_n = b
```

一个梯形面积：

```text
Area_i = h/2 * [f(x_i) + f(x_{i+1})]
```

总和公式：

```text
Integral ≈ h * [ f(x_0)/2 + f(x_1) + f(x_2) + ... + f(x_{n-1}) + f(x_n)/2 ]
```

### 5.2 串行伪代码

```c
/* Input: a, b, n */
h = (b-a)/n;
approx = (f(a) + f(b))/2.0;
for (i = 1; i <= n-1; i++) {
    x_i = a + i*h;
    approx += f(x_i);
}
approx = h*approx;
```

PPT 第 30 页强调循环起点：端点 `a` 和 `b` 已经以半权重加入，因此循环应从内部点 `i=1` 到 `n-1`。

### 5.3 并行化四步

PPT 给出并行化梯形法的通用设计流程：

1. Partition problem solution into tasks.
2. Identify communication channels between tasks.
3. Aggregate tasks into composite tasks.
4. Map composite tasks to cores.

在梯形积分中：

- 任务：计算各个小梯形面积。
- 通信：局部积分结果需要汇总。
- 聚合：把若干连续小梯形分给一个进程。
- 映射：每个进程负责一个子区间。

### 5.4 并行伪代码

PPT 中的并行伪代码：

```text
Get a, b, n;
h = (b-a)/n;
local_n = n/comm_sz;

local_a = a + my_rank*local_n*h;
local_b = local_a + local_n*h;
local_integral = Trap(local_a, local_b, local_n, h);

if (my_rank != 0)
    Send local_integral to process 0;
else
    total_integral = local_integral;
    for (proc = 1; proc < comm_sz; proc++) {
        Receive local_integral from proc;
        total_integral += local_integral;
    }

if (my_rank == 0)
    print result;
```

重要假设：`n` 可以被 `comm_sz` 整除，否则 `local_n = n/comm_sz` 会遗漏或需要额外处理。PPT 例子默认使用简单整除版本。

### 5.5 第一版 MPI 实现的核心代码

核心变量：

```c
int my_rank, comm_sz, n = 1024, local_n;
double a = 0.0, b = 3.0, h, local_a, local_b;
double local_int, total_int;
int source;
```

初始化与任务划分：

```c
MPI_Init(NULL, NULL);
MPI_Comm_rank(MPI_COMM_WORLD, &my_rank);
MPI_Comm_size(MPI_COMM_WORLD, &comm_sz);

h = (b-a)/n;              /* h is the same for all processes */
local_n = n/comm_sz;      /* So is the number of trapezoids */

local_a = a + my_rank*local_n*h;
local_b = local_a + local_n*h;
local_int = Trap(local_a, local_b, local_n, h);
```

点对点汇总：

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

打印与结束：

```c
if (my_rank == 0) {
    printf("With n = %d trapezoids, our estimate\n", n);
    printf("of the integral from %f to %f = %.15e\n", a, b, total_int);
}
MPI_Finalize();
```

### 5.6 I/O 问题

PPT 强调两个 I/O 现象：

1. 如果每个进程都直接 `printf`，输出可能交错，顺序不可预测。
2. 多数 MPI 实现只允许 `MPI_COMM_WORLD` 中的 0 号进程访问 `stdin`。

因此：

- 输入通常由进程 0 读取。
- 进程 0 再把输入数据发送给其他进程。
- 输出如果要有序，也通常由进程 0 汇总后打印。

### 5.7 用点对点通信读取输入

PPT 的 `Get_input` 思路：

```c
void Get_input(int my_rank, int comm_sz, double* a_p, double* b_p, int* n_p) {
    if (my_rank == 0) {
        printf("Enter a, b, and n\n");
        scanf("%lf %lf %d", a_p, b_p, n_p);
        for (int dest = 1; dest < comm_sz; dest++) {
            MPI_Send(a_p, 1, MPI_DOUBLE, dest, 0, MPI_COMM_WORLD);
            MPI_Send(b_p, 1, MPI_DOUBLE, dest, 0, MPI_COMM_WORLD);
            MPI_Send(n_p, 1, MPI_INT,    dest, 0, MPI_COMM_WORLD);
        }
    } else {
        MPI_Recv(a_p, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        MPI_Recv(b_p, 1, MPI_DOUBLE, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
        MPI_Recv(n_p, 1, MPI_INT,    0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    }
}
```

---

## 6. 集合通信 Collective Communication

### 6.1 Tree-structured global sum

PPT 用 8 个进程的树形全局求和说明：

第一阶段：

- 1 发给 0，3 发给 2，5 发给 4，7 发给 6。
- 0、2、4、6 把收到的值加到本地值中。
- 2 发给 0，6 发给 4。
- 0、4 加上收到的值。

第二阶段：

- 4 把最新值发给 0。
- 0 加上收到的值。

核心意义：树形汇总比所有进程直接发给 0 更像 `O(log p)` 层次，而不是单点线性汇总。

### 6.2 Collective vs. Point-to-Point

PPT 定义：

- **Collective communication**：涉及 communicator 中所有进程的通信函数，例如 `MPI_Reduce`。
- **Point-to-point communication**：两个进程之间的通信函数，例如 `MPI_Send`、`MPI_Recv`。

重要规则：

1. communicator 中所有进程都必须调用同一个 collective function。
2. 不能用一个进程的 `MPI_Reduce` 去匹配另一个进程的 `MPI_Recv`。
3. collective 的各进程参数必须 compatible。
4. `MPI_Reduce` 中的 `output_data_p` 只在 `dest_process` 上真正使用，但所有进程都必须传入对应实参，即便只是 `NULL`。
5. 点对点通信按 tag 和 communicator 匹配。
6. 集合通信不使用 tag，只根据 communicator 和调用顺序匹配。

### 6.3 `MPI_Reduce`

函数原型：

```c
int MPI_Reduce(
    void*        input_data_p,   /* in */
    void*        output_data_p,  /* out */
    int          count,          /* in */
    MPI_Datatype datatype,       /* in */
    MPI_Op       operator,       /* in */
    int          dest_process,   /* in */
    MPI_Comm     comm            /* in */
);
```

梯形法中替代手写 send/recv 汇总：

```c
MPI_Reduce(&local_int, &total_int, 1, MPI_DOUBLE, MPI_SUM, 0,
           MPI_COMM_WORLD);
```

数组归约例子：

```c
double local_x[N], sum[N];
MPI_Reduce(local_x, sum, N, MPI_DOUBLE, MPI_SUM, 0,
           MPI_COMM_WORLD);
```

### 6.4 MPI 预定义 reduction operators

| Operation value | Meaning |
|---|---|
| `MPI_MAX` | Maximum |
| `MPI_MIN` | Minimum |
| `MPI_SUM` | Sum |
| `MPI_PROD` | Product |
| `MPI_LAND` | Logical and |
| `MPI_BAND` | Bitwise and |
| `MPI_LOR` | Logical or |
| `MPI_BOR` | Bitwise or |
| `MPI_LXOR` | Logical exclusive or |
| `MPI_BXOR` | Bitwise exclusive or |
| `MPI_MAXLOC` | Maximum and location of maximum |
| `MPI_MINLOC` | Minimum and location of minimum |

### 6.5 多次 `MPI_Reduce` 的匹配顺序

PPT 的例子说明：集合通信不按变量名匹配，而按调用顺序匹配。

假设每个进程都调用两次 `MPI_Reduce`，operator 是 `MPI_SUM`，目标进程都是 0。

直觉上可能误以为：

- `b = 3`
- `d = 6`

但 PPT 指出：变量名与 `MPI_Reduce` 匹配无关，调用顺序决定匹配。最终：

```text
b = 1 + 2 + 1 = 4
d = 2 + 1 + 2 = 5
```

考试易错点：**collective communication 的匹配依据是 communicator + call order，不是 tag，也不是变量名。**

### 6.6 `MPI_Allreduce`

用途：当所有进程都需要全局归约结果时使用。

PPT 描述：

- 有时所有进程都需要 global sum 才能继续后续计算。
- 可以先做 global sum，再把结果分发给所有进程。
- `MPI_Allreduce` 等价于“归约 + 广播结果”的效果。

常用形式：

```c
MPI_Allreduce(&local_value, &global_value, 1, MPI_DOUBLE, MPI_SUM,
              MPI_COMM_WORLD);
```

### 6.7 Broadcast

Broadcast：一个进程拥有的数据发送给 communicator 中所有进程。

典型函数：

```c
int MPI_Bcast(
    void*        data_p,
    int          count,
    MPI_Datatype datatype,
    int          source_proc,
    MPI_Comm     comm
);
```

PPT 用 tree-structured broadcast 图示说明：广播也可以按树形结构扩散，而不是源进程逐个发送。

### 6.8 用 `MPI_Bcast` 改写 `Get_input`

PPT 的版本：

```c
void Get_input(
    int     my_rank,  /* in */
    int     comm_sz,  /* in */
    double* a_p,      /* out */
    double* b_p,      /* out */
    int*    n_p       /* out */) {

    if (my_rank == 0) {
        printf("Enter a, b, and n\n");
        scanf("%lf %lf %d", a_p, b_p, n_p);
    }

    MPI_Bcast(a_p, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
    MPI_Bcast(b_p, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
    MPI_Bcast(n_p, 1, MPI_INT,    0, MPI_COMM_WORLD);
}
```

要点：所有进程都调用 `MPI_Bcast`，但只有 root 进程的数据是广播源。

---

## 7. 数据分布、向量加法与矩阵向量乘法

### 7.1 数据分布问题

PPT 从“Compute a vector sum”引出：并行程序首先要决定数据如何分给进程。

以 12 个向量分量、3 个进程为例，PPT 展示不同 partition 方式。

### 7.2 三种分区方式

| 分区方式 | 英文 | 含义 |
|---|---|---|
| 块划分 | Block partitioning | 把连续的数据块分给每个进程 |
| 循环划分 | Cyclic partitioning | 按 round-robin 把元素分给各进程 |
| 块循环划分 | Block-cyclic partitioning | 以“块”为单位做 cyclic distribution |

Block partitioning 更简单，适合负载均匀且访问连续的场景。Cyclic / block-cyclic 更适合单个元素或块工作量不均匀的情况。

### 7.3 向量加法串行版本

目标：

```text
x + y = z
```

串行伪代码：

```c
for (i = 0; i < n; i++)
    z[i] = x[i] + y[i];
```

### 7.4 向量加法并行版本

并行思路：

- 每个进程只保存局部 `local_x`、`local_y`、`local_z`。
- 每个进程计算自己的局部向量和。
- 如果需要完整结果，再收集到 0 号进程或所有进程。

局部计算：

```c
void Parallel_vector_sum(double local_x[], double local_y[], double local_z[],
                         int local_n) {
    for (int local_i = 0; local_i < local_n; local_i++)
        local_z[local_i] = local_x[local_i] + local_y[local_i];
}
```

### 7.5 `MPI_Scatter`

PPT 定义：`MPI_Scatter` 可用于 0 号进程读入完整向量，然后只把每个进程需要的分量发送给对应进程。

典型原型：

```c
int MPI_Scatter(
    void*        send_buf_p,
    int          send_count,
    MPI_Datatype send_type,
    void*        recv_buf_p,
    int          recv_count,
    MPI_Datatype recv_type,
    int          src_proc,
    MPI_Comm     comm
);
```

语义：root 的 `send_buf_p` 被切成若干块，每个进程收到一块到 `recv_buf_p`。

### 7.6 Reading and distributing a vector

PPT 的思路：

```c
void Read_vector(double local_a[], int local_n, int n,
                 char vec_name[], int my_rank, MPI_Comm comm) {
    double* a = NULL;

    if (my_rank == 0) {
        a = malloc(n * sizeof(double));
        printf("Enter the vector %s\n", vec_name);
        for (int i = 0; i < n; i++)
            scanf("%lf", &a[i]);
        MPI_Scatter(a, local_n, MPI_DOUBLE,
                    local_a, local_n, MPI_DOUBLE, 0, comm);
        free(a);
    } else {
        MPI_Scatter(a, local_n, MPI_DOUBLE,
                    local_a, local_n, MPI_DOUBLE, 0, comm);
    }
}
```

要点：所有进程都要调用 `MPI_Scatter`；非 root 进程的发送缓冲区参数不真正使用，但仍要传入。

### 7.7 `MPI_Gather`

PPT 定义：把向量所有分量收集到 0 号进程，然后 0 号进程可以处理完整向量。

典型原型：

```c
int MPI_Gather(
    void*        send_buf_p,
    int          send_count,
    MPI_Datatype send_type,
    void*        recv_buf_p,
    int          recv_count,
    MPI_Datatype recv_type,
    int          dest_proc,
    MPI_Comm     comm
);
```

语义：每个进程发送自己的局部块，root 按 rank 顺序拼接到 `recv_buf_p`。

### 7.8 Print a distributed vector

PPT 的打印分布式向量思路：

1. 每个进程有 `local_b`。
2. 用 `MPI_Gather` 把所有 `local_b` 收集到 0 号进程的完整数组 `b`。
3. 0 号进程负责打印。
4. 释放完整数组。

这样可以避免多个进程同时输出造成不可预测顺序。

### 7.9 `MPI_Allgather`

PPT 定义：

- `MPI_Allgather` 会把每个进程 `send_buf_p` 的内容拼接起来。
- 拼接结果存放到每个进程的 `recv_buf_p` 中。
- `recv_count` 表示从每个进程接收的数据量。
- `MPI_Allgather` 没有 destination process 参数，因为所有进程都得到结果。

典型形式：

```c
int MPI_Allgather(
    void*        send_buf_p,
    int          send_count,
    MPI_Datatype send_type,
    void*        recv_buf_p,
    int          recv_count,
    MPI_Datatype recv_type,
    MPI_Comm     comm
);
```

### 7.10 矩阵向量乘法数学形式

目标：

```text
y = A x
```

第 `i` 个分量：

```text
y_i = A[i,0]x_0 + A[i,1]x_1 + ... + A[i,n-1]x_{n-1}
```

即 `y_i` 是矩阵 `A` 的第 `i` 行与向量 `x` 的 dot product。

### 7.11 串行矩阵向量乘法伪代码

```c
for (i = 0; i < m; i++) {
    y[i] = 0.0;
    for (j = 0; j < n; j++)
        y[i] += A[i][j] * x[j];
}
```

### 7.12 C 风格数组存储

PPT 强调 C style arrays 是按行连续存储的 row-major layout。

二维矩阵如果用一维数组保存，则：

```c
A[i][j]  <=>  A[i*n + j]
```

这在矩阵向量乘法的局部矩阵 `local_A` 中很重要。

### 7.13 MPI 矩阵向量乘法函数

PPT 的函数接口：

```c
void Mat_vect_mult(
    double   local_A[],  /* in  */
    double   local_x[],  /* in  */
    double   local_y[],  /* out */
    int      local_m,    /* in  */
    int      n,          /* in  */
    int      local_n,    /* in  */
    MPI_Comm comm        /* in  */) {

    double* x;
    int local_i, j;
    int local_ok = 1;
```

核心过程：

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

为什么用 `MPI_Allgather`：

- 每个进程只持有 `x` 的一段 `local_x`。
- 计算任意一行 `A` 与 `x` 的点积需要完整 `x`。
- 因此先把所有 `local_x` 收集到每个进程的完整 `x`。

---

## 8. MPI 派生数据类型 Derived Datatypes

### 8.1 为什么需要派生类型

PPT 定义：派生数据类型用于表示内存中的任意数据项集合。它保存：

- 每个数据项的基本 MPI 类型。
- 每个数据项在内存中的相对位置 displacement。

发送函数知道这些信息后，可以在发送前从内存中收集这些数据项；接收函数也能把收到的数据放回正确位置。

### 8.2 形式化定义

派生数据类型形式上由以下内容组成：

- 一串 basic MPI datatypes。
- 每个 datatype 对应一个 displacement。

PPT 用梯形积分输入 `a, b, n` 举例：

- `a`：`double`
- `b`：`double`
- `n`：`int`

这三个变量类型不同，内存位置也不一定连续，因此可以建立一个派生类型一次广播。

### 8.3 `MPI_Type_create_struct`

作用：构建由不同基本类型元素组成的派生 datatype。

典型原型：

```c
int MPI_Type_create_struct(
    int           count,
    int           array_of_blocklengths[],
    MPI_Aint      array_of_displacements[],
    MPI_Datatype  array_of_types[],
    MPI_Datatype* new_type_p
);
```

参数含义：

- `count`：有多少个块。
- `array_of_blocklengths`：每个块有几个元素。
- `array_of_displacements`：每个块相对起始地址的位移。
- `array_of_types`：每个块的 MPI 基本类型。
- `new_type_p`：输出的新派生类型。

### 8.4 `MPI_Get_address`

作用：返回 `location_p` 引用的内存位置地址。

```c
int MPI_Get_address(void* location_p, MPI_Aint* address_p);
```

PPT 强调：`MPI_Aint` 是足够大、能存放系统地址的整数类型。

### 8.5 `MPI_Type_commit`

作用：让 MPI 实现优化 datatype 的内部表示，使其可用于通信函数。

```c
int MPI_Type_commit(MPI_Datatype* new_mpi_t_p);
```

创建派生类型后，必须 commit 才能在 send/bcast 等通信中使用。

### 8.6 `MPI_Type_free`

作用：派生类型用完后释放 MPI 额外存储。

```c
int MPI_Type_free(MPI_Datatype* old_mpi_t_p);
```

### 8.7 构建输入派生类型

PPT 的 `Build_mpi_type` 结构：

```c
void Build_mpi_type(
    double*       a_p,            /* in  */
    double*       b_p,            /* in  */
    int*          n_p,            /* in  */
    MPI_Datatype* input_mpi_t_p   /* out */) {

    int array_of_blocklengths[3] = {1, 1, 1};
    MPI_Datatype array_of_types[3] = {MPI_DOUBLE, MPI_DOUBLE, MPI_INT};
    MPI_Aint a_addr, b_addr, n_addr;
    MPI_Aint array_of_displacements[3] = {0};
```

计算地址与 displacement：

```c
MPI_Get_address(a_p, &a_addr);
MPI_Get_address(b_p, &b_addr);
MPI_Get_address(n_p, &n_addr);

array_of_displacements[1] = b_addr - a_addr;
array_of_displacements[2] = n_addr - a_addr;
```

创建并提交类型：

```c
MPI_Type_create_struct(3, array_of_blocklengths,
                       array_of_displacements, array_of_types,
                       input_mpi_t_p);
MPI_Type_commit(input_mpi_t_p);
```

### 8.8 用派生类型改写 `Get_input`

PPT 的版本：

```c
void Get_input(int my_rank, int comm_sz,
               double* a_p, double* b_p, int* n_p) {
    MPI_Datatype input_mpi_t;

    Build_mpi_type(a_p, b_p, n_p, &input_mpi_t);

    if (my_rank == 0) {
        printf("Enter a, b, and n\n");
        scanf("%lf %lf %d", a_p, b_p, n_p);
    }

    MPI_Bcast(a_p, 1, input_mpi_t, 0, MPI_COMM_WORLD);
    MPI_Type_free(&input_mpi_t);
}
```

关键点：广播起始地址是 `a_p`，派生类型用 displacement 描述 `b_p` 和 `n_p` 相对 `a_p` 的位置。

---

## 9. MPI 程序性能评价

### 9.1 Elapsed parallel time：`MPI_Wtime`

PPT 定义：返回从过去某个时间点到当前经过的秒数。

典型用法：

```c
double start, finish, local_elapsed, elapsed;

MPI_Barrier(comm);
start = MPI_Wtime();

/* code to be timed */

finish = MPI_Wtime();
local_elapsed = finish - start;
MPI_Reduce(&local_elapsed, &elapsed, 1, MPI_DOUBLE, MPI_MAX, 0, comm);
```

为什么常用最大值：并行程序总时间由最慢进程决定。

### 9.2 Elapsed serial time

PPT 说明：串行程序计时不需要链接 MPI 库。常见做法是使用系统计时函数，例如 `gettimeofday`，返回从过去某个点开始的微秒数。

典型思想：

```c
double Get_time(void) {
    struct timeval t;
    gettimeofday(&t, NULL);
    return t.tv_sec + t.tv_usec / 1000000.0;
}
```

### 9.3 `MPI_Barrier`

PPT 定义：确保 communicator 中所有进程都开始调用该函数之前，没有进程能从该函数返回。

```c
int MPI_Barrier(MPI_Comm comm);
```

用途：

- 计时前同步所有进程，避免某些进程提前进入被测代码。
- 强调 barrier 是同步工具，不是数据通信工具。

### 9.4 矩阵向量乘法运行时间表

单位：seconds。

| `comm_sz` | order 1024 | 2048 | 4096 | 8192 | 16384 |
|---:|---:|---:|---:|---:|---:|
| 1 | 4.1 | 16.0 | 64.0 | 270 | 1100 |
| 2 | 2.3 | 8.5 | 33.0 | 140 | 560 |
| 4 | 2.0 | 5.1 | 18.0 | 70 | 280 |
| 8 | 1.7 | 3.3 | 9.8 | 36 | 140 |
| 16 | 1.7 | 2.6 | 5.9 | 19 | 71 |

观察：问题规模越大，增加进程数带来的收益越接近理想；小规模下通信和同步开销明显。

### 9.5 Speedup

PPT 公式：

```text
S(n,p) = T_serial(n) / T_parallel(n,p)
```

含义：并行程序相对串行程序快了多少倍。

### 9.6 Efficiency

PPT 公式：

```text
E(n,p) = S(n,p) / p = T_serial(n) / [p * T_parallel(n,p)]
```

含义：每个进程平均贡献了多少理想加速能力。

### 9.7 矩阵向量乘法 speedup 表

| `comm_sz` | 1024 | 2048 | 4096 | 8192 | 16384 |
|---:|---:|---:|---:|---:|---:|
| 1 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| 2 | 1.8 | 1.9 | 1.9 | 1.9 | 2.0 |
| 4 | 2.1 | 3.1 | 3.6 | 3.9 | 3.9 |
| 8 | 2.4 | 4.8 | 6.5 | 7.5 | 7.9 |
| 16 | 2.4 | 6.2 | 10.8 | 14.2 | 15.5 |

### 9.8 矩阵向量乘法 efficiency 表

| `comm_sz` | 1024 | 2048 | 4096 | 8192 | 16384 |
|---:|---:|---:|---:|---:|---:|
| 1 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| 2 | 0.89 | 0.94 | 0.97 | 0.96 | 0.98 |
| 4 | 0.51 | 0.78 | 0.89 | 0.96 | 0.98 |
| 8 | 0.30 | 0.61 | 0.82 | 0.94 | 0.98 |
| 16 | 0.15 | 0.39 | 0.68 | 0.89 | 0.97 |

### 9.9 Scalability

PPT 定义：如果可以随着进程数 `p` 增加而增加问题规模 `n`，并且效率不下降，则程序是 scalable 的。

两类 scalability：

- **Strongly scalable**：不增加问题规模也能维持常数效率。
- **Weakly scalable**：问题规模随进程数按相同比例增加时能维持常数效率。

---

## 10. 并行排序：Odd-even transposition sort

### 10.1 并行排序问题定义

PPT 假设：

- 有 `n` 个 keys。
- 有 `p = comm_sz` 个进程。
- 每个进程分配 `n/p` 个 keys。
- 不限制初始 keys 如何分配给进程。

算法结束时要求：

1. 每个进程内部的 keys 按递增顺序排序。
2. 如果 `0 <= q < r < p`，则进程 `q` 中每个 key 都小于等于进程 `r` 中每个 key。

也就是说：不仅每个进程内部有序，进程之间也要全局有序。

### 10.2 Serial bubble sort

PPT 提到串行 bubble sort，作为奇偶交换排序的基础直觉：通过相邻元素不断 compare-swap，把序列变有序。

### 10.3 Odd-even transposition sort

算法由一系列 phase 组成：

- Even phase：比较交换 `(0,1), (2,3), (4,5), ...`。
- Odd phase：比较交换 `(1,2), (3,4), (5,6), ...`。

例子：初始序列 `5, 9, 4, 3`。

```text
Start:       5, 9, 4, 3
Even phase: compare-swap (5,9) and (4,3) -> 5, 9, 3, 4
Odd phase:  compare-swap (9,3)           -> 5, 3, 9, 4
Even phase: compare-swap (5,3) and (9,4) -> 3, 5, 4, 9
Odd phase:  compare-swap (5,4)           -> 3, 4, 5, 9
```

### 10.4 并行 odd-even sort 思路

每个进程先对自己的局部 keys 排序，然后做 `comm_sz` 个 phase。

PPT 伪代码：

```text
Sort local keys;
for (phase = 0; phase < comm_sz; phase++) {
    partner = Compute_partner(phase, my_rank);
    if (I'm not idle) {
        Send my keys to partner;
        Receive keys from partner;
        if (my_rank < partner)
            Keep smaller keys;
        else
            Keep larger keys;
    }
}
```

含义：

- 相邻进程交换局部有序数组。
- rank 小的进程保留较小的一半 keys。
- rank 大的进程保留较大的一半 keys。
- 重复足够多 phase 后达到全局有序。

### 10.5 `Compute_partner`

PPT 给出的 partner 计算逻辑：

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

`MPI_PROC_NULL` 表示这个 phase 中当前进程没有合法 partner，通信调用可以安全地什么也不做。

### 10.6 并行奇偶排序运行时间表

单位：milliseconds。

| Processes | 200k | 400k | 800k | 1600k | 3200k |
|---:|---:|---:|---:|---:|---:|
| 1 | 88 | 190 | 390 | 830 | 1800 |
| 2 | 43 | 91 | 190 | 410 | 860 |
| 4 | 22 | 46 | 96 | 200 | 430 |
| 8 | 12 | 24 | 51 | 110 | 220 |
| 16 | 7.5 | 14 | 29 | 60 | 130 |

观察：该表展示进程数增加后排序时间下降，且大规模数据下更接近线性加速。

---

## 11. MPI 程序安全性 Safety

### 11.1 `MPI_Send` 的两种允许行为

MPI 标准允许 `MPI_Send` 有两种行为：

1. 把消息复制到 MPI 管理的 buffer 后立即返回。
2. 阻塞，直到匹配的 `MPI_Recv` 开始。

因此，同样的 `MPI_Send` 在不同实现、不同消息大小下可能表现不同。

### 11.2 buffering threshold

PPT 强调：许多 MPI 实现会设置一个阈值。

- 小消息：`MPI_Send` 可能被 buffer，因此较快返回。
- 大消息：超过阈值后可能改为 blocking。

这意味着程序可能在小输入时运行正常，在大输入时死锁。

### 11.3 Deadlock

如果每个进程都先执行阻塞的 `MPI_Send`，而没有任何进程先进入匹配的 `MPI_Recv`：

- 所有进程都等待别人接收。
- 没有进程能开始接收。
- 程序 hang / deadlock。

PPT 对 deadlock 的描述：每个进程都被阻塞，等待一个永远不会发生的事件。

### 11.4 Unsafe program

PPT 定义：如果程序的正确行为依赖 MPI 提供 buffering，那么这个程序是 unsafe 的。

unsafe 程序特点：

- 某些输入规模、消息大小、MPI 实现上可能正常。
- 换一组输入或实现可能 hang/crash。

考试关键词：**依赖 `MPI_Send` 自动缓冲的程序是不安全的。**

### 11.5 `MPI_Ssend`

PPT 定义：`MPI_Ssend` 是 MPI 标准定义的 `MPI_Send` 替代函数。

- 额外的 `s` 表示 synchronous。
- `MPI_Ssend` 保证阻塞，直到匹配的 receive 开始。

用途：暴露潜在不安全通信。如果程序用 `MPI_Send` 能跑，但换成 `MPI_Ssend` 死锁，说明原程序可能依赖 buffering。

### 11.6 Restructuring ring communication

PPT 展示了重构 ring communication 的安全做法：

- 不要让所有进程都先 send 再 receive。
- 可以让部分进程先 send、部分进程先 receive。
- 例如奇偶 rank 采用相反顺序，从而打破环形等待。

### 11.7 `MPI_Sendrecv`

PPT 定义：`MPI_Sendrecv` 是不需要自己手工安排通信顺序的替代方法。

功能：在一个调用中执行一个 blocking send 和一个 receive。

PPT 强调：

- `dest` 和 `source` 可以相同，也可以不同。
- MPI 会调度通信，使程序不会 hang 或 crash。
- 特别适合 ring communication、奇偶排序相邻进程交换等场景。

函数原型：

```c
int MPI_Sendrecv(
    void*        send_buf_p,     /* in  */
    int          send_buf_size,  /* in  */
    MPI_Datatype send_buf_type,  /* in  */
    int          dest,           /* in  */
    int          send_tag,       /* in  */
    void*        recv_buf_p,     /* out */
    int          recv_buf_size,  /* in  */
    MPI_Datatype recv_buf_type,  /* in  */
    int          source,         /* in  */
    int          recv_tag,       /* in  */
    MPI_Comm     communicator,   /* in  */
    MPI_Status*  status_p        /* out */
);
```

在并行 odd-even transposition sort 中，交换局部 keys 可用 `MPI_Sendrecv` 实现，避免手动 send/recv 顺序导致死锁。

---

## 12. Concluding Remarks

PPT 最后的总结包括：

1. MPI，即 Message-Passing Interface，是可被 C、C++、Fortran 程序调用的函数库。
2. Communicator 是一组可以互相发送消息的进程。
3. 很多并行程序使用 SPMD 方法。
4. 大多数串行程序是 deterministic：相同输入得到相同输出。
5. 并行程序常常不具备这种性质，尤其是输出顺序、消息到达顺序可能不确定。
6. Collective communications 涉及 communicator 中所有进程。
7. 计时并行程序时通常关心 elapsed time / wall clock time。
8. Speedup 是串行运行时间与并行运行时间之比。
9. Efficiency 是 speedup 除以并行进程数。
10. 如果能随着 `p` 增加而增加问题规模 `n`，同时效率不下降，则程序 scalable。
11. 如果 MPI 程序正确性依赖 `MPI_Send` 缓冲输入，则程序 unsafe。

---

## 13. MPI API 速查表

| 函数 | 作用 | 考试关键词 |
|---|---|---|
| `MPI_Init` | 初始化 MPI | 所有普通 MPI 调用之前 |
| `MPI_Finalize` | 结束 MPI 并清理 | 之后不再调用普通 MPI |
| `MPI_Comm_size` | communicator 中进程数 | `comm_sz` |
| `MPI_Comm_rank` | 当前进程 rank | `my_rank` |
| `MPI_Send` | 点对点发送 | buffer、count、datatype、dest、tag、comm |
| `MPI_Recv` | 点对点接收 | source、tag、status；阻塞直到匹配消息到达 |
| `MPI_Get_count` | 查询实际收到多少元素 | status + datatype |
| `MPI_Reduce` | 多进程归约到 root | operator、dest_process |
| `MPI_Allreduce` | 归约结果给所有进程 | reduce + broadcast 效果 |
| `MPI_Bcast` | root 广播给所有进程 | 所有进程都调用 |
| `MPI_Scatter` | root 分发数组块 | 每个进程收到一块 |
| `MPI_Gather` | 所有进程收集到 root | rank 顺序拼接 |
| `MPI_Allgather` | 所有进程收集到所有进程 | 无 destination 参数 |
| `MPI_Type_create_struct` | 创建结构型派生类型 | blocklengths、displacements、types |
| `MPI_Get_address` | 获取地址 | `MPI_Aint` |
| `MPI_Type_commit` | 提交派生类型 | 通信前必须 commit |
| `MPI_Type_free` | 释放派生类型 | 用完释放 |
| `MPI_Wtime` | 并行 wall-clock 计时 | 秒 |
| `MPI_Barrier` | communicator 同步 | 所有进程到达才返回 |
| `MPI_Ssend` | 同步发送 | guaranteed blocking until receive starts |
| `MPI_Sendrecv` | 同时 send 和 receive | MPI 调度避免死锁 |

---

## 14. 容易考的易错点

1. `MPI_Comm_size` 得到总进程数，`MPI_Comm_rank` 得到当前进程 rank。
2. `MPI_Send` 的 `count` 是元素个数，不是字节数。
3. `MPI_Recv` 一定阻塞直到匹配消息到达。
4. `MPI_Send` 是否阻塞取决于实现和消息大小，不能依赖 buffering。
5. tag 只用于点对点通信匹配，collective communication 不使用 tag。
6. collective communication 必须由 communicator 中所有进程以兼容参数、相同顺序调用。
7. `MPI_Reduce` 的输出缓冲区只在 root 上有意义，但每个进程仍要传实参。
8. `MPI_Allgather` 没有 destination process 参数。
9. 多个进程直接 `printf`，输出顺序不可预测。
10. 多数 MPI 实现只有 0 号进程能从 `stdin` 读取输入。
11. 梯形法内部循环是 `i=1` 到 `n-1`，端点已经半权重加入。
12. 简单 `local_n = n/comm_sz` 默认 `n` 可被进程数整除。
13. C 一维数组模拟矩阵时，`A[i][j]` 对应 `A[i*n+j]`。
14. 派生数据类型创建后要 `MPI_Type_commit`，用完要 `MPI_Type_free`。
15. 并行程序总运行时间由最慢进程决定，计时常取所有进程 elapsed time 的最大值。
16. Speedup = 串行时间 / 并行时间；Efficiency = Speedup / p。
17. Strong scalability 不增加问题规模也保持效率；weak scalability 随进程数同比增加问题规模保持效率。
18. unsafe MPI program 是指正确性依赖 `MPI_Send` 的缓冲行为。
19. 奇偶排序中边界进程没有 partner 时用 `MPI_PROC_NULL`。
20. `MPI_Sendrecv` 可避免相邻交换或环形通信中手动安排顺序导致的死锁。

---

## 15. 逐页覆盖表

| 页码 | 覆盖知识点 |
|---:|---|
| 1 | 主题：用 MPI 进行分布式内存编程 |
| 2 | 参考资料：Pacheco Chapter 3 Distributed-Memory Programming With MPI |
| 3 | Roadmap：first MPI program、common functions、trapezoidal rule、collectives、derived datatypes、performance、parallel sorting、safety |
| 4 | Distributed memory system 图：每个 CPU 有私有 memory，通过 interconnect 通信 |
| 5 | Shared memory system 图：多个 CPU 通过 interconnect 访问共享 memory |
| 6 | 经典 Hello World 程序导入 |
| 7 | MPI 进程 rank：0 到 p-1 |
| 8 | 第一个 MPI 程序：`MPI_Init`、`MPI_Comm_size`、`MPI_Comm_rank`、`MPI_Send`、`MPI_Recv`、`MPI_Finalize` |
| 9 | `mpicc -g -Wall -o mpi_hello mpi_hello.c` 编译参数 |
| 10 | `mpiexec -n` 运行命令 |
| 11 | 1 进程与 4 进程运行输出 |
| 12 | MPI 程序命名习惯、`mpi.h`、`MPI_` 前缀 |
| 13 | `MPI_Init` 与 `MPI_Finalize` 作用 |
| 14 | MPI 程序基本框架：Init 前/Finalize 后不做普通 MPI 调用 |
| 15 | Communicator 定义与 `MPI_COMM_WORLD` |
| 16 | `MPI_Comm_size` 与 `MPI_Comm_rank` |
| 17 | SPMD：单程序多数据；rank 0 可做不同工作 |
| 18 | `MPI_Send` 原型与 tag 作用 |
| 19 | MPI datatype 与 C datatype 对应表 |
| 20 | `MPI_Recv` 原型与接收缓冲区 |
| 21 | Message matching：source/dest、tag、communicator 匹配 |
| 22 | 接收方可不知道数据量、发送方或 tag |
| 23 | `MPI_Status`、`MPI_SOURCE`、`MPI_TAG`、`MPI_ERROR` |
| 24 | `MPI_Get_count` 查询实际接收数量 |
| 25 | `MPI_Send` 行为实现相关；`MPI_Recv` 阻塞；不要假设实现 |
| 26 | 梯形积分法主题页 |
| 27 | 梯形法用多个梯形近似曲线下面积 |
| 28 | 单个梯形：宽度 `h`，高度 `f(x_i)` 与 `f(x_{i+1})` |
| 29 | 梯形法公式：`h=(b-a)/n`，端点半权重 |
| 30 | 串行梯形法伪代码；内部循环从 `i=1` 到 `n-1` |
| 31 | 并行化四步：partition、communication、aggregate、map |
| 32 | 并行梯形法伪代码：局部区间、局部积分、0 号汇总 |
| 33 | 梯形法任务与通信：各任务计算梯形面积，最后求和 |
| 34 | 第一版代码：初始化、局部区间与非 0 进程发送 `local_int` |
| 35 | 第一版代码：0 号进程接收并累加、打印结果、Finalize |
| 36 | `Trap` 函数代码结构：端点半权重、内部点求和、乘以 `h` |
| 37 | I/O：每个进程都打印会导致输出问题 |
| 38 | 6 进程运行输出 unpredictable |
| 39 | 输入：多数 MPI 实现仅 0 号进程访问 `stdin`，0 号读后发送给其他进程 |
| 40 | 用点对点通信实现 `Get_input` |
| 41 | Collective communication 主题页 |
| 42 | Tree-structured communication 分阶段描述 |
| 43 | Tree-structured global sum 图 |
| 44 | Alternative tree-structured global sum 图 |
| 45 | Collective communication 与 point-to-point communication 定义 |
| 46 | `MPI_Reduce` 原型与局部积分/数组求和例子 |
| 47 | MPI 预定义归约操作表 |
| 48 | 所有进程必须调用相同 collective；不能用 reduce 匹配 recv |
| 49 | collective 参数必须 compatible，例如 root 不一致会出错 |
| 50 | `output_data_p` 只在 `dest_process` 使用，但所有进程要传实参 |
| 51 | 点对点按 tag 和 communicator 匹配；collective 按 communicator 和调用顺序匹配 |
| 52 | 多次 `MPI_Reduce` 示例导入 |
| 53 | 直觉误判：以为 `b=3`、`d=6` |
| 54 | 正确结果：按调用顺序匹配，`b=4`、`d=5` |
| 55 | `MPI_Allreduce`：所有进程都需要 global sum 时使用 |
| 56 | Global sum followed by distribution 图 |
| 57 | Butterfly-structured global sum 图 |
| 58 | Broadcast 定义：单个进程的数据发给 communicator 中所有进程 |
| 59 | Tree-structured broadcast 图 |
| 60 | 使用 `MPI_Bcast` 的 `Get_input` |
| 61 | Data distributions：计算 vector sum |
| 62 | 串行 vector addition |
| 63 | 12 分量向量在 3 个进程中的不同划分图 |
| 64 | Block、cyclic、block-cyclic partitioning 定义 |
| 65 | 并行 vector addition |
| 66 | `MPI_Scatter`：0 号读完整向量，只发送各进程所需部分 |
| 67 | Reading and distributing a vector：读入并 scatter |
| 68 | `MPI_Gather`：把各进程向量块收集到 0 号进程 |
| 69 | Print a distributed vector 第 1 部分 |
| 70 | Print a distributed vector 第 2 部分 |
| 71 | `MPI_Allgather`：把各进程数据拼接后放到每个进程；无目标进程参数 |
| 72 | Matrix-vector multiplication：`y_i` 是 A 第 i 行与 x 的点积 |
| 73 | 矩阵向量乘法的数据分布图 |
| 74 | 串行矩阵向量乘法伪代码 |
| 75 | C style arrays 的行主序存储 |
| 76 | 串行 matrix-vector multiplication 代码 |
| 77 | MPI matrix-vector multiplication function 第 1 部分：函数签名与变量 |
| 78 | MPI matrix-vector multiplication function 第 2 部分：`MPI_Allgather` 完整 x 后计算局部 y |
| 79 | MPI derived datatypes 主题页 |
| 80 | 派生类型用途：表示内存中不同类型、不同相对位置的数据集合 |
| 81 | 派生类型形式化定义；梯形法输入例子 |
| 82 | `MPI_Type_create_struct`：构建不同基本类型元素组成的派生类型 |
| 83 | `MPI_Get_address` 与 `MPI_Aint` |
| 84 | `MPI_Type_commit`：优化内部表示以用于通信 |
| 85 | `MPI_Type_free`：释放派生类型额外存储 |
| 86 | `Build_mpi_type` 第 1 部分：blocklengths、types、addresses、displacements |
| 87 | `Build_mpi_type` 第 2 部分：计算 displacement，创建 struct type，commit |
| 88 | 用派生类型的 `Get_input`：一次 `MPI_Bcast` 广播 `a,b,n` |
| 89 | Performance evaluation 主题页 |
| 90 | Elapsed parallel time：`MPI_Wtime` 返回秒数 |
| 91 | Elapsed serial time：无需 MPI 库，返回微秒级 elapsed time |
| 92 | 串行计时代码示意 |
| 93 | `MPI_Barrier` 定义：所有进程开始调用后才返回 |
| 94 | `MPI_Barrier` 代码/图示 |
| 95 | 矩阵向量乘法串行/并行运行时间表 |
| 96 | Speedup 公式 `S(n,p)=T_serial(n)/T_parallel(n,p)` |
| 97 | Efficiency 公式 `E(n,p)=S(n,p)/p` |
| 98 | 矩阵向量乘法 speedup 表 |
| 99 | 矩阵向量乘法 efficiency 表 |
| 100 | Scalability 定义：增加问题规模保持效率 |
| 101 | Strong scalability 与 weak scalability 定义 |
| 102 | Parallel sorting algorithm 主题页 |
| 103 | 并行排序问题定义：进程内有序，进程间全局有序 |
| 104 | 串行 bubble sort |
| 105 | Odd-even transposition sort：even phase 与 odd phase |
| 106 | 例子 `5,9,4,3` 经过多轮奇偶 phase 排序 |
| 107 | 串行 odd-even transposition sort |
| 108 | 奇偶排序任务间通信图；任务按 `a[i]` 标号 |
| 109 | Parallel odd-even transposition sort |
| 110 | 并行奇偶排序伪代码：sort local keys、找 partner、交换、保留小/大一半 |
| 111 | `Compute_partner`：按 phase 奇偶和 rank 奇偶决定 partner；越界为 `MPI_PROC_NULL` |
| 112 | MPI 标准允许 `MPI_Send` buffer 后返回或阻塞到 matching receive 开始 |
| 113 | MPI 实现可能按阈值从 buffering 切换到 blocking |
| 114 | 所有进程先 blocking send 会 deadlock |
| 115 | 依赖 MPI buffering 的程序是 unsafe |
| 116 | `MPI_Ssend`：synchronous send，保证阻塞到 matching receive 开始 |
| 117 | 重构 ring communication 以避免死锁 |
| 118 | 5 进程安全通信图 |
| 119 | `MPI_Sendrecv`：一个调用中完成 blocking send 和 receive，由 MPI 调度避免 hang/crash |
| 120 | `MPI_Sendrecv` 函数原型 |
| 121 | 用安全通信实现 parallel odd-even transposition sort |
| 122 | 并行 odd-even sort 运行时间表 |
| 123 | 总结：MPI 是 C/C++/Fortran 可调用库；communicator；SPMD |
| 124 | 总结：串行程序通常 deterministic，并行程序常不 deterministic；collective 涉及所有进程 |
| 125 | 总结：wall clock time、speedup、efficiency |
| 126 | 总结：scalable 与 unsafe MPI program |
