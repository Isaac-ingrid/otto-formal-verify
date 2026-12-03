<p align="right">
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a> | <a href="./SKILL.md">SKILL.md</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/en/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/en/hero-light.svg">
    <img src="./assets/readme/en/hero-light.svg" width="100%" alt="otto-formal-verify hero showing bounded TLA+ baseline plus mandatory safety and liveness negative controls and the counterexample-to-regression bridge">
  </picture>
</p>

**`otto-formal-verify` is a verification-design skill for AI coding agents working on high-risk state machines, multi-dimensional policy engines, and concurrent persistence protocols.** Instead of reaching for TLA+ everywhere or settling for hand-picked unit tests, it routes each failure class to the lightest check that actually catches bugs—Decision-Space Sweep Grids, Bounded TLA+ models with mandatory negative controls, or tamper-evident isolated journeys—and anchors every property to real code regressions.

<p align="center">
  <a href="#why-it-exists">Why It Exists</a> |
  <a href="#three-verification-routes">Three Routes</a> |
  <a href="#non-negotiable-rules">Core Rules</a> |
  <a href="#quick-start">Quick Start</a> |
  <a href="#examples">Examples</a> |
  <a href="#boundaries-privacy--data">Boundaries &amp; Data</a>
</p>

## Why It Exists

High-risk state logic breaks in ways ordinary unit tests rarely see: a forgotten combination across four policy dimensions, an acknowledgment sent before a durable database write, an oversized payload causing an endless reconnect cycle, or a formal model that stays green only because its invariants were never exercised against a broken mutation.

`otto-formal-verify` turns formal verification discipline into concrete, reusable engineering patterns:

- **Match rigor to the failure mode:** Single-step policy matrices use an exhaustive **Sweep Grid** against real code (zero model drift); multi-step concurrency and crash recovery use **Bounded TLA+**; critical UI/API paths use **Isolated Journeys** with retained artifacts.
- **Negative controls block "always-green" models:** Every TLA+ setup must pair its passing baseline (`Exit 0`, queue empty) with at least two deliberately mutated configs that fail with the exact expected exit codes and counterexample traces (safety violation `Exit 12`, liveness violation `Exit 13`).
- **Bidirectional `Model -> Code -> Regression` anchors:** Every modeled action and invariant maps to concrete source functions and fault-injection tests, so a counterexample trace turns directly into a failing code regression before any fix lands.
- **Zero-pollution toolchain blueprints:** Includes SHA-256 fail-closed pinning for `tla2tools.jar` and portable Windows x64 JRE caching under `.cache/verification/`, keeping global PATH untouched, plus path-filtered GitHub Actions templates.

### Expected Proof Gate Output (Route B)

A valid Bounded TLA+ runner never treats a parser error, timeout, or green mutant as a pass:

| Config | Required Exit | Required Evidence | Meaning |
| --- | :---: | --- | --- |
| `Model.cfg` | `0` | `0 states left on queue`, safety & liveness pass | Finite bounded design holds |
| `FaultSafety.cfg` | `12` | Named invariant violation + `State 1:` trace | Proves model catches safety ordering bugs (e.g., ack before persist) |
| `FaultLiveness.cfg` | `13` | Named temporal violation + `State 1:` trace | Proves model catches livelocks (e.g., poison-message retry loops) |

## Three Verification Routes

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/en/routes-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/en/routes-light.svg">
    <img src="./assets/readme/en/routes-light.svg" width="100%" alt="Three verification routes in otto-formal-verify: Route A Sweep Grid, Route B Bounded TLA+ with negative controls, Route C Isolated Receipt, all feeding a shared code regression loop">
  </picture>
</p>

| Route | Use When | Deliverable | Template |
| --- | --- | --- | --- |
| **Route A: Sweep Grid** | Pure single-step decision over finite states & thresholds (reaping, quotas, permissions, routing) | Exhaustive test over `±1` threshold buckets, contract-derived oracle run twice for idempotency, plus 2–3 realism anchors | [references/sweep-grid-template.md](./references/sweep-grid-template.md) |
| **Route B: Bounded TLA+** | Multi-step interleaving, crash/reconnect ordering, idempotent replay, leases, poison-event queues | Finite `.tla` model + passing baseline + 2 failing negative-control `.cfg`s + `Model -> Code -> Regression` map + path-filtered CI | [references/tla-checklist.md](./references/tla-checklist.md) |
| **Route C: Isolated Receipt** | Critical browser/API/CLI journeys needing auditable proof | Temp DB + loopback `port 0` fixture driving real UI/API, `receipt.json` with before/after input SHA-256 (`inputStable`), retained logs & traces | [SKILL.md](./SKILL.md) |

## Non-Negotiable Rules

1. **State proof bounds honestly:** Bounded TLC checks a finite design model, not full source refinement; a Sweep Grid verifies single-step decision structure, not cross-step races; an isolated fixture does not replace live production acceptance. Every verification doc lists both covered and uncovered layers.
2. **Zero fake greens:** Never shrink bounds, drop invariants, strengthen fairness, weaken contract oracles, or silently retry flaky runs to force green. Intentional policy changes require separate review across contract, model/oracle, and code.
3. **Close every counterexample in real code:** Keep the raw trace, locate the first invalid transition, map it to source, write a failing fault-injection test, fix the bug, and re-run both code anchors and positive/negative model checks.

