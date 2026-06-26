# 06 - 并行程序开发复习清单

对应笔记：[`notes/06-development.md`](../notes/06-development.md)

这份清单用于快速检查 `06-Development.pdf` 是否复习到位。

---

## 一、本讲定位与复习主线

- [ ] 能说明本讲主题：Parallel Program Development / 并行程序开发。
- [ ] 能说明本讲不是只学某个 API，而是学习如何把非平凡算法改造成并行程序。
- [ ] 能说出本讲两个主要案例：N-body problem 与 TSP tree search。
- [ ] 能说出 N-body 主线：物理模型 → 串行 solver → basic/reduced → OpenMP/Pthreads/MPI → 性能比较。
- [ ] 能说出 TSP 主线：搜索树 → DFS → best tour 同步 → 静态/动态划分 → 分布式终止检测。
- [ ] 能说明 Foster 方法在本讲中的作用：partitioning、communication、agglomeration、mapping。
- [ ] 能说明最终要会根据 shared/distributed memory、内存需求、通信量、同步复杂度选择 API。

---

## 二、N-body problem 基础

- [ ] 能定义 N-body problem：给定一组相互作用粒子，求未来 position 和 velocity。
- [ ] 能说明 N-body solver 的输入：mass、初始 position、初始 velocity。
- [ ] 能说明 N-body solver 的输出：未来某时刻的 position 和 velocity。
- [ ] 能说明模拟行星运动依赖 Newton's second law of motion 和 Newton's law of universal gravitation。
- [ ] 能写出粒子 `q` 受粒子 `k` 的力：`f_qk(t) = -G m_q m_k / |S_q(t)-S_k(t)|^3 * [S_q(t)-S_k(t)]`。
- [ ] 能解释 `S_q(t)`、`S_k(t)`、`m_q`、`m_k`、`G`、距离项分别表示什么。
- [ ] 能解释分母为什么是距离三次方：方向向量本身带一次距离，整体对应 `1/r^2`。
- [ ] 能解释负号表示力的方向指向对方粒子。
- [ ] 能写出粒子 `q` 的总力是所有 `k != q` 的力之和。
- [ ] 能由 `F=ma` 得到 `a_q(t)=S_q''(t)=F_q(t)/m_q`。
- [ ] 能说明 Euler's Method 的思想：用当前值和导数近似下一步。
- [ ] 能写出 Euler 更新：`pos += delta_t * vel`，`vel += delta_t / mass * force`。

---

## 三、Basic solver 与 reduced solver

- [ ] 能写出 basic solver 的串行整体结构：读输入；每个 timestep 输出、求力、更新位置速度；最后输出。
- [ ] 能写出 basic solver 的求力双重循环：对每个 `q`，遍历所有 `k != q`。
- [ ] 能解释 `x_diff`、`y_diff`、`dist`、`dist_cubed` 与物理公式的对应关系。
- [ ] 能说明 basic solver 每个时间步的求力复杂度是 `O(n^2)`。
- [ ] 能说明 basic solver 为什么会把每对粒子相互作用算两次。
- [ ] 能说出 Newton 第三定律：`f_kq = -f_qk`。
- [ ] 能写出 reduced algorithm：只遍历 `k > q`。
- [ ] 能说明 reduced algorithm 计算一次 `force_qk` 后要同时更新 `forces[q]` 和 `forces[k]`。
- [ ] 能比较 basic 与 reduced：reduced 计算量约减半，但并行同步更复杂。
- [ ] 能指出 reduced solver 并行化的核心风险：多个线程/进程可能同时写同一个 `forces` 元素。

---

## 四、用 Foster 方法理解 N-body 并行化

