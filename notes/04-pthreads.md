# 04 用 Pthreads 进行共享内存编程

> 来源：`04-Pthreads.pdf`，题名为“用Pthreads进行共享内存编程”，第 1-117 页。  
> 参考资料：Peter S. Pacheco，《并行程序设计导论》，Chapter 4 Shared-Memory Programming With Pthreads。  
> 主线：共享内存系统、POSIX Threads 程序结构、线程创建与回收、矩阵向量乘法、临界区、race condition、busy-waiting、mutex、semaphore、producer-consumer/message passing、barrier、condition variable、read-write lock、cache coherence、false sharing、thread safety。

---

## 0. Roadmap 与复习主线

PPT Roadmap 明确列出：

1. Problems programming shared memory systems.
2. Controlling access to a critical section.
3. Thread synchronization.
4. Programming with POSIX threads.
5. Mutexes.
6. Producer-consumer synchronization and semaphores.
7. Barriers and condition variables.
8. Read-write locks.
9. Thread safety.

一句话概括：**Pthreads 是 POSIX 系统上的共享内存多线程 API；线程共享同一进程地址空间，因此共享变量通信很方便，但也必须显式处理数据竞争、临界区、线程顺序、同步、缓存一致性、false sharing 和线程安全问题。**

---

## 1. Shared memory system、process 与 thread

### 1.1 Shared memory system

共享内存系统的结构是：多个 CPU/core 通过 interconnect 访问同一块 memory。

这意味着：

- 多个执行单元可以直接访问同一地址空间中的变量。
- 线程间通信可以通过共享变量完成，不需要 MPI 式显式 `send/recv`。
- 共享变量会带来数据竞争、临界区、同步、cache coherence、false sharing 等问题。

### 1.2 Process 与 Thread

PPT 定义：

- **Process**：一个正在运行或被挂起的程序实例。
- **Thread**：类似轻量级进程（light-weight process）。
- 在共享内存程序中，一个进程可以有多个控制线程（multiple threads of control）。

对比：

| 对象 | 典型特征 |
|---|---|
| Process | 更重，通常有独立地址空间；MPI 中常用进程作为并行执行单元 |
| Thread | 更轻，同一进程内多个线程共享全局变量、堆等资源 |

### 1.3 POSIX Threads / Pthreads

Pthreads 的含义：

- POSIX = Portable Operating System Interface。
- Pthreads = POSIX Threads。
- Pthreads 是 Unix-like 操作系统上的多线程编程 API 标准。
- 它是一个可以和 C 程序链接的库。
- 需要 `#include <pthread.h>`。
- Pthreads API 只在 POSIX 系统上可用，例如 Linux、MacOS X、Solaris、HPUX 等。

---

## 2. Pthreads Hello World

### 2.1 头文件、全局变量、线程函数声明

Hello World 示例包含：

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

/* Global variable: accessible to all threads */
int thread_count;

void *Hello(void *rank);   /* Thread function */
```

关键点：

- `pthread.h` 声明 Pthreads 的函数、常量、类型等。
- `thread_count` 是全局变量，所有线程都可以访问。
- 线程函数原型必须是 `void* function(void*)`。

### 2.2 `main` 中的线程句柄数组

```c
long thread;                       /* Use long in case of a 64-bit system */
pthread_t *thread_handles;

thread_count = strtol(argv[1], NULL, 10);
thread_handles = malloc(thread_count * sizeof(pthread_t));
```

要点：

- `pthread_t` 是 Pthreads 表示线程的类型。
- 一个线程对应一个 `pthread_t` 对象。
- 这里动态分配 `thread_handles` 数组，保存所有线程句柄。
- `thread_count` 从命令行读取。

### 2.3 创建线程：`pthread_create`

```c
for (thread = 0; thread < thread_count; thread++)
    pthread_create(&thread_handles[thread], NULL, Hello, (void*) thread);
```

函数原型：

```c
int pthread_create(
    pthread_t* thread_p,              /* out */
    const pthread_attr_t* attr_p,     /* in  */
    void* (*start_routine)(void*),    /* in  */
    void* arg_p                       /* in  */
);
```

参数含义：

- `thread_p`：输出参数，保存新线程的 `pthread_t` 对象；调用前要为其分配空间。
- `attr_p`：线程属性，本 PPT 不使用，直接传 `NULL`。
- `start_routine`：线程开始执行的函数。
- `arg_p`：传给线程函数的参数指针。

### 2.4 主线程与回收线程：`pthread_join`

```c
printf("Hello from the main thread\n");

for (thread = 0; thread < thread_count; thread++)
    pthread_join(thread_handles[thread], NULL);

