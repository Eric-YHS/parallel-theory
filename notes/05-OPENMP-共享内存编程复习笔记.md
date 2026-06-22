# 05-OPENMP：用 OpenMP 进行共享内存编程（期末复习整理）

> 来源：课程 PPT《用 OpenMP 进行共享内存编程》，任课教师：王桢。参考教材：Peter S. Pacheco，《并行程序设计导论》，Chapter 5：Shared-Memory Programming With OpenMP。  
> 目标：完整覆盖 PPT 中出现的概念、指令、代码模式、例题、性能现象与注意事项，适合作为期末复习提纲。

---

## 0. 本章 Roadmap

PPT 的主线包括：

1. 如何编写使用 OpenMP 的程序。
2. 如何通过较少源代码改动，把串行 `for` 循环并行化。
3. 任务并行（task parallelism）的基本思想。
4. 显式线程同步。
5. 共享内存编程中的标准问题：竞争条件、互斥、循环依赖、调度、线程安全等。

---

## 1. OpenMP 与共享内存模型

### 1.1 OpenMP 是什么

OpenMP 是用于**共享内存并行编程**的 API。

- MP = multiprocessing。
- 适用于每个线程或进程都有可能访问全部可用内存的系统。
- 系统可被看作多个 CPU / core 通过 interconnect 访问同一主存 memory。
- OpenMP 程序通常启动的是多个**线程**，不是多个进程。

### 1.2 共享内存系统

共享内存结构可抽象为：

```text
CPU / core 0
CPU / core 1
CPU / core 2
...
CPU / core p-1
     │
 Interconnect
     │
  Shared Memory
```

核心要点：

- 所有线程共享地址空间，因此访问同一变量非常方便。
- 也正因为共享变量方便，容易产生 race condition。
- OpenMP 的大量机制都是围绕“让线程并行执行，同时正确协调共享数据访问”展开的。

---

## 2. Pragmas：编译指示

### 2.1 pragma 的含义

`pragma` 是特殊的预处理器指令：

- 通常用于给编译器提供 C 标准之外的行为提示。
- 不支持某个 pragma 的编译器通常会忽略它。
- OpenMP 通过 `#pragma omp ...` 这种形式提供并行指令。

最基本形式：

```c
#pragma omp ...
```

### 2.2 使用 OpenMP 头文件

通常需要：

```c
#include <omp.h>
```

如果希望代码在不支持 OpenMP 的编译器下仍能编译，可写成：

```c
#ifdef _OPENMP
#include <omp.h>
#endif
```

`_OPENMP` 是支持 OpenMP 时编译器定义的宏。

---

## 3. Hello OpenMP：第一个并行程序

### 3.1 基本程序结构

PPT 中的 Hello 程序核心模式：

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
omp_get_thread_num();   // 当前线程在线程组中的编号，通常为 0,1,...,thread_count-1
omp_get_num_threads();  // 当前 parallel 区域中的线程总数
```

### 3.2 编译与运行

编译命令：

```bash
gcc -g -Wall -fopenmp -o omp_hello omp_hello.c
```

运行示例：

```bash
./omp_hello 4
```

可能输出：

```text
Hello from thread 0 of 4
Hello from thread 1 of 4
Hello from thread 2 of 4
Hello from thread 3 of 4
```

但输出顺序不确定，也可能是：

```text
Hello from thread 3 of 4
Hello from thread 1 of 4
Hello from thread 2 of 4
Hello from thread 0 of 4
```

原因：多个线程并发执行，调度顺序由运行时系统和操作系统决定。

---

## 4. `parallel` 指令、线程 fork/join 与常用术语

### 4.1 `#pragma omp parallel`

最基本的 OpenMP 并行指令：

```c
#pragma omp parallel
{
    /* structured block */
}
```

作用：

- fork 出一个线程组来执行后面的 structured block。
- 线程数由运行时系统决定。
- 结束 parallel block 时，线程会 join 回主执行流。

### 4.2 fork/join 模型

执行过程：

```text
单个线程执行串行部分
        │
        ├── fork：创建/唤醒多个线程
        │
多个线程并行执行 parallel block
        │
        └── join：等待所有线程结束，回到单线程执行
```

