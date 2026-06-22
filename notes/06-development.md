# 06-Development：并行程序开发

> 来源：`06-Development.pdf`，并行程序设计与算法，任课教师王桢。对应教材 Peter S. Pacheco《并行程序设计导论》第 6 章 Parallel Program Development。
>
> 本笔记严格按 PPT 覆盖，不额外扩展教材之外的大段内容。页码采用 PPT 原页码。

## 1. PPT 定位

本讲主题是 **Parallel Program Development / 并行程序开发**。PPT 不只是介绍某个 API，而是通过两个非平凡问题说明“如何把一个算法变成并行程序”：

1. **N-body problem**：从物理公式、串行伪代码出发，比较 basic solver 与 reduced solver，再分别用 OpenMP、Pthreads、MPI 并行化。
2. **Tree search / TSP**：从旅行商问题的串行 DFS 搜索出发，讨论共享内存和分布式内存下的静态/动态树划分、最优解维护、工作窃取/工作请求、终止检测。
3. **Foster 方法思想**：PPT 多次体现 partitioning、communication、agglomeration、mapping 的思路；尤其强调初始任务要多，再合并成适合线程/进程执行的粒度。
4. **API 选择原则**：最后比较 OpenMP、Pthreads、MPI 的适用条件：共享内存/分布式内存、内存需求、通信量、同步复杂度。

## 2. Roadmap 与总体结构

PPT 的路线图：

- Solving non-trivial problems：处理非玩具问题。
- The n-body problem：N 体问题。
- The traveling salesman problem：旅行商问题 TSP。
- Applying Foster's methodology：应用 Foster 并行设计方法。
- Starting from scratch on algorithms that have no serial analog：面对没有直接串行对应物的算法时，从头设计并行算法。

本讲可以按两条主线复习：

```text
主线 A：N-body solver
物理模型 -> 串行算法 -> basic / reduced 两种求力算法 -> OpenMP -> Pthreads -> MPI -> 性能比较

主线 B：TSP tree search
TSP 搜索树 -> 递归 DFS -> 非递归 DFS -> best tour 同步 -> Pthreads/OpenMP/MPI 静态与动态划分 -> 终止检测 -> 性能比较
```

---

# Part A. Two N-Body Solvers

## 3. N-body problem 的定义

**N-body problem**：给定一组相互作用的粒子，在一段时间内求出每个粒子的 **position** 和 **velocity**。

**N-body solver**：通过模拟粒子行为来求解 N-body problem 的程序。

输入与输出关系：

```text
输入：mass, position(time 0), velocity(time 0)
经过：N-body solver
输出：position(time x), velocity(time x)
```

在 PPT 的例子中，模拟行星运动需要使用：

- Newton's second law of motion：牛顿第二定律。
- Newton's law of universal gravitation：万有引力定律。

## 4. 粒子 q 受到粒子 k 的力

设：

- `S_q(t)`：粒子 `q` 在时间 `t` 的位置。
- `S_k(t)`：粒子 `k` 在时间 `t` 的位置。
- `m_q, m_k`：两个粒子的质量。
- `|S_q(t)-S_k(t)|`：两个粒子的距离。
- `G`：gravitational constant，万有引力常数。

PPT 中给出粒子 `k` 对粒子 `q` 的力：

```math
f_{qk}(t)
= -\frac{Gm_qm_k}{|S_q(t)-S_k(t)|^3}\,[S_q(t)-S_k(t)]
```

理解要点：

- 分母是距离的三次方，因为方向向量本身包含一次距离，整体对应万有引力大小的 `1/r^2` 规律。
- 负号表示力的方向指向对方粒子。
- 代码实现中通常先算 `x_diff = pos[q][X] - pos[k][X]`、`y_diff = pos[q][Y] - pos[k][Y]`，再用 `dist_cubed = dist*dist*dist`。

## 5. 粒子 q 受到的总力

粒子 `q` 受到其他所有粒子的力之和为：

```math
F_q(t)=\sum_{k=0,k\ne q}^{n-1} f_{qk}(t)
= -Gm_q\sum_{k=0,k\ne q}^{n-1}
\frac{m_k}{|S_q(t)-S_k(t)|^3}\,[S_q(t)-S_k(t)]
```

这对应串行算法中的双重循环：

```text
for each particle q
    for each particle k != q
        compute force from k to q
        accumulate into forces[q]
```

复杂度要点：

- basic solver 对每个 `q` 都遍历所有 `k != q`。
- 每个时间步求力的计算量是 `O(n^2)`。
- `f_qk` 和 `f_kq` 在 basic solver 中会被重复计算两次。

## 6. 加速度与 Euler 方法

根据牛顿第二定律：

```math
F_q(t)=m_q a_q(t)=m_q S_q''(t)
```

因此：

```math
a_q(t)=S_q''(t)=\frac{F_q(t)}{m_q}
```

代入总力公式得到：

```math
S_q''(t)
= -G\sum_{j=0,j\ne q}^{n-1}
\frac{m_j}{|S_q(t)-S_j(t)|^3}\,[S_q(t)-S_j(t)]
```

PPT 用切线近似函数，引出 Euler's Method：

```math
g(t_0+\Delta t) \approx g(t_0)+g'(t_0)\Delta t
```

在 N-body 程序中，对应更新：

```text
pos[q][X] += delta_t * vel[q][X]
pos[q][Y] += delta_t * vel[q][Y]
vel[q][X] += delta_t / masses[q] * forces[q][X]
vel[q][Y] += delta_t / masses[q] * forces[q][Y]
```

## 7. Basic N-body solver 的串行伪代码

PPT 的串行整体结构：

```text
Get input data;
for each timestep {
    if (timestep output)
        Print positions and velocities of particles;

    for each particle q
        Compute total force on q;

    for each particle q
        Compute position and velocity of q;
}
Print positions and velocities of particles;
```

其中求力部分可以写成：

```text
for each particle q {
    forces[q][X] = forces[q][Y] = 0;
    for each particle k != q {
        x_diff = pos[q][X] - pos[k][X];
        y_diff = pos[q][Y] - pos[k][Y];
        dist = sqrt(x_diff*x_diff + y_diff*y_diff);
        dist_cubed = dist*dist*dist;
        forces[q][X] -= G*masses[q]*masses[k]/dist_cubed * x_diff;
        forces[q][Y] -= G*masses[q]*masses[k]/dist_cubed * y_diff;
    }
}
```

注意：PPT 中强调 `x_diff`、`y_diff`、`dist`、`dist_cubed` 与公式中的距离、方向向量的对应关系。

## 8. Newton 第三定律与 reduced algorithm

牛顿第三定律：

```math
f_{kq} = -f_{qk}
```

含义：粒子 `q` 受到 `k` 的力，与粒子 `k` 受到 `q` 的力大小相等、方向相反。

因此可以只计算上三角 `k > q` 的粒子对：

