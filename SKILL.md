---
name: otto-formal-verify
description: >-
  为高风险状态机、多维策略判定、并发/持久化协议或关键端到端链路设计并落地可验证的检查体系：按场景选型决策空间穷举（Sweep Grid）、有界 TLA+ 模型加负向对照（Negative Controls）或隔离实证证据链（Receipt），并建立 Model → Code → Regression 双向映射闭环。设计、重构或加固并发协议、幂等重放、持久化与 Ack 顺序、崩溃恢复、复杂策略矩阵，或希望消除假测试与不可复现验收时使用；不用于常规增删改查或日常代码审查（交给 otto-code-review）。
license: MIT
compatibility: >-
  纯方法论与模板 Skill，宿主中立（不依赖子 Agent 或特定品牌工具）；
  路线 A 复用目标项目现有测试框架；路线 B 运行 TLC 需 Java 17+（或 Windows x64 便携 JRE）与 tla2tools.jar，已在 Windows 验证工作流设计，macOS/Linux 待实机验证。
metadata:
  version: "1.0.1"
---

# otto-formal-verify

面向高风险逻辑的通用验证设计指南。目标不是“为了炫技写数学公式”，而是用最小维护成本把**单测容易漏掉的组合爆炸、并发交错、崩溃恢复与假绿灯风险**变成可重复、可审计、不可作弊的自动化门禁。

## 第一步：先做三路选型（严禁滥用 TLA+）

根据被测对象的真实复杂度选择最轻、最贴近源码的路线；只有路线 A 覆盖不了的多步异步交错，才升级到路线 B：

| 问题特征 | 推荐路线 | 为什么选它 | 详细模板 |
| --- | --- | --- | --- |
| **单步纯决策组合爆炸**：有限维度的状态、阈值、超时、权限、路由判定，无多步异步交错 | **路线 A：Decision-Space Sweep Grid**（决策空间穷举） | 直接驱动真实代码与真实数据库跑完整个可区分决策空间，秒级完成、零模型漂移 | [references/sweep-grid-template.md](references/sweep-grid-template.md) |
| **多步并发交错 / 崩溃恢复 / 活性**：持久化先于 Ack、乱序重放、幂等去重、分布式租约/锁、队列防毒丸活锁 | **路线 B：Bounded TLA+ + Negative Controls**（有界模型 + 负向对照） | 穷举单测难以覆盖的任意时序交错与崩溃切面；强制配负向变异防止假绿灯模型 | [references/tla-checklist.md](references/tla-checklist.md) |
| **关键用户路径 / 跨边界端到端验收**：真实浏览器、API、CLI 与本地持久化联动，需要可追溯产物 | **路线 C：Isolated Journey + Receipt**（隔离实证与防篡改收据） | 隔离夹具 + 运行前后输入 SHA-256 指纹 + 日志/Trace 留存，杜绝“截图当通过” | 见下方「路线 C 落地铁律」 |

---

## 三条不可逾越的红线（所有路线共用）

1. **诚实声明证明边界**：
   - 有限界 TLC 检查的是**有界设计模型**，不是目标语言的精化证明（Refinement Proof），也不证明任意流长或未建模层；
   - 决策穷举格验证的是**单步决策结构**，不替代跨步竞态测试；
   - 隔离实证夹具验证的是**契约与核心闭环**，不替代真实凭据/生产验收。
   - 每份验证说明都必须明文列出「覆盖了什么」与「明确未覆盖什么」。
2. **禁止任何形式的假绿灯**：
   - 绝不通过缩小边界、删减不变量、加强公平性假设、弱化 Oracle 断言或静默重跑来把失败洗绿；
   - 解析错误、超时、缺失依赖或“负向对照意外通过”必须一律判 **FAIL**；
   - 若策略或协议本身需要有意变更，必须作为独立评审项同步更新文档契约、模型/Oracle 与代码。
3. **验证与业务代码双向锚定**：
   - 每条形式化属性必须映射到具体源码函数和可执行故障注入单测（`Model → Code → Regression`）；
   - 每个发现的反例必须走完闭环：保留原始 Trace → 定位首个非法状态迁移 → 补一条能复现该坏行为的代码回归单测 → 修复代码或经批准的策略 → 重跑代码回归与模型正/负对照。

---

## 路线 A：Decision-Space Sweep Grid（决策空间穷举）

详细写法见 [references/sweep-grid-template.md](references/sweep-grid-template.md)。执行步骤：

1. **提取全部可区分维度**：盘点决策函数读取的每个离散状态与连续阈值；连续时钟/数值按各阈值 `±1` 单位分桶，确保越界即翻转对应格。
2. **从文档契约独立转写 Oracle**：依据文档/注释契约写出 `expected(cell)`，逐条标注契约来源，严禁照抄被测代码的 `if/else` 结构。
3. **直接驱动真实实现跑两遍**：把每个组合写入真实（或隔离内存/本地）存储，连续执行两遍决策函数——第一遍验证 Safety / Liveness，第二遍验证幂等性（Exactly-Once）。
4. **补 2–3 个 Realism Anchors**：通过真实业务入口（而非手塞 SQL）驱动相同场景，证明穷举格构造的输入行结构与真实生产写入未发生 Schema 漂移。
5. **记录覆盖文件与同步基线**：在项目验证说明或单测头部记录覆盖的源码文件、最近确认同步的 Commit 以及明确排除项。