### 4.3 Clause（子句）

Clause 是修改 directive 行为的文本。

例如 `num_threads` 子句：

```c
#pragma omp parallel num_threads(thread_count)
```

含义：希望使用 `thread_count` 个线程执行后续 structured block。

注意：

- 系统可能对线程数量有限制。
- OpenMP 标准不保证一定启动 `thread_count` 个线程。
- 现实中只要线程数不是特别大，通常能得到期望线程数。
- 当前系统一般能启动数百乃至数千线程，但不等于启动越多越好。

### 4.4 team / master / slaves

- 执行 parallel block 的线程集合叫做 **team**。
- 原始线程叫做 **master**。
- 额外创建/加入的线程叫做 **slaves**。

注：新版 OpenMP 文档中更常用 primary thread 等术语，但本 PPT 使用 master/slaves。

### 4.5 不支持 OpenMP 时的降级写法

```c
#ifdef _OPENMP
int my_rank = omp_get_thread_num();
int thread_count = omp_get_num_threads();
#else
int my_rank = 0;
int thread_count = 1;
#endif
```

这样不使用 `-fopenmp` 编译时，程序仍能作为单线程程序运行。

---

## 5. 梯形积分法：从串行到 OpenMP

### 5.1 梯形法基本公式

对区间 `[a,b]` 划分为 `n` 个小区间，步长：

```text
h = (b - a) / n
```

梯形法近似：

```text
Integral ≈ h * [ f(x0)/2 + f(x1) + f(x2) + ... + f(x_{n-1}) + f(xn)/2 ]
```

其中：

```text
x_i = a + i*h
```

### 5.2 串行算法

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

### 5.3 第一个 OpenMP 版本的任务划分思想

PPT 把任务分成两类：

1. 计算各个梯形面积。
2. 把各个梯形面积累加到全局结果。

观察：

- 各个梯形面积计算之间没有通信。
- 每个局部计算任务最后都需要和“全局累加任务”通信。

假设梯形数远大于核数，因此使用任务聚合：

- 给每个线程分配一段连续的梯形。
- 通常一个线程绑定/对应一个 core。
- 每个线程计算局部积分 `my_result`。
- 再把 `my_result` 加到 `global_result`。

### 5.4 手动块划分

典型写法：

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

主函数中：

```c
double global_result = 0.0;

#pragma omp parallel num_threads(thread_count)
Trap(a, b, n, &global_result);
```

注意：这里假设 `n` 能被 `thread_count` 整除，否则还要处理余数。

---

## 6. 竞争条件、互斥与 `critical`

### 6.1 为什么 `global_result += my_result` 会出错

语句：

```c
global_result += my_result;
```

看似一条语句，但底层通常包含三步：

1. 从内存读 `global_result` 到寄存器。
2. 在寄存器中加上 `my_result`。
3. 把结果写回内存。

两个线程同时执行时可能交错，例如：

```text
Time  Thread 0                         Thread 1
0     global_result=0 to register       finish my_result
1     my_result=1 to register           global_result=0 to register
2     add my_result to global_result    my_result=2 to register
3     store global_result=1             add my_result to global_result
4                                       store global_result=2
```

正确结果本应为 `3`，却可能得到 `2`。这就是 race condition。

### 6.2 `critical` 指令

```c
#pragma omp critical
global_result += my_result;
```

含义：

- 同一时间最多只有一个线程可以执行后面的 structured block。
- 用于保护临界区，实现互斥。
- 可以保证共享变量更新的正确性。

### 6.3 过大临界区会串行化

错误思路：

```c
global_result = 0.0;

#pragma omp parallel num_threads(thread_count)
{
#   pragma omp critical
    global_result += Local_trap(a, b, n);
}
```

虽然正确，但整个 `Local_trap` 都在临界区中执行，导致线程顺序执行，几乎失去并行意义。

更好的方式：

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

原则：

- 耗时的局部计算放在临界区外并行执行。
- 只把真正需要互斥的共享更新放进临界区。

---

## 7. 变量作用域：shared / private

### 7.1 串行程序中的 scope