- [ ] 能说明初始设计时希望产生很多 tasks。
- [ ] 能说明 N-body 中可以把每个时间步内的位置、速度、总力计算都看作任务。
- [ ] 能说明 agglomeration 的作用：把任务合并成每个线程/进程负责一批粒子。
- [ ] 能说明 basic solver 中每个任务主要需要读取所有粒子的 positions。
- [ ] 能说明 basic solver 中下一时间步求力依赖更新后的全部 positions。
- [ ] 能说明 reduced solver 的通信更复杂，因为一个粒子对计算会同时影响两个粒子的 forces。
- [ ] 能说明本讲并行设计的核心不是“简单加 pragma”，而是检查依赖、通信和同步。

---

## 五、OpenMP 并行化 N-body

- [ ] 能说明 basic solver 中第一个求力循环为什么没有 race condition。
- [ ] 能说明 basic solver 中求力循环只写自己的 `forces[q]`，只读 `pos` 和 `masses`。
- [ ] 能说明 basic solver 中第二个更新循环为什么没有 race condition。
- [ ] 能说明更新循环中每个粒子的 `pos[q]`、`vel[q]`、`forces[q]` 只由一个线程访问。
- [ ] 能解释为什么要把 `#pragma omp parallel` 放在外层，避免 repeated forking and joining。
- [ ] 能解释外层 `parallel` 后为什么输出语句会被所有线程执行。
- [ ] 能说明 `#pragma omp single` 的作用：并行区中只有一个线程执行后续代码块。
- [ ] 能说明 reduced solver 的 `forces` 初始化可以并行。
- [ ] 能解释 reduced solver 的 race condition 来自 `forces[q] += force_qk` 和 `forces[k] -= force_qk`。
- [ ] 能说明 `critical` 方案正确，但会把 `forces` 访问基本串行化。
- [ ] 能说明每粒子一个 lock 粒度更细，但锁开销和竞争可能使性能仍然很差。
- [ ] 能完整说出 two-phase local forces 方案。
- [ ] 能说明 Phase I：每个线程把贡献写入自己的 `loc_forces[my_rank]`。
- [ ] 能说明 Phase II：每个粒子由一个线程汇总所有线程对它的贡献。
- [ ] 能解释 two-phase 方法为什么可以避免 race：用空间换同步。
- [ ] 能解释 block partition 在 reduced first phase 中为什么可能负载不均。
- [ ] 能解释 cyclic partition 为什么更均衡：较小和较大的 `q` 被轮转分配。

---

## 六、Pthreads 并行化 N-body

- [ ] 能说明 Pthreads 中 local variables 默认 private。
- [ ] 能说明 Pthreads 中 shared variables 通常是 global variables。
- [ ] 能说明 Pthreads 版本主要数据结构与 OpenMP 版本相同。
- [ ] 能说出 Pthreads 与 OpenMP 在循环并行化上的差异：Pthreads 要手动计算每个线程的循环范围。
- [ ] 能说出 barrier 差异：OpenMP `parallel for` 末尾有 implied barrier，Pthreads 需要显式 barrier。
- [ ] 能说明 PPT 提到有些系统不实现 Pthreads 标准中的 barrier。
- [ ] 能说明 Pthreads 更适合需要复杂线程同步的共享内存程序。

---

## 七、MPI 并行化 N-body

- [ ] 能说出 MPI basic solver 的数据结构选择：每进程存完整 `masses`。
- [ ] 能说出 MPI basic solver 使用一个 `n` 元素 `pos` 数组。
- [ ] 能说出 `loc_pos` 指向本进程负责的 `pos` block。
- [ ] 能写出 MPI basic solver 流程：local force、local update、`Allgather` positions。
- [ ] 能解释为什么每步后要 `Allgather local positions into global pos array`。
- [ ] 能解释输出时为什么要 gather velocities 到 process 0。
- [ ] 能说明 reduced solver 的直接 MPI 通信为什么复杂且可能慢。
- [ ] 能解释 ring of processes 的基本思路：反复发送和接收，让每个进程最终访问所有粒子 positions。
- [ ] 能写出 ring pass 中的 `source`、`dest`、`tmp_pos`、`tmp_forces`、`phase` 循环含义。
- [ ] 能说明 ring pass 中每个进程如何计算本地粒子与收到粒子之间的力。
- [ ] 能说明最终 phase 需要 carry out a vector sum。
- [ ] 能记住 MPI N-body 性能结论：MPI reduced solver 比 MPI basic solver 快。
- [ ] 能记住 OpenMP/MPI 对比结论：basic OpenMP 比 basic MPI 快。
- [ ] 能记住 OpenMP/MPI 对比结论：reduced solver 中 OpenMP 约等于 MPI。

