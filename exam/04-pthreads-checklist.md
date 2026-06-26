# 04 - 用 Pthreads 进行共享内存编程复习清单

对应笔记：[`notes/04-pthreads.md`](../notes/04-pthreads.md)

这份清单用于快速检查 `04-Pthreads.pdf` 是否复习到位。

---

## 一、本讲主线

- [ ] 能说明本讲主题：用 Pthreads 进行 shared-memory programming。
- [ ] 能说出共享内存程序的核心矛盾：线程共享地址空间，通信方便，但共享变量会带来 race condition、critical section、synchronization、cache coherence、false sharing、thread safety 等问题。
- [ ] 能说出本讲 Roadmap：共享内存系统问题、临界区控制、线程同步、POSIX threads、mutex、semaphore、barrier、condition variable、read-write lock、thread safety。
- [ ] 能把本讲和 MPI 区分开：MPI 主要靠进程间 message passing，Pthreads 主要靠同一进程内多个线程访问 shared memory。
- [ ] 能记住 Pthreads 是后续 OpenMP、CUDA 等共享/异构并行思想的基础之一。

---

## 二、共享内存、进程、线程、Pthreads

- [ ] 能定义 shared-memory system：多个 CPU/core 通过 interconnect 访问同一块 memory。
- [ ] 能说明共享内存中线程可以直接访问同一地址空间中的变量。
- [ ] 能说明共享变量通信不需要 MPI 式显式 `send/recv`，但需要同步。
- [ ] 能定义 Process：一个正在运行或被挂起的程序实例。
- [ ] 能定义 Thread：light-weight process，即轻量级进程。
- [ ] 能说明一个进程中可以有多个 threads of control。
- [ ] 能说明同一进程内多个线程通常共享全局变量和堆。
- [ ] 能说明局部变量通常是每个线程私有的。
- [ ] 能说明 Global variables 可能带来 subtle and confusing bugs。
- [ ] 能说明 POSIX = Portable Operating System Interface。
- [ ] 能说明 Pthreads = POSIX Threads。
- [ ] 能说明 Pthreads 是 Unix-like 系统上的多线程 C API 标准。
- [ ] 能记住 Pthreads 适用系统：Linux、MacOS X、Solaris、HPUX 等 POSIX 系统。
- [ ] 能说明 Pthreads 与 MPI 的启动差异：MPI 进程通常由脚本或 `mpiexec` 启动，Pthreads 线程由程序自己调用 `pthread_create` 创建。

---

## 三、Hello World 程序结构

- [ ] 能写出 Pthreads 头文件：`#include <pthread.h>`。
- [ ] 能说明 `pthread.h` 声明 Pthreads 的函数、常量和类型。
- [ ] 能说明 Hello World 常用头文件：`stdio.h`、`stdlib.h`、`pthread.h`。
- [ ] 能说明 `thread_count` 通常作为全局变量，被所有线程共享。
- [ ] 能说明 `pthread_t* thread_handles` 用来保存所有线程句柄。
- [ ] 能说明 `thread_count = strtol(argv[1], NULL, 10)` 是从命令行读取线程数。
- [ ] 能说明 `malloc(thread_count * sizeof(pthread_t))` 是为线程句柄数组分配空间。
- [ ] 能写出线程函数原型：`void* thread_function(void* args_p)`。
- [ ] 能说明线程函数参数和返回值都写成 `void*`，是为了能传递任意类型指针。
- [ ] 能说明 `Hello(void* rank)` 中要把 `rank` 转成 `long my_rank`。
- [ ] 能说明用 `long` 是为了兼容 64-bit system。
- [ ] 能说明主线程会先创建 worker threads，再调用 `pthread_join` 等待它们结束。
- [ ] 能说明每个创建出来的线程通常都要 join 一次。
- [ ] 能说明所有线程结束后再 `free(thread_handles)`。
- [ ] 能写出编译命令：`gcc -g -Wall -o pth_hello pth_hello.c -lpthread`。
- [ ] 能解释 `-g`：生成调试信息。
- [ ] 能解释 `-Wall`：打开常见 warning。
- [ ] 能解释 `-o pth_hello`：指定输出可执行文件名。
- [ ] 能解释 `-lpthread`：链接 Pthreads 库。
- [ ] 能写出运行命令：`./pth_hello <number of threads>`。
- [ ] 能说明多线程 Hello World 的输出顺序不一定固定。

