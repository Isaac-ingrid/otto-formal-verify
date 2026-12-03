<p align="right">
  <a href="./README.md">English</a> | <strong>简体中文</strong> | <a href="./SKILL.md">SKILL.md</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh-CN/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/zh-CN/hero-light.svg">
    <img src="./assets/readme/zh-CN/hero-light.svg" width="100%" alt="otto-formal-verify 首屏总览：展示有界 TLA+ 正向基线、安全与活性双负向对照退出码门禁，以及反例到源码故障注入回归的闭环">
  </picture>
</p>

**`otto-formal-verify` 是一个面向高风险状态机、多维策略引擎与并发持久化协议的通用验证设计 Skill。** 它拒绝到处滥用 TLA+，也不满足于手挑几个示例单测，而是按真实故障形态分流到最轻且充分的检查层——决策空间穷举（Sweep Grid）、有界 TLA+ 配强制负向对照，或带 SHA-256 收据的隔离实证夹具——并把每条属性双向锚定到真实源码回归。

<p align="center">
  <a href="#解决什么问题">解决什么问题</a> |
  <a href="#三条验证路线">三条验证路线</a> |
  <a href="#三条硬红线">三条硬红线</a> |
  <a href="#快速开始">快速开始</a> |
  <a href="#使用示例">使用示例</a> |
  <a href="#能力边界数据与隐私">边界与隐私</a>
</p>

## 解决什么问题

高风险状态逻辑常死在普通单测几乎覆盖不到的角落：四维策略表里漏掉一个组合分支、数据库尚未落盘就提前发出 Ack、超限毒丸消息触发无限断线重连，或者写了一个看起来绿灯常亮、实则抓不出任何缺陷的“空壳形式化模型”。

`otto-formal-verify` 把高可靠验证方法沉淀为可跨项目复用的工程模板：

- **按故障形态选最轻充分层**：无多步异步交错的纯决策逻辑走 **Sweep Grid 穷举单测**（直接跑真实源码，零模型漂移）；存在乱序、重放与崩溃恢复的协议走 **Bounded TLA+**；关键浏览器/API/CLI 路径走 **隔离实证夹具**。
- **强制负向对照，杜绝假绿灯模型**：每个 TLA+ 模型都必须同时配置 1 个正向基线（Exit `0` 且状态队列清空）和至少 2 个故意注入缺陷的负向配置（安全违例 Exit `12`、活性违例 Exit `13`），解析错误、超时或负向意外变绿一律判失败。
- **建立 `Model -> Code -> Regression` 双向锚点**：每个模型动作和不变量都映射到具体源码函数与故障注入回归测试；任何反例 Trace 必须先写成必红代码回归单测再修代码。
- **零污染跨平台工具链与 CI 模板**：内置 `toolchain.json` SHA-256 锁定（Fail-Closed）、Windows x64 便携 JRE 本地缓存（不改系统 PATH）、不可变证据目录留存，以及按受保护源码路径触发的 GitHub Actions 模板。

### 形式化门禁验收口径（路线 B）

运行器必须严格校验退出码、目标违例名称与反例轨迹，禁止把语法报错当成负向通过：

| 配置文件 | 必须退出码 | 必须命中证据 | 验收含义 |
| --- | :---: | --- | --- |
| `Model.cfg` | `0` | 日志含 `0 states left on queue`，安全与活性全通过 | 有界设计模型在全部可达状态成立 |
| `FaultSafety.cfg` | `12` | 命中预期安全不变量名 + `State 1:` 反例轨迹 | 证明破坏关键顺序（如先 Ack 后落盘）必被拦住 |
| `FaultLiveness.cfg` | `13` | 命中预期活性属性名 + `State 1:` 反例轨迹 | 证明出现毒丸死循环或活锁时检查不会失灵 |

## 三条验证路线

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh-CN/routes-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/zh-CN/routes-light.svg">
    <img src="./assets/readme/zh-CN/routes-light.svg" width="100%" alt="otto-formal-verify 三路选型矩阵：路线 A Sweep Grid 穷举格、路线 B Bounded TLA+ 双负向对照、路线 C 隔离实证收据，汇聚到统一的源码回归闭环">
  </picture>