---

## 八、TSP 与串行 tree search

- [ ] 能说明 TSP / Traveling Salesperson Problem 是寻找最小成本 tour。
- [ ] 能说明 TSP 是 NP-complete problem。
- [ ] 能说明 PPT 观点：没有已知算法在所有情况下都优于 exhaustive search。
- [ ] 能解释 search tree 与 DFS 的关系。
- [ ] 能写出递归 DFS 的核心逻辑：完整 tour 则检查并更新 best tour；未完整则尝试 feasible neighboring city。
- [ ] 能解释 `City_count(tour) == n` 的含义。
- [ ] 能解释 `Best_tour(tour)` 和 `Update_best_tour(tour)` 的作用。
- [ ] 能解释 `Feasible(tour, city)` 的两个含义：未访问，且可能导向更优解。
- [ ] 能解释 `Remove_last_city(tour)` 是回溯操作。
- [ ] 能解释第一种非递归 DFS 中 `NO_CITY` marker 的作用。
- [ ] 能说明第一种非递归 DFS 为什么要先 push `NO_CITY`，再 push children。
- [ ] 能解释第二种非递归 DFS：stack 中存的是 tour 的拷贝。
- [ ] 能记住三种串行实现结论：first iterative 更快，second iterative 更慢但更易并行。
- [ ] 能说明 first iterative 更快的原因：减少 repeated function calls。
- [ ] 能说明 second iterative 更慢的原因：反复 copying tour data structure。
- [ ] 能说明 pre-processor macro 替代小函数的目的：减少函数调用开销。

---

## 九、Best tour 同步

- [ ] 能说明多个线程/进程完成 tour 后都可能尝试更新全局 best tour。
- [ ] 能说明 `Best_tour` 只读 global best cost 时可以不加锁。
- [ ] 能说明读 best cost 时可能读到旧值，也可能读到新值。
- [ ] 能解释为什么不强制每次读到新值：同步代价不值得。
- [ ] 能写出 lock + test again 模式。
- [ ] 能解释第一次 test 的作用：过滤掉明显不优的 tour。
- [ ] 能解释加锁后第二次 test 的作用：防止基于旧值把较差 tour 写回去。
- [ ] 能解释 Scenario 1：27 和 22 竞争更新，最终 22 胜出。
- [ ] 能解释 Scenario 2：29 初看可更新，但锁后二次检查发现不优于 27，因此不更新。

---

## 十、Pthreads tree search

- [ ] 能说明 Pthreads static tree search 的思路：单线程 BFS 生成 partial tours，再分给线程。
- [ ] 能说明每个线程拿到自己的 `my_stack` 后独立执行 iterative tree search。
- [ ] 能列出静态版本相对串行第二迭代解法的四个差异：`my_stack`、stack 初始化、`Best_tour`、`Update_best_tour`。
- [ ] 能说明 Pthreads dynamic tree search 的思想：空闲线程等待，忙线程 split stack。
- [ ] 能说出实现使用 `pthread_cond_wait`、`pthread_cond_signal`、`pthread_cond_broadcast`。
- [ ] 能列出 split 前三个检查：stack 至少两个 tours、有线程 waiting、`new_stack == NULL`。
- [ ] 能解释为什么不能用 `Empty(stack)` 判断动态搜索终止。
- [ ] 能说明一个线程空了不代表全局没有工作。
- [ ] 能说明需要 `Terminated` function 代替简单 `Empty(stack)`。
- [ ] 能说出 `Terminated` 函数四类情况。
- [ ] 能说明情况一：能 split 并唤醒等待线程，返回 false。
- [ ] 能说明情况二：stack 非空，继续工作，返回 false。
- [ ] 能说明情况三：stack 空且自己是最后运行线程，广播终止，返回 true。
- [ ] 能说明情况四：stack 空但其他线程可能工作，进入 condition wait。
- [ ] 能解释 grouping termination variables 的意义：把等待线程数、新工作栈、锁、条件变量作为一组状态维护。
- [ ] 能记住性能结论：动态划分不一定总是更快，但负载不均时能显著改善。

