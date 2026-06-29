# 08 - 用 OpenMP 进行共享内存编程复习清单

对应笔记：[`notes/08-openmp.md`](../notes/08-openmp.md)

这份清单用于快速检查 `05-OPENMP (1)(1).pdf` 是否复习到位。

---

## 一、本讲主线

- [ ] 能说明本讲主题：用 OpenMP 进行 shared-memory programming。
- [ ] 能说明 OpenMP 是 API，适用于所有线程/进程可能访问全部可用内存的系统。
- [ ] 能画出共享内存系统：多个 CPU/core 通过 interconnect 访问同一块 memory。
- [ ] 能说出 OpenMP 程序通常启动多个 threads，而不是多个 processes。
- [ ] 能把 OpenMP 与 MPI 区分开：OpenMP 共享地址空间，MPI 显式消息传递。
- [ ] 能说出 Roadmap：写 OpenMP 程序、并行化串行 `for` 循环、task parallelism、显式同步、共享内存标准问题。

---

## 二、pragma、directive、clause 与 Hello 程序

- [ ] 能说明 `pragma` 是特殊预处理器指令。
- [ ] 能说明不支持某个 pragma 的编译器通常会忽略它。
- [ ] 能写出 OpenMP 指令基本形式：`#pragma omp ...`。
- [ ] 能说明 directive 是指令，例如 `parallel`、`parallel for`、`critical`。
- [ ] 能说明 clause 是修改 directive 行为的文本，例如 `num_threads(...)`。
- [ ] 能写出 OpenMP 头文件：`#include <omp.h>`。
- [ ] 能写出兼容非 OpenMP 编译器的 `_OPENMP` 宏判断。
- [ ] 能写出 Hello 程序中的 `#pragma omp parallel num_threads(thread_count)`。
- [ ] 能说明 `thread_count = strtol(argv[1], NULL, 10)` 从命令行读取线程数。
- [ ] 能写出 `omp_get_thread_num()`，并说明它返回当前线程编号。
- [ ] 能写出 `omp_get_num_threads()`，并说明它返回当前 parallel 区域线程总数。
- [ ] 能写出编译命令：`gcc -g -Wall -fopenmp -o omp_hello omp_hello.c`。
- [ ] 能说明运行命令：`./omp_hello 4`。
- [ ] 能说明 Hello 输出顺序不确定，因为线程调度顺序不确定。

---

## 三、`parallel`、fork/join、线程 team

- [ ] 能写出 `#pragma omp parallel`。
- [ ] 能说明 `parallel` 会 fork 出线程组执行后面的 structured block。
- [ ] 能说明 parallel block 结束后线程 join 回主执行流。
- [ ] 能说明线程数默认由运行时系统决定。
- [ ] 能写出 `#pragma omp parallel num_threads(thread_count)`。
- [ ] 能说明 OpenMP 标准不保证一定启动 `thread_count` 个线程。
- [ ] 能说明系统可能限制线程数。
- [ ] 能定义 team：执行 parallel block 的线程集合。
- [ ] 能定义 master：原始线程。
- [ ] 能定义 slaves：额外线程；同时知道这是 PPT 用语。

---

## 四、梯形积分法

- [ ] 能写出步长：`h = (b-a)/n`。
- [ ] 能写出节点：`x_i = a + i*h`。
- [ ] 能写出梯形法近似：`h * [f(x0)/2 + f(x1) + ... + f(xn)/2]`。
- [ ] 能看懂串行伪代码：先算两端点一半，再循环加中间点，最后乘 `h`。
- [ ] 能说明第一个 OpenMP 版本把任务分为两类：计算各个梯形面积、把局部结果加到全局结果。
- [ ] 能说明各梯形面积计算之间没有通信。
- [ ] 能说明每个线程最后都要把 `my_result` 加到 `global_result`。
- [ ] 能说明为什么要把多个 trapezoids 聚合成一个线程的连续块。
- [ ] 能写出 `local_n = n/thread_count`。
- [ ] 能写出 `local_a = a + my_rank*local_n*h`。
- [ ] 能写出 `local_b = local_a + local_n*h`。
- [ ] 能说明这个简单版本默认 `n` 能被 `thread_count` 整除。

