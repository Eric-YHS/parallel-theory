# 08 用 OpenMP 进行共享内存编程

> 来源：`05-OPENMP (1)(1).pdf`，题名为“用OpenMP进行共享内存编程”，第 1-93 页。  
> 参考资料：Peter S. Pacheco，《并行程序设计导论》，Chapter 5 Shared-Memory Programming With OpenMP。  
> 主线：OpenMP API、pragma/directive/clause、parallel 区域、线程 team、梯形积分、race condition、critical、shared/private/default/reduction、parallel for、循环依赖、π 估计、odd-even sort、loop scheduling、producer-consumer/message queue、barrier、atomic、named critical、locks、matrix-vector multiplication、thread safety。

---

## 0. Roadmap 与复习主线

PPT Roadmap 明确列出：

1. Writing programs that use OpenMP。
2. 用很小的源代码改动 parallelize many serial `for` loops。
3. Task parallelism。
4. Explicit thread synchronization。
5. Standard problems in shared-memory programming。

一句话概括：**OpenMP 是共享内存并行编程 API；程序员用 `#pragma omp ...` 告诉编译器和运行时系统在哪里创建线程、如何划分循环、如何处理共享变量与同步。考试重点不是背 API 名字，而是判断哪些循环能并行、哪些变量该 shared/private/reduction、哪些共享更新需要 critical/atomic/lock/barrier。**

---

## 1. OpenMP 与共享内存系统

### 1.1 OpenMP 是什么

PPT 定义：

- OpenMP 是用于 **shared-memory parallel programming** 的 API。
- `MP = multiprocessing`。
- 适用于每个 thread 或 process 都可能访问全部可用内存的系统。
- 系统可抽象成一组 cores / CPUs，它们都可以访问 main memory。

共享内存系统结构：

```text
CPU / core 0   CPU / core 1   ...   CPU / core p-1
      \            |                    /
               Interconnect
                    |
                 Memory
```

与 MPI 的区别：MPI 更偏 distributed memory，用显式 message passing；OpenMP 更偏 shared memory，用多个线程访问同一地址空间中的共享变量。

---

## 2. Pragmas、directives 与 clauses

### 2.1 `pragma`

`pragma` 是特殊的预处理器指令：

- 用来允许 C 基本规范之外的编译器行为。
- 如果编译器不支持某个 pragma，通常会忽略它。
- OpenMP 指令统一写成：

```c
#pragma omp ...
```

### 2.2 directive 与 clause

- **directive（指令）**：告诉 OpenMP 做什么，例如 `parallel`、`parallel for`、`critical`、`atomic`、`barrier`。
- **clause（子句）**：修改 directive 行为的文本，例如 `num_threads(thread_count)`、`reduction(+:sum)`、`private(i)`、`schedule(static,1)`。

---

## 3. Hello OpenMP 程序

### 3.1 头文件与基本程序

OpenMP 程序通常包含：

```c
#include <omp.h>
```

Hello 示例的核心结构：

```c
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

void Hello(void);  /* Thread function */

int main(int argc, char* argv[]) {
    int thread_count = strtol(argv[1], NULL, 10);

#   pragma omp parallel num_threads(thread_count)
    Hello();

    return 0;
}

void Hello(void) {
    int my_rank = omp_get_thread_num();
    int thread_count = omp_get_num_threads();

    printf("Hello from thread %d of %d\n", my_rank, thread_count);
}
```

关键函数：

```c
omp_get_thread_num();   /* 当前线程在线程组中的编号 */
omp_get_num_threads();  /* 当前 parallel 区域中的线程总数 */
```

### 3.2 编译与运行

编译：

```bash
gcc -g -Wall -fopenmp -o omp_hello omp_hello.c
```

运行：

```bash
./omp_hello 4
```

输出顺序不确定。可能是：

```text
Hello from thread 0 of 4
Hello from thread 1 of 4
Hello from thread 2 of 4
Hello from thread 3 of 4
```

也可能乱序，因为多个线程由运行时系统和操作系统调度，线程执行先后不固定。

### 3.3 不支持 OpenMP 时的兼容写法

```c
#ifdef _OPENMP
# include <omp.h>
#endif
```