串行程序中，变量的 scope 指变量在程序哪些位置可以被使用。

### 7.2 OpenMP 中的 scope

OpenMP 中，变量 scope 指的是在 parallel block 中哪些线程可以访问该变量。

- **shared scope**：team 中所有线程都能访问。
- **private scope**：只有某一个线程能访问，它在每个线程中各有一份私有副本。
- 默认情况下，在 parallel block 之前声明的变量通常是 shared。

### 7.3 常见判断

| 变量类型 | 通常作用域 |
|---|---|
| 循环外声明、多个线程都要读的输入变量 | `shared` |
| 每个线程独立计算的临时变量 | `private` |
| 循环索引变量 | 通常 `private`，`parallel for` 中循环变量一般自动私有 |
| 累加变量 | 优先考虑 `reduction` |

---

## 8. Reduction Clause

### 8.1 reduction operator 与 reduction

Reduction operator 是二元运算，例如：

- 加法 `+`
- 乘法 `*`
- 减法 `-`
- 位运算 `& | ^`
- 逻辑运算 `&& ||`

Reduction 是反复把同一个 reduction operator 应用于一串操作数，最后得到一个结果的计算。

中间结果通常存储在同一个变量中，这个变量叫做 reduction variable。

### 8.2 OpenMP reduction 子句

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

含义：

- OpenMP 为每个线程创建 `global_result` 的私有副本。
- 每个线程在私有副本上累加。
- parallel 区域结束时，运行时系统用 `+` 把各线程副本合并到原变量。
- 可以避免手写 `critical`，通常性能更好且代码更简洁。

---

## 9. `parallel for` 指令

### 9.1 作用

```c
#pragma omp parallel for
for (...) {
    ...
}
```

含义：

- fork 一个线程组。
- 要求后面的 structured block 必须是 `for` 循环。
- OpenMP 将循环迭代划分给多个线程并行执行。

### 9.2 梯形积分的 parallel for 版本

```c
h = (b-a)/n;
approx = (f(a) + f(b))/2.0;

#pragma omp parallel for num_threads(thread_count) reduction(+: approx)
for (i = 1; i <= n-1; i++)
    approx += f(a + i*h);

approx = h*approx;
```

核心：循环各次迭代互不依赖，累加用 `reduction`。

### 9.3 可并行化 `for` 的合法形式

OpenMP 对 `for` 循环形式有限制。PPT 总结的组成：

- 初始化：`index = start`
- 条件：`index < end`、`index <= end`、`index >= end`、`index > end`
- 更新：`index++`、`++index`、`index--`、`--index`、`index += incr`、`index -= incr`、`index = index + incr`、`index = incr + index`、`index = index - incr`

注意事项：

- `index` 必须是整数或指针类型，不能是 `float`。
- `start`、`end`、`incr` 类型必须兼容。
- 如果 `index` 是指针，则 `incr` 必须是整数类型。
- `start`、`end`、`incr` 在循环执行期间不能改变。
- 循环执行期间，`index` 只能由 `for` 语句的 increment expression 修改。

---

## 10. 循环依赖：不是所有循环都能 parallel for

### 10.1 Fibonacci 例子

串行正确写法：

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

原因：

- `fibo[i]` 依赖 `fibo[i-1]` 与 `fibo[i-2]`。
- 后面的迭代依赖前面迭代的计算结果。
- 并行后迭代顺序不保证，可能读到尚未计算的值。

PPT 示例中正确序列为：

```text
1 1 2 3 5 8 13 21 34 55
```

但并行错误结果可能为：

```text
1 1 2 3 5 8 0 0 0 0
```

### 10.2 OpenMP 不自动检查依赖

OpenMP 编译器不会检查 `parallel for` 循环中的迭代依赖。

结论：一个循环中如果某些迭代的结果依赖其他迭代，则不能直接用 OpenMP `parallel for` 正确并行化。

---

## 11. 估计 π：循环依赖、private 与 default

### 11.1 Leibniz 级数

PPT 使用：

```text
π = 4 * [1 - 1/3 + 1/5 - 1/7 + ...]
  = 4 * Σ_{k=0}^{∞} (-1)^k / (2k+1)
```