free(thread_handles);
return 0;
```

要点：

- 主线程会 fork 出若干 worker threads。
- 对每个线程调用一次 `pthread_join`。
- `pthread_join` 会等待对应线程结束。
- 所有线程结束后再释放线程句柄数组。

### 2.5 线程函数 `Hello`

```c
void *Hello(void *rank) {
    long my_rank = (long) rank;  /* Use long in case of a 64-bit system */

    printf("Hello from thread %ld of %d\n", my_rank, thread_count);

    return NULL;
}
```

要点：

- `rank` 被声明为 `void*`，在线程函数内部转换为 `long`。
- PPT 强调用 `long` 是为了兼容 64-bit system。
- 返回值为 `NULL`。

### 2.6 编译与运行

编译命令：

```bash
gcc -g -Wall -o pth_hello pth_hello.c -lpthread
```

含义：

- `-g`：生成调试信息。
- `-Wall`：打开常见 warning。
- `-o pth_hello`：指定可执行文件名。
- `-lpthread`：链接 Pthreads 库。

运行命令：

```bash
./pth_hello <number of threads>
./pth_hello 1
./pth_hello 4
```

示例输出中，主线程输出：

```text
Hello from the main thread
```

子线程输出类似：

```text
Hello from thread 0 of 4
Hello from thread 1 of 4
Hello from thread 2 of 4
Hello from thread 3 of 4
```

---

## 3. 全局变量与线程启动/停止机制

### 3.1 Global variables

PPT 明确提醒：

- 全局变量可能引入 subtle and confusing bugs。
- 只有真正需要时才使用全局变量。
- 全局变量是 shared variables，多个线程可以同时访问。

### 3.2 Pthreads 与 MPI 启动方式不同

- MPI 中进程通常由脚本或 `mpiexec` 启动。
- Pthreads 中线程由程序可执行文件自己启动，即主线程调用 `pthread_create` 创建其他线程。

### 3.3 `pthread_t` objects

PPT 对 `pthread_t` 的说明：

- `pthread_t` 是 opaque object。
- 它实际存储的数据是 system-specific。
- 用户代码不能直接访问它的数据成员。
- Pthreads 标准保证 `pthread_t` 存储了足够信息，可以唯一标识与它关联的线程。

### 3.4 线程函数原型

```c
void* thread_function(void* args_p);
```

解释：

- C 中 `void*` 可以转换成任意指针类型。
- 因此 `args_p` 可以指向一个包含多个参数的结构体或数组。
- 同理，线程函数返回的 `void*` 也可以指向多个返回值构成的数据对象。

### 3.5 Fork and join

PPT 图示说明：主线程 fork 出 thread 0、thread 1；这些线程并发执行；主线程再 join 它们。

结论：

- `pthread_create` 对应 fork / start thread。
- `pthread_join` 对应 wait / join thread。
- 一个 `pthread_join` 等待一个 `pthread_t` 对象对应的线程完成。

---

## 4. Pthreads 矩阵向量乘法

### 4.1 数学形式

给定矩阵 `A` 和向量 `x`，计算：

```text
y = A x
```

第 `i` 个分量为：

```text
y_i = a_{i0} x_0 + a_{i1} x_1 + ... + a_{i,n-1} x_{n-1}
```

也就是：

```text
y_i = sum_{j=0}^{n-1} a_{ij} x_j
```

### 4.2 串行伪代码

```c
/* For each row of A */
for (i = 0; i < m; i++) {
    y[i] = 0.0;
    /* For each element of the row and each element of x */
    for (j = 0; j < n; j++)
        y[i] += A[i][j] * x[j];
}
```

### 4.3 按行划分给线程

PPT 中 3 个线程的例子：

| Thread | Components of `y` |
|---|---|
| 0 | `y[0]`, `y[1]` |
| 1 | `y[2]`, `y[3]` |
| 2 | `y[4]`, `y[5]` |

即每个线程负责若干行，对应计算若干个 `y[i]`。

### 4.4 Pthreads 版本核心代码

```c
void *Pth_mat_vect(void *rank) {
    long my_rank = (long) rank;
    int i, j;
    int local_m = m / thread_count;
    int my_first_row = my_rank * local_m;
    int my_last_row = (my_rank + 1) * local_m - 1;

    for (i = my_first_row; i <= my_last_row; i++) {
        y[i] = 0.0;
        for (j = 0; j < n; j++)
            y[i] += A[i][j] * x[j];
    }

    return NULL;
}
```

关键点：

- `local_m = m / thread_count`：每个线程处理的行数。
- `my_first_row = my_rank * local_m`。
- `my_last_row = (my_rank + 1) * local_m - 1`。
- 这个示例默认 `m` 能被 `thread_count` 整除。
- 每个线程写不同的 `y[i]`，因此这个简单划分不需要互斥。

---

## 5. Critical sections、π 估计与 race condition

### 5.1 Leibniz 级数估计 π

PPT 使用公式：

```text
π = 4(1 - 1/3 + 1/5 - 1/7 + ... + (-1)^n/(2n+1) + ...)
```

串行代码：

```c
double factor = 1.0;
double sum = 0.0;
for (i = 0; i < n; i++, factor = -factor) {
    sum += factor / (2*i + 1);
}
pi = 4.0 * sum;
```

### 5.2 多线程求和的线程函数

PPT 给出线程函数框架：

```c
void *Thread_sum(void *rank) {
    long my_rank = (long) rank;
    double factor;
    long long i;
    long long my_n = n / thread_count;
    long long my_first_i = my_n * my_rank;
    long long my_last_i = my_first_i + my_n;

    if (my_first_i % 2 == 0)
        factor = 1.0;
    else
        factor = -1.0;

    for (i = my_first_i; i < my_last_i; i++, factor = -factor) {
        sum += factor / (2*i + 1);
    }

    return NULL;
}
```

问题在于：多个线程同时更新共享变量 `sum`。

### 5.3 Race condition

PPT 用 `x = x + y` 的例子说明 race condition：

- Thread 0 计算得到 `y = 1`，想做 `x = x + 1`。
- Thread 1 计算得到 `y = 2`，想做 `x = x + 2`。
- 如果二者都先把旧的 `x = 0` 读入寄存器，再分别写回，最终可能得到 `x = 1` 或 `x = 2`，而不是期望的 `x = 3`。

本质：读—改—写不是原子的，多个线程交错执行时结果不确定。

### 5.4 Critical section

**Critical section** 是访问或更新共享资源、且一次只能由一个线程执行的代码段。

在 π 求和中，下面这句就是临界区：

```c
sum += factor / (2*i + 1);
```

或者在局部求和后：

```c
sum += my_sum;
```

---

## 6. Busy-waiting

### 6.1 定义

Busy-waiting 指：线程反复测试某个条件，但在条件满足前实际上不做有用工作。

典型形式：

```c
while (flag != my_rank);
```

PPT 提醒：

- busy-waiting 可能持续占用 CPU 却没有任何有效计算。
- 要小心 optimizing compilers，因为编译器可能优化对 `flag` 的读取。
- `flag` 由主线程初始化为 0。

### 6.2 用 busy-waiting 顺序更新全局 `sum`

每次迭代都按线程编号顺序进入临界区：

```c
for (i = my_first_i; i < my_last_i; i++, factor = -factor) {
    while (flag != my_rank);
    sum += factor / (2*i + 1);
    flag = (flag + 1) % thread_count;
}
```

问题：每次循环都要等待，开销很大。

### 6.3 改进：先局部求和，再一次性进入临界区

```c
double my_sum = 0.0;