---

## 五、Race condition 与 `critical`

- [ ] 能说明 `global_result += my_result` 不是原子操作。
- [ ] 能把 `+=` 拆成 read、modify、write 三步。
- [ ] 能解释两个线程同时更新 `global_result` 为什么可能丢失一次更新。
- [ ] 能定义 race condition：结果依赖线程执行交错，因而不可预测。
- [ ] 能写出 `#pragma omp critical`。
- [ ] 能说明 `critical` 保证同一时间最多一个线程执行后面的 structured block。
- [ ] 能说明 `critical` 用于 mutual exclusion。
- [ ] 能解释为什么把整个 `Local_trap` 放进 `critical` 会迫使线程顺序执行。
- [ ] 能说明正确优化思路：局部计算在临界区外并行，只把全局更新放进临界区。
- [ ] 能说明临界区应尽量短。

---

## 六、变量作用域 shared/private/default

- [ ] 能说明串行程序中的 scope 是变量在程序中可用的位置。
- [ ] 能说明 OpenMP 中的 scope 是变量可被哪些线程访问。
- [ ] 能定义 shared scope：team 中所有线程都能访问。
- [ ] 能定义 private scope：只有单个线程能访问，每个线程有自己的副本。
- [ ] 能说明 parallel block 之前声明的变量默认通常是 shared。
- [ ] 能判断只读输入变量通常 `shared`。
- [ ] 能判断每线程临时变量通常 `private`。
- [ ] 能说明 `parallel for` 中循环索引变量通常自动私有。
- [ ] 能说明并行累加变量优先用 `reduction`。
- [ ] 能说明 `default(none)` 会要求显式声明外部变量作用域。
- [ ] 能解释为什么 `default(none)` 有利于考试和工程中减少 scope 错误。

---

## 七、Reduction Clause

- [ ] 能定义 reduction operator：二元运算，例如 `+`、`*`、`-`、`&`、`|`、`^`、`&&`、`||`。
- [ ] 能定义 reduction：反复把同一个 operator 应用于一串 operands，得到一个单一结果。
- [ ] 能定义 reduction variable：存储中间结果的变量。
- [ ] 能写出语法：`reduction(<operator>: <variable list>)`。
- [ ] 能写出例子：`reduction(+: global_result)`。
- [ ] 能说明 OpenMP 会为每个线程创建 reduction variable 的私有副本。
- [ ] 能说明每个线程在私有副本上累加。
- [ ] 能说明 parallel 区域结束时运行时系统合并各线程副本。
- [ ] 能说明能用 `reduction` 表达的累加通常不要手写 `critical`。

---

## 八、`parallel for` 与合法循环形式

- [ ] 能写出 `#pragma omp parallel for`。
- [ ] 能说明 `parallel for` 会 fork 线程组并划分循环迭代。
- [ ] 能说明 `parallel for` 后面的 structured block 必须是 `for` 循环。
- [ ] 能写出梯形积分的 `parallel for + reduction` 版本。
- [ ] 能说明 `for` 初始化一般形如 `index = start`。
- [ ] 能列出合法比较：`index < end`、`index <= end`、`index >= end`、`index > end`。
- [ ] 能列出合法更新：`index++`、`++index`、`index--`、`--index`、`index += incr`、`index -= incr`、`index = index + incr`、`index = incr + index`、`index = index - incr`。
- [ ] 能说明 `index` 必须是整数或指针类型，不能是 `float`。
- [ ] 能说明 `start`、`end`、`incr` 类型必须兼容。
- [ ] 能说明 `start`、`end`、`incr` 在循环执行期间不能改变。
- [ ] 能说明循环执行期间 `index` 只能由 increment expression 修改。

---

## 九、Data dependency 与 Fibonacci 反例