</p>

| 路线 | 适用场景 | 核心交付物 | 详细模板 |
| --- | --- | --- | --- |
| **路线 A：Sweep Grid** | 有限维度状态、阈值、超时、权限或路由的单步纯决策 | 阈值 `±1` 分桶全量枚举 + 独立文档契约 Oracle + 连续跑两遍验幂等 + 2–3 个真实链路锚点 | [references/sweep-grid-template.md](./references/sweep-grid-template.md) |
| **路线 B：Bounded TLA+** | 持久化先于 Ack、断线重放、幂等去重、租约防脑裂、毒丸防活锁 | 极小有限界 `.tla` + 1 正 2 负 `.cfg` + `Model -> Code -> Regression` 映射表 + 路径过滤 CI | [references/tla-checklist.md](./references/tla-checklist.md) |
| **路线 C：隔离实证收据** | 关键浏览器、API、CLI 与持久化联动的端到端可审计验收 | 独立临时库 + 随机回环端口 `0` + 真实入口操作 + 含前后 SHA-256 指纹（`inputStable`）的 `receipt.json` | [SKILL.md](./SKILL.md) |

## 三条硬红线

1. **诚实声明证明边界**：有限界 TLC 只检查有限设计模型，不是目标语言精化证明；Sweep Grid 只验证单步决策结构，不替代跨步并发测试；隔离夹具不等于生产真凭据验收。每份验证说明必须写清「覆盖了什么」与「未覆盖什么」。
2. **禁止制造假绿灯**：绝不靠缩小边界、删减不变量、加强公平性假设、弱化 Oracle 或静默重试把失败洗绿。策略本身有意调整时，必须单独评审并同步更新文档契约、模型/Oracle 与源码。
3. **每个反例必须落回源码回归**：保留原始 Trace -> 定位首个非法迁移 -> 对照映射表找到源码函数 -> 先补一条必红故障注入单测 -> 修复后双层复验。

## 快速开始

**前置条件**：任意包含高风险策略、状态机或协议代码的项目。**默认无需任何额外配置或 API Key。** 路线 A 直接复用项目现有测试框架；路线 B 需要 Java 17+（Windows x64 无全局 Java 时可按 [references/toolchain-and-ci.md](./references/toolchain-and-ci.md) 自动拉取便携 JRE）与 `tla2tools.jar`。

### 1. 安装 Skill

**方式一：直接让 Agent 安装（推荐）**

```text
请帮我安装这个 Skill：https://github.com/Isaac-ingrid/otto-formal-verify
```

**方式二：命令行安装**（可选安装方式；仅 `npx` 本身依赖 Node.js，本 Skill 运行不依赖 Node.js）：

```bash
npx skills add Isaac-ingrid/otto-formal-verify
```

**方式三：手动克隆**到项目的 `.agents/skills/` 目录：

```bash
git clone https://github.com/Isaac-ingrid/otto-formal-verify.git .agents/skills/otto-formal-verify
```

### 2. 对一个高风险模块做首次选型

指定仓库里一个关键策略或协议模块，让 Agent 按本 Skill 选型并搭骨架：

```text
请用 otto-formal-verify 分析 src/queue/delivery.ts 和 src/queue/ack.ts。
先判断该走路线 A（Sweep Grid）还是路线 B（Bounded TLA+），
明文列出覆盖边界与排除项，并输出带负向对照与源码回归映射的落地方案。
```

**完成判定**：输出明确的路线选择、覆盖与未覆盖边界清单，以及可直接落地的 Sweep Grid 维度/Oracle 规范或「1 正 2 负」TLA+ 配置与 `Model -> Code -> Regression` 映射表。

## 使用示例

### 为超时清理/回收策略编写决策空间穷举格

```text
请用 otto-formal-verify（路线 A）为定时回收决策函数设计 Sweep Grid 穷举测试：
所有时间阈值按 ±1 分钟分桶，从规格文档独立转写 Oracle（不照抄源码 if/else），
每个格连续执行两遍验证幂等，并补 3 个走真实业务入口的 Realism Anchors。
```

