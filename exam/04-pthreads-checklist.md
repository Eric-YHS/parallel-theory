# 04 Pthreads 共享内存编程 - 期末复习清单

> 对应笔记：[`notes/04-pthreads.md`](../notes/04-pthreads.md)  
> 对应 PPT：`04-Pthreads.pdf`，第 1-117 页。  
> 目标：把本讲可能以概念题、填空题、代码阅读题、伪代码题、性能分析题出现的内容压缩成考前 checklist。

---

## 1. 必须能口头解释的概念

- [ ] 共享内存系统：多个 CPU/core 通过 interconnect 访问同一块 memory。
- [ ] Process：正在运行或挂起的程序实例。
- [ ] Thread：light-weight process，同一进程中可有多个 threads of control。
- [ ] Pthreads：POSIX Threads，Unix-like 系统上的多线程 API 标准。
- [ ] Pthreads 适用系统：Linux、MacOS X、Solaris、HPUX 等 POSIX 系统。
- [ ] Pthreads 与 MPI 的启动差异：MPI 进程通常由脚本/`mpiexec` 启动，Pthreads 线程由程序自己创建。
- [ ] Global variables：所有线程可访问，容易引入 subtle bugs。
- [ ] Shared variables：多个线程共享的变量，需要考虑同步。
- [ ] `pthread_t`：opaque object，系统相关，用户不能直接访问内部成员，但可唯一标识线程。
- [ ] Critical section：更新共享资源且一次只能一个线程执行的代码段。
- [ ] Race condition：多个线程以不确定顺序访问共享资源，导致结果依赖执行交错。
- [ ] Busy-waiting：线程反复测试条件但不做有效工作。
- [ ] Mutex：mutual exclusion，同一时间只允许一个线程进入临界区。
- [ ] Semaphore：带计数的同步对象，可控制资源数量或线程顺序。
- [ ] Producer-consumer synchronization：生产者产生数据后通知消费者消费。
- [ ] Barrier：所有线程到达同步点后才能继续。
- [ ] Condition variable：线程等待某个条件/事件，条件满足时由其他线程 signal/broadcast。
- [ ] Read-write lock：多读单写；多个 reader 可并发，writer 需要独占。
- [ ] Cache coherence：多核缓存中同一内存位置副本需要保持一致。
- [ ] False sharing：不同线程写不同变量，但这些变量落在同一 cache line，导致无谓 invalidation。
- [ ] Thread safety：代码可被多个线程同时执行而不出错。
- [ ] Reentrant function：不依赖共享静态状态，可安全重入，通常更适合多线程。

---

## 2. 必须记住的头文件、编译与运行

- [ ] Pthreads 头文件：`#include <pthread.h>`。
- [ ] Semaphore 头文件：`#include <semaphore.h>`。
- [ ] Hello World 常用头文件：`stdio.h`、`stdlib.h`、`pthread.h`。
- [ ] Pthreads 编译命令：

```bash
gcc -g -Wall -o pth_hello pth_hello.c -lpthread
```

- [ ] `-g`：生成调试信息。
- [ ] `-Wall`：打开常见 warning。
- [ ] `-lpthread`：链接 Pthreads 库。
- [ ] 运行命令：

```bash
./pth_hello <number of threads>
```

---

## 3. 必须记住的 Pthreads API

### 3.1 线程创建与回收

- [ ] `pthread_t`：线程句柄类型。
- [ ] `pthread_create` 原型：

```c
int pthread_create(
    pthread_t* thread_p,
    const pthread_attr_t* attr_p,
    void* (*start_routine)(void*),
    void* arg_p
);
```

- [ ] `thread_p`：输出参数，保存新线程句柄。
- [ ] `attr_p`：线程属性；本 PPT 不使用，传 `NULL`。
- [ ] `start_routine`：线程执行函数。
- [ ] `arg_p`：传给线程函数的参数。
- [ ] 线程函数原型：

```c
void* thread_function(void* args_p);
```

- [ ] `pthread_join(thread, NULL)`：等待指定线程完成。
- [ ] 每个创建出的线程通常都要 join 一次。

### 3.2 Mutex API

- [ ] `pthread_mutex_t`：mutex 类型。
- [ ] `pthread_mutex_init(&mutex, NULL)`：初始化。
- [ ] `pthread_mutex_lock(&mutex)`：进入临界区前加锁。
- [ ] `pthread_mutex_unlock(&mutex)`：离开临界区后解锁。
- [ ] `pthread_mutex_destroy(&mutex)`：销毁。
- [ ] mutex 只保证互斥，不保证线程进入临界区的顺序。