```text
for each particle q
    forces[q] = 0;

for each particle q {
    for each particle k > q {
        compute force_qk;
        forces[q] += force_qk;
        forces[k] -= force_qk;
    }
}
```

reduced algorithm 的关键收益：

- 每对粒子只计算一次相互作用，而不是计算 `q -> k` 和 `k -> q` 两次。
- 理论上减少约一半的求力计算。

reduced algorithm 的关键风险：

- 一个循环迭代会同时更新 `forces[q]` 和 `forces[k]`。
- 并行化时，不同线程可能同时写同一个 `forces` 元素，容易产生 race condition。

---

# Part B. Parallelizing the N-Body Solvers

## 9. 用 Foster 方法思考 N-body 并行化

PPT 的初始想法：

- Initially, we want a lot of tasks。
- 将每个时间步内的位置、速度、总力计算都作为任务。
- 再通过 agglomeration 把任务合并，使每个线程/进程负责一批粒子。

### Basic solver 的任务通信

Basic solver 中：

- 计算 `F_q(t)` 需要读取所有粒子的当前位置 `S_k(t)`。
- 更新 `S_q(t+Δt)` 和 `V_q(t+Δt)` 依赖 `S_q(t)`、`V_q(t)`、`F_q(t)`。
- 下一时间步的求力又依赖更新后的全部位置。

agglomerated task 通常绑定一个粒子或一组粒子的：

```text
S_q, V_q, F_q
```

任务间通信主要是交换/读取位置 `S`。

### Reduced solver 的任务通信

Reduced solver 中，由于 `q < r` 的粒子对只算一次：

- 负责 `q` 的任务需要拿到 `S_r(t)` 来计算 `f_qr(t)`。
- 算出后既影响 `F_q`，也影响 `F_r`。
- 所以通信和同步比 basic solver 更复杂。

## 10. OpenMP 并行化 basic solver

第一版想法是在两个内部 `for` 循环前加：

```c
#pragma omp parallel for
```

需要检查 loop-carried dependences 和 race conditions。

### 第一个循环：求总力

```text
#pragma omp parallel for
for each particle q
    Compute total force on q;
```

PPT 结论：没有 race condition。

原因：

- 每个 `q` 只由一个线程负责。
- 每个线程只写自己的 `forces[q]`。
- `pos` 和 `masses` 只是被读。

### 第二个循环：更新位置和速度

```text
#pragma omp parallel for
for each particle q
    Compute position and velocity of q;
```

PPT 结论：没有 race condition。

原因：

- 对任意粒子 `q`，只有一个线程访问并更新 `pos[q]`、`vel[q]`、`forces[q]`。
- 标量变量只读。

### 避免 repeated forking and joining

如果每个循环都单独 `parallel for`，会反复创建和回收线程。PPT 改成外层一个并行区：

```c
#pragma omp parallel
for each timestep {
    if (timestep output)
        Print positions and velocities of particles;

    #pragma omp for
    for each particle q
        Compute total force on q;

    #pragma omp for
    for each particle q
        Compute position and velocity of q;
}
```

这样同一组线程会用于两个循环和外层所有 timestep。

### `single` directive

外层并行区引入一个问题：每个线程都会执行输出语句。解决：

```c
#pragma omp single
Print positions and velocities of particles;
```

`single` 的含义：只有一个线程执行紧随其后的代码块。

## 11. OpenMP 并行化 reduced solver

### 初始化 forces 可以并行

```text
#pragma omp for
for each particle q
    forces[q] = 0.0;
```

PPT 结论：可以并行，因为各迭代之间无依赖。

### reduced solver 的 race condition

问题来自：

```text
forces[q] += force_qk;
forces[k] -= force_qk;
```

在 reduced version 中，一个线程可能更新不属于自己负责粒子的 `forces[k]`。例如两个线程同时更新 `forces[3]`，就会造成 race condition。

### 第一种解决：critical

```c
#pragma omp critical
{
    forces[q][X] += force_qk[X];
    forces[q][Y] += force_qk[Y];
    forces[k][X] -= force_qk[X];
    forces[k][Y] -= force_qk[Y];
}
```

缺点：访问 `forces` 数组事实上被串行化，性能很差。

### 第二种解决：每个粒子一个 lock

```c
omp_set_lock(locks[q]);
forces[q][X] += force_qk[X];
forces[q][Y] += force_qk[Y];
omp_unset_lock(locks[q]);

omp_set_lock(locks[k]);
forces[k][X] -= force_qk[X];
forces[k][Y] -= force_qk[Y];
omp_unset_lock(locks[k]);
```

思路：细化锁粒度，每个粒子一个锁。

PPT 结论：性能甚至不如串行代码。原因是锁操作太频繁，锁开销和竞争抵消了 reduced algorithm 的计算节省。

### 第三种解决：两阶段算法

PPT 给出的最终思路：把 force computation 分成两个 phase。

**Phase I**：每个线程计算粒子对相互作用，把结果存到自己的局部力数组 `loc_forces[my_rank]`。

```text
#pragma omp for
for each particle q {
    for each particle k > q {
        compute force_qk;
        loc_forces[my_rank][q] += force_qk;
        loc_forces[my_rank][k] -= force_qk;
    }
}
```

**Phase II**：负责粒子 `q` 的线程把所有线程对该粒子的贡献加起来。

```text
#pragma omp for
for q = 0 to n-1 {
    forces[q] = 0;
    for thread = 0 to thread_count-1
        forces[q] += loc_forces[thread][q];
}
```

核心思想：

- Phase I 中每个线程只写自己的 `loc_forces`，避免写冲突。
- Phase II 中每个粒子的最终累加只由一个线程负责，避免写冲突。
- 用空间换同步，避免大量 critical/lock。

### block partition 与 cyclic partition

PPT 用 `6` 个粒子、`3` 个线程说明：

- **block partition**：线程 0 负责连续粒子，线程 1 负责下一段，线程 2 负责最后一段。
- 对 reduced algorithm，若按 `q` 分配，较小的 `q` 有更多 `k > q` 需要计算，因此 block partition 会造成负载不均。
- **cyclic partition**：按轮转方式分配粒子给线程，更能平衡每个线程拿到的上三角计算量。

PPT 明确结论：cyclic partition 在 reduced algorithm 的 first phase 中负载更均衡。

## 12. Pthreads 并行化 N-body solver

PPT 强调 Pthreads 与 OpenMP 的差异：

- Pthreads 中，默认 local variables 是 private。
- shared variables 通常作为 global variables。
- Pthreads 版本的主要数据结构与 OpenMP 版本相同。
- Pthreads 的启动过程与 OpenMP 类似。

主要不同点：

1. **循环划分需要手动写**：OpenMP 的 `omp for` 自动分配循环迭代；Pthreads 必须显式计算每个线程负责哪些 `q`。
2. **barrier 需要显式加入**：OpenMP `parallel for` 结尾有 implied barrier；Pthreads 需要在可能产生竞态的内层循环后手动加 barrier。
3. **Pthreads 标准虽包含 barrier，但有些系统不实现**：复习时要知道这句是 PPT 明确提到的细节。