for (i = my_first_i; i < my_last_i; i++, factor = -factor)
    my_sum += factor / (2*i + 1);

while (flag != my_rank);
sum += my_sum;
flag = (flag + 1) % thread_count;
```

这样只在最后汇总时进入临界区一次，比每个项都进入临界区好。

### 6.4 busy-waiting 的性能问题

PPT 的实验现象：

- 当线程数不超过核心数时，busy-waiting 与 mutex 版本都可以接近理想加速。
- 当线程数超过核心数时，busy-waiting 版本会显著变慢。
- 例如 2 个四核处理器系统上，`n = 10^8`：

| Threads | Busy-waiting | Mutex |
|---:|---:|---:|
| 1 | 2.90 | 2.90 |
| 2 | 1.45 | 1.45 |
| 4 | 0.73 | 0.73 |
| 8 | 0.38 | 0.38 |
| 16 | 0.50 | 0.38 |
| 32 | 0.80 | 0.40 |
| 64 | 3.56 | 0.38 |

原因：线程数大于 core 数时，正在 busy-wait 的线程可能占据 CPU，而真正应该进入临界区的线程反而没有被调度。

---

## 7. Mutexes

### 7.1 Mutex 的定义

Mutex = mutual exclusion。

PPT 定义：

- busy-waiting 的线程可能一直占用 CPU 却不做事。
- mutex 是一种特殊变量，可以限制同一时间只有一个线程访问临界区。
- Pthreads 的 mutex 类型是：

```c
pthread_mutex_t
```

### 7.2 mutex 初始化、加锁、解锁、销毁

初始化：

```c
int pthread_mutex_init(
    pthread_mutex_t* mutex_p,
    const pthread_mutexattr_t* attr_p
);
```

进入临界区前加锁：

```c
int pthread_mutex_lock(pthread_mutex_t* mutex_p);
```

离开临界区后解锁：

```c
int pthread_mutex_unlock(pthread_mutex_t* mutex_p);
```

不再使用时销毁：

```c
int pthread_mutex_destroy(pthread_mutex_t* mutex_p);
```

### 7.3 用 mutex 保护全局 `sum`

```c
void *Thread_sum(void *rank) {
    long my_rank = (long) rank;
    double factor, my_sum = 0.0;
    long long i;
    long long my_n = n / thread_count;
    long long my_first_i = my_n * my_rank;
    long long my_last_i = my_first_i + my_n;

    if (my_first_i % 2 == 0)
        factor = 1.0;
    else
        factor = -1.0;

    for (i = my_first_i; i < my_last_i; i++, factor = -factor)
        my_sum += factor / (2*i + 1);

    pthread_mutex_lock(&mutex);
    sum += my_sum;
    pthread_mutex_unlock(&mutex);

    return NULL;
}
```

### 7.4 mutex 与 busy-waiting 的区别

| 机制 | 特点 | 问题 |
|---|---|---|
| Busy-waiting | 可以强行规定访问顺序 | 浪费 CPU；线程数多于 core 时很差；可能受编译器优化影响 |
| Mutex | 保证互斥，系统负责阻塞/唤醒 | 不保证线程进入临界区的顺序 |

---

## 8. Producer-consumer synchronization 与 Semaphores

### 8.1 为什么只用 mutex 不够

PPT 提出：

- Busy-waiting 可以强制线程访问临界区的顺序。
- Mutex 只保证互斥，访问顺序交给系统调度。
- 有些应用必须控制线程访问临界区的顺序。

例如矩阵乘法不满足交换律：

```text
A * B * C != C * B * A
```

因此不能只依赖“谁先拿到 mutex 谁先执行”。

### 8.2 发送消息的第一次尝试

PPT 中的初步方案类似：

```c
messages[dest] = my_msg;
while (messages[my_rank] == NULL);
```

问题：在双核系统上运行 2 个以上线程时，有些消息可能永远收不到；根源是 busy-waiting 与调度/核心数量之间的冲突。

### 8.3 Semaphores 不是 Pthreads 的一部分

PPT 明确指出：semaphores are not part of Pthreads，需要额外包含：

```c
#include <semaphore.h>
```

信号量类型：

```c
sem_t
```

### 8.4 信号量函数

初始化：

```c
int sem_init(sem_t *sem, int pshared, unsigned int value);
```

- `pshared = 0`：信号量在当前进程的多个线程之间共享。
- `value`：信号量初始值。

等待：

```c
int sem_wait(sem_t *sem);
```

- 如果 `sem > 0`，解除阻塞，并将 `sem` 的值减 1。
- 如果 `sem == 0`，当前线程阻塞，直到其他线程 `sem_post`。

释放/通知：

```c
int sem_post(sem_t *sem);
```

- 将信号量的值加 1。
- 如果有线程阻塞在该信号量上，会唤醒其中一个线程。
- 被唤醒线程的选择机制由线程调度器决定。

销毁：

```c
int sem_destroy(sem_t *sem);
```

### 8.5 Semaphore 与 Mutex 的区别

| 机制 | 控制含义 |
|---|---|
| Mutex | 只允许 1 个线程进入临界区 |
| Semaphore | 允许最多 `value` 个线程同时通过；`value` 可为任意非负整数 |

### 8.6 用 semaphores 发送消息

核心思想：为每个线程准备一个信号量，初始值为 0，表示“还没有收到消息”。

伪代码结构：

```c
sem_t* semaphores;
char** messages;

