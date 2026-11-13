## Builder Track Weekly Report — Week 26

**Name:** Vo Duy Tuan Ngoc  
**Week Ending:** 13 November 2026  

---

## Overview

Work during **Week 26** focused on **upgrading the `ckb-whitehat` CLI (`https://github.com/nghiadang391/ckb-whitehat`) for unattended, bounded execution with automatic local-service discovery (`PR #1`, `a5836dc`), tightening the `SKILL.md` proof bar so only executed PoCs qualify as `PROVEN` findings, building `compare-runs.mjs` to score automated runs against manual baselines by content rather than ID, and executing the first full unattended automated challenge run against `Dular` (`dular/agent-run/`)**.

---

## Key Achievements & Technical Milestones

### 1. Unattended CLI Execution, Scoped Permissions & Service Auto-Detection (`cli/bin/ckb-whitehat.mjs`)
Hardened the `ckb-whitehat` terminal driver (`732c13c` -> `PR #1` `a5836dc`) so `ckb-whitehat run` can run unattended end-to-end without stalling or relying on hardcoded project config:
- **Scoped Tool Allowlist & Safety Controls**:
  - Added `DEFAULT_ALLOWED_TOOLS` (`Bash(node:*)`, `Bash(pg_isready:*)`, `Read`, `Write`, `Edit`, `Grep`, `Glob`, `LS`) and `--allowed-tools` / `CKB_WHITEHAT_ALLOWED_TOOLS`, deliberately excluding `curl` and `psql` by default to prevent hostile target files from exfiltrating local data or touching production databases.
  - Added opt-in `--dangerously-skip-permissions` (with explicit warning) for trusted targets.
- **Process-Group Watchdog & Completeness Verification (`spawnAgent`, `verifyRun`)**:
  - Replaced blocking `execFileSync` with `spawnAgent` tracking `--stall-timeout` (default `300s`) and `--max-runtime` (default `3600s`), killing the detached process group if an agent stalls on a prompt or exceeds the wall-clock cap.
  - Added `verifyRun` post-run completeness checks verifying a non-trivial `FINDINGS.md`, at least one PoC file in `poc/`, and the `CKB-WHITEHAT-RESULT:` marker line.
- **Generic Local Service Auto-Detection (`detectServices`)**:
  - Replaced hardcoded target DSNs with runtime probing of local PostgreSQL (`127.0.0.1:5432/5433/5434` via `pg_isready`) and local FNN nodes (`127.0.0.1:8227/8327` via `node_info` JSON-RPC), injecting only live detected services into the agent prompt.

---

### 2. Strict PoC Proof Bar & Content-Based Run Comparison (`SKILL.md`, `cli/bin/compare-runs.mjs`)
Eliminated unexecuted "paper findings" and false baseline-matching scores:
- **"The PoC Must Actually Run" (`SKILL.md`)**:
  - Enforced three explicit finding states in `FINDINGS.md`: **`PROVEN`** (executed, stdout/stderr captured, machine-readable `FINDING <id> FIRED` verdict line), **`UNPROVEN`** (reasoned from code but failed/not run), and **`STRUCTURAL`**.
  - Prohibited paraphrased or predicted output blocks and required any `UNPROVEN` finding to be listed in `## Honest limitations`.
- **Content-Based Baseline Scorer (`cli/bin/compare-runs.mjs` — `105df75`, `a5836dc`)**:
  - Built `compare-runs.mjs` to extract `F*`, `S*`, and `C4.*` headings and score coverage (`REDISCOVERED` / `MISSED`), novelty (`NEW`), and mandatory report sections (`## At a glance`, `On-chain evidence`, `Layer boundary`, `Honest limitations`).
  - Updated `sameFinding` to match by normalized keyword overlap (`>= 0.45`, or same ID with `>= 0.25` title overlap) so reused IDs (e.g., two different `F4` findings) never inflate coverage scores.

---

### 3. First Unattended Automated Challenge Run (`dular/agent-run/`)
Executed `ckb-whitehat run` unattended against `Dular` (`dular/agent-run/FINDINGS.md` + 9 standalone `.mjs` PoC/harness scripts):
- **Rediscovered Baseline Findings (`F1`–`F3`)**:
  - **`F1` (HIGH, Fired — `poc1-forged-callback.mjs`)**: Unauthenticated `POST /api/mpesa/callback/stk` forged success completing deposits and triggering operator FNN `send_payment` + ledger credit.
  - **`F2` (HIGH, Fired — `poc2-ledger-race.mjs`)**: Concurrent withdrawal race in `services/ledger.js debit()` driving balance negative (`-1000000000`), plus guarded-`UPDATE` regression verification (`--patched`).
  - **`F3` (HIGH, Fired — `poc3-demo-ramp-callback.mjs`)**: `DEMO_MODE` disabling the ramp callback token and confirming forged orders.
- **Novel Findings Discovered Beyond Manual Baseline (`F4`–`F5`)**:
  - **`F4` (MEDIUM, Fired)**: Unauthenticated `GET /api/verification/pilot` exposing operator `FundingLock` script, channel funding tx hashes/outpoints, `fiber_payments` hashes, and user phone last-4 digits.
  - **`F5` (MEDIUM, Structural)**: Unbounded per-deployment CKB capacity sponsor (`POST /api/fiber/browser/fund-ckb`, 200 CKB per user) against open OTP demo registration.
- **On-Chain Trace Harness (`onchain-trace.mjs`, `fnnstub.mjs`)**:
  - Recorded `C1` (GREEN control against local FNN nodes `8227`/`8327`) and `C2` (RED forged callback settlement trace).

---

## Test & Verification Results

- **Baseline Comparison (`node cli/bin/compare-runs.mjs dular/agent-run/FINDINGS.md dular/FINDINGS.md`)**:
  - **Coverage**: **3/9 (`33%`)** baseline findings rediscovered (`F1`, `F2`, `F3`), **6** missed (`F4`–`F9` from manual baseline), and **2 new findings** (`F4` pilot recon leak, `F5` unbounded CKB sponsor) discovered beyond the manual baseline.
  - **Report Structure**: **4/4 mandatory sections** (`## At a glance`, `On-chain evidence`, `Layer boundary`, `Honest limitations`) verified `ok`.
- **CLI Command Surface (`node cli/bin/ckb-whitehat.mjs --help`)**: Verified updated flags (`--allowed-tools`, `--dangerously-skip-permissions`, `--stall-timeout`, `--max-runtime`) and command help output.
- **Existing `tapfiber` PoC & Unit Suite**: **7/7 deterministic security checks** (`node tapfiber/poc/attack.mjs`) and **6/6 baseline unit tests** (`npm --prefix tapfiber test`) remain green.