## 13. MPI 并行化 basic N-body solver

### 数据结构选择

PPT 对 MPI basic solver 给出以下选择：

- 每个进程保存完整的全局质量数组 `masses`。
- 每个进程只使用一个 `n` 元素位置数组 `pos`。
- 每个进程使用指针 `loc_pos` 指向自己在 `pos` 中负责的 block 起点。
- 例如：
  - process 0: `local_pos = pos`
  - process 1: `local_pos = pos + loc_n`
  - 依此类推。

### MPI basic solver 伪代码

```text
Get input data;
for each timestep {
    if (timestep output)
        Print positions and velocities of particles;

    for each local particle loc_q
        Compute total force on loc_q;

    for each local particle loc_q
        Compute position and velocity of loc_q;

    Allgather local positions into global pos array;
}
Print positions and velocities of particles;
```

输出伪代码：

```text
Gather velocities onto process 0;
if (my_rank == 0) {
    Print timestep;
    for each particle
        Print pos[particle] and vel[particle];
}
```

关键点：

- 每个进程计算自己负责的 local particles。
- 求下一时间步的力需要全体位置，因此每一步后要 `Allgather` local positions 到全局 `pos`。
- 输出时 velocities 需要 gather 到 0 号进程。

## 14. MPI 并行化 reduced N-body solver

PPT 首先指出：reduced solver 的直接 MPI 通信会很复杂；如果实现不小心，可能非常慢。

### ring of processes

PPT 使用 ring pass 算法：

- 进程构成一个环。
- 通过反复发送和接收数据，每个进程最终可以访问所有粒子的 positions。
- 对 `4` 个进程、`8` 个粒子、cyclic partition 的例子：
  - Phase 1：每个进程把自己负责粒子的 positions 发给低 rank 邻居，并接收高 rank 邻居负责粒子的 positions。
  - Phase 2：每个进程继续转发第一阶段收到的位置。

### ring pass 中的力计算

每个 phase 中，一个进程可以：

1. 计算自己负责粒子与收到的粒子 positions 之间的 inter-particle forces。
2. 一旦算出相互作用力，就把力加到本地 forces 数组，同时从收到的 forces 数组中减去该力。

### reduced MPI solver 伪代码

```text
source = (my_rank + 1) % comm_sz;
dest = (my_rank - 1 + comm_sz) % comm_sz;
Copy loc_pos into tmp_pos;
loc_forces = tmp_forces = 0;

Compute forces due to interactions among local particles;
for (phase = 1; phase < comm_sz; phase++) {
    Send current tmp_pos and tmp_forces to dest;
    Receive new tmp_pos and tmp_forces from source;

    owner = (my_rank + phase) % comm_sz;
    Compute forces due to interactions among my particles
        and owner's particles;
}

Send current tmp_pos and tmp_forces to dest;
Receive new tmp_pos and tmp_forces from source;
```

PPT 在 `2` 个进程、`4` 个粒子、cyclic partition 的例子中强调：最终 phase 需要 carry out a vector sum。

### MPI N-body 性能表

PPT 表 1：MPI n-body solvers 运行时间，单位秒。

| Processes | Basic | Reduced |
|---:|---:|---:|
| 1 | 17.30 | 8.68 |
| 2 | 8.65 | 4.45 |
| 4 | 4.35 | 2.30 |
| 8 | 2.20 | 1.26 |
| 16 | 1.13 | 0.78 |

PPT 结论：Reduced solver is better than basic solver。

PPT 表 2：OpenMP 与 MPI N-body solvers 运行时间，单位秒。

| Threads / Processes | OpenMP Basic | OpenMP Reduced | MPI Basic | MPI Reduced |
|---:|---:|---:|---:|---:|
| 1 | 15.13 | 8.77 | 17.30 | 8.68 |
| 2 | 7.62 | 4.42 | 8.65 | 4.45 |
| 4 | 3.85 | 2.26 | 4.35 | 2.30 |

PPT 结论：

- Basic OpenMP solver is faster than basic MPI solver。
- Reduced solver 中 OpenMP 约等于 MPI。

---

# Part C. Tree Search and TSP

## 15. Tree search problem 与 TSP

PPT 选择 TSP 作为树搜索例子。

**TSP / Traveling Salesperson Problem**：在给定城市和边成本的情况下，找到最小成本 tour。

PPT 明确强调：

- TSP 是 NP-complete problem。
- 没有已知算法能在所有情况下都比 exhaustive search 更好。
- 例子是 four-city TSP 与对应 search tree。

复习时要抓住：TSP 并行化不是简单循环并行，而是搜索树上的任务划分、剪枝、共享最优解和终止检测。

## 16. 递归 DFS 求解 TSP

PPT 的递归深度优先搜索逻辑：

```text
Depth_first_search(tour) {
    if (City_count(tour) == n) {
        if (Best_tour(tour))
            Update_best_tour(tour);
    } else {
        for each neighboring city {
            if (Feasible(tour, city)) {
                Add_city(tour, city);
                Depth_first_search(tour);
                Remove_last_city(tour);
            }
        }
    }
}
```

逐行意义：

- `City_count(tour) == n`：判断 partial tour 是否已经包含 `n` 个城市。
- `Best_tour(tour)`：判断完整 tour 是否比当前 best tour 成本更低。
- `Update_best_tour(tour)`：用当前 tour 替换全局 best tour。
- `Feasible(tour, city)`：判断 city 是否未访问，且是否可能导向更低成本 tour。
- `Remove_last_city(tour)`：递归返回后回溯，避免影响后续递归调用。

## 17. 非递归 DFS：第一种迭代解法

PPT 给出不使用递归的 depth-first TSP 解法，使用 stack 和 `NO_CITY` marker。

关键思想：

- `NO_CITY` 是标记，用来说明一个节点的所有 children 已经访问完。
- 在 push 一个节点的所有 children 之前，先 push `NO_CITY`。
- 当 pop 到 `NO_CITY` 时，说明该回溯了，需要 `Remove_last_city(curr_tour)`。

伪代码结构：

```text
for (city = n-1; city >= 1; city--)
    Push(stack, city);

while (!Empty(stack)) {
    city = Pop(stack);

    if (city == NO_CITY)
        Remove_last_city(curr_tour);
    else {
        Add_city(curr_tour, city);

        if (City_count(curr_tour) == n) {
            if (Best_tour(curr_tour))
                Update_best_tour(curr_tour);
            Remove_last_city(curr_tour);
        } else {
            Push(stack, NO_CITY);
            for (nbr = n-1; nbr >= 1; nbr--)
                if (Feasible(curr_tour, nbr))
                    Push(stack, nbr);
        }
    }
}
```

## 18. 非递归 DFS：第二种迭代解法

第二种非递归方法的 stack 存的是 tour 的拷贝。

