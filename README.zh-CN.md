<p align="right">
  <a href="./README.md">English</a> | <strong>简体中文</strong> | <a href="./SKILL.md">SKILL.md</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/zh-CN/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/zh-CN/hero-light.svg">
    <img src="./assets/readme/zh-CN/hero-light.svg" width="100%" alt="otto-formal-verify 首屏总览：普鲁士蓝图风形式化门禁单，展示正向 Exit 0、安全 Exit 12 与活性 Exit 13 双负向对照，以及源码回归锚点">
  </picture>
</p>

**`otto-formal-verify` 是一个面向高风险状态机、多维策略引擎与并发持久化协议的验证设计 Skill。** 它按真实故障形态分流到最轻且充分的检查层——Sweep Grid 穷举、有界 TLA+ 双负向对照或隔离实证收据——并全部锚定回真实源码回归。

<p align="center">
  <a href="#解决什么问题">解决什么问题</a> |
  <a href="#三条验证路线">三条验证路线</a> |
  <a href="#三条硬红线">三条硬红线</a> |
  <a href="#快速开始">快速开始</a> |
  <a href="#使用示例">使用示例</a> |
  <a href="#能力边界数据与隐私">边界与隐私</a>
</p>

## 解决什么问题

高风险状态逻辑常死在普通单测看不到的角落：四维策略表漏掉一个组合分支、数据库未落盘就提前发出 Ack、超限毒丸消息引发无限断线重连，或写了一个绿灯常亮却抓不出任何缺陷的“空壳模型”。

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong>1. 按故障形态选最轻充分层</strong><br>
      单步纯策略走 <strong>Sweep Grid 穷举</strong>（零模型漂移）；多步并发与崩溃恢复走 <strong>Bounded TLA+</strong>；关键端到端路径走 <strong>隔离实证收据</strong>。
    </td>
    <td width="50%" valign="top">
      <strong>2. 强制负向对照，防空壳模型</strong><br>
      每个 TLA+ 模型都必须配齐正向基线（<code>Exit 0</code>）和至少 2 个故意报错的负向变异（安全 <code>Exit 12</code>、活性 <code>Exit 13</code>）。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>3. 双向锚定源码故障回归</strong><br>
      每条模型动作与不变量均映射到真实源码函数和故障注入单测，任何反例先写成必红单测再修代码。
    </td>
    <td width="50%" valign="top">
      <strong>4. 零污染工具链与路径 CI</strong><br>
      内置 <code>tla2tools.jar</code> 与 Windows x64 便携 JRE 的 SHA-256 锁定模板（不改 PATH）及按核心路径触发的 CI 配置。
    </td>
  </tr>
</table>

### 常规测试 vs `otto-formal-verify`

| 常见薄弱验证 | 使用 `otto-formal-verify` 后 |
| --- | --- |
| 对四维超时回收策略手挑 3 个示例单测。 | **路线 A（Sweep Grid）：** 按 `±1` 阈值分桶全量枚举真实代码，对照文档 Oracle 连跑两遍验幂等 + 3 个真实链路锚点。 |
| TLA+ 模型退出码为 `0`，却从未验证不变量真能拦住缺陷。 | **路线 B（Bounded TLA+）：** 强制验证 `Model.cfg` Exit `0`（队列清空）+ `FaultSafety` Exit `12` + `FaultLive` Exit `13`，拒绝解析错误或假绿变异。 |
| “手动点了一遍，截了张图看起来没问题。” | **路线 C（隔离实证收据）：** 独立临时库 + 随机回环端口 `0` 走真实入口，输出含前后 SHA-256（`inputStable`）的 `receipt.json` 与完整 Trace。 |

### 形式化门禁验收口径（路线 B）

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
    <img src="./assets/readme/zh-CN/routes-light.svg" width="100%" alt="otto-formal-verify 三路选型矩阵：路线 A Sweep Grid 穷举格、居中主卡片路线 B Bounded TLA+ 双负向对照、路线 C 隔离实证收据，共同落回源码故障回归闭环">
  </picture>
</p>

| 路线 | 适用场景 | 核心交付物 | 详细模板 |
| --- | --- | --- | --- |
| **路线 A：Sweep Grid** | 有限维度状态、阈值、超时、权限或路由的单步纯决策 | 阈值 `±1` 分桶全量枚举 + 独立文档契约 Oracle + 双跑验幂等 + 2–3 个真实锚点 | [references/sweep-grid-template.md](./references/sweep-grid-template.md) |
| **路线 B：Bounded TLA+** | 持久化先于 Ack、断线重放、幂等去重、租约防脑裂、毒丸防活锁 | 极小有限界 `.tla` + 1 正 2 负 `.cfg` + `Model -> Code -> Regression` 映射表 + 路径 CI | [references/tla-checklist.md](./references/tla-checklist.md) |
| **路线 C：隔离实证收据** | 关键浏览器、API、CLI 与持久化联动的端到端可审计验收 | 独立临时库 + 随机回环端口 `0` + 真实入口操作 + 含 `inputStable` 的 `receipt.json` | [SKILL.md](./SKILL.md) |

## 三条硬红线