### 3.3 Semaphore API

- [ ] `sem_t`：semaphore 类型。
- [ ] `sem_init(sem_t *sem, int pshared, unsigned int value)`：初始化。
- [ ] `pshared = 0`：当前进程的多个线程共享。
- [ ] `value`：初始计数值。
- [ ] `sem_wait(&sem)`：若值为 0 则阻塞；通过后值减 1。
- [ ] `sem_post(&sem)`：值加 1；可能唤醒一个等待线程。
- [ ] `sem_destroy(&sem)`：销毁。
- [ ] semaphores 不属于 Pthreads，需要 `<semaphore.h>`。

### 3.4 Condition variable API

- [ ] `pthread_cond_t`：条件变量类型。
- [ ] `pthread_cond_init(&cond_var, NULL)`：初始化。
- [ ] `pthread_cond_wait(&cond_var, &mutex)`：释放 mutex 并阻塞；唤醒后重新获取 mutex。
- [ ] `pthread_cond_signal(&cond_var)`：唤醒一个等待线程。
- [ ] `pthread_cond_broadcast(&cond_var)`：唤醒所有等待线程。
- [ ] `pthread_cond_destroy(&cond_var)`：销毁。
- [ ] condition variable 总是和 mutex 搭配使用。

### 3.5 Read-write lock API

- [ ] `pthread_rwlock_t`：读写锁类型。
- [ ] `pthread_rwlock_init(&rwlock, NULL)`：初始化。
- [ ] `pthread_rwlock_rdlock(&rwlock)`：获取读锁。
- [ ] `pthread_rwlock_wrlock(&rwlock)`：获取写锁。
- [ ] `pthread_rwlock_unlock(&rwlock)`：释放读锁或写锁。
- [ ] `pthread_rwlock_destroy(&rwlock)`：销毁。

---

## 4. 必须会写/看懂的代码骨架

### 4.1 Pthreads Hello World 主程序

```c
int thread_count;

int main(int argc, char* argv[]) {
    long thread;
    pthread_t* thread_handles;

    thread_count = strtol(argv[1], NULL, 10);
    thread_handles = malloc(thread_count * sizeof(pthread_t));

    for (thread = 0; thread < thread_count; thread++)
        pthread_create(&thread_handles[thread], NULL, Hello, (void*) thread);

    printf("Hello from the main thread\n");

    for (thread = 0; thread < thread_count; thread++)
        pthread_join(thread_handles[thread], NULL);

    free(thread_handles);
    return 0;
}
```

### 4.2 Pthreads Hello World 线程函数

```c
void* Hello(void* rank) {
    long my_rank = (long) rank;
    printf("Hello from thread %ld of %d\n", my_rank, thread_count);
    return NULL;
}
```

- [ ] `rank` 从 `void*` 转为 `long`。
- [ ] `thread_count` 是全局共享变量。

### 4.3 矩阵向量乘法行划分

```c
void* Pth_mat_vect(void* rank) {
    long my_rank = (long) rank;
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

- [ ] `local_m = m/thread_count`。
- [ ] `my_first_row = my_rank*local_m`。
- [ ] `my_last_row = (my_rank+1)*local_m - 1`。

### 4.4 π 的串行 Leibniz 求和

```c
double factor = 1.0;
double sum = 0.0;
for (i = 0; i < n; i++, factor = -factor)
    sum += factor/(2*i + 1);
pi = 4.0 * sum;
```

- [ ] 公式：`π = 4(1 - 1/3 + 1/5 - 1/7 + ...)`。

### 4.5 π 的线程局部区间

```c
long long my_n = n / thread_count;
long long my_first_i = my_n * my_rank;
long long my_last_i = my_first_i + my_n;

if (my_first_i % 2 == 0)
    factor = 1.0;
else
    factor = -1.0;
```

- [ ] `my_first_i` 偶数则 `factor=1.0`，奇数则 `factor=-1.0`。

### 4.6 错误的共享 `sum` 更新

```c
for (i = my_first_i; i < my_last_i; i++, factor = -factor)
    sum += factor/(2*i + 1);