---

## 四、线程创建与回收 API

- [ ] 能说明 `pthread_t` 是线程句柄类型。
- [ ] 能说明 `pthread_t` 是 opaque object，内部数据 system-specific，用户代码不能直接访问内部成员。
- [ ] 能说明 Pthreads 标准保证 `pthread_t` 能唯一标识一个线程。
- [ ] 能写出 `pthread_create(&thread_handles[thread], NULL, Hello, (void*) thread)`。
- [ ] 能说明 `pthread_create` 第一个参数 `thread_p` 是输出参数，用来保存新线程句柄。
- [ ] 能说明 `pthread_create` 第二个参数 `attr_p` 是线程属性，本 PPT 中传 `NULL`。
- [ ] 能说明 `pthread_create` 第三个参数 `start_routine` 是线程开始执行的函数。
- [ ] 能说明 `pthread_create` 第四个参数 `arg_p` 是传给线程函数的参数。
- [ ] 能写出 `pthread_join(thread_handles[thread], NULL)`。
- [ ] 能说明 `pthread_join` 会等待指定线程完成。
- [ ] 能说明 fork and join 图：主线程 fork 出多个线程，最后 join 回来。

---

## 五、矩阵向量乘法的并行化

- [ ] 能写出矩阵向量乘法：`y = A x`。
- [ ] 能写出第 `i` 个分量：`y_i = sum_{j=0}^{n-1} a_{ij} x_j`。
- [ ] 能看懂串行伪代码：外层循环遍历 `i` 行，内层循环遍历 `j` 列。
- [ ] 能说明并行化思路：按行划分矩阵，每个线程负责计算若干个 `y[i]`。
- [ ] 能记住 PPT 中 3 个线程的例子：thread 0 算 `y[0], y[1]`；thread 1 算 `y[2], y[3]`；thread 2 算 `y[4], y[5]`。
- [ ] 能写出每个线程处理的行数：`local_m = m / thread_count`。
- [ ] 能写出起始行：`my_first_row = my_rank * local_m`。
- [ ] 能写出结束行：`my_last_row = (my_rank + 1) * local_m - 1`。
- [ ] 能说明每个线程只写自己负责的 `y[i]`，所以这个简单划分不需要 mutex。
- [ ] 能说明这个示例默认 `m` 能被 `thread_count` 整除。
- [ ] 能说明 `A` 和 `x` 主要被读，`y` 被不同线程写入不同位置。

---

## 六、Critical section 与 race condition

- [ ] 能定义 Critical section：访问或更新共享资源，且一次只能由一个线程执行的代码段。
- [ ] 能写出 Leibniz 级数估计 π：`π = 4(1 - 1/3 + 1/5 - 1/7 + ...)`。
- [ ] 能看懂串行 π 求和：`sum += factor/(2*i + 1)`，每次循环后 `factor = -factor`。
- [ ] 能说明并行 π 求和中每个线程计算自己的局部区间。
- [ ] 能写出局部项数：`my_n = n / thread_count`。
- [ ] 能写出局部起点：`my_first_i = my_n * my_rank`。
- [ ] 能写出局部终点：`my_last_i = my_first_i + my_n`。
- [ ] 能判断 `my_first_i` 为偶数时 `factor = 1.0`，奇数时 `factor = -1.0`。
- [ ] 能说明错误写法：多个线程直接更新共享 `sum`。
- [ ] 能说明 `sum += x` 不是原子操作，本质是 read-modify-write。
- [ ] 能用 `x = x + y` 解释 race condition：两个线程都读到旧 `x`，最后可能丢失一次更新。
- [ ] 能说明 race condition 的结果依赖线程执行交错，因此结果不确定。
- [ ] 能说明双线程 π 估计异常的原因是共享 `sum` 没有保护。

---

## 七、Busy-waiting