**完成标准**：穷举测试全部通过、单次运行秒级完成、失败输出直接可读出反例维度标签、Realism Anchors 全部通过。

---

## 路线 B：Bounded TLA+ + Negative Controls（有界形式化建模）

详细写法见 [references/tla-checklist.md](references/tla-checklist.md)，工具链与 CI 接入见 [references/toolchain-and-ci.md](references/toolchain-and-ci.md)。执行步骤：

1. **最小可行边界建模**：把并发对象抽象为极小有限界（如 1–2 个工作单元、2–3 个事件、有限崩溃预算），确保 TLC 能在数秒内穷尽全部可达状态（`0 states left on queue`）。
2. **明确写清 Safety 与 Liveness 不变量**：
   - Safety：例如 `TypeOK`、`AckAfterPersist`、`AtMostOnce`、`NoFalseSuccess`；
   - Liveness：配合必要的弱公平性（`WF`）约束，写清终态进展属性（如 `AllResolved`），并明文列出公平性成立的前提假设。
3. **强制编写至少 2 个负向对照配置（Negative Controls）**：
   - 一个故意触发 **Safety 不变量违例**（如先 Ack 后落盘，要求 TLC 以精确非零退出码 + 预期不变量名失败并产出反例 Trace）；
   - 一个故意触发 **Liveness 时序违例**（如毒丸消息无限重试导致无法收敛，要求 TLC 报出预期时序违例）；
   - 故障开关仅用于模型变异校验，绝不能变成业务特性开关。
4. **搭建零污染自包含运行器与 `Model → Code → Regression` 映射表**：
   - 使用锁定 SHA-256 的工具链缓存（`.cache/verification/`），不污染全局 Java/PATH；
   - 每次运行将模型快照、配置、日志、反例 Trace 与 `summary.json`（含前后输入文件 SHA-256 `inputStable`）留存至独立证据目录 `.verification/evidence/`；
   - 在 `formal/README.md` 写清每个模型动作/不变量对应的源码函数与故障注入回归测试。
5. **接入路径过滤 CI**：在 `.github/workflows/` 添加仅监听 `formal/**`、验证脚本与映射源码路径的免密钥检查任务。

**完成标准**：正向基线 Exit 0 且队列清空；全部负向对照按预期退出码与违例名精准失败；代码层存在对应故障注入回归单测；`formal/README.md` 边界与假设声明完整。

---

## 路线 C：Isolated Journey + Tamper-Evident Receipt（隔离实证与证据链）

适用于需要证明关键端到端路径（UI / API / CLI / 数据库迁移）真实跑通的场景：

1. **零污染独立夹具**：每次运行自动创建独立临时数据库/目录并绑定随机本地回环端口（`port 0`），运行真实迁移与鉴权仪式，禁止连向开发服或生产实例；测试期间屏蔽未授权的外部网络请求。
2. **真实入口操作**：通过真实按钮、表单或公开 API 驱动行为，禁止用内部状态 setter 跳过用户路径；禁止用纯“端口打开”或“最终截图”冒充就绪与通过，必须断言可观测持久化副作用。
3. **单实例锁与原子清理**：用仓库内锁文件（记录 PID 与证据目录）防止并发测试互踩；在 `finally` 中仅清理进程、临时库与锁，**永久保留失败与成功证据**。
4. **防篡改收据（`receipt.json`）**：记录命令、退出码、工具版本、运行前后所有声明输入文件的 SHA-256 指纹（`inputStable`）及 Git dirty 状态；任何 `passed: false`、输入变动、缺失产物（日志/截图/状态 JSON/Trace ZIP）或被跳过的必测场景一律阻断通过。
5. **项目专属化封装**：落地到具体仓库时，将项目路由、命令和未覆盖边界沉淀为该仓库本地的 `.agents/skills/verify-<project>/SKILL.md`，随代码库一同演进，不放进全局通用技能目录。

## 资源导航

- [references/sweep-grid-template.md](references/sweep-grid-template.md)：决策空间穷举格的设计模板、阈值分桶方法、Oracle 写法与失败排查表。
- [references/tla-checklist.md](references/tla-checklist.md)：有界 TLA+ 建模清单、正/负向对照验收规范与 `Model → Code → Regression` 闭环模板。
- [references/toolchain-and-ci.md](references/toolchain-and-ci.md)：跨平台（含 Windows 便携 JRE）SHA-256 锁定工具链、独立证据运行器与路径过滤 CI 模板。