---

## 十一、OpenMP tree search

- [ ] 能说明 OpenMP tree search 的 static/dynamic 问题与 Pthreads 基本相同。
- [ ] 能说明 OpenMP 缺少完全对应 Pthreads condition variable 的机制。
- [ ] 能写出 OpenMP emulated condition wait 的核心：释放锁、busy wait、再加锁。
- [ ] 能说明 `awakened_thread` 和 `work_remains` 的作用。
- [ ] 能说明该方法是 busy-waiting，会浪费 CPU。
- [ ] 能记住性能结论：OpenMP implementation 大体 comparable to Pthreads implementation。
- [ ] 能说明 OpenMP 适合已有串行程序能通过 directives 改造的情况。

---

## 十二、MPI static tree search

- [ ] 能说出 MPI static TSP 的流程：process 0 读 adjacency matrix。
- [ ] 能说出 process 0 要把 adjacency matrix broadcast 给所有进程。
- [ ] 能说出 MPI static TSP 要 partition tree。
- [ ] 能说出各进程搜索时需要检查和更新 best tour。
- [ ] 能说出搜索结束后 process 0 获得 global best tour 并输出。
- [ ] 能解释为什么不能用 `MPI_Scatter` 分 partial tours。
- [ ] 能说明 `MPI_Scatterv` 可以给不同进程发送不同数量对象。
- [ ] 能说明 `MPI_Gatherv` 可以从不同进程收集不同数量对象。
- [ ] 能解释维护 best tour 时为什么不能用 blocking collective `MPI_Bcast`。
- [ ] 能解释为什么不能直接阻塞 `MPI_Recv` 等新 best cost。
- [ ] 能说明 `MPI_Send + NEW_COST_TAG + MPI_Iprobe` 的组合。
- [ ] 能写出 `MPI_Iprobe` 的作用：只检查是否有消息，不真正接收。
- [ ] 能说明 `MPI_Iprobe` + `MPI_Recv` 可以做到有消息就收、没消息就继续计算。
- [ ] 能说明打印 best tour 的做法：local best、`MPI_Allreduce`、global best 所在进程发给 process 0。

---

## 十三、MPI send modes

- [ ] 能列出四种 send mode：Standard、Synchronous、Ready、Buffered。
- [ ] 能配对 Standard send：`MPI_Send`。
- [ ] 能配对 Synchronous send：`MPI_Ssend`。
- [ ] 能配对 Ready send：`MPI_Rsend`。
- [ ] 能配对 Buffered send：`MPI_Bsend`。
- [ ] 能说明 `MPI_Send` 是否阻塞到 receive posted 由 MPI 实现决定。
- [ ] 能说明 `MPI_Ssend` 会阻塞到 matching receive posted。
- [ ] 能说明 `MPI_Rsend` 要求 send 开始前 matching receive 已 posted，否则错误。
- [ ] 能说明 `MPI_Bsend` 的临时 buffer 由用户程序提供。
- [ ] 能辨析最容易错的点：`MPI_Rsend` 前提最强，`MPI_Bsend` 不是 MPI 自动给 buffer。

---

## 十四、MPI dynamic tree search 与终止检测