- [ ] 能定义 Busy-waiting：线程反复测试条件，但在条件满足前不做有用工作。
- [ ] 能写出典型形式：`while (flag != my_rank);`。
- [ ] 能说明 `flag` 通常由主线程初始化为 0。
- [ ] 能说明 busy-waiting 可以强行控制线程按编号顺序进入临界区。
- [ ] 能说明 busy-waiting 可能持续占用 CPU。
- [ ] 能说明 busy-waiting 可能受 optimizing compiler 影响。
- [ ] 能说明最慢写法：每一项求和都 busy-waiting 后更新全局 `sum`。
- [ ] 能说明改进写法：先在线程内计算 `my_sum`，最后只进入一次临界区执行 `sum += my_sum`。
- [ ] 能说明当线程数不超过 core 数时，busy-waiting 和 mutex 可能表现接近。
- [ ] 能说明当线程数大于 core 数时，busy-waiting 会因为空转线程占用 CPU 而明显变慢。
- [ ] 能记住 PPT 表中 64 threads 时 busy-waiting 为 `3.56s`，mutex 仍约 `0.38s`。
- [ ] 能解释为什么线程数大于 core 数时 busy-waiting 糟糕：正在空转的线程可能占住 CPU，而真正该继续的线程没有被调度。

---

## 八、Mutex

- [ ] 能说明 Mutex = mutual exclusion。
- [ ] 能说明 mutex 是一种特殊变量，用来限制同一时间只有一个线程进入临界区。
- [ ] 能写出 mutex 类型：`pthread_mutex_t`。
- [ ] 能写出初始化：`pthread_mutex_init(&mutex, NULL)`。
- [ ] 能写出加锁：`pthread_mutex_lock(&mutex)`。
- [ ] 能写出解锁：`pthread_mutex_unlock(&mutex)`。
- [ ] 能写出销毁：`pthread_mutex_destroy(&mutex)`。
- [ ] 能说明进入临界区前必须 lock，离开临界区后必须 unlock。
- [ ] 能说明 mutex 保护 π 求和时，应先算局部 `my_sum`，再一次性加到全局 `sum`。
- [ ] 能说明临界区应该尽量短。
- [ ] 能说明 mutex 保证互斥，但不保证线程进入临界区的顺序。
- [ ] 能说明如果程序语义需要顺序，例如 `A*B*C`，不能依赖 mutex 的随机调度。
- [ ] 能区分 busy-waiting 与 mutex：busy-waiting 可控制顺序但浪费 CPU；mutex 可阻塞等待但不保证顺序。

---

## 九、Producer-consumer synchronization 与 Semaphores

- [ ] 能说明 producer-consumer synchronization 的核心：生产者产生数据后通知消费者消费。
- [ ] 能说明为什么只用 mutex 不够：mutex 只管互斥，不管指定顺序。
- [ ] 能说明有些任务必须控制顺序，例如矩阵乘法通常不满足交换律：`A*B*C != C*B*A`。
- [ ] 能说明发送消息的第一次尝试可能使用 `messages[dest] = my_msg` 和 busy-waiting。
- [ ] 能说明 busy-waiting 版消息传递在双核系统运行 2 个以上线程时可能出问题。
- [ ] 能说明 semaphores 不属于 Pthreads，需要额外包含 `#include <semaphore.h>`。
- [ ] 能写出 semaphore 类型：`sem_t`。
- [ ] 能写出初始化：`sem_init(sem_t *sem, int pshared, unsigned int value)`。
- [ ] 能说明 `pshared = 0` 表示当前进程内多个线程共享 semaphore。
- [ ] 能说明 `value` 是 semaphore 初始计数值，可为任意非负整数。
- [ ] 能写出等待：`sem_wait(&sem)`。
- [ ] 能说明 `sem_wait` 在值为 0 时阻塞，通过后值减 1。
- [ ] 能写出通知：`sem_post(&sem)`。
- [ ] 能说明 `sem_post` 会让值加 1，并可能唤醒一个等待线程。
- [ ] 能写出销毁：`sem_destroy(&sem)`。
- [ ] 能区分 mutex 和 semaphore：mutex 一次只允许 1 个线程进入；semaphore 可允许最多 `value` 个线程通过。
- [ ] 能说明消息传递常用模式：每个线程一个初值为 0 的 semaphore。
- [ ] 能说明发送方先写 `messages[dest]`，再对接收方的 semaphore 执行 `sem_post`。
- [ ] 能说明接收方对自己的 semaphore 执行 `sem_wait`，直到消息到达。
- [ ] 能说明 semaphores 保证等待/通知，不保证全局打印顺序。

---

## 十、Barrier 与 Condition variable