串行代码：

```c
double factor = 1.0;
double sum = 0.0;

for (k = 0; k < n; k++) {
    sum += factor/(2*k+1);
    factor = -factor;
}

pi_approx = 4.0*sum;
```

### 11.2 错误并行方案 #1：`factor` 有循环依赖

```c
double factor = 1.0;
double sum = 0.0;

#pragma omp parallel for num_threads(thread_count) reduction(+:sum)
for (k = 0; k < n; k++) {
    sum += factor/(2*k+1);
    factor = -factor;
}

pi_approx = 4.0*sum;
```

问题：`factor` 的值依赖上一轮迭代；多个线程并行迭代时，`factor = -factor` 的顺序不确定，因此存在 loop dependency。

### 11.3 正确方案 #2：每次迭代独立计算 factor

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

关键点：不再用 `factor = -factor` 依赖前一轮，而是通过 `k` 的奇偶性直接计算符号；`private(factor)` 确保每个线程有自己的 `factor` 副本；`sum` 用 `reduction(+:sum)`。

### 11.4 `default` 子句

`default` 子句让程序员显式指定变量作用域。PPT 中推荐写法：

```c
double sum = 0.0;

#pragma omp parallel for num_threads(thread_count) \
    default(none) reduction(+:sum) private(k, factor) shared(n)
for (k = 0; k < n; k++) {
    if (k % 2 == 0)
        factor = 1.0;
    else
        factor = -1.0;

    sum += factor/(2*k+1);
}
```

作用：

- `default(none)` 要求所有在 parallel block 外声明但在 block 内使用的变量都必须显式声明作用域。
- 有助于避免误把变量当成 shared 或 private。
- 常用于考试和工程中检查 OpenMP 变量作用域是否清楚。

---

## 12. OpenMP 中更多循环：排序

### 12.1 Bubble Sort 串行代码

```c
for (list_length = n; list_length >= 2; list_length--)
    for (i = 0; i < list_length-1; i++)
        if (a[i] > a[i+1]) {
            tmp = a[i];
            a[i] = a[i+1];
            a[i+1] = tmp;
        }
```

普通冒泡排序中相邻比较/交换会互相影响，直接粗暴并行化内部循环并不安全。

### 12.2 Serial Odd-Even Transposition Sort

奇偶交换排序把排序分成若干 phase：

```c
for (phase = 0; phase < n; phase++)
    if (phase % 2 == 0)
        for (i = 1; i < n; i += 2)
            if (a[i-1] > a[i]) Swap(&a[i-1], &a[i]);
    else
        for (i = 1; i < n-1; i += 2)
            if (a[i] > a[i+1]) Swap(&a[i], &a[i+1]);
```

含义：

- 偶数 phase 比较 `(0,1), (2,3), (4,5), ...`
- 奇数 phase 比较 `(1,2), (3,4), (5,6), ...`
- 同一个 phase 内的比较对不重叠，因此可以并行。
- phase 与 phase 之间有依赖，需要按顺序执行。

PPT 表格示例：数组 `[9,7,8,6]`

```text
phase 0: compare (9,7), (8,6) -> 7 9 6 8
phase 1: compare (9,6)        -> 7 6 9 8
phase 2: compare (7,6), (9,8) -> 6 7 8 9
phase 3: compare (7,8)        -> 6 7 8 9
```

### 12.3 第一种 OpenMP Odd-Even Sort：每个 phase 创建 parallel for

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

特点：每个 phase 中都有一个 `parallel for`；每次 phase 都 fork/join 线程，开销较大。

### 12.4 第二种 OpenMP Odd-Even Sort：一个 parallel 区域 + 多个 `for`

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

核心区别：外层只创建一次线程组；`#pragma omp for` 告诉 OpenMP 用已有 team 并行化后面的 `for` 循环；`omp for` 末尾默认有 barrier，使所有线程完成当前 phase 后再进入下一 phase，这对 odd-even sort 是必要的。

### 12.5 性能对比

PPT 给出的运行时间表，单位秒：