```text
Push_copy(stack, tour);   // tour 只访问 hometown
while (!Empty(stack)) {
    curr_tour = Pop(stack);

    if (City_count(curr_tour) == n) {
        if (Best_tour(curr_tour))
            Update_best_tour(curr_tour);
    } else {
        for (nbr = n-1; nbr >= 1; nbr--)
            if (Feasible(curr_tour, nbr)) {
                Add_city(curr_tour, nbr);
                Push_copy(stack, curr_tour);
                Remove_last_city(curr_tour);
            }
    }
    Free_tour(curr_tour);
}
```

PPT 对三种串行实现的运行时间比较，单位秒：

| Recursive | First Iterative | Second Iterative |
|---:|---:|---:|
| 30.5 | 29.2 | 32.9 |

PPT 结论：

- First iterative solution 更快，因为减少了 repeated function calls 的开销。
- Second iterative solution 更慢，因为反复 copying tour data structure。
- 但 second iterative solution 容易并行化，因为每个 stack 元素就是一个相对独立的 partial tour。

## 19. pre-processor macros

PPT 用 `Tour_city` 说明宏可以消除函数调用开销。

函数形式：

```c
int Tour_city(tour_t tour, int i) {
    return tour->cities[i];
}
```

宏形式：

```c
#define Tour_city(tour, i) (tour->cities[i])
```

复习点：宏版本避免函数调用开销，但要注意宏没有类型检查、参数求值等 C 语言常见风险；PPT 只要求知道这里是为了降低访问 tour 中第 `i` 个城市的开销。

---

# Part D. Maintaining the Best Tour

## 20. 为什么 best tour 需要同步

当一个线程/进程完成一个 tour 后，需要检查它是否比当前全局 best tour 更好。

PPT 的策略：

- `Best_tour` 只读 global best cost，不需要加锁，因为多个 reader 之间没有竞争。
- 如果当前 tour 不更好，就不尝试更新。
- 如果当前 tour 看起来更好，才进入更新逻辑。

## 21. 读旧值的问题

如果另一个线程正在更新，而当前线程读取 best cost：

- 当前线程可能读到旧值。
- 也可能读到新值。
- 新值更理想，但为了保证总能读到新值而付出额外同步代价，不值得。

因此 PPT 接受第一次 `Best_tour` 检查可能基于旧值，但要求更新时必须再次检查。

## 22. lock + test again

当线程决定自己有更优解时，需要保证两点：

1. 用 mutex 锁住全局 best tour，防止 race condition。
2. 加锁后再次测试，防止第一次测试是基于旧值，从而把更差的 tour 写回去。

模式：

```text
if (local_tour_cost < global_best_cost) {
    lock(best_tour_mutex);
    if (local_tour_cost < global_best_cost)
        update global best tour;
    unlock(best_tour_mutex);
}
```

PPT 两个场景：

- Scenario 1：global 初始 30，process x 的 local 为 27，process y 的 local 为 22。x 先更新到 27，y 加锁后再次检查，仍更优，于是更新到 22。
- Scenario 2：global 初始 30，process x 的 local 为 27，process y 的 local 为 29。x 先更新到 27，y 加锁后再次检查，发现 29 不优于 27，不更新。

---

# Part E. Parallelizing Tree Search with Pthreads

## 23. Pthreads 静态并行化 TSP

PPT 的静态并行化思想：

1. 单个线程先用 BFS 生成至少 `thread_count` 个 partial tours。
2. 将这些 partial tours 分给各个线程。
3. 每个线程对自己拿到的 partial tours 执行 iterative tree search。

与串行迭代版相比有四个差异：

- 使用 `my_stack` 而不是全局 `stack`。
- stack 初始化不同。
- `Best_tour` 函数实现不同。
- `Update_best_tour` 函数实现不同。

伪代码：

```text
Partition_tree(my_rank, my_stack);
while (!Empty(my_stack)) {
    curr_tour = Pop(my_stack);

    if (City_count(curr_tour) == n) {
        if (Best_tour(curr_tour))
            Update_best_tour(curr_tour);
    } else {
        for (city = n-1; city >= 1; city--)
            if (Feasible(curr_tour, city)) {
                Add_city(curr_tour, city);
                Push_copy(my_stack, curr_tour);
                Remove_last_city(curr_tour);
            }
    }
    Free_tour(curr_tour);
}
```

## 24. Pthreads 动态并行化 TSP

Basic idea：

1. 当一个线程没有工作时，等待其他线程提供工作。
2. 如果某个线程仍有工作，并且发现至少一个线程无工作，则它可以 split its stack，把一部分工作提供给等待线程。

实现中使用：

- `pthread_cond_wait`
- `pthread_cond_signal`
- `pthread_cond_broadcast`

### split 前检查

线程在 split 之前需要检查：

- 自己的 stack 至少有两个 tours。
- 有线程正在 waiting。
- `new_stack` 变量是 `NULL`。

### 终止问题

动态并行化中不能简单用 `Empty(stack)` 判断结束。

- 一个线程空了，不代表全局没有工作。
- 可能另一个线程稍后会 split stack 给它。
- 只有所有线程都没有工作时，程序才能真正终止。

因此 PPT 使用 `Terminated` function 代替 `Empty(stack)`。

## 25. Pthreads Terminated 函数逻辑

PPT 的 `Terminated` 逻辑分两页给出。核心分支如下。

### 分支 1：自己能 split，且有人等待

条件：

```text
my_stack_size >= 2
threads_in_cond_wait > 0
new_stack == NULL
```

动作：

```text
lock term_mutex;
if (threads_in_cond_wait > 0 && new_stack == NULL) {
    Split my_stack creating new_stack;
    pthread_cond_signal(&term_cond_var);
}
unlock term_mutex;
return false;
```

### 分支 2：自己的 stack 非空

```text
if (!Empty(my_stack))
    return false;
```

含义：还有工作，继续搜索，不终止。

### 分支 3：自己的 stack 空，且自己是最后一个运行线程

如果 `threads_in_cond_wait == thread_count - 1`，说明其他线程都在等待，当前线程也没工作，于是：

```text
threads_in_cond_wait++;
pthread_cond_broadcast(&term_cond_var);
return true;
```

含义：所有线程都没有工作，可以广播唤醒大家退出。

### 分支 4：自己的 stack 空，但还有其他线程可能工作

当前线程进入 condition wait：

```text
threads_in_cond_wait++;
while (pthread_cond_wait(&term_cond_var, &term_mutex) != 0);
```

被唤醒后：

- 如果 `threads_in_cond_wait < thread_count`，说明拿到了 work：
  - `my_stack = new_stack`
  - `new_stack = NULL`
  - `threads_in_cond_wait--`
  - return false
- 否则说明所有线程 done：return true。

## 26. grouping termination variables

PPT 单独一页说明 grouping the termination variables。复习点：动态终止检测涉及多个共享变量，例如：

- `threads_in_cond_wait`
- `new_stack`
- `term_mutex`
- `term_cond_var`