- [ ] 能定义 Barrier：所有线程都到达同步点后，任何线程才能继续执行。
- [ ] 能用一句话解释 barrier：大家都到齐，再一起出发。
- [ ] 能说明 barrier 可用于计时：统一开始，最后取所有线程 elapsed time 的最大值。
- [ ] 能说明 barrier 可用于调试：所有线程到达某处后，0 号线程再打印提示。
- [ ] 能说明 busy-waiting barrier 的核心：用共享 `counter` 统计到达线程数。
- [ ] 能写出 busy-waiting barrier 的核心形式：`counter++` 后等待 `while (counter < thread_count);`。
- [ ] 能说明多个 barrier 不能简单复用同一个 `counter`。
- [ ] 能说明 semaphore barrier 中 `count_sem` 用来保护 `counter`。
- [ ] 能说明 semaphore barrier 中前 `thread_count - 1` 个线程在 `barrier_sem` 上等待。
- [ ] 能说明 semaphore barrier 中最后到达的线程负责唤醒其他线程。
- [ ] 能定义 Condition variable：允许线程在某个条件/事件发生前挂起，条件满足时由其他线程 signal 或 broadcast。
- [ ] 能说明 condition variable 总是和 mutex 搭配使用。
- [ ] 能写出条件变量类型：`pthread_cond_t`。
- [ ] 能写出初始化：`pthread_cond_init(&cond_var, NULL)`。
- [ ] 能写出等待：`pthread_cond_wait(&cond_var, &mutex)`。
- [ ] 能说明 `pthread_cond_wait` 会释放 mutex 并阻塞，唤醒后重新获取 mutex。
- [ ] 能解释为什么 `pthread_cond_wait` 需要 mutex：等待前释放它，醒来后重新获得它。
- [ ] 能写出 `pthread_cond_signal(&cond_var)`：唤醒一个等待线程。
- [ ] 能写出 `pthread_cond_broadcast(&cond_var)`：唤醒所有等待线程。
- [ ] 能写出销毁：`pthread_cond_destroy(&cond_var)`。
- [ ] 能说明 barrier 场景通常需要 `broadcast`。
- [ ] 能说明 condition variable barrier 中最后到达线程会把 `counter` 清零并 `broadcast`。

---

## 十一、Read-write lock 与并发链表

- [ ] 能说明 PPT 用 sorted linked list 作为共享数据结构例子。
- [ ] 能说明链表节点包含 `data` 和 `next`。
- [ ] 能说明 Pthreads 版本中 `head_p` 是全局共享指针。
- [ ] 能说明 `Member(value)` 判断有序链表中是否存在 `value`。
- [ ] 能说明 `Insert(value)` 在有序链表中插入新值。
- [ ] 能说明 `Delete(value)` 删除链表中的指定值并释放节点。
- [ ] 能解释并发 bug 1：`Member(5)` 与 `Delete(5)` 并发，可能一边检查一边删除。
- [ ] 能解释并发 bug 2：`Member(8)` 与 `Delete(5)` 并发，可能访问已经被释放的节点。
- [ ] 能说明方案一：一个 mutex 保护整个链表。
- [ ] 能说明一个 mutex 的优点：简单、安全。
- [ ] 能说明一个 mutex 的缺点：所有操作串行化，多个 `Member` 也不能同时读。
- [ ] 能说明方案二：每个节点一个 mutex。
- [ ] 能说明每节点 mutex 的优点：理论上锁粒度更细。
- [ ] 能说明每节点 mutex 的缺点：程序复杂、lock/unlock 开销大、每个节点存 mutex 有空间开销。
- [ ] 能说明 PPT 性能表中每节点 mutex 在给定实验中最慢。
- [ ] 能说明 read-write lock 的核心思想：多读单写。
- [ ] 能说明多个 reader 可以同时持有读锁。
- [ ] 能说明同一时刻最多一个 writer 持有写锁。
- [ ] 能说明有 writer 时，其他 reader 和 writer 都要等待。
- [ ] 能说明有 reader 时，其他 reader 可以继续读，但 writer 要等待。
- [ ] 能写出读写锁类型：`pthread_rwlock_t`。
- [ ] 能写出初始化：`pthread_rwlock_init(&rwlock, NULL)`。
- [ ] 能写出读锁：`pthread_rwlock_rdlock(&rwlock)`。
- [ ] 能写出写锁：`pthread_rwlock_wrlock(&rwlock)`。
- [ ] 能写出释放：`pthread_rwlock_unlock(&rwlock)`。
- [ ] 能写出销毁：`pthread_rwlock_destroy(&rwlock)`。
- [ ] 能说明链表中 `Member` 用读锁。
- [ ] 能说明链表中 `Insert/Delete` 用写锁。
- [ ] 能记住实验结论：99.9% `Member`、0.05% `Insert`、0.05% `Delete` 时，read-write lock 明显优于单 mutex。
- [ ] 能记住实验结论：80% `Member`、10% `Insert`、10% `Delete` 时，read-write lock 和单 mutex 差别不大。
- [ ] 能记住实验结论：每节点一个 mutex 可能因为锁开销和空间开销反而很慢。