```

- [ ] 这是 race condition，因为多个线程同时读改写 `sum`。

### 4.7 Busy-waiting 保护临界区

```c
while (flag != my_rank);
sum += my_sum;
flag = (flag + 1) % thread_count;
```

- [ ] 可以控制线程顺序。
- [ ] 浪费 CPU。
- [ ] 线程数大于 core 数时可能严重变慢。

### 4.8 Mutex 保护临界区

```c
pthread_mutex_lock(&mutex);
sum += my_sum;
pthread_mutex_unlock(&mutex);
```

- [ ] 先局部 `my_sum`，再一次性加到全局 `sum`。
- [ ] 临界区尽量短。

### 4.9 Semaphore 发送消息

```c
dest = (my_rank + 1) % thread_count;
messages[dest] = my_msg;
sem_post(&semaphores[dest]);

sem_wait(&semaphores[my_rank]);
printf("Thread %ld > %s\n", my_rank, messages[my_rank]);
```

- [ ] 每个线程对应一个初值为 0 的 semaphore。
- [ ] 发送方写消息后 `sem_post` 接收方。
- [ ] 接收方 `sem_wait` 自己的 semaphore。

### 4.10 Busy-waiting barrier

```c
pthread_mutex_lock(&barrier_mutex);
counter++;
pthread_mutex_unlock(&barrier_mutex);

while (counter < thread_count);
```

- [ ] 多个 barrier 不能简单复用同一个 counter。

### 4.11 Semaphore barrier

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

### 4.12 Condition variable barrier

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

- [ ] `pthread_cond_wait` 会释放 mutex 并阻塞。
- [ ] 被唤醒后重新获得 mutex。

### 4.13 Read-write lock 保护链表

```c
pthread_rwlock_rdlock(&rwlock);
Member(value);
pthread_rwlock_unlock(&rwlock);