- [ ] 能说明 MPI dynamic 与 Pthreads/OpenMP 的关键差异：没有中心化共享 waiting 信息。
- [ ] 能说明空进程应该向其他进程发送 work request。
- [ ] 能说出 dynamic MPI `Terminated` 流程。
- [ ] 能说明有可 split work 时执行 `Fulfill_request` 并返回 false。
- [ ] 能说明无可 split work 时执行 `Send_rejects`。
- [ ] 能说明 stack 非空时继续工作。
- [ ] 能说明 stack 空时宣布 out-of-work。
- [ ] 能说明如果 no work left 就退出，否则 request work。
- [ ] 能说明收到 work 后要 receive work 并返回 false。
- [ ] 能解释 `MPI_Pack` 的作用：把数据打包到连续内存。
- [ ] 能解释 `Split_stack` 为什么要 pack new stack。
- [ ] 能说明 distributed termination detection 为什么 nontrivial。
- [ ] 能说明简单 `oow` 副本算法为什么会出错：消息延迟/乱序导致局部状态不一致。
- [ ] 能解释 PPT 中错误案例的核心：process 0 漏看从 process 1 转移来的 work。
- [ ] 能完整说出 energy conservation 终止检测算法。
- [ ] 能说明初始每个进程有 `1` unit energy。
- [ ] 能说明没工作时把 energy 发给 process 0。
- [ ] 能说明分 work 时 energy 对半分。
- [ ] 能说明 process 0 收到 `comm_sz` units energy 时终止。
- [ ] 能记住性能结论：小型 shared-memory systems 上 Pthreads 优于 MPI。
- [ ] 能记住性能结论：大问题上 MPI 更 scalable，可能给出更好性能。

---

## 十五、API 选择与本讲结论

- [ ] 能说明 reduced MPI N-body 中 ring pass 更容易实现且更可能 scalable。
- [ ] 能说明一个计算量更少的算法，如果通信模式复杂，未必容易并行。
- [ ] 能说明好的并行算法常常需要重新组织通信。
- [ ] 能说明 distributed memory 中 termination detection 是 nontrivial problem。
- [ ] 能说明 API 选择要看 shared-memory 还是 distributed-memory。
- [ ] 能说明 API 选择要看 memory requirements。
- [ ] 能说明 API 选择要看 processes/threads 之间的 communication amount。
- [ ] 能说明内存需求大或 distributed memory 版本 cache-friendly 时，MPI/distributed memory 可能更快。
- [ ] 能说明通信很多时 shared memory 可能更快。
- [ ] 能说明已有串行程序可通过 directives 改造时，OpenMP 通常是 clear choice。
- [ ] 能说明需要复杂线程同步时，Pthreads 更容易使用。
- [ ] 能把 N-body 与 TSP 两个案例统一理解为：并行程序开发的难点在依赖、同步、通信、负载均衡和终止检测。

---

## 十六、考前重点默写题

- [ ] 默写 N-body basic solver 串行伪代码。
- [ ] 默写 N-body reduced solver 的 `k > q` 更新逻辑。
- [ ] 解释 reduced solver 并行化为什么有 race condition。
- [ ] 比较 `critical`、per-particle lock、two-phase local forces 三种方案。
- [ ] 解释 block partition 与 cyclic partition 在 reduced solver 中的负载差异。
- [ ] 默写 MPI basic solver 中 `Allgather local positions into global pos array` 的位置。
- [ ] 解释 MPI reduced solver ring pass。
- [ ] 默写递归 DFS 求 TSP 的逻辑。
- [ ] 解释 `NO_CITY` marker。
- [ ] 解释为什么 second iterative TSP 更易并行但串行更慢。
- [ ] 写出 best tour 的 lock + test again 模式。
- [ ] 解释 Pthreads dynamic tree search 的 split 条件。
- [ ] 解释为什么 dynamic tree search 不能简单用 `Empty(stack)` 判断终止。
- [ ] 解释 OpenMP emulated condition wait 为什么是 busy-waiting。
- [ ] 比较 `MPI_Scatter` 与 `MPI_Scatterv`。
- [ ] 比较 `MPI_Scatterv` 与 `MPI_Gatherv`。
- [ ] 比较四种 MPI send mode。
- [ ] 写出 `MPI_Iprobe` 的使用场景。
- [ ] 解释 MPI dynamic partitioning 中为什么要主动 request work。
- [ ] 解释 `MPI_Pack` 在 `Split_stack` 中的作用。
- [ ] 解释 `oow` 终止检测算法为何错误。
- [ ] 解释 energy conservation termination detection。
- [ ] 根据内存需求、通信量、同步复杂度选择 OpenMP/Pthreads/MPI。