```c
#ifdef _OPENMP
int my_rank = omp_get_thread_num();
int thread_count = omp_get_num_threads();
#else
int my_rank = 0;
int thread_count = 1;
#endif
```

`_OPENMP` 是支持 OpenMP 时编译器会定义的宏。

---

## 4. `parallel`、fork/join、team/master/slaves

### 4.1 `#pragma omp parallel`

最基本的并行指令：

```c
#pragma omp parallel
{
    /* structured block */
}
```

含义：

- fork 一个线程组执行后面的 structured block。
- 线程数由运行时系统决定。
- parallel block 结束时 join 回主执行流。

### 4.2 `num_threads`

```c
#pragma omp parallel num_threads(thread_count)
```

含义：希望用 `thread_count` 个线程执行后面的 block。

注意：

- 系统可能限制可启动线程数。
- OpenMP 标准不保证一定启动 `thread_count` 个线程。
- 现实中只要线程数不是特别大，通常能得到期望线程数。
- 当前系统一般可启动数百甚至数千线程，但线程越多不一定越快。

### 4.3 术语

- **team**：执行 parallel block 的线程集合。
- **master**：原始线程。
- **slaves**：额外线程。PPT 使用 master/slaves 说法；新版文档常用 primary thread 等术语。

---

## 5. 梯形积分法：从串行到 OpenMP

### 5.1 梯形法公式

区间 `[a,b]` 划分为 `n` 个小区间：

```text
h = (b - a) / n
x_i = a + i*h
```

梯形法近似：

```text
Integral ≈ h * [ f(x0)/2 + f(x1) + f(x2) + ... + f(x_{n-1}) + f(xn)/2 ]
```

串行伪代码：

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

### 5.2 第一个 OpenMP 版本的任务划分

PPT 将任务分成两类：

1. 计算每个 trapezoid 面积。
2. 把局部面积加到 `global_result`。

因为 trapezoid 数通常远大于 core 数，所以做任务聚合：每个线程负责一段连续 trapezoids，并计算自己的 `my_result`。

典型手动块划分：

```c
void Trap(double a, double b, int n, double* global_result_p) {
    double h, x, my_result;
    double local_a, local_b;
    int i, local_n;
    int my_rank = omp_get_thread_num();
    int thread_count = omp_get_num_threads();

    h = (b-a)/n;
    local_n = n/thread_count;
    local_a = a + my_rank*local_n*h;
    local_b = local_a + local_n*h;

    my_result = (f(local_a) + f(local_b))/2.0;
    for (i = 1; i <= local_n-1; i++) {
        x = local_a + i*h;
        my_result += f(x);
    }
    my_result = my_result*h;

#   pragma omp critical
    *global_result_p += my_result;
}
```

主函数：

```c
double global_result = 0.0;

#pragma omp parallel num_threads(thread_count)
Trap(a, b, n, &global_result);
```

这里默认 `n` 能被 `thread_count` 整除；否则需要处理余数。

---

## 6. Race condition、mutual exclusion 与 `critical`

### 6.1 `global_result += my_result` 为什么会错

```c
global_result += my_result;
```

这不是一个真正不可分割的操作，底层一般是：

1. 读 `global_result` 到寄存器。
2. 在寄存器里加 `my_result`。
3. 写回 `global_result`。

两个线程可能交错执行：

```text
Time  Thread 0                         Thread 1
0     global_result=0 to register       finish my_result
1     my_result=1 to register           global_result=0 to register
2     add my_result to global_result    my_result=2 to register
3     store global_result=1             add my_result to global_result
4                                       store global_result=2
```

正确结果应为 3，却可能得到 2。这就是 **race condition**。

### 6.2 `critical`

```c
#pragma omp critical
global_result += my_result;
```

含义：同一时间最多只有一个线程能执行后面的 structured block。它实现 mutual exclusion，可保护临界区。

### 6.3 临界区过大会串行化

不好的写法：

```c
global_result = 0.0;
#pragma omp parallel num_threads(thread_count)
{
#   pragma omp critical
    global_result += Local_trap(a, b, n);
}
```

它把整个 `Local_trap` 放入临界区，导致线程顺序执行。

更好的写法：

