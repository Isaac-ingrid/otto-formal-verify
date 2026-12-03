<p align="right">
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a> | <a href="./SKILL.md">SKILL.md</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/en/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/en/hero-light.svg">
    <img src="./assets/readme/en/hero-light.svg" width="100%" alt="otto-formal-verify hero showing Prussian blueprint proof gate with baseline Exit 0, mandatory Safety Exit 12 and Liveness Exit 13 negative controls, and code regression anchors">
  </picture>
</p>

**`otto-formal-verify` is a verification-design skill for AI coding agents handling high-risk state machines, policy matrices, and concurrent persistence protocols.** It routes each failure class to the lightest sufficient check—Sweep Grids, Bounded TLA+ with negative controls, or tamper-evident isolated receipts—anchored directly to real code regressions.

<p align="center">
  <a href="#why-it-exists">Why It Exists</a> |
  <a href="#three-verification-routes">Three Routes</a> |
  <a href="#non-negotiable-rules">Core Rules</a> |
  <a href="#quick-start">Quick Start</a> |
  <a href="#examples">Examples</a> |
  <a href="#boundaries-privacy--data">Boundaries &amp; Data</a>
</p>

## Why It Exists

High-risk state logic fails in corners ordinary unit tests miss: one untested combination across four policy dimensions, an acknowledgment sent before durable storage flush, an oversized payload looping reconnects forever, or a formal model that stays green only because its invariants were never tested against a broken mutant.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong>1. Match Rigor to Failure Mode</strong><br>
      Use exhaustive <strong>Sweep Grids</strong> for single-step policies (zero model drift), <strong>Bounded TLA+</strong> for multi-step races, and <strong>Isolated Receipts</strong> for critical E2E flows.
    </td>
    <td width="50%" valign="top">
      <strong>2. Mandatory Negative Controls</strong><br>
      Every TLA+ model pairs its passing baseline (<code>Exit 0</code>) with at least two broken mutants that must fail with exact traces (<code>Exit 12</code> safety, <code>Exit 13</code> liveness).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>3. Bidirectional Code Anchors</strong><br>
      Every modeled action and invariant maps to real source functions and fault-injection tests so counterexamples become failing code tests before fixes land.
    </td>
    <td width="50%" valign="top">
      <strong>4. Zero-Pollution Toolchain &amp; CI</strong><br>
      Includes SHA-256 fail-closed pinning for <code>tla2tools.jar</code> and portable Windows x64 JRE caching under <code>.cache/verification/</code> plus path-filtered CI YAML.
    </td>
  </tr>
</table>

### Ad-Hoc Checks vs `otto-formal-verify`

| Common Weak Verification | With `otto-formal-verify` |
| --- | --- |
| 3 hand-picked unit tests on a 4-dimension timeout policy. | **Route A (Sweep Grid):** enumerates every `±1` threshold bucket against a doc-transcribed oracle twice (idempotency) + 3 realism anchors. |
| A TLA+ spec runs and exits `0`, with no proof the invariants can catch a fault. | **Route B (Bounded TLA+):** enforces `Baseline` Exit `0` (`0 states left`) + `FaultSafety` Exit `12` + `FaultLiveness` Exit `13`, rejecting parser errors or green mutants. |
| "Manual test passed — here is a screenshot." | **Route C (Isolated Receipt):** runs temp DB + loopback `port 0` through real UI/API, saving `receipt.json` with before/after SHA-256 (`inputStable`) and full traces. |

### Required Proof Gate Matrix (Route B)

| Config | Required Exit | Required Evidence | Meaning |
| --- | :---: | --- | --- |
| `Model.cfg` | `0` | `0 states left on queue`, safety &amp; liveness pass | Finite bounded design holds across all reachable states |
| `FaultSafety.cfg` | `12` | Named invariant violation + `State 1:` trace | Proves model catches safety ordering bugs (e.g., ack before persist) |
| `FaultLiveness.cfg` | `13` | Named temporal violation + `State 1:` trace | Proves model catches livelocks (e.g., poison-message retry cycles) |

## Three Verification Routes

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/en/routes-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/en/routes-light.svg">
    <img src="./assets/readme/en/routes-light.svg" width="100%" alt="Three verification routes: Route A Sweep Grid for single-step policies, focal Route B Bounded TLA+ with negative controls for concurrent protocols, and Route C Isolated Receipt for end-to-end flows">
  </picture>
</p>

| Route | Use When | Core Deliverable | Template |
| --- | --- | --- | --- |
| **Route A: Sweep Grid** | Single-step decision over finite states &amp; thresholds (reaping, quotas, permissions, routing) | Exhaustive `±1` bucket test, doc-contract oracle run twice for idempotency, + 2–3 realism anchors | [references/sweep-grid-template.md](./references/sweep-grid-template.md) |
| **Route B: Bounded TLA+** | Multi-step interleaving, crash/reconnect ordering, idempotent replay, leases, poison queues | Small finite `.tla` + 1 baseline &amp; 2 negative-control `.cfg`s + `Model -> Code -> Regression` map + path CI | [references/tla-checklist.md](./references/tla-checklist.md) |
| **Route C: Isolated Receipt** | Critical browser/API/CLI flows needing auditable proof | Temp DB + loopback `port 0`, real UI/API actions, `receipt.json` (`inputStable`), retained logs &amp; traces | [SKILL.md](./SKILL.md) |

## Non-Negotiable Rules

> [!IMPORTANT]
> **Zero fake greens &amp; honest proof bounds.** Never shrink model bounds, drop invariants, strengthen fairness, weaken contract oracles, or silently retry flaky runs to force green. Every verification doc must declare both covered behavior and excluded layers (finite TLC is a bounded design check, not a full source refinement proof).