---

## 十二、Cache coherence 与 false sharing

- [ ] 能说明 cache 位于 CPU 和 main memory 之间，对共享内存程序性能影响很大。
- [ ] 能说明 write-miss：core 更新的变量不在自己的 cache 中，需要访问内存或从别的 cache 获取 cache line。
- [ ] 能说明 cache coherence 用来保持多核缓存中同一内存位置副本一致。
- [ ] 能说明 cache coherence 通常以 cache line 为单位，而不是以单个变量为单位。
- [ ] 能说明矩阵向量乘法中 `8,000,000 x 8` 的特点：`y` 很长，容易有大量 write misses。
- [ ] 能说明矩阵向量乘法中 `8 x 8,000,000` 的特点：`x` 很长，容易有大量 read misses。
- [ ] 能说明 `8000 x 8000` 相对更均衡，效率更好。
- [ ] 能定义 false sharing：不同线程写不同变量或数组元素，但这些变量落在同一个 cache line，导致无谓 invalidation。
- [ ] 能说明 false sharing 是“逻辑上没有共享，硬件 cache line 上发生共享”。
- [ ] 能说明 false sharing 会让看似互不冲突的并行写操作变慢。

---

## 十三、Thread safety、reentrant function 与 `strtok_r`

- [ ] 能定义 thread-safe：代码可以被多个线程同时执行而不产生错误。
- [ ] 能说明如果函数内部使用共享静态状态，就可能不是 thread-safe。
- [ ] 能定义 reentrant function：不依赖共享静态状态，可安全重入，通常更适合多线程。
- [ ] 能说明 token 是由空白字符分隔的连续字符序列。
- [ ] 能说明空白字符包括空格、tab、newline。
- [ ] 能说明多线程 tokenize 文件时，PPT 按行 round-robin 分配给线程。
- [ ] 能说明 PPT 用 semaphores 串行化读取输入行。
- [ ] 能写出 `strtok` 第一次调用：`strtok(my_line, " \t\n")`。
- [ ] 能写出 `strtok` 后续调用：`strtok(NULL, " \t\n")`。
- [ ] 能说明 `strtok` 内部用 static storage 缓存“当前处理到哪里”。
- [ ] 能说明多线程调用 `strtok` 时，一个线程会覆盖另一个线程的缓存状态。
- [ ] 能说明 `strtok` 不是 thread-safe，两个线程运行时可能丢 token。
- [ ] 能记住 PPT 还列出 `random`、`localtime` 可能不是 thread-safe。
- [ ] 能说明解决方案是使用 `strtok_r`。
- [ ] 能写出 `strtok_r` 的核心：用 `saveptr` 保存调用者自己的状态。
- [ ] 能说明每个线程有自己的 `saveptr`，就不会共享 `strtok` 的静态状态。

---

## 十四、API 速查

- [ ] Pthreads 基础：`pthread_t`、`pthread_create`、`pthread_join`、`pthread.h`、`-lpthread`。
- [ ] Mutex：`pthread_mutex_t`、`pthread_mutex_init`、`pthread_mutex_lock`、`pthread_mutex_unlock`、`pthread_mutex_destroy`。
- [ ] Semaphore：`sem_t`、`sem_init`、`sem_wait`、`sem_post`、`sem_destroy`、`semaphore.h`。
- [ ] Condition variable：`pthread_cond_t`、`pthread_cond_init`、`pthread_cond_wait`、`pthread_cond_signal`、`pthread_cond_broadcast`、`pthread_cond_destroy`。
- [ ] Read-write lock：`pthread_rwlock_t`、`pthread_rwlock_init`、`pthread_rwlock_rdlock`、`pthread_rwlock_wrlock`、`pthread_rwlock_unlock`、`pthread_rwlock_destroy`。
- [ ] 能把 `pthread_create`、`pthread_join` 归到线程生命周期管理。
- [ ] 能把 mutex 归到临界区互斥。
- [ ] 能把 semaphore 归到计数同步、等待/通知、producer-consumer/message passing。
- [ ] 能把 barrier 归到所有线程同步点。
- [ ] 能把 condition variable 归到事件/条件等待。
- [ ] 能把 read-write lock 归到读多写少的数据结构保护。