- [ ] 能写出 Fibonacci 串行代码：`fibo[i] = fibo[i-1] + fibo[i-2]`。
- [ ] 能说明该循环的后面迭代依赖前面迭代。
- [ ] 能说明 OpenMP 编译器不会自动检查 `parallel for` 的迭代依赖。
- [ ] 能说明 Fibonacci 不能直接 `parallel for`。
- [ ] 能记住 PPT 正确序列：`1 1 2 3 5 8 13 21 34 55`。
- [ ] 能解释错误并行可能得到 `1 1 2 3 5 8 0 0 0 0` 的原因。
- [ ] 能总结判断原则：有迭代间依赖的循环不能直接并行。

---

## 十、π 估计、`private` 与 `default(none)`

- [ ] 能写出 Leibniz 级数：`π = 4 * [1 - 1/3 + 1/5 - 1/7 + ...]`。
- [ ] 能看懂串行代码中 `factor = -factor` 交替正负号。
- [ ] 能说明错误并行方案 #1 的问题是 `factor` 有 loop dependency。
- [ ] 能说明 `sum` 应使用 `reduction(+:sum)`。
- [ ] 能说明正确方案用 `k % 2` 独立计算 `factor`。
- [ ] 能说明 `private(factor)` 让每个线程有自己的 `factor`。
- [ ] 能写出规范子句：`default(none) reduction(+:sum) private(k, factor) shared(n)`。
- [ ] 能说明 `private` 不能自动消除算法依赖，算法本身要改成迭代独立。

---

## 十一、Bubble sort 与 Odd-even transposition sort

- [ ] 能看懂 bubble sort 中相邻元素比较交换。
- [ ] 能说明普通 bubble sort 的相邻交换存在依赖，不能粗暴并行内部循环。
- [ ] 能说明 odd-even transposition sort 按 phase 交替比较不同相邻对。
- [ ] 能说明偶数 phase 比较 `(0,1), (2,3), ...`。
- [ ] 能说明奇数 phase 比较 `(1,2), (3,4), ...`。
- [ ] 能说明同一 phase 内比较对不重叠，所以可并行。
- [ ] 能说明 phase 与 phase 之间有依赖，必须顺序执行。
- [ ] 能复现 `[9,7,8,6]` 的 phase 变化结果。
- [ ] 能说明第一种 OpenMP odd-even sort 每个 phase 创建 `parallel for`，开销大。
- [ ] 能说明第二种写法外层一个 `parallel`，内部多个 `#pragma omp for`。
- [ ] 能说明 `omp for` 使用已有 team，不重新创建线程组。
- [ ] 能说明 `omp for` 末尾默认有 barrier，对 phase 顺序是必要的。
- [ ] 能记住性能表趋势：Two `for` directives 比 Two `parallel for` directives 更快。
- [ ] 能记住表中 4 线程时间：`parallel for` 为 `0.305s`，`for` 为 `0.239s`。

---

## 十二、Loop scheduling

- [ ] 能说明为什么需要 scheduling：迭代工作量可能不均匀。
- [ ] 能看懂 PPT 函数 `f(i)`：调用 `sin` 大约 `i` 次。
- [ ] 能说明 `f(2i)` 约为 `f(i)` 两倍耗时。
- [ ] 能说明默认块划分在后面迭代更重时会负载不均。
- [ ] 能记住结果：1 线程 `3.67s`。
- [ ] 能记住 2 线程默认分配 `2.76s`，speedup `1.33`。
- [ ] 能记住 2 线程 cyclic assignment `1.84s`，speedup `1.99`。
- [ ] 能说明 `schedule(static,1)` 实现 cyclic / round-robin 分配。
- [ ] 能写出语法：`schedule(type, chunksize)`。
- [ ] 能列出 type：`static`、`dynamic`、`guided`、`auto`、`runtime`。

---

## 十三、`static`、`dynamic`、`guided`、`runtime`、`auto`