## Quick Start

**Requirements:** Any repository with high-risk state, policy, or protocol code. **No extra configuration or API keys are required.** Route A uses your existing test runner; Route B requires Java 17+ (or the portable Windows x64 JRE setup described in [references/toolchain-and-ci.md](./references/toolchain-and-ci.md)) and `tla2tools.jar`.

### 1. Install the skill

**Option A — Ask your agent (easiest):**

```text
Please install this skill: https://github.com/Isaac-ingrid/otto-formal-verify
```

**Option B — Install via CLI** (optional installer; requires Node.js only for `npx`, not for running this skill):

```bash
npx skills add Isaac-ingrid/otto-formal-verify
```

**Option C — Manual clone** into your repository's `.agents/skills/` directory:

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

**Done when:** the agent outputs a clear route choice with explicit assumptions/non-goals, plus either a runnable Sweep Grid test specification or a bounded `.tla` design with 1 baseline config, 2 negative-control configs, and a `Model -> Code -> Regression` table.

## Examples

### Build a Sweep Grid for a timeout/reaping policy

```text
Use otto-formal-verify (Route A) to design an exhaustive Sweep Grid for sweepWorkers().
Bucket every threshold at +/-1 minute, transcribe the oracle strictly from our spec doc
(not the code's if/else branches), run each cell twice to verify idempotency, and add 3 realism anchors.
```

### Model durable persist-before-ack delivery with TLA+

```text
Use otto-formal-verify (Route B) to model our outbox replay and cumulative ack protocol.
Keep bounds small so TLC finishes in seconds, include ack-before-persist (Exit 12) and
poison-payload (Exit 13) negative controls, and wire a SHA-256 pinned runner + path-filtered CI workflow.
```

### Build a tamper-evident E2E evidence runner

```text
Use otto-formal-verify (Route C) to wrap our checkout smoke flow in an isolated loopback fixture.
Emit receipt.json with before/after SHA-256 input hashes (inputStable) and retain logs, state JSON, and traces on failure.
```

## Boundaries, Privacy & Data

- **No extra keys & offline-first execution:** This skill is pure design guidance and templates; it sends zero repository data to third-party services. Network access happens only if you adopt the optional Route B `setup-tla` script and explicitly run it to download SHA-256 verified open-source binaries (`tla2tools.jar` / Temurin JRE) from GitHub Releases; model checking itself runs offline.
- **Platform & host compatibility:** Host-neutral (requires no subagents or proprietary tools). The TLA+ runner and portable JRE layout are verified on Windows; macOS and Linux rely on standard `JAVA_HOME` and are pending live verification.
- **Not for routine CRUD or daily diff reviews:** Use [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review) for standard code review; invoke `otto-formal-verify` only when combinatorial policies, concurrency/recovery protocols, or high-stakes end-to-end proof justify dedicated verification.
- **No refinement proofs claimed:** Finite TLC exploration catches protocol design flaws within bounded states and explicit fairness assumptions; it does not mathematically prove unbounded streams or arbitrary language-runtime interleavings.
- **Project-specific skills stay in target repos:** Use this global skill to design verification harnesses, then place repo-specific runners (e.g., `.agents/skills/verify-<app>/SKILL.md`) inside each target repository so they version alongside its routes and schemas.

<details>
<summary><strong>Cross-platform TLA+ toolchain &amp; path-filtered CI overview</strong></summary>

`references/toolchain-and-ci.md` documents a self-contained layout that avoids global Java/PATH modifications:

- `scripts/verification/toolchain.json` pins release URLs and SHA-256 checksums for `tla2tools.jar` and a portable Windows x64 Temurin 17 JRE (fails closed on hash mismatch).
- `scripts/verification/setup-tla.mjs` performs explicit downloads only; `run-tla.mjs` runs completely offline.
- Each run copies exact `.tla` / `.cfg` snapshots into `.verification/evidence/formal-<uuid>/`, deletes disposable TLC `-metadir` scratch in `finally`, and records `inputStable` in `summary.json`.
- `.github/workflows/formal-verification.yml` triggers only when `formal/**`, verification scripts, or mapped protocol files change.

</details>

## Repository Layout

| Path | Role |
| --- | --- |
| [SKILL.md](./SKILL.md) | Primary agent instructions: three-route decision table, three red lines, completion criteria |
| [references/sweep-grid-template.md](./references/sweep-grid-template.md) | Route A blueprint: `±1` bucketing, contract oracle, idempotency pass, realism anchors, failure table |
| [references/tla-checklist.md](./references/tla-checklist.md) | Route B checklist: finite bounds, 3 required `.cfg` files, `Model -> Code -> Regression` loop |
| [references/toolchain-and-ci.md](./references/toolchain-and-ci.md) | SHA-256 pinned toolchain, Windows portable JRE setup, evidence runner, and path-filtered CI YAML |

## Companion Skill & License

- Companion daily review entry point: [otto-code-review](https://github.com/Isaac-ingrid/otto-code-review)
- License: [MIT](./LICENSE)