---

## 十五、高频判断题/填空题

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
- [ ] Race condition 会让结果依赖线程执行交错。
- [ ] Busy-waiting 会浪费 CPU。
- [ ] Busy-waiting 可能受 optimizing compiler 影响。
- [ ] Mutex 保证互斥，但不保证进入顺序。
- [ ] Semaphore 可以初始化为任意非负值。
- [ ] `sem_wait` 可能阻塞。
- [ ] `sem_post` 会增加 semaphore 的值。
- [ ] `pshared = 0` 表示当前进程内线程共享 semaphore。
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

## 十六、本讲小结必须会背

- [ ] Pthreads = POSIX Threads，是共享内存多线程 C API。
- [ ] Pthreads 程序基本三件套：`pthread.h`、`pthread_create`、`pthread_join`。
- [ ] 编译 Pthreads 程序通常要加 `-lpthread`。
- [ ] 线程函数原型必须是 `void* f(void*)`。
- [ ] 全局变量通常被线程共享，局部变量通常线程私有。
- [ ] 共享变量上的 read-modify-write 可能产生 race condition。
- [ ] Critical section 是访问/更新共享资源、一次只能一个线程执行的代码段。
- [ ] Busy-waiting 可以用 `while(flag != my_rank);` 控制顺序，但浪费 CPU。
- [ ] Mutex 用 `lock/unlock` 保护临界区，只保证互斥，不保证顺序。
- [ ] Semaphore 用 `sem_wait/sem_post` 表达等待和通知，可用于 producer-consumer/message passing。
- [ ] Barrier 让所有线程在同步点等待，直到全部到达后继续。
- [ ] Condition variable 用于等待条件，`pthread_cond_wait` 会释放 mutex，醒后重新获得 mutex。
- [ ] Read-write lock 允许多个 reader 同时读，writer 需要独占访问。
- [ ] Read-write lock 最适合读多写少。
- [ ] Cache coherence 以 cache line 为单位，可能导致 false sharing。
- [ ] 使用 static 缓存状态的 C 库函数可能不是 thread-safe，例如 `strtok`。
- [ ] 多线程分词应使用 `strtok_r`，因为它用 `saveptr` 保存调用者自己的状态。

---

## 十七、逐页核对

