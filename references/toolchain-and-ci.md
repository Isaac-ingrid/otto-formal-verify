# 跨平台 TLA+ 工具链锁定、证据运行器与 CI 模板

本指南总结了一套**零全局污染、Windows/Linux/macOS 通用、SHA-256 Fail-Closed 校验、自动留存证据**的 TLA+ 工程化接入方案。

## 1. 推荐目录结构

```text
<repo>/
├── formal/
│   ├── README.md                  # 范围、假设、Model->Code->Regression 映射表
│   ├── <Model>.tla                # 主 TLA+ 规范
│   ├── <Model>.cfg                # 正向基线（期望 Exit 0）
│   ├── <FaultSafety>.cfg          # 安全性负向对照（期望 Exit 12）
│   └── <FaultLiveness>.cfg        # 活性负向对照（期望 Exit 13）
├── scripts/verification/
│   ├── toolchain.json             # 锁定版本、URL 与 SHA-256
│   ├── toolchain.mjs              # 校验本地缓存、解析 Java 路径（优先项目环境变量/便携 JRE）
│   ├── setup-tla.mjs              # 显式下载与校验安装（与离线校验严格分离）
│   ├── run-tla.mjs                # 跑正/负对照、留存快照与 summary.json、清理 state scratch
│   └── verification.test.mjs      # 运行器结果判定逻辑自测（验证假绿灯/解析错误必判 FAIL）
├── .cache/verification/           # gitignored：tla2tools.jar 与 Windows 便携 JRE
└── .verification/evidence/        # gitignored：每次运行的不可变证据目录
```

## 2. `toolchain.json`：锁定版本与 SHA-256（Fail-Closed）

- 显式下载与离线检查必须分成两个脚本（`setup-tla.mjs` vs `run-tla.mjs`），避免检查阶段偷偷联网。
- 所有下载产物（`tla2tools.jar` 与 Windows x64 便携 Temurin JRE）都用 SHA-256 锁定；校验不通过直接报错中止，**禁止为了绕过校验而顺手改哈希**，工具升级必须单独评审。
- 下方 JSON 中的版本号与 SHA-256 为已核验的**参考快照示例**；落地到新项目时，请按目标项目选用的官方 Release 资产自行核对并锁定哈希。

```json
{
  "tla": {
    "release": "v1.7.4",
    "url": "https://github.com/tlaplus/tlaplus/releases/download/v1.7.4/tla2tools.jar",
    "sha256": "936a262061c914694dfd669a543be24573c45d5aa0ff20a8b96b23d01e050e88",
    "filename": "tla2tools-1.7.4.jar"
  },
  "windowsJre": {
    "version": "17.0.21+9",
    "url": "https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21%2B9/OpenJDK17U-jre_x64_windows_hotspot_17.0.21_9.zip",
    "sha256": "fe4656bd78fb09812dc38c49da777f79cc33e7ee435a254be82f9e7f40d9d117",
    "directory": "jdk-17.0.21+9-jre"
  }
}
```

Windows 无全局 Java 时，由 `setup-tla.mjs --java` 解压便携 JRE 到 `.cache/verification/java/`，**不修改系统 PATH、不安装全局软件**；macOS/Linux 通过 `JAVA_HOME` 或自定义 `VERIFY_JAVA` 指定 Java 17+。

## 3. `run-tla.mjs` 核心设计要点

1. **确定性参数**：固定 `-workers 1 -seed 0 -fp 0` 并显式传 `-metadir <临时 scratch 目录>`。
2. **精准判定 `accepted(test, result)`**：
   - 正向用例：`status === 0` 且 stdout 匹配 `Model checking completed. No error has been found.` **且** 匹配 `0 states left on queue`；
   - 负向用例：`status === expectedExit`（12 或 13）且 stdout 匹配**目标不变量/时序属性名称** **且** 包含 `State 1:` 轨迹。
3. **证据留存与清理分离**：
   - 每次运行建唯一目录 `.verification/evidence/formal-<uuid>/`，每个用例拷贝当次 `.tla` 与 `Model.cfg` 快照、保存完整 `tlc.log` 与反例 `_TTrace_*.tla`；
   - `finally` 中**只删 `-metadir` 状态缓存**，绝不删证据目录；
   - 运行前后分别对所有声明输入文件计算 SHA-256，写入 `summary.json` 的 `inputs` 与 `inputStable`，若运行期间文件发生改动直接判 `passed: false`。

## 4. 路径过滤 GitHub Actions 模板

把形式化检查挂在独立工作流上，**只监听模型文件、验证脚本与映射到的核心协议源码**，无需 `npm install`、无需个人密钥、十几秒内即可跑完并归档证据：

```yaml
name: Formal model check

on:
  workflow_dispatch:
  pull_request:
    paths:
      - 'formal/**'
      - 'scripts/verification/**'
      # 按 formal/README.md 映射表列出受保护的核心源码与回归测试：
      - 'src/protocol/**'
      - 'test/protocol-contract.*'
      - '.github/workflows/formal-verification.yml'

permissions:
  contents: read

jobs:
  tlc:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - run: node --test scripts/verification/verification.test.mjs
      - run: node scripts/verification/setup-tla.mjs
      - run: node scripts/verification/run-tla.mjs
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: formal-model-evidence
          path: .verification/evidence/
          if-no-files-found: ignore
```

> 说明：建议在 `.gitignore` 中加入 `.cache/verification/` 和 `.verification/`，确保缓存与本地证据不被误提交进仓库。