1. **State proof bounds honestly:** Bounded TLC checks a finite design model; Sweep Grids verify single-step decision structure; isolated fixtures do not replace live production acceptance.
2. **Keep policy changes separate from bug fixes:** Intentional contract edits require independent review across spec comments, model/oracle, and source together.
3. **Close every counterexample in real code:** Preserve the raw trace -> locate the first invalid transition -> map to source -> add a failing fault-injection test -> fix -> re-run code anchors and positive/negative model checks.

## Quick Start

**Requirements:** Any repository with high-risk state, policy, or protocol code. **No extra configuration or API keys are required.** Route A reuses your existing test runner; Route B requires Java 17+ (or the portable Windows x64 JRE setup in [references/toolchain-and-ci.md](./references/toolchain-and-ci.md)) and `tla2tools.jar`.

### 1. Install the skill

**Option A — Ask your agent (easiest):**

```text
Please install this skill: https://github.com/Isaac-ingrid/otto-formal-verify
```

**Option B — Install via CLI** (optional installer; `npx` requires Node.js, the skill itself does not):

```bash
npx skills add Isaac-ingrid/otto-formal-verify
```

**Option C — Manual clone** into `.agents/skills/`:

```bash
git clone https://github.com/Isaac-ingrid/otto-formal-verify.git .agents/skills/otto-formal-verify
```

### 2. Run your first route triage

Point your agent at one concrete high-risk module in your repository:

```text
Use otto-formal-verify on src/queue/delivery.ts and src/queue/ack.ts.
Decide whether Route A (Sweep Grid) or Route B (Bounded TLA+) fits,
state explicit scope and exclusions, and scaffold the model/test plan with negative controls.
```

**Done when:** the agent outputs a route decision with explicit assumptions and exclusions, plus either a runnable Sweep Grid spec or a bounded `.tla` design with 1 baseline config, 2 failing negative-control configs, and a `Model -> Code -> Regression` table.

> [!TIP]
> For routine daily diffs and PRs, start with the companion [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review) skill—it automatically probes for `formal/*.tla` and `verify-*` assets and escalates here when a protocol change lacks proof.

## Examples

- **Route A (Sweep Grid for a timeout/reaping policy):** `Use otto-formal-verify (Route A) on sweepWorkers(). Bucket thresholds at +/-1 minute, transcribe the oracle from our spec doc (not the code's if/else), run each cell twice for idempotency, and add 3 realism anchors.`
- **Route B (Bounded TLA+ for persist-before-ack delivery):** `Use otto-formal-verify (Route B) to model outbox replay and cumulative ack. Keep bounds small for second-scale TLC, add ack-before-persist (Exit 12) and poison-payload (Exit 13) controls, and wire a SHA-256 pinned runner + path-filtered CI.`
- **Route C (Tamper-evident E2E evidence):** `Use otto-formal-verify (Route C) to wrap our checkout flow in an isolated loopback fixture that emits receipt.json (inputStable) and retains logs, state JSON, and traces on failure.`

<details>
<summary><strong>Cross-platform TLA+ toolchain &amp; path-filtered CI layout</strong></summary>

[references/toolchain-and-ci.md](./references/toolchain-and-ci.md) details a zero-global-pollution layout:

- `scripts/verification/toolchain.json` pins release URLs and SHA-256 checksums for `tla2tools.jar` and a portable Windows x64 Temurin 17 JRE (fails closed on hash mismatch).
- `scripts/verification/setup-tla.mjs` handles explicit downloads only; `run-tla.mjs` runs strictly offline.
- Each run writes exact `.tla` / `.cfg` snapshots, logs, counterexample traces, and `summary.json` (`inputStable`) into `.verification/evidence/formal-<uuid>/`, deleting only disposable TLC `-metadir` scratch in `finally`.
- `.github/workflows/formal-verification.yml` triggers only when `formal/**`, verification scripts, or mapped protocol source files change.

</details>

## Boundaries, Privacy & Data

- **No extra keys & offline-first execution:** Pure design methodology and templates; sends zero repository data to third-party services. Network access occurs only if you adopt the optional Route B `setup-tla` script and explicitly run it to fetch SHA-256 verified open-source binaries (`tla2tools.jar` / Temurin JRE) from GitHub Releases; model checking itself runs offline.
- **Platform & host compatibility:** Host-neutral (requires no subagents or proprietary tools). The TLA+ runner and portable JRE layout are verified on Windows; macOS and Linux rely on standard `JAVA_HOME` and are pending live verification.
- **Not for routine CRUD or daily diff reviews:** Use [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review) for standard code review; invoke `otto-formal-verify` when combinatorial policies, concurrency/recovery protocols, or high-stakes E2E proof justify dedicated verification.
- **Project-specific runners stay in target repos:** Keep repo-specific routes and schemas inside each target repo's `.agents/skills/verify-<app>/SKILL.md` rather than in global skills.

## Repository Layout

```text
otto-formal-verify/
├── SKILL.md                         # Three-route decision matrix, three red lines & completion criteria
├── README.md                        # English homepage
├── README.zh-CN.md                  # Chinese homepage
├── LICENSE                          # MIT License
├── assets/readme/                   # Adaptive Light/Dark pure SVGs (en & zh-CN)
└── references/
    ├── sweep-grid-template.md       # Route A: ±1 buckets, contract oracle, 2x run & realism anchors
    ├── tla-checklist.md             # Route B: finite bounds, 3 required .cfgs & regression loop
    └── toolchain-and-ci.md          # SHA-256 pinned toolchain, portable JRE & path-filtered CI YAML
```

## License

Released under the [MIT License](./LICENSE). Companion daily review skill: [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review).
