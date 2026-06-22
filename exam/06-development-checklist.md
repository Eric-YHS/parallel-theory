# 06-Development 期末复习清单

> 对应 `06-Development.pdf`：Parallel Program Development / 并行程序开发。
>
> 用法：逐项自测。能不用看笔记说出“为什么”和“怎么做”，才算掌握。

## A. N-body 基础

- [ ] 能说明 N-body problem 的输入和输出：mass、初始 position、初始 velocity，输出未来 position 和 velocity。
- [ ] 能写出粒子 `q` 受 `k` 的力：
  - [ ] 知道 `S_q(t)`、`S_k(t)`、`m_q`、`m_k`、`G` 的含义。
  - [ ] 知道分母是距离三次方，负号表示方向。
- [ ] 能写出粒子 `q` 的总力是所有 `k != q` 的力之和。
- [ ] 能由 `F=ma` 得到 `a_q(t)=S_q''(t)=F_q(t)/m_q`。
- [ ] 能说明 Euler's Method 的思想：用当前值和导数近似下一步。
- [ ] 能写出位置和速度更新代码：`pos += dt*vel`，`vel += dt/mass*force`。

## B. Basic solver 与 reduced solver

- [ ] 能写出 basic solver 的串行伪代码：每个 timestep 输出、求力、更新位置速度。
- [ ] 能写出 basic solver 的求力双重循环。
- [ ] 能解释 `x_diff`、`y_diff`、`dist`、`dist_cubed` 的含义。
- [ ] 能说明 basic solver 为什么每对粒子作用会算两次。
- [ ] 能说出 Newton 第三定律：`f_kq=-f_qk`。
- [ ] 能写出 reduced algorithm：只遍历 `k > q`，同时更新 `forces[q]` 和 `forces[k]`。
- [ ] 能比较 basic 与 reduced：
  - [ ] reduced 计算量更少。
  - [ ] reduced 并行同步更复杂。

## C. OpenMP 并行化 N-body

- [ ] 能说明 basic solver 中第一个求力循环为什么无 race condition。
- [ ] 能说明 basic solver 中第二个更新循环为什么无 race condition。
- [ ] 能解释为什么要把 `parallel` 放在外层，避免 repeated forking and joining。
- [ ] 能解释外层 `parallel` 后为什么输出会被所有线程执行。
- [ ] 能说明 `#pragma omp single` 的作用。
- [ ] 能解释 reduced solver 的 race condition 来自哪里。
- [ ] 能说明 `critical` 方案正确但会串行化 `forces` 访问。
- [ ] 能说明每粒子一个 lock 为什么粒度更细但性能仍可能差。
- [ ] 能完整说出两阶段 reduced OpenMP 算法：
  - [ ] Phase I：每线程写自己的 `loc_forces[my_rank]`。
  - [ ] Phase II：每个粒子由一个线程汇总所有线程贡献。
- [ ] 能解释为什么两阶段方法可以避免 race。
- [ ] 能解释 block partition 在 reduced first phase 中为什么可能负载不均。
- [ ] 能解释 cyclic partition 为什么更均衡。

## D. Pthreads 并行化 N-body

- [ ] 知道 Pthreads local variables 默认 private。
- [ ] 知道 Pthreads shared variables 通常是 global。
- [ ] 能说出 Pthreads 与 OpenMP 在循环并行化上的差异：Pthreads 要手动算每个线程的循环范围。
- [ ] 能说出 barrier 差异：OpenMP `parallel for` 末尾有 implied barrier，Pthreads 需要显式 barrier。
- [ ] 知道 PPT 提到有些系统不实现 Pthreads 标准中的 barrier。

## E. MPI 并行化 N-body

- [ ] 能说出 MPI basic solver 的数据结构选择：
  - [ ] 每进程存完整 `masses`。
  - [ ] 使用一个 `n` 元素 `pos` 数组。
  - [ ] `loc_pos` 指向本进程负责的 `pos` block。
- [ ] 能写出 MPI basic solver 流程：local force、local update、`Allgather` positions。
- [ ] 能解释为什么每步后要 `Allgather local positions into global pos array`。
- [ ] 能解释输出时为什么要 gather velocities 到 process 0。
- [ ] 能说出 reduced solver 的直接 MPI 通信为什么复杂且可能慢。
- [ ] 能解释 ring pass：source、dest、tmp_pos、tmp_forces、phase 循环。
- [ ] 能说明 ring pass 中每个进程如何计算自己粒子与收到粒子之间的力。
- [ ] 能记住性能结论：
  - [ ] MPI 中 reduced solver 比 basic solver 快。
  - [ ] basic OpenMP 比 basic MPI 快。
  - [ ] reduced solver 中 OpenMP 约等于 MPI。