- [ ] 能说明 `static`：迭代在循环执行前分配。
- [ ] 能说明 `static` 开销低，但工作量不均时可能负载不均。
- [ ] 能复现 12 个迭代、3 个线程、`static,1` 分配：`0,3,6,9` / `1,4,7,10` / `2,5,8,11`。
- [ ] 能复现 `static,2` 分配：`0,1,6,7` / `2,3,8,9` / `4,5,10,11`。
- [ ] 能复现 `static,4` 分配：`0,1,2,3` / `4,5,6,7` / `8,9,10,11`。
- [ ] 能说明 `dynamic`：线程完成一个 chunk 后向运行时系统请求下一个 chunk。
- [ ] 能说明 `dynamic` 适合负载不均，但调度开销更高。
- [ ] 能说明 `guided`：后续 chunk size 逐渐减小。
- [ ] 能说明 guided 前期大 chunk 降低开销，后期小 chunk 改善负载均衡。
- [ ] 能记住 guided 示例 chunk 大小大致 `5000, 2500, 1250, 625, ...`。
- [ ] 能说明 `runtime` 由环境变量 `OMP_SCHEDULE` 决定。
- [ ] 能写出示例：`export OMP_SCHEDULE="dynamic,4"`。
- [ ] 能说明 `auto` 由编译器和/或运行时系统决定。

---

## 十四、Producers / Consumers 与 queues

- [ ] 能说明 queue 可抽象为超市排队付款的顾客队伍。
- [ ] 能说明队列是多线程应用中的自然数据结构。
- [ ] 能定义 producer threads：产生请求或数据。
- [ ] 能定义 consumer threads：消费请求，查找或生成数据。
- [ ] 能说明每个线程可以有 shared message queue。
- [ ] 能说明发送消息等价于 enqueue 到目的线程的队列。
- [ ] 能说明接收消息等价于从自己队列头部 dequeue。
- [ ] 能看懂 message-passing 程序骨架：先 `Send_msg()` 和 `Try_receive()`，再 `while (!Done()) Try_receive()`。

---

## 十五、发送、接收、终止检测与 barrier

- [ ] 能说明 `dest = random() % thread_count` 随机选择目标线程。
- [ ] 能说明 `Enqueue` 修改共享队列，需要互斥保护。
- [ ] 能说明一个普通 `critical` 会让所有队列入队操作全局串行化。
- [ ] 能说明 `Try_receive` 需要检查 `queue_size`。
- [ ] 能说明检查 `queue_size` 与 `Dequeue` 之间也可能有 race condition。
- [ ] 能写出终止检测条件：`queue_size == 0 && done_sending == thread_count`。
- [ ] 能说明 `done_sending` 是每个线程完成发送循环后递增。
- [ ] 能说明 `done_sending` 的更新也需要同步保护。
- [ ] 能说明 master thread 启动时获取命令行参数并分配队列数组。
- [ ] 能说明队列数组必须 shared，因为任意线程可能向任意队列发送。
- [ ] 能说明为什么需要显式 `#pragma omp barrier`：避免有些线程使用尚未初始化的队列。
- [ ] 能说明 barrier 会阻塞线程，直到 team 中所有线程都到达。

---

## 十六、`atomic` 指令

- [ ] 能写出 `#pragma omp atomic`。
- [ ] 能说明 `atomic` 只能保护单个 C 赋值语句构成的临界区。
- [ ] 能列出允许形式：`x <op>= <expression>`、`x++`、`++x`、`x--`、`--x`。
- [ ] 能列出 `<op>`：`+`、`*`、`-`、`/`、`&`、`^`、`|`、`<<`、`>>`。
- [ ] 能说明很多处理器提供特殊 load-modify-store 指令。
- [ ] 能说明只做 load-modify-store 的临界区用 `atomic` 通常更高效。
- [ ] 能区分 `atomic` 与 `critical`：`critical` 更通用，`atomic` 更受限但常更快。

---

## 十七、Named critical 与 locks

- [ ] 能写出 `#pragma omp critical(name)`。
- [ ] 能说明同名 critical block 互斥。
- [ ] 能说明不同名 critical block 可以同时执行。
- [ ] 能说明 critical name 在编译时确定。
- [ ] 能说明消息队列例子中希望每个队列一个临界区，但队列数量运行时才知道。
- [ ] 能说明这种场景需要 locks。
- [ ] 能定义 lock：由数据结构和函数组成，用于显式强制互斥。
- [ ] 能写出 `omp_lock_t lock`。
- [ ] 能写出 `omp_init_lock(&lock)`。
- [ ] 能写出 `omp_set_lock(&lock)`。
- [ ] 能写出 `omp_unset_lock(&lock)`。
- [ ] 能写出 `omp_destroy_lock(&lock)`。
- [ ] 能说明每个队列一个 lock 的好处：访问不同队列可并发，访问同一队列才互斥。