```c
global_result = 0.0;
#pragma omp parallel num_threads(thread_count)
{
    double my_result = 0.0;  /* private */

    my_result += Local_trap(a, b, n);

#   pragma omp critical
    global_result += my_result;
}
```

原则：耗时的局部计算放在临界区外，只把真正需要互斥的共享更新放进临界区。

---

## 7. 变量作用域：shared、private、default

### 7.1 scope 的含义

串行程序中，scope 指变量在程序哪些位置可以被使用。OpenMP 中，scope 指 parallel block 中哪些线程可以访问该变量。

- **shared scope**：team 中所有线程都能访问。
- **private scope**：只有单个线程访问，每个线程各有一份私有副本。
- 默认情况下，parallel block 之前声明的变量通常是 shared。

常见判断：

| 变量 | 通常作用域 |
|---|---|
| 循环外声明、所有线程只读的输入变量 | `shared` |
| 每个线程独立计算的临时变量 | `private` |
| `parallel for` 的循环索引变量 | 通常自动私有 |
| 并行累加变量 | 优先用 `reduction` |

### 7.2 `default(none)`

`default` 子句让程序员显式指定变量作用域。`default(none)` 要求 parallel 区域外声明但在区域内使用的变量必须显式写明 `shared`、`private` 或 `reduction` 等。

考试意义：看到复杂 OpenMP 代码时，优先问“每个变量到底属于哪个线程？”

---

## 8. Reduction Clause

### 8.1 reduction operator 与 reduction variable

Reduction operator 是二元运算，例如：

```text
+, *, -, &, |, ^, &&, ||
```

Reduction 是反复把同一个 reduction operator 应用于一串操作数，最后得到一个单一结果。中间结果存储的变量叫 **reduction variable**。

### 8.2 OpenMP `reduction`

语法：

```c
reduction(<operator>: <variable list>)
```

例子：

```c
global_result = 0.0;
#pragma omp parallel num_threads(thread_count) reduction(+: global_result)
global_result += Local_trap(a, b, n);
```

含义：OpenMP 为每个线程创建 `global_result` 私有副本；每个线程在自己的副本上累加；parallel 区域结束时用 `+` 合并所有副本。

能用 `reduction` 表达的累加，通常比手写 `critical` 更清晰、更高效。

---

## 9. `parallel for` 指令

### 9.1 基本含义

```c
#pragma omp parallel for
for (...) {
    ...
}
```

含义：

- fork 一个线程组。
- 后面的 structured block 必须是 `for` 循环。
- OpenMP 把循环迭代划分给多个线程执行。

梯形积分的 `parallel for` 版本：

```c
h = (b-a)/n;
approx = (f(a) + f(b))/2.0;

#pragma omp parallel for num_threads(thread_count) reduction(+: approx)
for (i = 1; i <= n-1; i++)
    approx += f(a + i*h);

approx = h*approx;
```

### 9.2 可并行化 `for` 的合法形式

PPT 给出的合法形式：

```c
for (index = start; index <  end; index++)
for (index = start; index <= end; ++index)
for (index = start; index >= end; index--)
for (index = start; index >  end; --index)
for (index = start; index <  end; index += incr)
for (index = start; index <  end; index -= incr)
for (index = start; index <  end; index = index + incr)
for (index = start; index <  end; index = incr + index)
for (index = start; index <  end; index = index - incr)
```

限制：

- `index` 必须是整数或指针类型，不能是 `float`。
- `start`、`end`、`incr` 类型必须兼容。
- 如果 `index` 是指针，则 `incr` 必须是整数。
- `start`、`end`、`incr` 在循环执行期间不能改变。
- 循环执行期间，`index` 只能由 `for` 的 increment expression 修改。

---

## 10. Data dependencies：不是所有循环都能并行

Fibonacci 串行代码：

```c
fibo[0] = fibo[1] = 1;
for (i = 2; i < n; i++)
    fibo[i] = fibo[i-1] + fibo[i-2];
```

错误并行化：

```c
fibo[0] = fibo[1] = 1;
#pragma omp parallel for num_threads(2)
for (i = 2; i < n; i++)
    fibo[i] = fibo[i-1] + fibo[i-2];
```

原因：`fibo[i]` 依赖前面迭代的 `fibo[i-1]` 和 `fibo[i-2]`。OpenMP 编译器不会检查 `parallel for` 中的迭代依赖。

