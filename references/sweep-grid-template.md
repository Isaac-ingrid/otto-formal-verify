# 路线 A：Decision-Space Sweep Grid（决策空间穷举）模板

当一个核心函数是**基于有限可观测事实做纯状态决策**（如定时清理/回收策略、权限判定矩阵、重试/熔断决策、计费/配额状态路由）时，手写十几个单测极易遗漏角落组合，而单独建 TLA+ 又可能与源码产生漂移。Sweep Grid 直接对真实实现做全组合穷举，兼顾完备性与零漂移。

## 1. 适用判断（4 个条件全满足即选本路线）

1. 决策输入可归约为少数几个离散枚举 + 少数几个与常量比较的时钟/数值阈值；
2. 笛卡尔积总格数可控（通常 100 – 10,000 格，能在 1–15 秒内跑完）；
3. 单次决策内部无多步异步消息交错（跨步并发竞态交由常规并发测试或路线 B）；
4. 决策一旦出错后果严重（如误杀活任务、权限越界、卡死永久不回收）。

## 2. 四步实现模板

### Step 1：维度提取与阈值 `±1` 分桶

将连续数值或时间维度按每个业务阈值的左右各偏 1 个最小单位切桶，保证阈值常量发生漂移时必有测试格翻转：

```text
示例：假设有三个时间阈值 T1=10m, T2=20m, T3=45m
时间分桶取点：0m, 9m, 10m, 11m, 19m, 20m, 21m, 44m, 45m, 46m（以及“从未发生/null”）
```

### Step 2：从文档契约独立转写 Oracle（核心铁律）

- **禁止照抄源码的 `if/else` 顺序**；必须对照规格文档或契约注释写出 `expected(cell)`。
- 每条分支注释标明所依据的契约条款来源。
- 明确区分三类性质：
  - **Safety**：绝不误执行破坏性动作（如绝不误关闭仍可能运行的任务）；
  - **Liveness**：每个应当被清理/流转的异常状态必在某次判定被处理；
  - **Exactly-Once（幂等性）**：对同一未变世界连续执行**两遍**，第二遍不得重复通知、重复扣费或重复关闭。

```ts
// 伪代码骨架（可迁移到任意测试框架：Vitest / Jest / pytest / go test）
for (const state of WORKER_STATES) {
  for (const cmd of COMMAND_SHAPES) {
    for (const node of NODE_SHAPES) {
      for (const clock of CLOCK_BUCKETS) {
        const cellId = `[${state}|${cmd.label}|${node.label}|${clock.label}]`;
        seedIsolatedStorage(state, cmd, node, clock);

        const pass1 = runRealDecisionOnce();
        const pass2 = runRealDecisionOnce(); // 验证幂等

        const want = expectedFromContract({ state, cmd, node, clock });
        assertEqual(pass1, want.pass1, `${cellId} pass1 mismatch`);
        assertEqual(pass2, want.pass2Idempotent, `${cellId} pass2 must be no-op`);
      }
    }
  }
}
```

### Step 3：补 2–3 个 Realism Anchors（真实链路锚点）

穷举循环通常直接向测试存储写入种子行以换取速度。为了防止数据库迁移或业务写入逻辑改了字段后，种子行与生产脱节，测试文件末尾必须附带 2–3 个**走真实业务入口写入状态**的集成锚点测试，验证相同契约在真实写入路径上同样成立。

### Step 4：明确记录覆盖范围与同步基线

在测试文件头或项目专属验证说明里保留 3 段信息：
- **Covered**：受保护的函数名、常量名、依赖的数据表/字段；
- **Sync commit**：上次确认穷举格与代码契约一致的提交哈希；
- **Out of scope**：明确未覆盖的内容（例如多步并发交错、调度器触发间隔、外部通知渲染）。

## 3. 失败诊断 4 分支表

| 失败现象 | 真实含义 | 正确处置 |
| --- | --- | --- |
| 某格失败，且契约文档与 Oracle 一致 | **源码真 Bug** | 保留该格 `[cellId]` 作为反例，修复源码，绝不弱化 Oracle |
| 某格失败，且最新契约文档与 Oracle 不一致 | **Oracle 漂移** | 核实契约变更确属有意，再同步更新 Oracle 及条款引用 |
| 穷举格全绿，但 Realism Anchors 失败 | **种子行 Schema 漂移** | 业务写入结构已变，更新穷举格的种子构造逻辑后重跑 |
| 大面积报数据库/类型错误 | **表结构或签名迁移** | 同步更新种子表结构，若新增影响决策的可观测字段必须作为新维度加入循环（禁止抽样） |