| thread_count | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| Two `parallel for` directives | 0.770 | 0.453 | 0.358 | 0.305 |
| Two `for` directives | 0.732 | 0.376 | 0.294 | 0.239 |

结论：使用一个 parallel 区域加多个 `omp for` 更快，因为减少反复创建和销毁线程组的开销。

---

## 13. Loop Scheduling：循环调度

### 13.1 为什么需要 scheduling

有些循环的每次迭代工作量不同。PPT 定义函数：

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

`f(i)` 调用 `sin` 大约 `i` 次，所以 `f(i)` 的运行时间与 `i` 成正比。于是循环：

```c
sum = 0.0;
for (i = 0; i <= n; i++)
    sum += f(i);
```

中，后面的迭代比前面的迭代重。

### 13.2 默认块划分的问题

如果默认按连续块划分给两个线程，前半段较小 `i` 工作轻，后半段较大 `i` 工作重，容易负载不均衡。

PPT 结果：

- `n = 10,000`
- 1 个线程：运行时间 `3.67s`
- 2 个线程默认分配：运行时间 `2.76s`，speedup = `1.33`
- 2 个线程 cyclic assignment：运行时间 `1.84s`，speedup = `1.99`

### 13.3 cyclic partitioning

循环分配思想：

```text
Thread 0: 0, n/t, 2n/t, ...
Thread 1: 1, n/t+1, 2n/t+1, ...
...
Thread t-1: t-1, n/t+t-1, 2n/t+t-1, ...
```

在 OpenMP 中可用：

```c
#pragma omp parallel for num_threads(thread_count) \
    reduction(+:sum) schedule(static, 1)
for (i = 0; i <= n; i++)
    sum += f(i);
```

`static,1` 表示 chunk size 为 1 的静态循环分配，即 round-robin / cyclic。

### 13.4 schedule 子句语法

```c
schedule(type, chunksize)
```

`type` 可取：`static`、`dynamic`、`guided`、`auto`、`runtime`。

### 13.5 `static`

含义：迭代在循环执行前就分配给各线程。若给定 chunk size，则先将迭代切成连续 chunk，再按线程顺序轮转分配。开销低，但当每个迭代耗时差异大时可能负载不均衡。

PPT 示例：12 个迭代 `0,1,...,11`，3 个线程。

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

### 13.6 `dynamic`

含义：迭代被划分为大小为 `chunksize` 的连续 chunk；每个线程执行完一个 chunk 后，再向运行时系统请求下一个 chunk，直到所有迭代完成。适合迭代耗时不均匀的情况，但运行时调度开销比 `static` 大。

### 13.7 `guided`

含义：每个线程执行完 chunk 后也会继续请求新 chunk，但随着计算推进，新分配的 chunk size 会逐渐减小。早期用大 chunk 减少调度开销，后期用小 chunk 改善负载均衡。

PPT 示例：梯形法迭代 `1–9999`，2 个线程，guided schedule。chunk 大小大致从 `5000, 2500, 1250, 625, 312, 156, ...` 逐渐减小，直到 1。

### 13.8 `runtime`

含义：循环调度方式由环境变量 `OMP_SCHEDULE` 在运行时决定。`OMP_SCHEDULE` 可以设置成 `static`、`dynamic`、`guided` 等可用于 schedule 子句的值。

```bash
export OMP_SCHEDULE="dynamic,4"
```

```c
#pragma omp parallel for schedule(runtime)
for (...) {
    ...
}
```

优点：不用重新编译程序即可测试不同调度策略。

### 13.9 `auto`

由编译器和/或运行时系统决定调度策略，程序员把调度选择交给系统。

---

## 14. Producers and Consumers：生产者-消费者与队列

### 14.1 队列

队列可以抽象为超市排队付款的顾客队伍，是多线程应用中的自然数据结构。

生产者-消费者模型：

- Producer threads 产生请求或数据。
- Consumer threads 消费请求，查找或生成需要的数据。

### 14.2 共享消息队列

在共享内存程序中，可以让每个线程都有一个 shared message queue：线程 A 给线程 B “发送消息”即把消息 enqueue 到 B 的队列中；线程 B “接收消息”即从自己队列头部 dequeue 消息。虽然这像 message passing，但底层仍是 shared-memory + shared queue。