PPT 示例中，正确序列应为：

```text
1 1 2 3 5 8 13 21 34 55
```

但错误并行可能得到：

```text
1 1 2 3 5 8 0 0 0 0
```

结论：**如果一个循环的某些迭代结果依赖其他迭代，就不能直接用 OpenMP `parallel for` 正确并行化。**

---

## 11. π 估计：循环依赖、`private` 与 `default`

Leibniz 级数：

```text
π = 4 * [1 - 1/3 + 1/5 - 1/7 + ...]
  = 4 * Σ (-1)^k / (2k+1)
```

串行写法：

```c
double factor = 1.0;
double sum = 0.0;
for (k = 0; k < n; k++) {
    sum += factor/(2*k+1);
    factor = -factor;
}
pi_approx = 4.0*sum;
```

错误并行方案 #1：

```c
double factor = 1.0;
double sum = 0.0;

#pragma omp parallel for num_threads(thread_count) reduction(+:sum)
for (k = 0; k < n; k++) {
    sum += factor/(2*k+1);
    factor = -factor;
}
```

问题：`factor` 依赖上一轮迭代，存在 loop dependency。

正确方案 #2：根据 `k` 的奇偶性直接计算符号，并确保 `factor` 私有：

```c
double sum = 0.0;

#pragma omp parallel for num_threads(thread_count) \
    reduction(+:sum) private(factor)
for (k = 0; k < n; k++) {
    if (k % 2 == 0)
        factor = 1.0;
    else
        factor = -1.0;

    sum += factor/(2*k+1);
}
```

更规范的考试写法：

```c
#pragma omp parallel for num_threads(thread_count) \
    default(none) reduction(+:sum) private(k, factor) shared(n)
for (k = 0; k < n; k++) {
    if (k % 2 == 0) factor = 1.0;
    else            factor = -1.0;
    sum += factor/(2*k+1);
}
```

---

## 12. OpenMP 中更多循环：排序

### 12.1 Bubble Sort

串行冒泡排序：

```c
for (list_length = n; list_length >= 2; list_length--)
    for (i = 0; i < list_length-1; i++)
        if (a[i] > a[i+1]) {
            tmp = a[i];
            a[i] = a[i+1];
            a[i+1] = tmp;
        }
```

相邻比较/交换会互相影响，不能简单把内部循环粗暴并行化。

### 12.2 Serial Odd-Even Transposition Sort

奇偶交换排序把排序分为多个 phase：

```c
for (phase = 0; phase < n; phase++)
    if (phase % 2 == 0)
        for (i = 1; i < n; i += 2)
            if (a[i-1] > a[i]) Swap(&a[i-1], &a[i]);
    else
        for (i = 1; i < n-1; i += 2)
            if (a[i] > a[i+1]) Swap(&a[i], &a[i+1]);
```

- 偶数 phase 比较 `(0,1), (2,3), (4,5), ...`。
- 奇数 phase 比较 `(1,2), (3,4), (5,6), ...`。
- 同一 phase 内比较对不重叠，可以并行。
- 不同 phase 之间有依赖，必须按顺序执行。

PPT 示例 `[9,7,8,6]`：

```text
phase 0: compare (9,7), (8,6) -> 7 9 6 8
phase 1: compare (9,6)        -> 7 6 9 8
phase 2: compare (7,6), (9,8) -> 6 7 8 9
phase 3: compare (7,8)        -> 6 7 8 9
```

### 12.3 第一种 OpenMP Odd-Even Sort

每个 phase 都创建一个 `parallel for`：

```c
for (phase = 0; phase < n; phase++) {
    if (phase % 2 == 0) {
#       pragma omp parallel for num_threads(thread_count) \
            default(none) shared(a, n) private(i, tmp)
        for (i = 1; i < n; i += 2) {
            if (a[i-1] > a[i]) {
                tmp = a[i-1];
                a[i-1] = a[i];
                a[i] = tmp;
            }
        }
    } else {
#       pragma omp parallel for num_threads(thread_count) \
            default(none) shared(a, n) private(i, tmp)
        for (i = 1; i < n-1; i += 2) {
            if (a[i] > a[i+1]) {
                tmp = a[i+1];
                a[i+1] = a[i];
                a[i] = tmp;
            }
        }
    }
}
```