### 为落盘先于 Ack 的可靠投递协议建有界 TLA+

```text
请用 otto-formal-verify（路线 B）给事件重放与累积 Ack 协议建有界 TLA+ 模型。
保持极小有限界让 TLC 秒级清空队列，配套 ack-before-persist（Exit 12）和
poison-event（Exit 13）两个负向对照，并接上 SHA-256 工具链锁定脚本与路径过滤 CI。
```

### 为关键端到端流程补防篡改证据收据

```text
请用 otto-formal-verify（路线 C）把核心下单冒烟流程改造成独立回环夹具，
生成带运行前后输入 SHA-256（inputStable）的 receipt.json，并在失败时完整保留日志、状态 JSON 与 Trace。
```

## 能力边界、数据与隐私

- **无需密钥，默认离线无外传**：本 Skill 为纯设计方法论与模板，不会将仓库代码或日志发送到任何外部服务；仅当你选用路线 B 并主动执行 `setup-tla` 时，才会从 GitHub Releases 下载经 SHA-256 校验的开源工具（`tla2tools.jar` / 便携 JRE），模型检查本身完全离线执行。
- **平台与宿主兼容**：宿主中立（不依赖子 Agent 或专属插件）；TLA+ 工具链与便携 JRE 结构已在 Windows 验证，macOS/Linux 使用标准 `JAVA_HOME`、待实机验证。
- **不用于常规增删改查或日常代码审查**：日常提交与 PR 审查请交给配套技能 [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review)；仅当存在组合爆炸、并发恢复协议或高风险端到端验收需求时启用本 Skill。
- **不宣称源码级数学精化证明**：有界模型检查用于尽早暴露协议设计缺陷，必须在 `formal/README.md` 写明有限界、弱公平性假设与未建模层。
- **项目专属验证脚本留在目标仓库内**：本全局 Skill 提供通用方法论与模板；落地到具体项目后，请将项目专属的路由、Schema 和运行命令放进该仓库的 `.agents/skills/verify-<project>/SKILL.md` 随代码一起版本化。

<details>
<summary><strong>跨平台 TLA+ 工具链锁定与路径过滤 CI 结构</strong></summary>

[references/toolchain-and-ci.md](./references/toolchain-and-ci.md) 提供了不污染本机环境的完整落地结构：

- `scripts/verification/toolchain.json`：锁定 `tla2tools.jar` 与 Windows x64 便携 Temurin 17 JRE 的下载 URL 与 SHA-256，校验失败直接中止（Fail-Closed）。
- `scripts/verification/setup-tla.mjs` 与 `run-tla.mjs` 严格分离：前者负责显式下载校验，后者离线执行正/负对照。
- 每次运行将模型/配置快照、完整日志、反例 Trace 与含 `inputStable` 的 `summary.json` 写入 `.verification/evidence/formal-<uuid>/`，`finally` 仅清理临时状态缓存。
- `.github/workflows/formal-verification.yml` 仅在 `formal/**`、验证脚本或映射到的核心源码变更时触发，免密钥、十几秒内完成并上传证据产物。

</details>

## 目录结构

| 路径 | 职责 |
| --- | --- |
| [SKILL.md](./SKILL.md) | 主技能指令：三路选型矩阵、三条硬红线与各路线完成标准 |
| [references/sweep-grid-template.md](./references/sweep-grid-template.md) | 路线 A 模板：阈值 `±1` 分桶、文档契约 Oracle、幂等双跑、Realism Anchors 与失败 4 分支排查表 |
| [references/tla-checklist.md](./references/tla-checklist.md) | 路线 B 清单：有界建模范围、三套必备 `.cfg`、`Model -> Code -> Regression` 与反例五步闭环 |
| [references/toolchain-and-ci.md](./references/toolchain-and-ci.md) | 跨平台 SHA-256 工具链锁定、Windows 便携 JRE、防篡改证据运行器与路径过滤 CI 模板 |

## 配套技能与许可证

- 配套日常代码审查入口：[otto-code-review](https://github.com/Isaac-ingrid/otto-code-review)
- 开源协议：[MIT](./LICENSE)