---

## 十八、互斥机制 caveats

- [ ] 能说明不要混用不同互斥机制保护同一个共享资源。
- [ ] 能举例：`critical` 不一定排斥 `atomic`。
- [ ] 能说明 OpenMP 互斥构造不保证 fairness。
- [ ] 能说明极端情况下线程可能长期阻塞。
- [ ] 能说明嵌套 mutual exclusion constructs 有危险。
- [ ] 能解释嵌套锁可能导致死锁：线程 0 持有 A 等 B，线程 1 持有 B 等 A。

---

## 十九、Matrix-vector multiplication

- [ ] 能写出矩阵向量乘法：`y_i = a_{i0}x_0 + ... + a_{i,n-1}x_{n-1}`。
- [ ] 能看懂串行代码：外层遍历行 `i`，内层遍历列 `j`。
- [ ] 能说明 OpenMP 并行外层 `i` 循环。
- [ ] 能写出子句：`default(none) private(i, j) shared(A, x, y, m, n)`。
- [ ] 能说明 `i,j` 私有。
- [ ] 能说明 `A,x,y,m,n` 共享。
- [ ] 能说明每个线程写不同 `y[i]`，所以没有写写冲突。
- [ ] 能说明如果并行内层 `j`，对 `y[i]` 的累加需要 reduction 或同步。
- [ ] 能写出 speedup 公式：`T_serial / T_parallel`。
- [ ] 能写出 efficiency 公式：`Speedup / thread_count`。
- [ ] 能记住 PPT 表中 `8 × 8,000,000` 维度效率较差，因为外层只有 8 个任务。

---

## 二十、Thread-safety 与总结

- [ ] 能说明 thread-safe 的含义：多个线程同时调用也能正确工作。
- [ ] 能说明 `strtok` 不是 thread-safe。
- [ ] 能解释原因：`strtok` 内部维护静态状态，多线程调用可能互相覆盖状态。
- [ ] 能说明改进方向：使用 `strtok_r` 等线程安全版本。
- [ ] 能说明在并行区域调用 C 库函数时要检查 thread-safety。
- [ ] 能说出 OpenMP 总结：标准、特殊函数、pragmas、多线程、clauses。
- [ ] 能说出共享内存程序主要问题：race condition。
- [ ] 能列出 OpenMP 互斥机制：critical、named critical、atomic、simple locks。
- [ ] 能说明默认多数系统对 `parallel for` 使用 block partitioning。
- [ ] 能说明 OpenMP 提供多种 scheduling options。
- [ ] 能定义 OpenMP 变量 scope。
- [ ] 能定义 reduction 并说明它得到单个结果。

---

## 二十一、一页速背

- [ ] OpenMP = shared-memory parallel programming API。
- [ ] 编译必须加 `-fopenmp`。
- [ ] `parallel` 创建线程组；`parallel for` 创建线程组并分配循环迭代；`for` 用已有线程组分配循环。
- [ ] `num_threads` 是请求，不是保证。
- [ ] `omp_get_thread_num()` 返回线程编号；`omp_get_num_threads()` 返回线程数。
- [ ] `shared` 所有线程共享；`private` 每线程一份；复杂代码用 `default(none)`。
- [ ] `reduction` = 私有副本 + 局部计算 + 最后合并。
- [ ] 有循环依赖不能直接 `parallel for`。
- [ ] race condition 来自共享变量未同步更新。
- [ ] `critical` 通用但可能慢；`atomic` 受限但通常快；locks 适合多个动态资源。
- [ ] `static` 预分配，`dynamic` 边执行边取任务，`guided` chunk 逐渐变小，`runtime` 看 `OMP_SCHEDULE`，`auto` 交给系统。
- [ ] `barrier` 等所有线程到达。
- [ ] `strtok` 非线程安全，应考虑 `strtok_r`。