问题：每个 phase 都 fork/join 一次，线程创建和同步开销较大。

### 12.4 第二种 OpenMP Odd-Even Sort

只创建一次 parallel 区域，内部用 `#pragma omp for` 使用已有 team：

```c
#pragma omp parallel num_threads(thread_count) \
    default(none) shared(a, n) private(i, tmp, phase)
for (phase = 0; phase < n; phase++) {
    if (phase % 2 == 0) {
#       pragma omp for
        for (i = 1; i < n; i += 2) {
            if (a[i-1] > a[i]) {
                tmp = a[i-1];
                a[i-1] = a[i];
                a[i] = tmp;
            }
        }
    } else {
#       pragma omp for
        for (i = 1; i < n-1; i += 2) {
            if (a[i] > a[i+1]) {
                tmp = a[i+1];
                a[i+1] = a[i];
                a[i] = tmp;
            }
        }
    }
}
```

`omp for` 告诉 OpenMP 用现有线程组并行化后面的循环。`omp for` 末尾默认有 barrier，这保证所有线程完成当前 phase 后才能进入下一 phase。

### 12.5 性能对比

PPT 运行时间表，单位秒：

| thread_count | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| Two `parallel for` directives | 0.770 | 0.453 | 0.358 | 0.305 |
| Two `for` directives | 0.732 | 0.376 | 0.294 | 0.239 |

结论：一个 parallel 区域 + 多个 `omp for` 更快，因为减少反复创建/销毁线程组的开销。

---

## 13. Loop Scheduling：循环调度

### 13.1 为什么需要 schedule

PPT 定义函数 `f(i)`：

```c
double f(int i) {
    int j, start = i*(i+1)/2, finish = start + i;
    double return_val = 0.0;

    for (j = start; j <= finish; j++) {
        return_val += sin(j);
    }
    return return_val;
}
```

`f(i)` 调用 `sin` 大约 `i` 次，因此 `f(2i)` 的时间约为 `f(i)` 的两倍。循环：

```c
sum = 0.0;
for (i = 0; i <= n; i++)
    sum += f(i);
```

后面的迭代更重。若默认块划分给两个线程，后半段线程工作量更大，会负载不均。

PPT 结果：

- `n = 10,000`，1 个线程：`3.67s`。
- 2 个线程默认分配：`2.76s`，speedup = `1.33`。
- 2 个线程 cyclic assignment：`1.84s`，speedup = `1.99`。

### 13.2 cyclic partitioning 与 `static,1`

循环分配思想：

```text
Thread 0: 0, t, 2t, ...
Thread 1: 1, t+1, 2t+1, ...
...
Thread t-1: t-1, 2t-1, 3t-1, ...
```

OpenMP 写法：

```c
#pragma omp parallel for num_threads(thread_count) \
    reduction(+:sum) schedule(static, 1)
for (i = 0; i <= n; i++)
    sum += f(i);
```

`static,1` 表示 chunk size 为 1 的静态循环分配，即 round-robin / cyclic。

### 13.3 `schedule(type, chunksize)`

语法：

```c
schedule(type, chunksize)
```

`type` 可取：

- `static`
- `dynamic`
- `guided`
- `auto`
- `runtime`

### 13.4 `static`

迭代在循环执行前分配给各线程。若给定 chunk size，则先切成连续 chunk，再按线程顺序轮转分配。

PPT 例子：12 个迭代 `0,1,...,11`，3 个线程。

`schedule(static,1)`：

```text
Thread 0: 0, 3, 6, 9
Thread 1: 1, 4, 7, 10
Thread 2: 2, 5, 8, 11
```

`schedule(static,2)`：

```text
Thread 0: 0,1, 6,7
Thread 1: 2,3, 8,9
Thread 2: 4,5, 10,11
```

`schedule(static,4)`：

```text
Thread 0: 0,1,2,3
Thread 1: 4,5,6,7
Thread 2: 8,9,10,11
```

### 13.5 `dynamic`

迭代被切成大小为 `chunksize` 的连续 chunks。每个线程执行完一个 chunk 后，再向运行时系统请求下一个 chunk，直到完成所有迭代。