/* main thread initializes each semaphore to 0 */
for (thread = 0; thread < thread_count; thread++)
    sem_init(&semaphores[thread], 0, 0);
```

每个线程发送给目标线程：

```c
dest = (my_rank + 1) % thread_count;
messages[dest] = my_msg;
sem_post(&semaphores[dest]);

sem_wait(&semaphores[my_rank]);
printf("Thread %ld > %s\n", my_rank, messages[my_rank]);
```

含义：

- 发送方把消息写到接收方对应的槽位。
- 发送方对接收方信号量 `sem_post`。
- 接收方在自己的信号量上 `sem_wait`，直到消息到达。
- 输出顺序不一定固定，因为 semaphores 保证等待/通知，不保证全局打印顺序。

---

## 9. Barriers

### 9.1 Barrier 的定义

Barrier 是一个同步点：所有线程都必须到达该点之后，任何线程才能继续往后执行。

可以理解为：大家都到齐，再一起出发。

### 9.2 Barrier 的用途：计时

PPT 说明，barrier 可用于计时最慢线程：

1. 所有线程先到 barrier。
2. 到齐后统一开始计时。
3. 每个线程执行自己的任务。
4. 最后取所有线程 elapsed time 的最大值作为并行程序时间。

### 9.3 Barrier 的用途：调试

PPT 给出调试思想：

```c
Barrier();
if (my_rank == 0) {
    printf("All threads reached this point\n");
    fflush(stdout);
}
```

含义：只有所有线程都到达某个位置后，0 号线程才打印提示。

### 9.4 Busy-waiting + mutex 实现 barrier

基本思想：用共享计数器 `counter` 记录已经到达 barrier 的线程数。

```c
pthread_mutex_lock(&barrier_mutex);
counter++;
pthread_mutex_unlock(&barrier_mutex);

while (counter < thread_count);
```

PPT 强调：如果程序中有多个 barrier，一个 `counter` 可能不够；需要为每个 barrier 使用独立 counter，或者用更安全的 barrier 实现。

### 9.5 Semaphore 实现 barrier

PPT 中的结构：

```c
int counter = 0;
sem_t count_sem;    /* initialized to 1 */
sem_t barrier_sem;  /* initialized to 0 */
```

思想：

- `count_sem` 保护 `counter`。
- 前 `thread_count - 1` 个到达的线程在 `barrier_sem` 上等待。
- 最后一个到达的线程负责唤醒其他线程。

伪代码：

```c
sem_wait(&count_sem);
if (counter == thread_count - 1) {
    counter = 0;
    sem_post(&count_sem);
    for (j = 0; j < thread_count - 1; j++)
        sem_post(&barrier_sem);
} else {
    counter++;
    sem_post(&count_sem);
    sem_wait(&barrier_sem);
}
```

---

## 10. Condition variables

### 10.1 条件变量的定义

Condition variable 是一种数据对象，允许线程在某个事件或条件发生前挂起；另一个线程可以在事件发生时 signal/broadcast，使等待线程继续执行。

PPT 强调：**condition variable 总是和 mutex 关联使用。**

### 10.2 条件变量等待过程

概念流程：

1. 线程进入临界区，持有 mutex。
2. 检查条件是否满足。
3. 如果条件满足，就 signal/broadcast 其他线程。
4. 如果条件不满足，线程会释放 mutex 并阻塞。
5. 被唤醒后，线程会重新获得 mutex，然后继续执行。
6. 最后退出临界区并释放 mutex。

### 10.3 为什么 `pthread_cond_wait` 需要 mutex

PPT 中文解释的重点：

- 调用 `pthread_cond_wait` 时，线程处在临界区并持有 mutex。
- `pthread_cond_wait` 会在阻塞前释放相关 mutex，让其他线程能够进入临界区修改条件。
- 当条件满足并被唤醒时，等待线程必须重新获得该 mutex 才能继续执行。
- 因此 `pthread_cond_wait` 必须知道要释放和重新获取的是哪一个 mutex。

### 10.4 条件变量实现 barrier

PPT 中的典型代码结构：

```c
pthread_mutex_lock(&mutex);
counter++;
if (counter == thread_count) {
    counter = 0;
    pthread_cond_broadcast(&cond_var);
} else {
    while (pthread_cond_wait(&cond_var, &mutex) != 0);
}
pthread_mutex_unlock(&mutex);
```

涉及 API：

```c
pthread_cond_init
pthread_cond_wait
pthread_cond_signal
pthread_cond_broadcast
pthread_cond_destroy
```

其中：

- `pthread_cond_signal`：唤醒一个等待线程。
- `pthread_cond_broadcast`：唤醒所有等待线程。
- barrier 场景通常需要 broadcast。

---

## 11. Read-write locks 与链表例子

### 11.1 链表数据结构

PPT 使用 sorted linked list 作为共享数据结构。

节点结构：

```c
struct list_node_s {
    int data;
    struct list_node_s* next;
};
```

为了简化，Pthreads 版本使用全局变量：

```c
struct list_node_s* head_p;
```

### 11.2 `Member`

`Member(value)` 判断有序链表中是否存在 `value`。

伪代码逻辑：

```c
curr_p = head_p;
while (curr_p != NULL && curr_p->data < value)
    curr_p = curr_p->next;