### 14.3 Message-Passing 程序骨架

```c
for (sent_msgs = 0; sent_msgs < send_max; sent_msgs++) {
    Send_msg();
    Try_receive();
}

while (!Done())
    Try_receive();
```

含义：每个线程先发送一定数量的消息；发送过程中也尝试接收；发送完后继续接收，直到整个系统终止条件满足。

### 14.4 Sending Messages

```c
mesg = random();
dest = random() % thread_count;

#pragma omp critical
Enqueue(queue, dest, my_rank, mesg);
```

`Enqueue` 修改共享队列，必须被互斥机制保护。若用普通 `critical`，所有队列的入队操作都被同一个全局临界区串行化。

### 14.5 Receiving Messages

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

从共享队列 dequeue 也可能需要互斥。真实程序中，判断 `queue_size` 与 `Dequeue` 之间也要小心 race condition。

### 14.6 Termination Detection

```c
queue_size = enqueued - dequeued;

if (queue_size == 0 && done_sending == thread_count)
    return TRUE;
else
    return FALSE;
```

含义：当前所有队列中没有待处理消息，且所有线程都已完成发送。`done_sending` 由每个线程在完成其发送循环后递增，对它的更新也需要同步保护。

### 14.7 Startup：队列初始化与 barrier

程序开始时：master thread 获取命令行参数并分配 message queue 数组，每个线程一个队列。队列数组需要 shared，因为任意线程都可能向任意其他线程的队列发送消息。

同步问题：某些线程可能先完成自己队列的分配，而其他线程还没完成。因此需要显式 barrier：

```c
#pragma omp barrier
```

线程遇到 barrier 后阻塞，直到 team 中所有线程都到达 barrier，之后所有线程继续执行。

---

## 15. Atomic Directive

### 15.1 `atomic` 与 `critical` 的区别

`atomic` 只能保护由**单个 C 赋值语句**构成的临界区。

```c
#pragma omp atomic
x += expr;
```

相比 `critical`：`critical` 可保护任意 structured block；`atomic` 只能保护有限的更新语句，但通常更高效。

### 15.2 `atomic` 允许的语句形式

PPT 给出的形式包括：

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

### 15.3 为什么 atomic 更高效

许多处理器提供特殊的 load-modify-store 指令。如果临界区只是 load、modify、store，那么用底层原子指令保护会比进入通用临界区更高效。

---

## 16. Named Critical Sections 与 Locks

### 16.1 Named critical

```c
#pragma omp critical(name)
{
    ...
}
```

性质：不同名字的 critical block 可以同时执行；同名 critical block 互斥；名字在编译时确定。

局限：PPT 的消息队列例子希望“每个线程队列一个不同临界区”，但队列数量可能运行时决定，`critical(name)` 的名字不能动态生成，因此需要更灵活的 locks。

### 16.2 Locks 的概念

Lock 由数据结构和函数组成，允许程序员显式地对临界区强制互斥。一般流程：

```c
/* Executed by one thread */
Initialize the lock data structure;

/* Executed by multiple threads */
Attempt to lock or set the lock data structure;
Critical section;
Unlock or unset the lock data structure;

/* Executed by one thread */
Destroy the lock data structure;
```

OpenMP 常用函数：

```c
omp_lock_t lock;

omp_init_lock(&lock);
omp_set_lock(&lock);
omp_unset_lock(&lock);
omp_destroy_lock(&lock);
```

### 16.3 在消息传递程序中使用 locks

原来用一个全局 critical 的入队：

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

优点：访问不同队列的线程可以并发，只在访问同一个队列时互斥，比一个全局 critical 细粒度。

---

## 17. 互斥机制的 Caveats

PPT 总结了几个重要陷阱：

1. 不要混用不同互斥机制保护同一个临界区。例如 `critical` 不一定会排斥 `atomic`。同一个共享资源应使用一致的互斥机制。
2. OpenMP 的互斥构造不保证 fairness。可能出现某个线程长期抢不到锁，极端情况下线程可能一直被阻塞。
3. 嵌套 locks / critical 可能导致死锁。例如线程 0 持有 lock A 等待 lock B，线程 1 持有 lock B 等待 lock A。