适合迭代耗时不均，但有运行时调度开销。

### 13.6 `guided`

每个线程执行完 chunk 后继续请求新 chunk，但随着计算推进，新 chunk size 逐渐减小。前期大 chunk 降低调度开销，后期小 chunk 改善负载均衡。

PPT 例子：梯形法迭代 `1-9999`，2 个线程，guided schedule。chunk 大小大致从 `5000, 2500, 1250, 625, 312, 156, ...` 逐渐减小，直到 1。

### 13.7 `runtime` 与 `OMP_SCHEDULE`

`runtime` 表示循环调度方式由环境变量 `OMP_SCHEDULE` 在运行时决定。`OMP_SCHEDULE` 可以取 `static`、`dynamic`、`guided` 等值。

```bash
export OMP_SCHEDULE="dynamic,4"
```

```c
#pragma omp parallel for schedule(runtime)
for (...) {
    ...
}
```

优点：不用重新编译程序即可测试调度策略。

### 13.8 `auto`

由编译器和/或运行时系统决定调度方式，程序员把调度选择交给系统。

---

## 14. Producers and Consumers、Queues 与 Message-Passing

### 14.1 队列与生产者-消费者

队列可看作超市排队付款的顾客队伍，是多线程应用中的自然数据结构。

- Producer threads 产生请求或数据。
- Consumer threads 消费请求，查找或生成需要的数据。

### 14.2 用共享队列模拟 message passing

每个线程可以有一个 shared message queue：

- 线程 A 发送给线程 B：把消息 enqueue 到 B 的队列。
- 线程 B 接收消息：从自己队列头部 dequeue。

它表面像 message passing，但底层是 shared memory + shared queue。

PPT 程序骨架：

```c
for (sent_msgs = 0; sent_msgs < send_max; sent_msgs++) {
    Send_msg();
    Try_receive();
}

while (!Done())
    Try_receive();
```

### 14.3 Sending Messages

```c
mesg = random();
dest = random() % thread_count;

#pragma omp critical
Enqueue(queue, dest, my_rank, mesg);
```

`Enqueue` 修改共享队列，需要互斥。如果用一个普通 `critical`，所有队列的入队都被同一个全局临界区串行化。

### 14.4 Receiving Messages

```c
if (queue_size == 0)
    return;
else if (queue_size == 1)
#   pragma omp critical
    Dequeue(queue, &src, &mesg);
else
    Dequeue(queue, &src, &mesg);

Print_message(src, mesg);
```

真实程序中，检查 `queue_size` 与 `Dequeue` 之间也可能存在 race condition，需要小心同步。

### 14.5 Termination Detection

```c
queue_size = enqueued - dequeued;

if (queue_size == 0 && done_sending == thread_count)
    return TRUE;
else
    return FALSE;
```

终止条件：所有队列中没有待处理消息，并且所有线程都完成发送。`done_sending` 在每个线程完成发送循环后递增，对它的更新也需要同步保护。

### 14.6 Startup 与 barrier

程序开始时，master thread 获取命令行参数并分配 message queue 数组，每个线程一个队列。队列数组必须 shared，因为任意线程都可能向任意其他线程的队列发送消息。

有些线程可能先分配完自己的队列，而其他线程还没完成，所以需要显式 barrier：

```c
#pragma omp barrier
```

线程遇到 barrier 后阻塞，直到 team 中所有线程都到达 barrier，之后所有线程继续执行。

---

## 15. `atomic`、named `critical` 与 locks

### 15.1 `atomic`

与 `critical` 不同，`atomic` 只能保护由单个 C 赋值语句构成的临界区。

```c
#pragma omp atomic
x += expr;
```

允许的语句形式：

```c
x <op>= <expression>;
x++;
++x;
x--;
--x;
```

其中 `<op>` 可以是：

```text
+, *, -, /, &, ^, |, <<, >>
```

许多处理器提供特殊的 load-modify-store 指令；只做 load-modify-store 的临界区用 `atomic` 往往比通用 `critical` 更高效。

### 15.2 named critical

```c
#pragma omp critical(name)
{
    ...
}
```

- 同名 critical block 互斥。
- 不同名 critical block 可以同时执行。
- 名字在编译时确定。