## F. TSP 与串行 tree search

- [ ] 能说明 TSP 是 NP-complete。
- [ ] 能说明 PPT 观点：没有已知解法在所有情况下都优于 exhaustive search。
- [ ] 能解释 search tree 与 DFS 的关系。
- [ ] 能写出递归 DFS 的核心逻辑：
  - [ ] 完整 tour：检查并更新 best tour。
  - [ ] 未完整：遍历 neighboring city，Feasible 则 Add、递归、Remove。
- [ ] 能解释 `Feasible(tour, city)` 的两个含义：未访问、可能导向更优解。
- [ ] 能解释第一种非递归 DFS 中 `NO_CITY` marker 的作用。
- [ ] 能解释第二种非递归 DFS 为什么更容易并行。
- [ ] 能记住三种串行实现结论：
  - [ ] First iterative 更快，因为少了 repeated function calls。
  - [ ] Second iterative 更慢，因为反复复制 tour data structure。
  - [ ] Second iterative 易并行。
- [ ] 能说明 pre-processor macro 替代小函数的目的：减少函数调用开销。

## G. Best tour 同步

- [ ] 能说明为什么 `Best_tour` 只读 global best cost 时可不加锁。
- [ ] 能说明读 best cost 时可能读到旧值或新值。
- [ ] 能解释为什么不强制每次读到新值：同步代价不值得。
- [ ] 能写出 lock + test again 模式。
- [ ] 能解释 Scenario 1：27 和 22 竞争更新，最终 22 胜出。
- [ ] 能解释 Scenario 2：29 初看可更新，但锁后二次检查发现不优于 27，因此不更新。

## H. Pthreads tree search

- [ ] 能说明静态 Pthreads tree search 的思路：单线程 BFS 生成 partial tours，再分给线程。
- [ ] 能列出静态版本相对串行第二迭代解法的四个差异：
  - [ ] `my_stack` 代替 `stack`。
  - [ ] stack 初始化。
  - [ ] `Best_tour`。
  - [ ] `Update_best_tour`。
- [ ] 能说明动态 Pthreads tree search 的思想：空闲线程等待，忙线程 split stack。
- [ ] 知道实现使用 `pthread_cond_wait/signal/broadcast`。
- [ ] 能列出 split 前三个检查：
  - [ ] stack 至少两个 tours。
  - [ ] 有线程 waiting。
  - [ ] `new_stack == NULL`。
- [ ] 能解释为什么不能用 `Empty(stack)` 判断动态搜索终止。
- [ ] 能说出 `Terminated` 函数四类情况：
  - [ ] 能 split 并唤醒等待线程。
  - [ ] stack 非空，继续工作。
  - [ ] stack 空且自己是最后运行线程，广播终止。
  - [ ] stack 空但其他线程可能工作，进入 condition wait。
- [ ] 能解释 grouping termination variables 的意义。

## I. OpenMP tree search

- [ ] 知道 OpenMP tree search 的 static/dynamic 问题与 Pthreads 基本相同。
- [ ] 能写出 OpenMP emulated condition wait 的核心：释放锁、busy wait、再加锁。
- [ ] 能说明该方法是 busy-waiting，会浪费 CPU。
- [ ] 能记住性能结论：OpenMP implementation 大体 comparable to Pthreads implementation。

## J. MPI static tree search

- [ ] 能说出 MPI static TSP 的流程：
  - [ ] process 0 读 adjacency matrix。
  - [ ] broadcast 给所有进程。
  - [ ] partition tree。
  - [ ] 检查和更新 best tour。
  - [ ] 搜索结束后 process 0 获得 best tour 输出。
- [ ] 能解释为什么不能用 `MPI_Scatter` 分 partial tours。
- [ ] 能说明 `MPI_Scatterv` 可以给不同进程发送不同数量对象。
- [ ] 能说明 `MPI_Gatherv` 可以从不同进程收集不同数量对象。
- [ ] 能解释维护 best tour 时为什么不能用 blocking collective `MPI_Bcast`。
- [ ] 能解释为什么不能直接阻塞 `MPI_Recv` 等新 best cost。
- [ ] 能说明 `MPI_Send + NEW_COST_TAG + MPI_Iprobe` 的组合。
- [ ] 能写出 `MPI_Iprobe` 的作用：只检查，不接收。