---

## 十七、逐页核对

- [ ] 第 1 页：标题，并行程序开发；任课教师王桢。
- [ ] 第 2 页：参考资料：Pacheco《并行程序设计导论》第 6 章 Parallel Program Development。
- [ ] 第 3 页：Roadmap：非平凡问题、N-body、TSP、Foster 方法、无串行类比算法。
- [ ] 第 4 页：Two N-Body Solvers。
- [ ] 第 5 页：N-body problem 与 N-body solver 定义。
- [ ] 第 6 页：N-body solver 输入输出：mass、初始 position/velocity 到未来 position/velocity。
- [ ] 第 7 页：模拟行星运动依赖牛顿第二定律和万有引力定律。
- [ ] 第 8 页：粒子 `q` 受 `k` 的力：质量、位置、距离、引力常数。
- [ ] 第 9 页：粒子 `q` 受到的总力是所有 `k != q` 的力之和。
- [ ] 第 10 页：由牛顿第二定律得到加速度与 `S_q''(t)`。
- [ ] 第 11 页：Basic solver 串行整体伪代码：每个 timestep 先求力再更新位置速度。
- [ ] 第 12 页：求力代码：`x_diff/y_diff/dist/dist_cubed` 与 `forces[q]` 累加。
- [ ] 第 13 页：牛顿第三定律：作用力与反作用力大小相等方向相反。
- [ ] 第 14 页：`f_qk` 与 `f_kq=-f_qk` 的矩阵反对称结构。
- [ ] 第 15 页：Reduced algorithm：只算 `k > q`，同时更新 `forces[q]` 和 `forces[k]`。
- [ ] 第 16 页：用切线近似函数，为 Euler 方法铺垫。
- [ ] 第 17 页：Euler's Method：逐步沿切线近似更新。
- [ ] 第 18 页：N-body 并行化：应用 Foster 方法，初始产生大量任务。
- [ ] 第 19 页：Basic solver 中任务间通信关系。
- [ ] 第 20 页：Basic solver agglomerated tasks 的通信。
- [ ] 第 21 页：Reduced solver agglomerated tasks 的通信，`q < r`。
- [ ] 第 22 页：Reduced algorithm 中计算粒子 `q` 总力的代码。
- [ ] 第 23 页：串行伪代码中的两个内部粒子循环原则上可映射到 cores。
- [ ] 第 24 页：OpenMP 并行化 basic solver。
- [ ] 第 25 页：第一版 `parallel for` 尝试，检查 loop-carried dependence 和 race。
- [ ] 第 26 页：第一个求力循环无 race：只写 `forces[q]`，只读 `pos/masses`。
- [ ] 第 27 页：第二个更新循环无 race：单线程访问对应粒子的 `pos/vel/mass/force`。
- [ ] 第 28 页：避免 repeated fork/join；外层 `parallel` 后输出会被所有线程执行。
- [ ] 第 29 页：用 OpenMP `single` 限制只有一个线程输出。
- [ ] 第 30 页：OpenMP 并行化 reduced solver。
- [ ] 第 31 页：`forces` 初始化可并行，因为迭代无依赖。
- [ ] 第 32 页：Reduced version 的 `forces[3]` 可能被多线程同时更新导致 race。
- [ ] 第 33 页：第一种方案：`critical`，正确但访问 `forces` 被串行化。
- [ ] 第 34 页：第二种方案：每粒子一个 lock，但性能不如串行。
- [ ] 第 35 页：第三种方案：两阶段计算，线程先写自己的 local forces，再汇总。
- [ ] 第 36 页：Revised algorithm phase I：线程计算并写入 `loc_forces[my_rank]`。
- [ ] 第 37 页：Revised algorithm phase II：负责粒子 `q` 的线程汇总各线程贡献。
- [ ] 第 38 页：6 粒子、3 线程、block partition 的 reduced force 矩阵例子。
- [ ] 第 39 页：block partition 下 first phase 负载不均。
- [ ] 第 40 页：6 粒子、3 线程、cyclic partition 例子。
- [ ] 第 41 页：cyclic partition 下 first phase 负载更均衡。
- [ ] 第 42 页：Pthreads 并行化 solvers。
- [ ] 第 43 页：Pthreads：局部变量默认 private，共享变量通常 global，数据结构与 OpenMP 相同。
- [ ] 第 44 页：Pthreads 与 OpenMP 差异：必须显式确定每个线程的循环变量范围。
- [ ] 第 45 页：Pthreads 需要显式 barrier；OpenMP parallel for 末尾有 implied barrier。
- [ ] 第 46 页：MPI 并行化 solvers。
- [ ] 第 47 页：MPI basic solver 的数据结构：全局 masses、pos、`loc_pos` 指针。
- [ ] 第 48 页：MPI basic solver 伪代码：local force/update 后 Allgather positions。
- [ ] 第 49 页：输出伪代码：velocities gather 到 process 0，再由 0 输出。
- [ ] 第 50 页：Reduced solver 的 MPI 通信实现复杂，粗糙实现可能很慢。
- [ ] 第 51 页：Ring of processes：通过环形传递使每进程访问全部 positions。
- [ ] 第 52 页：4 进程 8 粒子 cyclic partition 的 ring pass positions。
- [ ] 第 53 页：Ring pass 中计算本地粒子与收到粒子的相互作用，并更新本地/收到 forces。
- [ ] 第 54 页：MPI reduced solver 伪代码：source/dest、tmp_pos/tmp_forces、phase 循环。
- [ ] 第 55 页：2 进程 4 粒子 cyclic partition 的 ring force 计算，最终 vector sum。
- [ ] 第 56 页：MPI N-body 性能：reduced solver 优于 basic solver。
- [ ] 第 57 页：OpenMP 与 MPI N-body 性能：basic OpenMP 快于 basic MPI；reduced 近似。
- [ ] 第 58 页：Tree search。
- [ ] 第 59 页：TSP 是 NP-complete；没有通用优于穷举的已知解法。
- [ ] 第 60 页：Four-city TSP 示例。
- [ ] 第 61 页：Four-city TSP 的 search tree。
- [ ] 第 62 页：递归 DFS 求解 TSP 伪代码。
- [ ] 第 63 页：第一种非递归 DFS：stack + `NO_CITY` marker。
- [ ] 第 64 页：第二种非递归 DFS：stack 存 tour 拷贝，易并行但复制开销大。
- [ ] 第 65 页：用 pre-processor macro 替代函数访问 `tour->cities[i]`。
- [ ] 第 66 页：三种串行 tree search 运行时间；第一迭代快，第二迭代易并行。
- [ ] 第 67 页：完成 tour 后检查是否优于当前 best tour；只读 best cost 可不加锁。
- [ ] 第 68 页：读取 best cost 时可能看到旧值或新值，强制读新值不划算。
- [ ] 第 69 页：更新 best tour 前必须 lock，并在 lock 后 test again。
- [ ] 第 70 页：Scenario 1：local 27 和 22 都优于 30，最终更新到 22。
- [ ] 第 71 页：Scenario 2：local 29 初看优于 30，但加锁后二次检查不优于 27，不更新。
- [ ] 第 72 页：Pthreads 并行化 tree search。
- [ ] 第 73 页：Pthreads 静态划分：BFS 生成 partial tours，分给线程，各自 iterative search。
- [ ] 第 74 页：Pthreads static TSP 伪代码。
- [ ] 第 75 页：Pthreads 动态划分：空闲线程等待，忙线程 split stack 供给工作。
- [ ] 第 76 页：split 前检查 stack 数、waiting 线程、`new_stack`；终止需要 Terminated 函数。
- [ ] 第 77 页：Pthreads Terminated 函数第 1 页：能 split、非空、最后线程分支。
- [ ] 第 78 页：Pthreads Terminated 函数第 2 页：condition wait，被唤醒后拿工作或退出。
- [ ] 第 79 页：Grouping termination variables。
- [ ] 第 80 页：Pthreads tree search 性能表，含 split 次数。
- [ ] 第 81 页：OpenMP 并行化 tree search。
- [ ] 第 82 页：OpenMP static/dynamic tree search 与 Pthreads 问题相同，有少量改动。
- [ ] 第 83 页：OpenMP emulated condition wait，使用 busy-waiting。
- [ ] 第 84 页：OpenMP 与 Pthreads tree search 性能大体可比。
- [ ] 第 85 页：MPI 静态划分实现 tree search。
- [ ] 第 86 页：MPI static：0 号读 adjacency matrix 并广播；树划分；best tour；0 号输出。
- [ ] 第 87 页：`MPI_Scatter` 不适用，使用 `MPI_Scatterv` 发送不同数量对象。
- [ ] 第 88 页：`MPI_Gatherv` 收集不同数量对象。
- [ ] 第 89 页：发现新 best tour 时发送给其他进程；不能用 blocking `MPI_Bcast`。
- [ ] 第 90 页：简单方式：`MPI_Send` + `NEW_COST_TAG`；不能用阻塞 `MPI_Recv` 等消息。
- [ ] 第 91 页：`MPI_Iprobe` 检查消息是否可用，不实际接收。
- [ ] 第 92 页：`MPI_Iprobe` 循环接收新 best cost 的代码。
- [ ] 第 93 页：MPI 四种 send mode：standard、synchronous、ready、buffered。
- [ ] 第 94 页：`MPI_Send` 行为由实现决定；`MPI_Ssend` 阻塞到 matching receive posted。
- [ ] 第 95 页：`MPI_Rsend` 要求 receive 已 posted；`MPI_Bsend` 需要用户提供 buffer。
- [ ] 第 96 页：打印 best tour：各进程存 local best，`MPI_Allreduce` 找全局 best，再发给 0。
- [ ] 第 97 页：MPI 动态划分实现 tree search。
- [ ] 第 98 页：MPI 动态划分没有中心 waiting 信息；空进程应向其他进程请求工作。
- [ ] 第 99 页：MPI dynamic Terminated 流程图。
- [ ] 第 100 页：Terminated 函数第 1 页：能 split、send rejects、空 stack、out-of-work、no work left。
- [ ] 第 101 页：Terminated 函数第 2 页：发送 work request，检查并接收 work。
- [ ] 第 102 页：`MPI_Pack` 与 `Split_stack`：把 new stack 打包到连续内存再发送。
- [ ] 第 103 页：分布式终止检测；共享内存算法搬到 MPI 会出错；`oow` 副本思路。
- [ ] 第 104 页：`oow` 错误案例：消息顺序导致 process 0 漏看 work transfer。
- [ ] 第 105 页：简单能量守恒终止检测算法。
- [ ] 第 106 页：MPI 与 Pthreads tree search 性能：小共享内存 Pthreads 好，大问题 MPI 更可扩展。
- [ ] 第 107 页：结论：reduced MPI N-body 中 ring pass 更易实现且可能更 scalable；分布式终止难。
- [ ] 第 108 页：API 选择看 shared/distributed memory、内存需求、通信量。
- [ ] 第 109 页：大内存或缓存友好时 distributed memory 可能更快；通信多时 shared memory 可能更快。
- [ ] 第 110 页：OpenMP 适合已有串行程序插 directives；复杂同步时 Pthreads 更容易。