- [ ] 第 1 页：题名“用 Pthreads 进行共享内存编程”。
- [ ] 第 2 页：参考资料 Pacheco Chapter 4 Shared-Memory Programming With Pthreads。
- [ ] 第 3 页：Roadmap 九条主线。
- [ ] 第 4 页：Shared memory system 图，多个 CPU 经 interconnect 访问 memory。
- [ ] 第 5 页：Process 与 thread 定义，thread 是 light-weight process。
- [ ] 第 6 页：POSIX Threads / Pthreads 定义、库、C API、Unix-like 标准。
- [ ] 第 7 页：Pthreads 只在 POSIX 系统可用。
- [ ] 第 8 页：Hello World 头文件、`pthread.h`、全局变量、线程函数声明、`pthread_t*`。
- [ ] 第 9 页：`pthread_create` 创建线程，主线程打印，`pthread_join` 等待，释放句柄。
- [ ] 第 10 页：`Hello` 线程函数，`rank` 转 `long`，输出 thread rank，返回 `NULL`。
- [ ] 第 11 页：编译命令 `gcc -g -Wall -o ... -lpthread`。
- [ ] 第 12 页：运行命令与 1/4 线程输出示例。
- [ ] 第 13 页：全局变量可能引入 subtle bugs；shared variables。
- [ ] 第 14 页：MPI 进程由脚本启动，Pthreads 线程由可执行程序启动。
- [ ] 第 15 页：`pthread_create` 原型、每个线程一个 `pthread_t` 对象。
- [ ] 第 16 页：`pthread_t` 是 opaque、system-specific、唯一标识线程。
- [ ] 第 17 页：`thread_p` 调用前分配，`attr_p` 本讲传 `NULL`。
- [ ] 第 18 页：`start_routine` 与 `arg_p` 参数含义。
- [ ] 第 19 页：线程函数原型 `void* thread_function(void*)`。
- [ ] 第 20 页：主线程 fork and join 两个线程图示。
- [ ] 第 21 页：`pthread_join` 每线程调用一次，等待对应线程完成。
- [ ] 第 22 页：矩阵向量乘法主题页与公式示意。
- [ ] 第 23 页：串行矩阵向量乘法伪代码与 `y_i` 求和公式。
- [ ] 第 24 页：3 个 Pthreads 按 `y` 分量/矩阵行划分任务。
- [ ] 第 25 页：Pthreads 矩阵向量乘法代码：`local_m`、first row、last row、双重循环。
- [ ] 第 26 页：Critical sections 主题页。
- [ ] 第 27 页：π 的 Leibniz 级数与串行求和代码。
- [ ] 第 28 页：双核处理器实验，单线程正常，双线程因 race 结果异常。
- [ ] 第 29 页：π 求和线程函数：局部区间、`factor` 奇偶初始化、共享 `sum` 更新。
- [ ] 第 30 页：Race condition 时间序列，`x = x + y` 可能丢失更新。
- [ ] 第 31 页：Busy-waiting 定义、`while(flag != my_rank);`、编译器优化警告。
- [ ] 第 32 页：每次迭代 busy-waiting 更新全局 `sum`。
- [ ] 第 33 页：局部 `my_sum` 的全局求和函数前半部分。
- [ ] 第 34 页：循环后用 busy-waiting 一次性 `sum += my_sum`。
- [ ] 第 35 页：Mutex 引入，busy-waiting 浪费 CPU，mutex 限制临界区单线程访问。
- [ ] 第 36 页：`pthread_mutex_t` 与 `pthread_mutex_init`。
- [ ] 第 37 页：`pthread_mutex_lock` 和 `pthread_mutex_unlock`。
- [ ] 第 38 页：`pthread_mutex_destroy`。
- [ ] 第 39 页：mutex 版全局求和函数前半部分。
- [ ] 第 40 页：mutex 版全局求和函数后半部分：lock、更新 sum、unlock。
- [ ] 第 41 页：π 程序运行时间表，线程数大于 core 数时 busy-waiting 变差。
- [ ] 第 42 页：busy-waiting 在线程多于 core 时的调度问题。
- [ ] 第 43 页：Producer-consumer synchronization and semaphores 主题页。
- [ ] 第 44 页：busy-waiting 控制访问顺序，mutex 顺序由系统决定。
- [ ] 第 45 页：mutex 顺序问题，矩阵乘法不交换律。
- [ ] 第 46 页：发送消息第一次尝试，双核 2+ 线程时某些消息可能永远收不到。
- [ ] 第 47 页：semaphore 函数语法，semaphore 不属于 Pthreads，需要额外头文件。
- [ ] 第 48 页：`sem_init`、`sem_wait`、`sem_post`、`pshared = 0` 与初值含义。
- [ ] 第 49 页：Semaphore 与 mutex 区别。
- [ ] 第 50 页：用 semaphores 发送消息：每线程一个初始为 0 的 semaphore，post/wait。
- [ ] 第 51 页：Barriers and condition variables 主题页。
- [ ] 第 52 页：Barrier 定义：所有线程到达同步点后才能继续。
- [ ] 第 53 页：barrier 可用于计时，统计最慢线程 elapsed time。
- [ ] 第 54 页：barrier 可用于调试。
- [ ] 第 55 页：busy-waiting + mutex 实现 barrier。
- [ ] 第 56 页：busy-waiting barrier 的问题：需要为每个 barrier 使用 counter。
- [ ] 第 57 页：semaphore barrier 的变量：`counter`、`count_sem`、`barrier_sem`。
- [ ] 第 58 页：semaphore barrier 代码，最后到达线程唤醒其他线程。
- [ ] 第 59 页：Condition variable 定义：线程可 suspend until event/condition。
- [ ] 第 60 页：condition variable 与 mutex 关联，wait/signal 流程。
- [ ] 第 61 页：condition variable barrier 代码，`counter`、`broadcast`、`pthread_cond_wait`。
- [ ] 第 62 页：`pthread_cond_wait` 为什么释放并重新获取 mutex。
- [ ] 第 63 页：Read-write locks 主题页。
- [ ] 第 64 页：Linked list functions：Member、Insert、Delete。
- [ ] 第 65 页：有序链表示例：0、1、2、5、6、9。
- [ ] 第 66 页：链表节点结构 `data` 与 `next`。
- [ ] 第 67 页：`Member` 函数前半部分。
- [ ] 第 68 页：`Member` 函数后半部分。
- [ ] 第 69 页：`Insert` 函数前半部分。
- [ ] 第 70 页：`Insert` 函数后半部分。
- [ ] 第 71 页：`Delete` 函数前半部分。
- [ ] 第 72 页：`Delete` 函数后半部分。
- [ ] 第 73 页：Pthreads 链表简化：全局 `head_p`。
- [ ] 第 74 页：多线程链表问题：`Member(5)` 与 `Delete(5)` 并发。
- [ ] 第 75 页：多线程链表问题：`Member(8)` 与 `Delete(5)` 并发。
- [ ] 第 76 页：一个 mutex 保护整个链表。
- [ ] 第 77 页：`Pth_member` 使用一个 mutex 包裹 `Member`。
- [ ] 第 78 页：一个 mutex 的性能含义。
- [ ] 第 79 页：每个节点一个 mutex。
- [ ] 第 80 页：节点结构增加 mutex 字段。
- [ ] 第 81 页：每节点 mutex 的 `Member` 前半部分。
- [ ] 第 82 页：每节点 mutex 的 `Member` 后半部分。
- [ ] 第 83 页：每节点 mutex 的问题：复杂、慢、空间开销大。
- [ ] 第 84 页：Read-write lock：读锁/写锁，多读单写规则。
- [ ] 第 85 页：读多写少实验表，read-write lock 最优。
- [ ] 第 86 页：写比例较高实验表，read-write lock 与单 mutex 差别小。
- [ ] 第 87 页：Cache coherence 主题页。
- [ ] 第 88 页：Cache、write-miss、共享内存性能影响。
- [ ] 第 89 页：矩阵向量乘法 cache 性能表。
- [ ] 第 90 页：`8,000,000 x 8` 情况，大量 `y` write misses。
- [ ] 第 91 页：`8 x 8,000,000` 情况，大量 `x` read misses。
- [ ] 第 92 页：False sharing：多个线程写同一 cache line 中不同 `y` 元素。
- [ ] 第 93 页：Thread-safety 主题页。
- [ ] 第 94 页：Thread-safe 定义。
- [ ] 第 95 页：Tokenizing 定义。
- [ ] 第 96 页：多线程 tokenize 文件，按行 round-robin 分配。
- [ ] 第 97 页：用 semaphores 串行化每次读一行。
- [ ] 第 98 页：`strtok` 用法，首次传字符串，后续传 `NULL`。
- [ ] 第 99 页：多线程 tokenizer 代码前半。
- [ ] 第 100 页：多线程 tokenizer 代码后半，使用 `strtok` 分词。
- [ ] 第 101 页：单线程 tokenizer 输出正确。
- [ ] 第 102 页：双线程 tokenizer 输出出现丢 token。
- [ ] 第 103 页：`strtok` 用 static storage 缓存状态，非线程私有。
- [ ] 第 104 页：两线程调用 `strtok` 的交错导致缓存状态被覆盖。
- [ ] 第 105 页：其他非线程安全函数：`random`、`localtime`。
- [ ] 第 106 页：Reentrant function / thread-safe function。
- [ ] 第 107 页：`strtok_r`：用 `saveptr` 保存线程私有状态。
- [ ] 第 108 页：总结：thread 类似 lightweight process；全局共享、局部私有。
- [ ] 第 109 页：总结：race condition 与临界区。
- [ ] 第 110 页：总结：busy-waiting 的 flag/while 机制及缺点。
- [ ] 第 111 页：总结：mutex 作为临界区锁。
- [ ] 第 112 页：总结：semaphore、`sem_wait`、`sem_post`。
- [ ] 第 113 页：总结：barrier。
- [ ] 第 114 页：总结：read-write lock。
- [ ] 第 115 页：总结：static 缓存函数可能非线程安全。
- [ ] 第 116 页：Supplementary materials。
- [ ] 第 117 页：Pthread mutex usage example，全局 mutex、lock/unlock 保护临界区。