pthread_rwlock_wrlock(&rwlock);
Insert(value);   /* or Delete(value) */
pthread_rwlock_unlock(&rwlock);
```

- [ ] `Member` 用读锁。
- [ ] `Insert/Delete` 用写锁。

### 4.14 `strtok_r` 替代 `strtok`

```c
char* saveptr;
my_token = strtok_r(my_line, " \t\n", &saveptr);
while (my_token != NULL) {
    /* process token */
    my_token = strtok_r(NULL, " \t\n", &saveptr);
}
```

- [ ] `strtok` 用 static 缓存状态，不是 thread-safe。
- [ ] `strtok_r` 用 `saveptr` 保存调用者自己的状态。

---

## 5. 必须会解释的例子与实验结论

### 5.1 `x = x + y` 的 race condition

- [ ] `x = x + y` 实际包含读 `x`、读 `y`、加法、写回。
- [ ] 两个线程同时执行时，可能都读到旧 `x=0`。
- [ ] 结果可能是 `1` 或 `2`，而不是期望的 `3`。

### 5.2 π 双线程估计异常

- [ ] 单线程随着 `n` 增大估计更准确。
- [ ] 两线程如果共享 `sum` 无保护，会因为 race condition 得到错误估计。

### 5.3 Busy-waiting 与 mutex 运行时间

- [ ] 在线程数不超过核心数时，busy-waiting 和 mutex 可能表现相近。
- [ ] 线程数大于 core 数时，busy-waiting 会因为空转线程占用 CPU 而变慢。
- [ ] PPT 表中 64 threads 时 busy-waiting 为 3.56s，而 mutex 仍约 0.38s。

### 5.4 Mutex 不能控制顺序

- [ ] mutex 只保证一次一个线程进入临界区。
- [ ] 它不保证 thread 0、1、2、... 的顺序。
- [ ] 如果程序语义需要顺序，例如 `A*B*C`，不能依赖 mutex 的随机调度。

### 5.5 Read-write lock 性能

- [ ] 读多写少时，RW lock 最有优势。
- [ ] 读写比例接近时，RW lock 与单 mutex 差别不大。
- [ ] 每节点一个 mutex 可能因为锁开销和空间开销变得最慢。

### 5.6 Cache 与 false sharing

- [ ] `8,000,000 x 8`：`y` 很长，容易有大量 write misses。
- [ ] `8 x 8,000,000`：`x` 很长，容易有大量 read misses。
- [ ] false sharing：不同线程写不同元素，但元素在同一个 cache line，导致 cache coherence invalidation。

### 5.7 `strtok` 非线程安全

- [ ] `strtok` 第一次传字符串，后续传 `NULL`。
- [ ] 它内部用 static storage 缓存状态。
- [ ] 多线程调用会互相覆盖缓存状态。
- [ ] 应使用 `strtok_r`。
- [ ] PPT 还列出 `random`、`localtime` 可能不是 thread-safe。

---

## 6. 高频判断题/填空题

- [ ] Pthreads 是 POSIX 系统上的多线程 API。
- [ ] Pthreads 程序需要链接 `-lpthread`。
- [ ] `pthread.h` 声明 Pthreads 函数、常量和类型。
- [ ] `pthread_t` 的内部成员不能由用户代码直接访问。
- [ ] `pthread_create` 的 `attr_p` 在本 PPT 示例中传 `NULL`。
- [ ] 线程函数返回类型是 `void*`，参数类型也是 `void*`。
- [ ] 全局变量通常被所有线程共享。
- [ ] 局部变量通常对每个线程私有。
- [ ] `sum += x` 不是原子操作。
- [ ] Critical section 应该一次只允许一个线程执行。
- [ ] Busy-waiting 会浪费 CPU。
- [ ] Busy-waiting 可能受 optimizing compiler 影响。
- [ ] Mutex 保证互斥，但不保证进入顺序。
- [ ] Semaphore 可以初始化为任意非负值。
- [ ] `sem_wait` 可能阻塞。
- [ ] `sem_post` 会增加 semaphore 的值。
- [ ] `pshared=0` 表示当前进程内线程共享 semaphore。
- [ ] Barrier 要求所有线程到达后才能继续。
- [ ] Condition variable 必须和 mutex 结合使用。
- [ ] `pthread_cond_wait` 会释放并重新获取 mutex。
- [ ] Read-write lock 允许多个 reader 同时读。
- [ ] Read-write lock 对 writer 是独占的。
- [ ] Cache coherence 通常以 cache line 为单位。
- [ ] False sharing 是“逻辑上没有共享，硬件 cache line 上发生共享”。
- [ ] `strtok` 不是 thread-safe。
- [ ] `strtok_r` 是可重入替代方案。

---

## 7. 10 分钟考前速背版

1. Pthreads = POSIX Threads，共享内存多线程 C API，`pthread.h` + `-lpthread`。
2. 线程函数原型：`void* f(void*)`。
3. 创建线程：`pthread_create(&handle, NULL, f, arg)`。
4. 等待线程：`pthread_join(handle, NULL)`。
5. 全局变量共享，局部变量私有；共享变量会产生 race condition。
6. `sum += x` 是临界区，不是原子操作。
7. Busy-waiting：`while(flag != my_rank);`，可控顺序但浪费 CPU。
8. Mutex：`pthread_mutex_lock/unlock`，保证互斥，不保证顺序。
9. Semaphore：`sem_init/sem_wait/sem_post`，可用于 producer-consumer/message passing。
10. Barrier：所有线程到齐再继续，可用于计时和调试。
11. Condition variable：等待条件，`pthread_cond_wait` 会释放 mutex，醒后重新获取。
12. Read-write lock：`Member` 用读锁，`Insert/Delete` 用写锁；读多写少最有用。
13. Cache coherence 按 cache line 工作；false sharing 会拖慢并行程序。
14. `strtok` 用 static 状态，非线程安全；多线程用 `strtok_r`。

---

## 8. 本讲页码覆盖核对

- [ ] 1-3 页：题名、参考资料、Roadmap。
- [ ] 4-7 页：共享内存系统、process/thread、Pthreads/POSIX、适用系统。
- [ ] 8-12 页：Hello World、头文件、`pthread_create`、`pthread_join`、编译运行。
- [ ] 13-21 页：全局变量、线程启动、`pthread_t`、线程函数原型、fork/join。
- [ ] 22-25 页：矩阵向量乘法、串行伪代码、按行划分、Pthreads 代码。
- [ ] 26-34 页：critical section、π 估计、race condition、busy-waiting。
- [ ] 35-42 页：mutex、mutex API、mutex 版求和、busy-waiting vs mutex 性能。
- [ ] 43-50 页：producer-consumer、mutex 顺序问题、semaphore API、message sending。
- [ ] 51-62 页：barrier、计时、调试、busy-waiting barrier、semaphore barrier、condition variable barrier。
- [ ] 63-86 页：链表、Member/Insert/Delete、链表并发 bug、单 mutex、每节点 mutex、read-write lock、性能表。
- [ ] 87-92 页：cache coherence、矩阵向量 cache 性能、write/read misses、false sharing。
- [ ] 93-107 页：thread safety、tokenizing、`strtok`、static cached state、`strtok_r`。
- [ ] 108-117 页：concluding remarks 与 mutex usage example。