这些变量共同描述“线程是否等待、是否有新工作、是否终止”的状态，应当作为一组状态来维护，避免状态更新不一致。

## 27. Pthreads tree search 性能

PPT 的 15-city problems 运行时间，单位秒，括号中是 stacks were split 的次数。

| Threads | First Problem Serial | First Problem Static | First Problem Dynamic | Second Problem Serial | Second Problem Static | Second Problem Dynamic |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 32.9 | 32.7 | 34.7 (0) | 26.0 | 25.8 | 27.5 (0) |
| 2 |  | 27.9 | 28.9 (7) |  | 25.8 | 19.2 (6) |
| 4 |  | 25.7 | 25.9 (47) |  | 25.8 | 9.3 (49) |
| 8 |  | 23.8 | 22.4 (180) |  | 24.0 | 5.7 (256) |

复习重点：

- 动态划分不一定总是更快，但能在负载不均时显著改善。
- split 次数反映动态负载均衡开销和活跃程度。

---

# Part F. Parallelizing Tree Search with OpenMP

## 28. OpenMP 树搜索

PPT 结论：OpenMP 实现 static 和 dynamic parallel tree search 面临的问题与 Pthreads 基本相同，但有一些小改动。

关键区别：OpenMP 缺少和 Pthreads condition variable 完全对应的机制，因此 PPT 给出 emulated condition wait。

## 29. OpenMP emulated condition wait

PPT 代码片段：

```c
/* Global vars */
int awakened_thread = -1;
work_remains = 1;  /* true */

omp_unset_lock(&term_lock);
while (awakened_thread != my_rank && work_remains);
omp_set_lock(&term_lock);
```

PPT 明确标注：Busy-waiting。

含义：

- OpenMP 这里用轮询模拟等待。
- 这会消耗 CPU，效率不如真正的 condition variable。

## 30. OpenMP 与 Pthreads tree search 性能

PPT 性能表结论：For most parts, OpenMP implementation is comparable to Pthreads implementation。

表中数据，单位秒：

| Threads | First Static OMP | First Static Pth | First Dynamic OMP | First Dynamic Pth | Second Static OMP | Second Static Pth | Second Dynamic OMP | Second Dynamic Pth |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 32.5 | 32.7 | 33.7 (0) | 34.7 (0) | 25.6 | 25.8 | 26.6 (0) | 27.5 (0) |
| 2 | 27.7 | 27.9 | 28.0 (6) | 28.9 (7) | 25.6 | 25.8 | 18.8 (9) | 19.2 (6) |
| 4 | 25.4 | 25.7 | 33.1 (75) | 25.9 (47) | 25.6 | 25.8 | 9.8 (52) | 9.3 (49) |
| 8 | 28.0 | 23.8 | 19.2 (134) | 22.4 (180) | 23.8 | 24.0 | 6.3 (163) | 5.7 (256) |

---

# Part G. Tree Search with MPI and Static Partitioning

## 31. MPI 静态划分实现 TSP

PPT 给出的步骤：

1. process 0 读取 adjacency matrix。
2. process 0 将 adjacency matrix broadcast 给所有进程。
3. Partitioning the tree。
4. Checking and updating the best tour。
5. 搜索结束后，确保 process 0 有 global best tour 的拷贝，用于输出。

## 32. partitioning the tree：MPI_Scatterv

PPT 强调不能直接用 `MPI_Scatter`：

- 初始 partial tours 的数量不一定能被 `comm_sz` 整除。
- 每个进程收到的对象数可能不同。

因此使用 `MPI_Scatterv`：

- `MPI_Scatterv` 是 `MPI_Scatter` 的变体。
- 可以向不同进程发送不同数量的对象。
- 发给 process `q` 的数据从：

```text
sendbuf + displacement[q]
```

开始，其中 `sendtype = MPI_INT`。

## 33. gathering：MPI_Gatherv

`MPI_Gatherv` 是 `MPI_Gather` 的变体，可以从 communicator 中不同进程收集不同数量的对象。

与 `MPI_Scatterv` 的对应关系：

- `Scatterv`：root 向各进程发送不同数量数据。
- `Gatherv`：root 从各进程接收不同数量数据。

## 34. MPI 中维护 best tour

当某个进程找到新的 best tour：

- 应把它发送给其他进程。
- 不能用 `MPI_Bcast`，因为它是 blocking collective。
- communicator 中每个进程都必须调用 `MPI_Bcast`，不适合“某个进程随时发现更优解”的异步场景。

PPT 的简单做法：

- 用 `MPI_Send` 将新的 best cost 发送给所有其他进程。
- 使用特殊 tag：`NEW_COST_TAG`。
- 目标进程周期性检查有没有新的 best tour cost 到达。

不能直接用 `MPI_Recv` 的原因：

- `MPI_Recv` 会阻塞，直到匹配消息到达。
- 搜索过程中不能为了等 best cost 消息而停止计算。

## 35. MPI_Iprobe

`MPI_Iprobe` 用于检查是否有消息可用。

特点：

- 它不会真正接收消息。
- 如果有符合条件的消息，`*msg_avail_p` 被设为 TRUE。
- `status_p->MPI_SOURCE` 会被设为消息来源进程的 rank。

PPT 代码：

```c
MPI_Iprobe(MPI_ANY_SOURCE, NEW_COST_TAG, comm,
           &msg_avail, &status);
while (msg_avail) {
    MPI_Recv(&received_cost, 1, MPI_INT, status.MPI_SOURCE,
             NEW_COST_TAG, comm, MPI_STATUS_IGNORE);
    if (received_cost < best_tour_cost)
        best_tour_cost = received_cost;
    MPI_Iprobe(MPI_ANY_SOURCE, NEW_COST_TAG, comm,
               &msg_avail, &status);
}
```

复习点：`MPI_Iprobe` + `MPI_Recv` 组合实现“有消息就收，没有就继续计算”。

## 36. MPI send modes

PPT 列出四种 send mode：

| Mode | Routine | PPT 中的含义 |
|---|---|---|
| Standard | `MPI_Send` | MPI 实现决定是否复制消息到内部存储，或阻塞直到 matching receive posted。 |
| Synchronous | `MPI_Ssend` | send 阻塞直到 matching receive posted。 |
| Ready | `MPI_Rsend` | 除非 matching receive 已经在 send 开始前 posted，否则错误。 |
| Buffered | `MPI_Bsend` | 若 matching receive 未 posted，MPI 必须把消息复制到本地临时存储；该临时存储由用户程序提供，而不是 MPI 实现自动提供。 |

这一部分容易考概念辨析，尤其是 `MPI_Send` 行为由实现决定、`MPI_Rsend` 前提最强、`MPI_Bsend` 需要用户提供 buffer。

## 37. 打印 best tour

PPT 做法：

- 每个进程保存自己的 local best tour。
- 搜索结束后调用 `MPI_Allreduce`。
- 拥有 global best tour 的进程再把它发送给 process 0 输出。

---

# Part H. Tree Search with MPI and Dynamic Partitioning