if (curr_p == NULL || curr_p->data > value)
    return 0;
else
    return 1;
```

### 11.3 `Insert`

`Insert(value)` 在有序链表中插入新值。

逻辑：

- 用 `pred_p` 和 `curr_p` 找插入位置。
- 如果 `value` 已存在，返回 0。
- 如果不存在，创建 `temp_p`，把它插入到 `pred_p` 与 `curr_p` 之间。
- 如果插入位置是表头，需要更新 `head_p`。

### 11.4 `Delete`

`Delete(value)` 删除链表中的 `value`。

逻辑：

- 用 `pred_p` 和 `curr_p` 找待删除节点。
- 如果找到，修改前驱指针或 `head_p`。
- `free(curr_p)`。
- 如果找不到，返回 0。

### 11.5 并发链表会出现的 bug

PPT 举了两个问题：

1. `Member(5)` 与 `Delete(5)` 并发：一个线程正在判断 5 是否存在，另一个线程可能已经删除 5。
2. `Member(8)` 与 `Delete(5)` 并发：遍历到节点 5 后，另一个线程释放了节点 5，原线程继续访问会出错。

根源：共享链表被多个线程同时读写，且没有同步。

### 11.6 方案一：一个 mutex 保护整个链表

```c
pthread_mutex_lock(&list_mutex);
Member(value);   /* or Insert/Delete */
pthread_mutex_unlock(&list_mutex);
```

优点：简单、安全。

缺点：所有操作都串行化，即使多个 `Member` 本来可以同时读，也被迫排队。

适合：`Insert/Delete` 比例较高时，简单 mutex 可能已经足够。

### 11.7 方案二：每个节点一个 mutex

节点结构增加：

```c
pthread_mutex_t mutex;
```

思想：遍历链表时对当前节点加锁，对不再需要的节点解锁。

优点：锁粒度更细，理论上允许更多并发。

缺点：

- 程序复杂。
- 每经过一个节点都可能 lock/unlock，开销很大。
- 每个节点存一个 mutex，空间开销也更大。
- PPT 的性能表显示这种方案在给定实验中最慢。

### 11.8 Read-write locks

读写锁的思想：

- 多个线程可以同时持有读锁。
- 同一时刻最多一个线程持有写锁。
- 有线程持有写锁时，其他读者和写者都要等待。
- 有线程持有读锁时，其他读者可以继续读，但写者要等待。

Pthreads 类型：

```c
pthread_rwlock_t
```

常用 API：

```c
pthread_rwlock_init
pthread_rwlock_rdlock
pthread_rwlock_wrlock
pthread_rwlock_unlock
pthread_rwlock_destroy
```

链表中：

```c
pthread_rwlock_rdlock(&rwlock);
Member(value);
pthread_rwlock_unlock(&rwlock);