## K. MPI send modes

- [ ] 能列出四种 send mode：
  - [ ] Standard：`MPI_Send`。
  - [ ] Synchronous：`MPI_Ssend`。
  - [ ] Ready：`MPI_Rsend`。
  - [ ] Buffered：`MPI_Bsend`。
- [ ] 能说明 `MPI_Send` 是否阻塞到 receive posted 由 MPI 实现决定。
- [ ] 能说明 `MPI_Ssend` 会阻塞到 matching receive posted。
- [ ] 能说明 `MPI_Rsend` 要求 send 开始前 matching receive 已 posted，否则错误。
- [ ] 能说明 `MPI_Bsend` 的临时 buffer 由用户程序提供。
- [ ] 能说明打印 best tour 的做法：local best、`MPI_Allreduce`、global best 所在进程发给 process 0。

## L. MPI dynamic tree search 与终止检测

- [ ] 能说明 MPI dynamic 与 Pthreads/OpenMP 的关键差异：没有中心化共享 waiting 信息。
- [ ] 能说明空进程应该向其他进程发送 work request。
- [ ] 能说出 dynamic MPI Terminated 流程：
  - [ ] 有可 split work：`Fulfill_request`，返回 false。
  - [ ] 无可 split work：`Send_rejects`。
  - [ ] stack 非空：继续工作。
  - [ ] stack 空：宣布 out-of-work。
  - [ ] no work left：退出。
  - [ ] 否则 request work，检查并接收 work。
- [ ] 能解释 `MPI_Pack` 的作用：把数据打包到连续内存。
- [ ] 能解释 `Split_stack` 为什么要 pack new stack。
- [ ] 能说明简单 `oow` 副本算法为什么会出错：消息延迟/乱序导致局部状态不一致。
- [ ] 能解释 PPT 中错误案例的核心：process 0 漏看从 process 1 转移来的 work。
- [ ] 能完整说出 energy conservation 终止检测算法：
  - [ ] 初始每进程 1 unit energy。
  - [ ] 没工作时把 energy 发给 process 0。
  - [ ] 分 work 时 energy 对半分。
  - [ ] process 0 收到 `comm_sz` energy 时终止。
- [ ] 能记住性能结论：小型共享内存 Pthreads 优于 MPI；大问题 MPI 更 scalable。

## M. 最终 API 选择原则

- [ ] 能说明 reduced MPI N-body 中 ring pass 更容易实现且更可能 scalable。
- [ ] 能说明 distributed memory 中的 termination detection 是 nontrivial。
- [ ] 能根据内存需求和通信量选择 API：
  - [ ] 内存需求大或 distributed memory 版本 cache-friendly：MPI/distributed memory 可能更快。
  - [ ] 通信很多：shared memory 可能更快。
- [ ] 能在 OpenMP 与 Pthreads 中选择：
  - [ ] 串行程序可通过 directives 改造：OpenMP。
  - [ ] 需要复杂线程同步：Pthreads。

## N. 考前重点默写题

1. 默写 N-body basic solver 串行伪代码。
2. 默写 N-body reduced solver 的 `k > q` 更新逻辑。
3. 解释 reduced solver 并行化为什么有 race condition。
4. 比较 `critical`、per-particle lock、two-phase local forces 三种方案。
5. 解释 block partition 与 cyclic partition 在 reduced solver 中的负载差异。
6. 默写 MPI basic solver 中 `Allgather local positions into global pos array` 的位置。
7. 解释 MPI reduced solver ring pass。
8. 默写递归 DFS 求 TSP 的逻辑。
9. 解释 `NO_CITY` marker。
10. 解释为什么 second iterative TSP 更易并行但串行更慢。
11. 写出 best tour 的 lock + test again 模式。
12. 解释 Pthreads dynamic tree search 的 split 条件。
13. 解释为什么 dynamic tree search 不能简单用 `Empty(stack)` 判断终止。
14. 解释 OpenMP emulated condition wait 为什么是 busy-waiting。
15. 比较 `MPI_Scatter` 与 `MPI_Scatterv`。
16. 比较四种 MPI send mode。
17. 写出 `MPI_Iprobe` 的使用场景。
18. 解释 MPI dynamic partitioning 中为什么要主动 request work。
19. 解释 `oow` 终止检测算法为何错误。
20. 解释 energy conservation termination detection。
21. 根据内存需求、通信量、同步复杂度选择 OpenMP/Pthreads/MPI。