> [!IMPORTANT]
> **禁止制造假绿灯，诚实声明证明边界。** 绝不靠缩小边界、删减不变量、加强公平性假设、弱化 Oracle 或静默重试把失败洗绿。每份验证说明都必须明文列出覆盖行为与未覆盖层（有限界 TLC 是设计检查，不是源码精化证明）。

1. **诚实声明证明边界**：有限界 TLC 只检查有限设计模型；Sweep Grid 只验证单步决策结构；隔离夹具不等于生产真凭据验收。
2. **策略变更与缺陷修复分离**：业务契约本身有意调整时，必须单独评审并同步更新文档注释、模型/Oracle 与源码。
3. **每个反例必须落回源码回归**：保留原始 Trace -> 定位首个非法迁移 -> 映射到源码函数 -> 先补一条必红故障注入单测 -> 修复后双层复验。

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

**方式三：手动克隆**到项目 `.agents/skills/` 目录：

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

**完成判定**：输出明确的路线选择、假设与排除项清单，以及可直接落地的 Sweep Grid 维度/Oracle 规范或「1 正 2 负」TLA+ 配置与 `Model -> Code -> Regression` 映射表。

> [!TIP]
> 日常提交与 PR 代码审查建议从配套的 [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review) 入口启动——它会自动探测项目中的 `formal/*.tla` 与 `verify-*` 资产，在协议改动缺少验证时提示衔接本 Skill。

## 使用示例

- **路线 A（超时回收 Sweep Grid）**：`请用 otto-formal-verify（路线 A）为定时回收函数设计穷举测试：阈值按 ±1 分钟分桶，从规格文档转写 Oracle（不照抄源码 if/else），每格连跑两遍验幂等并补 3 个 Realism Anchors。`
- **路线 B（落盘先于 Ack 有界 TLA+）**：`请用 otto-formal-verify（路线 B）给事件重放与累积 Ack 建有界 TLA+ 模型，配套 ack-before-persist（Exit 12）与 poison-event（Exit 13）负向对照，并接上 SHA-256 锁定运行器与路径过滤 CI。`
- **路线 C（防篡改端到端收据）**：`请用 otto-formal-verify（路线 C）把核心下单冒烟流程改造成独立回环夹具，输出带前后 SHA-256（inputStable）的 receipt.json 并在失败时留存日志、状态 JSON 与 Trace。`

<details>
<summary><strong>跨平台 TLA+ 工具链锁定与路径过滤 CI 结构</strong></summary>

[references/toolchain-and-ci.md](./references/toolchain-and-ci.md) 提供了零全局污染的完整结构：

- `scripts/verification/toolchain.json`：锁定 `tla2tools.jar` 与 Windows x64 便携 Temurin 17 JRE 的 URL 与 SHA-256，校验失败直接中止（Fail-Closed）。
- `scripts/verification/setup-tla.mjs` 与 `run-tla.mjs` 严格分离：前者显式下载校验，后者纯离线跑正/负对照。
- 每次运行将模型/配置快照、日志、反例 Trace 与含 `inputStable` 的 `summary.json` 写入 `.verification/evidence/formal-<uuid>/`，`finally` 仅清理临时 `-metadir` 状态缓存。
- `.github/workflows/formal-verification.yml` 仅在 `formal/**`、验证脚本或映射到的核心源码变更时触发，免密钥、十几秒内跑完并上传证据。

</details>

## 能力边界、数据与隐私

- **无需密钥，默认离线无外传**：本 Skill 为纯设计方法论与模板，不会将仓库代码或日志发送到任何外部服务；仅当你选用路线 B 并主动执行 `setup-tla` 时，才会从 GitHub Releases 下载经 SHA-256 校验的开源工具（`tla2tools.jar` / 便携 JRE），模型检查本身完全离线执行。
- **平台与宿主兼容**：宿主中立（不依赖子 Agent 或专属插件）；TLA+ 工具链与便携 JRE 结构已在 Windows 验证，macOS/Linux 使用标准 `JAVA_HOME`、待实机验证。
- **不用于常规增删改查或日常代码审查**：日常提交与 PR 审查请交给配套技能 [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review)；仅当存在组合爆炸、并发恢复协议或高风险端到端验收需求时启用本 Skill。
- **项目专属验证脚本留在目标仓库内**：本全局 Skill 提供通用方法论与模板；落地到具体项目后，请将项目专属的路由、Schema 和运行命令放进该仓库的 `.agents/skills/verify-<project>/SKILL.md` 随代码一起版本化。

## 目录结构

```text
otto-formal-verify/
├── SKILL.md                         # 三路选型矩阵、三条硬红线与各路线完成标准
├── README.md                        # 英文首页
├── README.zh-CN.md                  # 简体中文首页
├── LICENSE                          # MIT 许可证
├── assets/readme/                   # 亮/暗自适应纯 SVG（en 与 zh-CN）
└── references/
    ├── sweep-grid-template.md       # 路线 A：±1 分桶、文档契约 Oracle、双跑幂等与真实锚点
    ├── tla-checklist.md             # 路线 B：有限界范围、三套必备 .cfg 与反例五步闭环
    └── toolchain-and-ci.md          # SHA-256 锁定工具链、便携 JRE 与路径过滤 CI 模板
```

## 许可证

本项目采用 [MIT License](./LICENSE) 开源。配套日常代码审查入口：[otto-code-review](https://github.com/Isaac-ingrid/otto-code-review)。