pthread_rwlock_wrlock(&rwlock);
Insert(value);   /* or Delete(value) */
pthread_rwlock_unlock(&rwlock);
```

### 11.9 Read-write lock 的性能结论

PPT 给出两组实验。

第一组：100,000 ops/thread，99.9% `Member`，0.05% `Insert`，0.05% `Delete`。

| Threads | RW locks | One mutex for entire list | One mutex per node |
|---:|---:|---:|---:|
| 1 | 0.213 | 0.211 | 1.680 |
| 2 | 0.123 | 0.450 | 5.700 |
| 4 | 0.093 | 0.385 | 3.450 |
| 8 | 0.115 | 0.457 | 2.700 |

结论：读操作极多时，read-write lock 明显优于单 mutex。

第二组：100,000 ops/thread，80% `Member`，10% `Insert`，10% `Delete`。

| Threads | RW locks | One mutex for entire list | One mutex per node |
|---:|---:|---:|---:|
| 1 | 2.48 | 2.50 | 12.00 |
| 2 | 4.97 | 5.13 | 29.60 |
| 4 | 4.69 | 5.04 | 17.00 |
| 8 | 4.71 | 5.11 | 12.00 |

结论：写操作比例较高时，read-write lock 和一个 mutex 保护整个链表差别不大；每节点一个 mutex 仍然很慢。

---

## 12. Cache coherence 与 false sharing

### 12.1 Cache 对共享内存程序性能的影响

PPT 提醒：cache 是位于 CPU 和 main memory 之间的高速小容量存储，对共享内存程序性能影响巨大。

一个典型问题是 write-miss：

- 当某个 core 更新的变量不在自己的 cache 中，就需要访问内存或从别的 cache 获取 cache line。
- 多线程共享数据时，cache coherence 会带来额外开销。

### 12.2 矩阵向量乘法性能表

PPT 比较三种矩阵形状：

| Threads | `8,000,000 x 8` time | eff | `8000 x 8000` time | eff | `8 x 8,000,000` time | eff |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.393 | 1.000 | 0.345 | 1.000 | 0.441 | 1.000 |
| 2 | 0.217 | 0.906 | 0.188 | 0.918 | 0.300 | 0.735 |
| 4 | 0.139 | 0.707 | 0.115 | 0.750 | 0.388 | 0.290 |

PPT 解释：

- `8,000,000 x 8`：`A` 很多行，`x` 很短，`y` 很长；会产生大量对 `y` 的 write misses。
- `8 x 8,000,000`：`x` 很长，会产生大量对 `x` 的 read misses。
- `8000 x 8000` 相对更均衡，效率更好。

### 12.3 False sharing

False sharing 的场景：

- 多个线程写不同变量或数组元素。
- 这些变量恰好位于同一个 cache line。
- Cache coherence 以 cache line 为单位，而不是以单个变量为单位。
- 因此一个线程写某个元素，会导致其他 core 中同一 cache line 的副本失效，即使其他线程访问的是不同元素。

PPT 图示例子：thread 0、1、2、3 写 `y` 中不同位置，但这些位置落在同一个 cache line 中，导致不必要的 cache invalidation。

结论：false sharing 会让看似互不冲突的并行写操作变慢。

---

## 13. Thread safety

### 13.1 定义

Thread-safe 指：某段代码可以被多个线程同时执行而不产生错误。

如果函数内部使用共享静态状态，或者返回/修改共享缓冲区，就可能不是 thread-safe。

### 13.2 Tokenizing 问题

PPT 例子：把文件分成 tokens。

- token 是由空白字符分隔的连续字符序列。
- 空白字符包括空格、tab、newline。
- 多线程方案：把文件按行划分给线程，例如第 1 行 thread 0，第 2 行 thread 1，……第 `t` 行 thread `t`，第 `t+1` 行又回到 thread 0。

为了串行化读输入行，PPT 使用 semaphores 控制每次只有一个线程读取一行。

### 13.3 `strtok` 的用法

首次调用：

```c
my_token = strtok(my_line, " \t\n");
```

后续调用：

```c
my_token = strtok(NULL, " \t\n");
```

含义：

- 第一次传入要分割的字符串。
- 后续传入 `NULL`，表示继续分割上一次的字符串。
- `strtok` 内部会缓存“当前处理到哪里”。

### 13.4 多线程使用 `strtok` 的问题

PPT 现象：

- 一个线程运行时，token 输出正确。
- 两个线程运行时，可能丢 token。

原因：

- `strtok` 使用 static storage class 缓存输入行的位置。
- 这个缓存状态在多个线程之间共享，不是每个线程私有。
- 线程 0 调用 `strtok` 后，线程 1 调用 `strtok` 会覆盖线程 0 的缓存状态。
- 所以 `strtok` 不是 thread-safe。

PPT 还指出可能不安全的 C 库函数包括：

- `random` from `stdlib.h`
- `localtime` from `time.h`

### 13.5 `strtok_r`

解决方案：使用可重入版本 `strtok_r`。

典型写法：

```c
char *saveptr;
my_token = strtok_r(my_line, " \t\n", &saveptr);
while (my_token != NULL) {
    /* process token */
    my_token = strtok_r(NULL, " \t\n", &saveptr);
}
```

`strtok_r` 把状态保存在调用者提供的 `saveptr` 中，因此每个线程可以有自己的 `saveptr`，不会共享 `strtok` 的静态状态。

---

## 14. PPT concluding remarks

PPT 最后总结的知识点：

1. Thread 与 process 类似，但更 lightweight。
2. 在 Pthreads 程序中，全局变量通常被所有线程共享，局部变量通常对每个线程私有。
3. 当多个线程不确定地访问共享资源时，可能出现 race condition。
4. Critical section 是更新共享资源的代码段，通常应该串行执行。
5. Busy-waiting 可以用 flag 和空 `while` 实现顺序控制，但浪费 CPU，并且可能受编译器优化影响。
6. Mutex 可以保护临界区，保证同一时间只有一个线程执行临界区。
7. Semaphore 是无符号整数加等待/通知操作，可以初始化为任意非负值。
8. `sem_wait` 会在信号量为 0 时阻塞，唤醒后减少信号量；`sem_post` 增加信号量并可能唤醒一个等待线程。
9. Barrier 让所有线程在同一个同步点等待，直到全部到达后继续。
10. Read-write lock 允许多个 reader 同时读，但 writer 需要独占访问。
11. 使用 static 缓存状态的 C 库函数可能不是 thread-safe，例如 `strtok`；应使用 `strtok_r` 等可重入版本。

---

## 15. API 速查表

### 15.1 Pthreads 基础

| API / 类型 | 用途 |
|---|---|
| `pthread_t` | 线程句柄类型，opaque object |
| `pthread_create` | 创建线程 |
| `pthread_join` | 等待线程结束 |
| `pthread.h` | Pthreads 头文件 |
| `-lpthread` | 链接 Pthreads 库 |

### 15.2 Mutex

| API / 类型 | 用途 |
|---|---|
| `pthread_mutex_t` | mutex 类型 |
| `pthread_mutex_init` | 初始化 mutex |
| `pthread_mutex_lock` | 加锁，进入临界区前调用 |
| `pthread_mutex_unlock` | 解锁，离开临界区后调用 |
| `pthread_mutex_destroy` | 销毁 mutex |

### 15.3 Semaphore

| API / 类型 | 用途 |
|---|---|
| `sem_t` | semaphore 类型 |
| `sem_init` | 初始化 semaphore |
| `sem_wait` | 等待；若值为 0 则阻塞；通过后值减 1 |
| `sem_post` | 释放/通知；值加 1，可能唤醒等待线程 |
| `sem_destroy` | 销毁 semaphore |
| `semaphore.h` | semaphore 头文件 |

### 15.4 Condition variable

| API / 类型 | 用途 |
|---|---|
| `pthread_cond_t` | condition variable 类型 |
| `pthread_cond_init` | 初始化条件变量 |
| `pthread_cond_wait` | 释放 mutex 并阻塞；唤醒后重新获得 mutex |
| `pthread_cond_signal` | 唤醒一个等待线程 |
| `pthread_cond_broadcast` | 唤醒所有等待线程 |
| `pthread_cond_destroy` | 销毁条件变量 |

### 15.5 Read-write lock

| API / 类型 | 用途 |
|---|---|
| `pthread_rwlock_t` | read-write lock 类型 |
| `pthread_rwlock_init` | 初始化读写锁 |
| `pthread_rwlock_rdlock` | 获取读锁 |
| `pthread_rwlock_wrlock` | 获取写锁 |
| `pthread_rwlock_unlock` | 释放读锁或写锁 |
| `pthread_rwlock_destroy` | 销毁读写锁 |

---

## 16. 易错点汇总

1. `pthread_create` 的线程函数必须是 `void* (*)(void*)`。
2. `pthread_t` 是 opaque object，不能假设其内部结构。
3. `attr_p` 本讲不用，传 `NULL`。
4. `pthread_join` 要对每个创建出来的线程调用一次。
5. 全局变量是共享变量，局部变量通常是线程私有变量。
6. `sum += x` 不是原子操作，可能产生 race condition。
7. Busy-waiting 可以控制顺序，但浪费 CPU，线程数大于 core 数时尤其糟糕。
8. Mutex 保证互斥，但不保证线程进入临界区的顺序。
9. Semaphore 不属于 Pthreads，需要 `<semaphore.h>`。
10. `sem_init` 中 `pshared=0` 表示在当前进程的多个线程之间共享。
11. Condition variable 必须和 mutex 配合使用。
12. `pthread_cond_wait` 会释放 mutex 并阻塞，醒来后重新获取 mutex。
13. Read-write lock 适合读多写少；写操作较多时优势会下降。
14. 每个节点一个 mutex 不一定快，可能因为 lock/unlock 和存储开销变得最慢。
15. Cache coherence 以 cache line 为单位，可能造成 false sharing。
16. `strtok` 非线程安全，应使用 `strtok_r`。

---

## 17. 逐页覆盖表

| 页码 | 覆盖内容 |
|---:|---|
| 1 | 题名：用 Pthreads 进行共享内存编程 |
| 2 | 参考资料：Pacheco Chapter 4 Shared-Memory Programming With Pthreads |
| 3 | Roadmap：共享内存问题、临界区、同步、POSIX threads、mutex、semaphore、barrier、condition variable、read-write lock、thread safety |
| 4 | Shared memory system 图：多个 CPU 经 interconnect 访问 memory |
| 5 | Process 与 thread 定义；thread 是 light-weight process；一个进程可有多个线程 |
| 6 | POSIX Threads / Pthreads 定义、库、C API、Unix-like 标准 |
| 7 | Caveat：Pthreads 只在 POSIX 系统可用 |
| 8 | Hello World 头文件、`pthread.h`、全局变量、线程函数声明、`pthread_t*` |
| 9 | `pthread_create` 创建线程；主线程打印；`pthread_join` 等待；释放句柄 |
| 10 | `Hello` 线程函数、`rank` 转 `long`、输出 thread rank、返回 `NULL` |
| 11 | 编译命令 `gcc -g -Wall -o ... -lpthread` |
| 12 | 运行命令与 1/4 线程输出示例 |
| 13 | 全局变量可能引入 subtle bugs；限制使用；shared variables |
| 14 | MPI 进程由脚本启动，Pthreads 线程由程序可执行文件启动 |
| 15 | `pthread_create` 原型、`pthread_t` 每线程一个对象 |
| 16 | `pthread_t` 是 opaque、system-specific、唯一标识线程 |
| 17 | `thread_p` 调用前分配；`attr_p` 本讲传 `NULL` |
| 18 | `start_routine` 与 `arg_p` 参数含义 |
| 19 | 线程函数原型 `void* thread_function(void*)`；参数和返回值都可指向多值对象 |
| 20 | 主线程 fork and join 两个线程图示 |
| 21 | `pthread_join` 每线程调用一次，等待对应线程完成 |
| 22 | 矩阵向量乘法主题页与公式示意 |
| 23 | 串行矩阵向量乘法伪代码与 `y_i` 求和公式 |
| 24 | 3 个 Pthreads 按 `y` 分量/矩阵行划分任务 |
| 25 | Pthreads 矩阵向量乘法代码：`local_m`、first/last row、双重循环 |
| 26 | Critical sections 主题页 |
| 27 | π 的 Leibniz 级数与串行求和代码 |
| 28 | 双核处理器实验：单线程估计随 `n` 增大更好；双线程因 race 结果异常 |
| 29 | π 求和线程函数：局部区间、`factor` 奇偶初始化、共享 `sum` 更新 |
| 30 | Race condition 时间序列：`x=x+y` 可能丢失更新 |
| 31 | Busy-waiting 定义、`while(flag != my_rank);`、编译器优化警告 |
| 32 | 每次迭代 busy-waiting 更新全局 `sum` |
| 33 | 局部 `my_sum` 的全局求和函数前半部分 |
| 34 | 循环后用 busy-waiting 进入临界区，一次性 `sum += my_sum` |
| 35 | Mutex 引入：busy-waiting 浪费 CPU；mutex 限制临界区单线程访问 |
| 36 | `pthread_mutex_t` 与 `pthread_mutex_init` |
| 37 | `pthread_mutex_lock` 和 `pthread_mutex_unlock` |
| 38 | `pthread_mutex_destroy` |
| 39 | mutex 版全局求和函数前半部分 |
| 40 | mutex 版全局求和函数后半部分：lock、更新 sum、unlock |
| 41 | π 程序运行时间表；线程数大于 core 数时 busy-waiting 变差 |
| 42 | busy-waiting 在线程多于 core 时的调度问题示意 |
| 43 | Producer-consumer synchronization and semaphores 主题页 |
| 44 | busy-waiting 控制访问顺序；mutex 顺序由系统决定；有时需要控制顺序 |
| 45 | mutex solution 的问题：矩阵乘法不交换律 |
| 46 | 发送消息第一次尝试；双核 2+ 线程时某些消息永远收不到 |
| 47 | semaphore 函数语法；semaphore 不属于 Pthreads，需要额外头文件 |
| 48 | `sem_init`、`sem_wait`、`sem_post` 中文解释，`pshared=0` 与初值含义 |
| 49 | Semaphore 与 mutex 区别：mutex 单线程，semaphore 可允许多个线程 |
| 50 | 用 semaphores 发送消息：每线程一个初始为 0 的 semaphore，post/wait |
| 51 | Barriers and condition variables 主题页 |
| 52 | Barrier 定义：所有线程到达同步点后才能继续 |
| 53 | barrier 可用于计时：统计最慢线程 elapsed time |
| 54 | barrier 可用于调试：所有线程到达后由 0 号线程打印 |
| 55 | 用 busy-waiting + mutex 实现 barrier 的代码 |
| 56 | busy-waiting barrier 的问题：需要为每个 barrier 使用 counter |
| 57 | 用 semaphores 实现 barrier 的变量：`counter`、`count_sem`、`barrier_sem` |
| 58 | semaphore barrier 代码：最后到达线程唤醒其他线程 |
| 59 | Condition variable 定义：线程可 suspend until event/condition |
| 60 | condition variable 与 mutex 关联，伪代码解释 wait/signal 流程 |
| 61 | condition variable barrier 代码：`counter`、`broadcast`、`pthread_cond_wait` |
| 62 | 中文解释：`pthread_cond_wait` 为什么释放并重新获取 mutex |
| 63 | Read-write locks 主题页 |
| 64 | Linked list functions：Member、Insert、Delete |
| 65 | 有序链表示例：0、1、2、5、6、9 |
| 66 | 链表节点结构 `data` 与 `next` |
| 67 | `Member` 函数前半部分 |
| 68 | `Member` 函数后半部分 |
| 69 | `Insert` 函数前半部分 |
| 70 | `Insert` 函数后半部分 |
| 71 | `Delete` 函数前半部分 |
| 72 | `Delete` 函数后半部分 |
| 73 | Pthreads 链表简化：全局 `head_p`，函数参数减少 |
| 74 | 多线程链表问题：`Member(5)` 与 `Delete(5)` 并发 |
| 75 | 多线程链表问题：`Member(8)` 与 `Delete(5)` 并发，可能访问被释放节点 |
| 76 | 方案一：一个 mutex 保护整个链表 |
| 77 | `Pth_member` 使用一个 mutex 包裹 `Member` |
| 78 | 一个 mutex 的性能含义：插删多时可接受，member 多时串行化严重 |
| 79 | 方案二：每个节点一个 mutex |
| 80 | 节点结构增加 mutex 字段 |
| 81 | 每节点 mutex 的 `Member` 前半部分 |
| 82 | 每节点 mutex 的 `Member` 后半部分 |
| 83 | 每节点 mutex 的问题：复杂、慢、存储开销大 |
| 84 | Read-write lock：读锁/写锁，多读单写规则 |
| 85 | 读多写少实验表：read-write lock 最优 |
| 86 | 写比例较高实验表：read-write lock 与单 mutex 差别小，每节点 mutex 慢 |
| 87 | Cache coherence 主题页 |
| 88 | Cache、write-miss、共享内存性能影响 |
| 89 | 矩阵向量乘法 cache 性能表：三种矩阵形状和效率 |
| 90 | `8,000,000 x 8` 情况：大量 `y` write misses |
| 91 | `8 x 8,000,000` 情况：大量 `x` read misses |
| 92 | False sharing：多个线程写同一 cache line 中不同 `y` 元素 |
| 93 | Thread-safety 主题页 |
| 94 | Thread-safe 定义 |
| 95 | Tokenizing 定义：空白分隔的连续字符 |
| 96 | 多线程 tokenize 文件：按行 round-robin 分配 |
| 97 | 用 semaphores 串行化每次读一行，然后 tokenize |
| 98 | `strtok` 用法：首次传字符串，后续传 `NULL` |
| 99 | 多线程 tokenizer 代码前半：信号量轮转读行 |
| 100 | 多线程 tokenizer 代码后半：使用 `strtok` 分词 |
| 101 | 单线程 tokenizer 输出正确 |
| 102 | 双线程 tokenizer 输出出现丢 token |
| 103 | `strtok` 用 static storage 缓存状态，非线程私有 |
| 104 | 两线程调用 `strtok` 的交错导致缓存状态被覆盖 |
| 105 | 其他非线程安全函数：`random`、`localtime` |
| 106 | Reentrant function / thread-safe function |
| 107 | `strtok_r`：用 `saveptr` 保存线程私有状态 |
| 108 | 总结：thread 类似 lightweight process；全局共享、局部私有 |
| 109 | 总结：race condition 与临界区 |
| 110 | 总结：busy-waiting 的 flag/while 机制及缺点 |
| 111 | 总结：mutex 作为临界区锁 |
| 112 | 总结：semaphore、`sem_wait`、`sem_post` |
| 113 | 总结：barrier |
| 114 | 总结：read-write lock |
| 115 | 总结：static 缓存函数可能非线程安全 |
| 116 | Supplementary materials |
| 117 | Pthread mutex usage example：全局 mutex、lock/unlock 保护临界区 |