## 38. MPI 动态划分与共享内存的关键差异

PPT 明确指出：MPI 与 OpenMP/Pthreads 的关键差异是：

- MPI 没有中心化的共享信息仓库来记录哪些进程正在 waiting for work。
- 一个进程没工作时，不是简单 busy-wait 或直接 termination，而应该向其他进程发送 work request。

## 39. 动态 MPI Terminated function 流程

PPT 流程图要点：

1. 检查本进程是否有 work 可 split。
   - 有：`Fulfill_request`，然后返回 false，说明仍有工作。
   - 没有：`Send_rejects`，告诉请求者自己没有多余工作。
2. 检查 stack 是否为空。
   - 不空：返回 false，继续工作。
   - 空：如果是最后一个仍可能工作的进程，则返回 true；否则宣布 out-of-work。
3. 检查是否所有进程都 no work left。
   - 是：quit。
   - 否：向其他进程 request work。
4. 检查是否收到 work。
   - 有：receive work，返回 false。
   - 没有：继续循环。

PPT 代码片段概括：

```text
if (My_avail_tour_count(my_stack) >= 2) {
    Fulfill_request(my_stack);
    return false;
} else {
    Send_rejects();
    if (!Empty_stack(my_stack))
        return false;
    else {
        if (comm_sz == 1) return true;
        Out_of_work();
        work_request_sent = false;
        while (1) {
            Clear_msgs();
            if (No_work_left())
                return true;
            if (!work_request_sent) {
                Send_work_request();
                work_request_sent = true;
            } else {
                Check_for_work(&work_request_sent, &work_avail);
                if (work_avail) {
                    Receive_work(my_stack);
                    return false;
                }
            }
        }
    }
}
```

## 40. Splitting stack 与 MPI_Pack

PPT 强调：

- `MPI_Pack`：把数据 packing 到一个 contiguous memory buffer。
- `Split_stack` 会把 `new_stack` 的内容打包到连续内存中，然后把这块连续内存发送给接收者。

复习点：MPI 发送复杂结构时，经常要打包，因为内存中的结构未必连续。

## 41. Distributed termination detection

PPT 说明：

- `Out_of_work()` 和 `No_work_left()` 实现 termination detection algorithm。
- 共享内存程序中的 termination detection algorithm 直接搬到 MPI 中会有问题。

### 错误的 oow 计数想法

假设每个进程保存 `oow`，表示 out-of-work 的进程数量。

- 初始 `oow = 0`。
- 每当一个进程没工作或收到工作时，都向其他进程发消息，让其他进程更新自己的 `oow` 副本。

PPT 表 6.10 展示这种方法可能出错：

- 错误点：process 1 发给 process 0 的 work 被 process 0 的视角“漏掉”。
- 原因：process 0 先收到 process 2 out-of-work 的通知，再收到 process 1 已收到 work 的通知，消息顺序导致局部 `oow` 判断不一致。

## 42. 简单的分布式终止检测算法：energy conservation

PPT 给出一个简单算法，核心思想是跟踪一个 **守恒且可精确测量的量**，例如 energy。

算法：

1. 初始时，每个进程有 `1` unit energy。
2. 当一个进程没有工作时，把自己的 energy 发送给 process 0。
3. 当一个进程满足别人的 work request 时，把自己的 energy 一分为二：
   - 保留一半给自己。
   - 发送一半给另一个进程。
4. 当 process 0 收到总计 `comm_sz` units energy 时，程序终止。

复习点：终止检测不是“大家都说空了”这么简单，而要避免消息延迟和乱序造成错误判断。

## 43. MPI 与 Pthreads tree search 性能

PPT 结论：

- Pthreads 在小型 shared-memory systems 上优于 MPI。
- 对大问题，MPI 更可扩展，可能给出更好性能。

PPT 性能表，单位秒，括号中为 split 次数。

| Th/Pr | First Static Pth | First Static MPI | First Dynamic Pth | First Dynamic MPI | Second Static Pth | Second Static MPI | Second Dynamic Pth | Second Dynamic MPI |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 35.8 | 40.9 | 41.9 (0) | 56.5 (0) | 27.4 | 31.5 | 32.3 (0) | 43.8 (0) |
| 2 | 29.9 | 34.9 | 34.3 (9) | 55.6 (5) | 27.4 | 31.5 | 22.0 (8) | 37.4 (9) |
| 4 | 27.2 | 31.7 | 30.2 (55) | 52.6 (85) | 27.4 | 31.5 | 10.7 (44) | 21.8 (76) |
| 8 | 35.7 |  |  | 45.5 (165) | 35.7 |  | 16.5 (161) |  |
| 16 | 20.1 |  |  | 10.5 (441) | 17.8 |  | 0.1 (173) |  |

---

# Part I. Concluding Remarks

## 44. N-body 的结论

在 reduced MPI solution 中，ring pass algorithm：

- 更容易实现。
- 可能更可扩展。

这说明：一个表面上“计算量更少”的算法，如果通信模式复杂，未必容易并行；好的并行算法常常需要重新组织通信。

## 45. 分布式终止是难点

在 distributed memory 环境中，如果进程之间会互相发送 work，那么 determining when to terminate 是 nontrivial problem。

原因：

- 进程局部没工作，不等于全局没工作。
- 进程之间的消息可能延迟或乱序。
- work request、reject、work transfer、out-of-work notification 都会影响全局状态。

## 46. API 选择原则

PPT 最后的判断原则：

1. 选择 API 时，应考虑 shared-memory 还是 distributed-memory。
2. 应看应用的 memory requirements。
3. 应看 processes/threads 之间的 communication amount。

更具体地说：

- 如果内存需求很大，或 distributed memory 版本可以主要使用 cache，那么 distributed memory 程序可能快得多。
- 如果通信很多，shared memory 程序可能更快。
- 在 OpenMP 与 Pthreads 之间选择时：
  - 如果已有串行程序，并且可以通过插入 OpenMP directives 并行化，则 OpenMP 通常是 clear choice。
  - 如果需要复杂线程同步，则 Pthreads 更容易使用。

---

# 术语表