局限：消息队列例子希望每个线程队列有一个不同临界区，但队列数量是运行时决定的，`critical(name)` 不能动态生成名字，因此需要 locks。

### 15.3 Locks

Lock 由数据结构和函数组成，允许程序员显式强制互斥。

基本流程：

```c
/* one thread */
Initialize the lock data structure;

/* multiple threads */
Attempt to lock or set the lock data structure;
Critical section;
Unlock or unset the lock data structure;

/* one thread */
Destroy the lock data structure;
```

OpenMP 常用 lock API：

```c
omp_lock_t lock;

omp_init_lock(&lock);
omp_set_lock(&lock);
omp_unset_lock(&lock);
omp_destroy_lock(&lock);
```

### 15.4 在消息传递程序中使用 locks

原来一个全局 critical：

```c
#pragma omp critical
/* q_p = msg_queues[dest] */
Enqueue(q_p, my_rank, mesg);
```

改成每个队列一个 lock：

```c
/* q_p = msg_queues[dest] */
omp_set_lock(&q_p->lock);
Enqueue(q_p, my_rank, mesg);
omp_unset_lock(&q_p->lock);
```

出队同理：

```c
/* q_p = msg_queues[my_rank] */
omp_set_lock(&q_p->lock);
Dequeue(q_p, &src, &mesg);
omp_unset_lock(&q_p->lock);
```

优点：访问不同队列的线程可以并发，只在访问同一个队列时互斥，粒度比全局 `critical` 更细。

### 15.5 Mutual exclusion caveats

PPT 强调三个陷阱：

1. 不要用不同互斥机制保护同一个临界区。例如 `critical` 可能不排斥 `atomic`。
2. OpenMP 互斥构造不保证 fairness，极端情况下线程可能长期阻塞。
3. 嵌套互斥构造有危险，可能导致死锁。

---

## 16. Matrix-vector multiplication

数学形式：

```text
y_i = a_{i0}x_0 + a_{i1}x_1 + ... + a_{i,n-1}x_{n-1}
```

串行代码：

```c
for (i = 0; i < m; i++) {
    y[i] = 0.0;
    for (j = 0; j < n; j++)
        y[i] += A[i][j]*x[j];
}
```

OpenMP 外层循环并行化：

```c
#pragma omp parallel for num_threads(thread_count) \
    default(none) private(i, j) shared(A, x, y, m, n)
for (i = 0; i < m; i++) {
    y[i] = 0.0;
    for (j = 0; j < n; j++)
        y[i] += A[i][j]*x[j];
}
```

原因：每个线程写不同的 `y[i]`，无写写冲突；`A` 和 `x` 只读；`i,j` 私有。

PPT 运行时间和效率表：

| Threads | 8,000,000×8 Time | 8,000,000×8 Eff. | 8000×8000 Time | 8000×8000 Eff. | 8×8,000,000 Time | 8×8,000,000 Eff. |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.322 | 1.000 | 0.264 | 1.000 | 0.333 | 1.000 |
| 2 | 0.219 | 0.735 | 0.189 | 0.698 | 0.300 | 0.555 |
| 4 | 0.141 | 0.571 | 0.119 | 0.555 | 0.303 | 0.275 |

效率公式：

```text
Speedup = T_serial / T_parallel
Efficiency = Speedup / thread_count
```

现象：外层可分配任务太少时，例如 `8 × 8,000,000` 只有 8 行，线程数增加后负载划分和开销问题明显，效率较低。

---

## 17. Thread-Safety

PPT Tokenize 示例中，在并行区域里调用 `strtok`：

```c
#pragma omp parallel num_threads(thread_count) \
    default(none) private(my_rank, i, j, my_token) \
    shared(lines, line_count)
{
    my_rank = omp_get_thread_num();

#   pragma omp for schedule(static, 1)
    for (i = 0; i < line_count; i++) {
        printf("Thread %d > line %d = %s", my_rank, i, lines[i]);

        j = 0;
        my_token = strtok(lines[i], " \t\n");
        while (my_token != NULL) {
            printf("Thread %d > token %d = %s\n", my_rank, j, my_token);
            my_token = strtok(NULL, " \t\n");
            j++;
        }
    }
}
```