---

## 18. Matrix-vector multiplication

### 18.1 数学形式

```text
y_i = a_{i0}x_0 + a_{i1}x_1 + ... + a_{i,n-1}x_{n-1}
```

其中矩阵 `A` 为 `m × n`，向量 `x` 长度为 `n`，结果向量 `y` 长度为 `m`。

### 18.2 串行代码

```c
for (i = 0; i < m; i++) {
    y[i] = 0.0;
    for (j = 0; j < n; j++)
        y[i] += A[i][j]*x[j];
}
```

### 18.3 OpenMP 并行化

每个 `i` 对应一行，计算不同 `y[i]` 之间互不依赖，因此可并行外层循环：

```c
#pragma omp parallel for num_threads(thread_count) \
    default(none) private(i, j) shared(A, x, y, m, n)
for (i = 0; i < m; i++) {
    y[i] = 0.0;
    for (j = 0; j < n; j++)
        y[i] += A[i][j]*x[j];
}
```

注意：`i, j` 是私有变量；`A, x, y, m, n` 是共享变量；每个线程写不同 `y[i]`，无写写冲突。若并行内层 `j` 循环，则 `y[i]` 的累加需要 reduction 或其他同步。

### 18.4 运行时间与效率

PPT 给出不同矩阵维度下的运行时间和效率：

| Threads | 8,000,000×8 Time | 8,000,000×8 Eff. | 8000×8000 Time | 8000×8000 Eff. | 8×8,000,000 Time | 8×8,000,000 Eff. |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.322 | 1.000 | 0.264 | 1.000 | 0.333 | 1.000 |
| 2 | 0.219 | 0.735 | 0.189 | 0.698 | 0.300 | 0.555 |
| 4 | 0.141 | 0.571 | 0.119 | 0.555 | 0.303 | 0.275 |

效率公式：

```text
Efficiency = Speedup / thread_count
Speedup = T_serial / T_parallel
```

现象：维度不同会显著影响并行效率。当外层可分配的行数很少（如 `8 × 8,000,000`），外层并行只有 8 个任务，线程数增加后负载和开销问题明显，效率较低。

---

## 19. Thread-Safety

### 19.1 PPT 中的 Tokenize 例子

```c
void Tokenize(
    char* lines[]      /* in/out */,
    int line_count     /* in     */,
    int thread_count   /* in     */) {

    int my_rank, i, j;
    char *my_token;

#   pragma omp parallel num_threads(thread_count) \
        default(none) private(my_rank, i, j, my_token) \
        shared(lines, line_count)
    {
        my_rank = omp_get_thread_num();

#       pragma omp for schedule(static, 1)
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
}
```

### 19.2 线程安全问题

`strtok` 典型问题：它内部维护静态状态，多线程同时调用时，不同线程的 tokenization 状态可能相互覆盖，因此 `strtok` 不是线程安全的。

改进方向：使用线程安全版本，例如 POSIX 的 `strtok_r`；或保证同一时间只有一个线程调用相关非线程安全函数，但这会降低并行性。考试中看到 C 库函数出现在并行区域时，要思考它是否 thread-safe。

---

## 20. 本章总结

### 20.1 OpenMP 基础

- OpenMP 是共享内存系统编程标准。
- OpenMP 使用特殊函数和预处理器 directive，即 pragmas。
- OpenMP 程序通常启动多个线程，而不是多个进程。
- OpenMP directive 可以由 clauses 修改，例如 `num_threads`、`private`、`shared`、`default`、`reduction`、`schedule`。

### 20.2 Race condition 与 mutual exclusion

共享内存程序中的主要问题之一是 race condition。OpenMP 提供多种互斥机制：

- `critical`
- named `critical`
- `atomic`
- simple locks

选择原则：简单单变量更新优先考虑 `atomic` 或 `reduction`；一般临界区用 `critical`；多个动态资源分别加锁用 locks；能用 reduction 表达的累加，不要手写 critical。

### 20.3 循环并行化