| 术语 | 含义 |
|---|---|
| N-body problem | 求一组相互作用粒子在一段时间内的位置和速度。 |
| N-body solver | 通过模拟粒子行为求解 N-body problem 的程序。 |
| Basic solver | 对每个粒子 `q` 遍历所有 `k != q` 计算总力，粒子对作用会算两次。 |
| Reduced solver | 利用 `f_kq = -f_qk`，只计算 `k > q` 的粒子对。 |
| Euler's Method | 用当前值和导数近似下一时间步的值。 |
| Race condition | 多线程/进程并发访问共享数据且至少一个写，结果依赖执行时序。 |
| OpenMP `parallel for` | 用 OpenMP 并行化循环。 |
| OpenMP `single` | 并行区中只让一个线程执行某段代码。 |
| OpenMP `critical` | 一次只允许一个线程进入的临界区。 |
| lock per particle | 给每个粒子一个锁，细化同步粒度。 |
| local forces array | 每个线程维护自己的局部力数组，最后汇总。 |
| block partition | 连续块划分。 |
| cyclic partition | 轮转划分，常用于改善负载均衡。 |
| `MPI_Allgather` | 所有进程收集所有进程的数据，最终每个进程都有完整数据。 |
| ring pass | 进程成环传递数据，使每个进程逐步接触所有粒子数据。 |
| vector sum | 多个向量贡献最终求和。 |
| TSP | Traveling Salesperson Problem，旅行商问题。 |
| NP-complete | NP 完全问题。 |
| exhaustive search | 穷举搜索。 |
| DFS | Depth-first search，深度优先搜索。 |
| `NO_CITY` | 非递归 DFS 中标记子节点访问完毕的特殊值。 |
| partial tour | 只访问了部分城市的路径。 |
| best tour | 当前已知的最低成本完整 tour。 |
| `Best_tour` | 判断当前 tour 是否优于当前 best tour。 |
| `Update_best_tour` | 更新全局 best tour。 |
| `MPI_Scatterv` | 向不同进程发送不同数量对象。 |
| `MPI_Gatherv` | 从不同进程收集不同数量对象。 |
| `MPI_Iprobe` | 非阻塞检查是否有匹配消息可接收。 |
| `MPI_Send` | 标准发送，是否 buffer 或阻塞由 MPI 实现决定。 |
| `MPI_Ssend` | 同步发送，阻塞直到 matching receive posted。 |
| `MPI_Rsend` | ready send，要求 receive 已经 posted。 |
| `MPI_Bsend` | buffered send，需要用户提供临时 buffer。 |
| `MPI_Pack` | 把数据打包到连续内存 buffer。 |
| termination detection | 判断分布式/动态负载程序是否全局终止。 |
| energy conservation termination | 用守恒量 energy 判断分布式终止。 |

---

# 容易漏掉的细节

1. Basic N-body solver 的两个内部循环都可以直接并行，因为每个线程只写自己负责的 `q`。
2. Reduced solver 算得少，但并行同步更复杂，因为一次粒子对计算会更新两个 `forces` 元素。
3. `critical` 正确但会串行化；每粒子一个 lock 粒度更细，但开销仍可能比串行更差。
4. 两阶段 `loc_forces` 方法用空间换同步，是 reduced OpenMP 版本的关键。
5. Reduced solver 中 cyclic partition 比 block partition 更容易平衡上三角计算负载。
6. OpenMP `parallel` 外包住 timestep 后，输出代码要加 `single`，否则所有线程都会打印。
7. OpenMP 的 `for` 末尾有 implied barrier；Pthreads 需要显式 barrier。
8. MPI basic solver 每步需要 `Allgather local positions into global pos array`。
9. MPI reduced solver 的 ring pass 是为降低复杂通信而设计的。
10. TSP 的第二种迭代法更慢，但更容易并行化。
11. best tour 第一次检查可以不加锁，但真正更新前必须 lock 后 test again。
12. OpenMP 模拟 condition wait 用 busy-waiting，不是真正 condition variable。
13. MPI 维护 best tour 不能用阻塞式 collective `MPI_Bcast`。
14. `MPI_Iprobe` 只检查消息，不接收消息。
15. `MPI_Rsend` 使用条件最苛刻：send 开始前必须已有 matching receive。
16. `MPI_Bsend` 的临时 buffer 由用户提供。
17. MPI 动态划分没有中心共享状态，没工作的进程要主动 request work。
18. 分布式终止检测不能简单靠每个进程维护 `oow` 副本。
19. energy termination detection 的关键是 energy 守恒，process 0 收齐 `comm_sz` energy 才能终止。
20. API 选择要看内存和通信：大内存/缓存友好偏 MPI，通信重偏共享内存；简单改造偏 OpenMP，复杂同步偏 Pthreads。

---

# 逐页覆盖表