问题：`strtok` 内部维护静态状态，多线程同时调用时，不同线程的 tokenization 状态可能互相覆盖，所以 `strtok` 不是 thread-safe。

改进：使用线程安全版本，例如 POSIX 的 `strtok_r`；或者保证同一时间只有一个线程调用非线程安全函数，但这会降低并行性。

考试提醒：在并行区域看到 C 库函数时，要问它是否 thread-safe。

---

## 18. Concluding Remarks

PPT 最后四页总结：

1. OpenMP 是 shared-memory systems 的编程标准。
2. OpenMP 使用特殊函数和 preprocessor directives / pragmas。
3. OpenMP 程序启动多个 threads，而不是多个 processes。
4. 许多 OpenMP directives 可被 clauses 修改。
5. 共享内存程序主要问题之一是 race condition。
6. OpenMP 提供多种 mutual exclusion 机制：`critical`、named `critical`、`atomic`、simple locks。
7. 默认多数系统对 `parallel for` 使用 block partitioning。
8. OpenMP 提供多种 scheduling options。
9. OpenMP 中变量 scope 是变量可被哪些线程访问。
10. Reduction 是反复用同一 reduction operator 作用于一串 operands，得到单个结果。

---

## 19. 考试高频判断点

- `#pragma omp parallel` 后是 structured block。
- `#pragma omp parallel for` 后必须是 `for` 循环。
- `#pragma omp for` 不新建线程组，而是用已有 team 并行化循环。
- `num_threads(thread_count)` 不保证一定启动指定数量线程。
- OpenMP 编译器不会检查循环依赖。
- Fibonacci 递推不能直接 `parallel for`。
- `factor = -factor` 形式的 π 估计有循环依赖。
- `private(factor)` 只能保证每个线程有私有副本，不能自动消除算法依赖；需要把 `factor` 改成由 `k` 独立计算。
- `default(none)` 能逼迫程序员显式说明变量作用域。
- 共享累加优先考虑 `reduction`，其次才是 `critical` / `atomic`。
- `critical` 可保护多语句，但可能开销大、串行化严重。
- `atomic` 只保护特定单条更新语句，但通常更快。
- named critical 的名字编译时确定，不能按运行时队列编号动态生成。
- locks 适合给多个动态资源分别加锁。
- 不要混用 `critical`、`atomic`、locks 保护同一个共享资源。
- OpenMP 互斥构造不保证 fairness。
- 嵌套互斥可能死锁。
- `static,1` 可实现 cyclic 分配。
- `dynamic` 适合负载不均，但有调度开销。
- `guided` 的 chunk 逐渐变小。
- `runtime` 由 `OMP_SCHEDULE` 决定。
- `barrier` 会阻塞线程直到 team 中所有线程都到达。
- `strtok` 不是 thread-safe，多线程应考虑 `strtok_r`。

---

## 20. 页码覆盖索引

| PPT 页码 | 知识点 |
|---:|---|
| 1-3 | 题名、参考资料、Roadmap |
| 4-5 | OpenMP 定义，共享内存系统结构 |
| 6-8 | `pragma`、Hello OpenMP、编译运行、输出顺序不确定 |
| 9-15 | `parallel`、fork/join、clause、`num_threads`、team/master/slaves、`_OPENMP` |
| 16-25 | 梯形积分法、任务划分、race condition、`critical` |
| 26-28 | OpenMP 变量 scope、shared/private、默认规则 |
| 29-35 | reduction operator、reduction variable、`reduction(op:var)` |
| 36-43 | `parallel for`、合法循环形式、data dependency、Fibonacci 反例 |
| 44-48 | π 估计、`factor` 循环依赖、`private`、`default(none)` |
| 49-55 | Bubble sort、odd-even transposition sort、两种 OpenMP 写法、性能表 |
| 56-69 | Loop scheduling、`schedule`、`static/dynamic/guided/auto/runtime`、`OMP_SCHEDULE` |
| 70-78 | Producers/Consumers、queues、message-passing、termination detection、startup、barrier |
| 79-86 | `atomic`、named `critical`、locks、互斥机制 caveats |
| 87-89 | Matrix-vector multiplication、运行时间与效率、thread-safety |
| 90-93 | 总结：OpenMP 标准、race condition、mutual exclusion、scheduling、scope、reduction |