- 许多串行 `for` 循环可通过 `parallel for` 少量修改并行化。
- 但 OpenMP 不会自动检查循环依赖。
- 有迭代间依赖的循环不能直接 parallel for。
- 默认大多数系统对 parallel for 使用块划分。
- OpenMP 提供多种 scheduling 选择，以适应负载均衡需求。

### 20.4 变量作用域

OpenMP 中变量 scope 是指变量可被哪些线程访问：`shared` 表示 team 中所有线程共享，`private` 表示每个线程有自己的副本。parallel block 外声明的变量默认多为 shared。推荐在复杂并行区域使用 `default(none)` 显式声明作用域。

### 20.5 Reduction

Reduction 是反复对一串操作数应用同一个二元运算，最终得到单个结果的计算。

```c
#pragma omp parallel for reduction(+:sum)
```

可自动完成私有副本创建、各线程局部累加、线程结束后的合并。

---

## 21. 考试速记清单

### 21.1 指令与子句

```c
#pragma omp parallel
#pragma omp parallel num_threads(thread_count)
#pragma omp parallel for
#pragma omp for
#pragma omp critical
#pragma omp critical(name)
#pragma omp atomic
#pragma omp barrier
```

```c
private(...)
shared(...)
default(none)
reduction(op: var)
schedule(type, chunksize)
```

### 21.2 常用函数

```c
omp_get_thread_num()
omp_get_num_threads()

omp_init_lock(&lock)
omp_set_lock(&lock)
omp_unset_lock(&lock)
omp_destroy_lock(&lock)
```

### 21.3 编译命令

```bash
gcc -g -Wall -fopenmp -o program program.c
```

### 21.4 判断题高频点

- `parallel for` 后面必须是 `for` 循环。
- `parallel` 后面是 structured block。
- `num_threads` 不保证一定启动指定数量线程。
- `parallel for` 不检查循环依赖。
- `fibo[i] = fibo[i-1] + fibo[i-2]` 不能直接 parallel for。
- `critical` 可以保护多语句，但开销大。
- `atomic` 只能保护特定单条更新语句，但通常更高效。
- `reduction` 是并行累加的优先方案。
- `default(none)` 强制显式声明外部变量作用域。
- `static,1` 可实现 cyclic 分配。
- `dynamic` 适合负载不均，但有调度开销。
- `guided` chunk 逐渐变小。
- `runtime` 由 `OMP_SCHEDULE` 决定。
- named critical 的名字编译时确定，不能按运行时队列编号动态生成。
- locks 适合给多个动态资源分别加锁。
- 不要混用 `critical`、`atomic`、locks 保护同一个共享资源。
- OpenMP 互斥构造不保证公平性。
- 嵌套互斥可能死锁。
- C 库函数并不一定 thread-safe，例如 `strtok`。

---

## 22. 页码知识点索引

| PPT 页码 | 知识点 |
|---:|---|
| 1–3 | 课程标题、参考资料、Roadmap |
| 4–5 | OpenMP 定义，共享内存系统 |
| 6–8 | pragmas，Hello OpenMP，编译运行与输出不确定性 |
| 9–15 | `parallel`、fork/join、clause、`num_threads`、team/master/slaves、`_OPENMP` |
| 16–25 | 梯形积分法，任务划分，race condition，`critical` |
| 26–28 | 变量作用域，shared/private，默认规则 |
| 29–35 | reduction 概念、语法与可用运算符 |
| 36–43 | `parallel for`，合法循环形式，循环依赖，Fibonacci 反例 |
| 44–48 | π 估计，`factor` 依赖，`private`，`default(none)` |
| 49–55 | Bubble sort，odd-even transposition sort，两种 OpenMP 写法与性能对比 |
| 56–69 | 循环调度，`schedule`，`static/dynamic/guided/auto/runtime`，`OMP_SCHEDULE` |
| 70–78 | 生产者-消费者、队列、消息传递、终止检测、barrier |
| 79–86 | `atomic`、named `critical`、locks、互斥 caveats |
| 87–89 | 矩阵向量乘法，运行效率，thread safety |
| 90–93 | 总结：OpenMP 标准、race condition、互斥、调度、scope、reduction |