| 页码 | 知识点 |
|---:|---|
| 1 | 标题：并行程序开发；任课教师王桢。 |
| 2 | 参考资料：Pacheco《并行程序设计导论》第 6 章 Parallel Program Development。 |
| 3 | Roadmap：非平凡问题、N-body、TSP、Foster 方法、无串行类比算法。 |
| 4 | Two N-Body Solvers。 |
| 5 | N-body problem 与 N-body solver 定义。 |
| 6 | N-body solver 输入输出：mass、初始 position/velocity 到未来 position/velocity。 |
| 7 | 模拟行星运动依赖牛顿第二定律和万有引力定律。 |
| 8 | 粒子 `q` 受 `k` 的力：质量、位置、距离、引力常数。 |
| 9 | 粒子 `q` 受到的总力是所有 `k != q` 的力之和。 |
| 10 | 由牛顿第二定律得到加速度与 `S_q''(t)`。 |
| 11 | Basic solver 串行整体伪代码：每个 timestep 先求力再更新位置速度。 |
| 12 | 求力代码：`x_diff/y_diff/dist/dist_cubed` 与 `forces[q]` 累加。 |
| 13 | 牛顿第三定律：作用力与反作用力大小相等方向相反。 |
| 14 | `f_qk` 与 `f_kq=-f_qk` 的矩阵反对称结构。 |
| 15 | Reduced algorithm：只算 `k > q`，同时更新 `forces[q]` 和 `forces[k]`。 |
| 16 | 用切线近似函数，为 Euler 方法铺垫。 |
| 17 | Euler's Method：逐步沿切线近似更新。 |
| 18 | N-body 并行化：应用 Foster 方法，初始产生大量任务。 |
| 19 | Basic solver 中任务间通信关系。 |
| 20 | Basic solver agglomerated tasks 的通信。 |
| 21 | Reduced solver agglomerated tasks 的通信，`q < r`。 |
| 22 | Reduced algorithm 中计算粒子 `q` 总力的代码。 |
| 23 | 串行伪代码中的两个内部粒子循环原则上可映射到 cores。 |
| 24 | OpenMP 并行化 basic solver。 |
| 25 | 第一版 `parallel for` 尝试，检查 loop-carried dependence 和 race。 |
| 26 | 第一个求力循环无 race：只写 `forces[q]`，只读 `pos/masses`。 |
| 27 | 第二个更新循环无 race：单线程访问对应粒子的 `pos/vel/mass/force`。 |
| 28 | 避免 repeated fork/join；外层 `parallel` 后输出会被所有线程执行。 |
| 29 | 用 OpenMP `single` 限制只有一个线程输出。 |
| 30 | OpenMP 并行化 reduced solver。 |
| 31 | `forces` 初始化可并行，因为迭代无依赖。 |
| 32 | Reduced version 的 `forces[3]` 可能被多线程同时更新导致 race。 |
| 33 | 第一种方案：`critical`，正确但访问 `forces` 被串行化。 |
| 34 | 第二种方案：每粒子一个 lock，但性能不如串行。 |
| 35 | 第三种方案：两阶段计算，线程先写自己的 local forces，再汇总。 |
| 36 | Revised algorithm phase I：线程计算并写入 `loc_forces[my_rank]`。 |
| 37 | Revised algorithm phase II：负责粒子 `q` 的线程汇总各线程贡献。 |
| 38 | 6 粒子、3 线程、block partition 的 reduced force 矩阵例子。 |
| 39 | block partition 下 first phase 负载不均。 |
| 40 | 6 粒子、3 线程、cyclic partition 例子。 |
| 41 | cyclic partition 下 first phase 负载更均衡。 |
| 42 | Pthreads 并行化 solvers。 |
| 43 | Pthreads：局部变量默认 private，共享变量通常 global，数据结构与 OpenMP 相同。 |
| 44 | Pthreads 与 OpenMP 差异：必须显式确定每个线程的循环变量范围。 |
| 45 | Pthreads 需要显式 barrier；OpenMP parallel for 末尾有 implied barrier。 |
| 46 | MPI 并行化 solvers。 |
| 47 | MPI basic solver 的数据结构：全局 masses、pos、`loc_pos` 指针。 |
| 48 | MPI basic solver 伪代码：local force/update 后 Allgather positions。 |
| 49 | 输出伪代码：velocities gather 到 process 0，再由 0 输出。 |
| 50 | Reduced solver 的 MPI 通信实现复杂，粗糙实现可能很慢。 |
| 51 | Ring of processes：通过环形传递使每进程访问全部 positions。 |
| 52 | 4 进程 8 粒子 cyclic partition 的 ring pass positions。 |
| 53 | Ring pass 中计算本地粒子与收到粒子的相互作用，并更新本地/收到 forces。 |
| 54 | MPI reduced solver 伪代码：source/dest、tmp_pos/tmp_forces、phase 循环。 |
| 55 | 2 进程 4 粒子 cyclic partition 的 ring force 计算，最终 vector sum。 |
| 56 | MPI N-body 性能：reduced solver 优于 basic solver。 |
| 57 | OpenMP 与 MPI N-body 性能：basic OpenMP 快于 basic MPI；reduced 近似。 |
| 58 | Tree search。 |
| 59 | TSP 是 NP-complete；没有通用优于穷举的已知解法。 |
| 60 | Four-city TSP 示例。 |
| 61 | Four-city TSP 的 search tree。 |
| 62 | 递归 DFS 求解 TSP 伪代码。 |
| 63 | 第一种非递归 DFS：stack + `NO_CITY` marker。 |
| 64 | 第二种非递归 DFS：stack 存 tour 拷贝，易并行但复制开销大。 |
| 65 | 用 pre-processor macro 替代函数访问 `tour->cities[i]`。 |
| 66 | 三种串行 tree search 运行时间；第一迭代快，第二迭代易并行。 |
| 67 | 完成 tour 后检查是否优于当前 best tour；只读 best cost 可不加锁。 |
| 68 | 读取 best cost 时可能看到旧值或新值，强制读新值不划算。 |
| 69 | 更新 best tour 前必须 lock，并在 lock 后 test again。 |
| 70 | Scenario 1：local 27 和 22 都优于 30，最终更新到 22。 |
| 71 | Scenario 2：local 29 初看优于 30，但加锁后二次检查不优于 27，不更新。 |
| 72 | Pthreads 并行化 tree search。 |
| 73 | Pthreads 静态划分：BFS 生成 partial tours，分给线程，各自 iterative search。 |
| 74 | Pthreads static TSP 伪代码。 |
| 75 | Pthreads 动态划分：空闲线程等待，忙线程 split stack 供给工作。 |
| 76 | split 前检查 stack 数、waiting 线程、`new_stack`；终止需要 Terminated 函数。 |
| 77 | Pthreads Terminated 函数第 1 页：能 split、非空、最后线程分支。 |
| 78 | Pthreads Terminated 函数第 2 页：condition wait，被唤醒后拿工作或退出。 |
| 79 | Grouping termination variables。 |
| 80 | Pthreads tree search 性能表，含 split 次数。 |
| 81 | OpenMP 并行化 tree search。 |
| 82 | OpenMP static/dynamic tree search 与 Pthreads 问题相同，有少量改动。 |
| 83 | OpenMP emulated condition wait，使用 busy-waiting。 |
| 84 | OpenMP 与 Pthreads tree search 性能大体可比。 |
| 85 | MPI 静态划分实现 tree search。 |
| 86 | MPI static：0 号读 adjacency matrix 并广播；树划分；best tour；0 号输出。 |
| 87 | `MPI_Scatter` 不适用，使用 `MPI_Scatterv` 发送不同数量对象。 |
| 88 | `MPI_Gatherv` 收集不同数量对象。 |
| 89 | 发现新 best tour 时发送给其他进程；不能用 blocking `MPI_Bcast`。 |
| 90 | 简单方式：`MPI_Send` + `NEW_COST_TAG`；不能用阻塞 `MPI_Recv` 等消息。 |
| 91 | `MPI_Iprobe` 检查消息是否可用，不实际接收。 |
| 92 | `MPI_Iprobe` 循环接收新 best cost 的代码。 |
| 93 | MPI 四种 send mode：standard、synchronous、ready、buffered。 |
| 94 | `MPI_Send` 行为由实现决定；`MPI_Ssend` 阻塞到 matching receive posted。 |
| 95 | `MPI_Rsend` 要求 receive 已 posted；`MPI_Bsend` 需要用户提供 buffer。 |
| 96 | 打印 best tour：各进程存 local best，`MPI_Allreduce` 找全局 best，再发给 0。 |
| 97 | MPI 动态划分实现 tree search。 |
| 98 | MPI 动态划分没有中心 waiting 信息；空进程应向其他进程请求工作。 |
| 99 | MPI dynamic Terminated 流程图。 |
| 100 | Terminated 函数第 1 页：能 split、send rejects、空 stack、out-of-work、no work left。 |
| 101 | Terminated 函数第 2 页：发送 work request，检查并接收 work。 |
| 102 | `MPI_Pack` 与 `Split_stack`：把 new stack 打包到连续内存再发送。 |
| 103 | 分布式终止检测；共享内存算法搬到 MPI 会出错；`oow` 副本思路。 |
| 104 | `oow` 错误案例：消息顺序导致 process 0 漏看 work transfer。 |
| 105 | 简单能量守恒终止检测算法。 |
| 106 | MPI 与 Pthreads tree search 性能：小共享内存 Pthreads 好，大问题 MPI 更可扩展。 |
| 107 | 结论：reduced MPI N-body 中 ring pass 更易实现且可能更 scalable；分布式终止难。 |
| 108 | API 选择看 shared/distributed memory、内存需求、通信量。 |
| 109 | 大内存或缓存友好时 distributed memory 可能更快；通信多时 shared memory 可能更快。 |
| 110 | OpenMP 适合已有串行程序插 directives；复杂同步时 Pthreads 更容易。 |
