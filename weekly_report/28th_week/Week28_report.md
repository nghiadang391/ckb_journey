## Builder Track Weekly Report — Week 28

**Name:** Vo Duy Tuan Ngoc  
**Week Ending:** 27 November 2026  

---

## Overview

Work during **Week 28** focused on **evolving `ckb-whitehat` (`https://github.com/nghiadang391/ckb-whitehat`) from `v0.1.1` through `v0.4.3` (PRs `#4`–`#15`), shipping a self-updating CLI with a responsive zero-overflow live TUI and NDJSON agent streaming (`v0.1.2`–`v0.1.10`), read-only AI-assisted `init` with per-command dependency approval (`v0.2.0`), an auto-provisioned Docker CKB/Fiber devnet + scratch Postgres harness with strict post-run RPC verification and reusable invariant attack packs (`v0.3.0`–`v0.3.1`), multi-agent support (`claude` -> `agy` -> `codex`) with broad-allow + strict-denylist guardrails (`v0.4.0`–`v0.4.2`), and full remediation of all Critical (`C1`–`C3`) and High (`H1`–`H6`) internal security audit findings (`v0.4.3`)**.

---

## Key Achievements & Technical Milestones

### 1. Self-Updater, Responsive Live TUI & Real-Time Agent Streaming (`v0.1.2`–`v0.1.10`, PRs `#4`–`#7`)
Built a terminal-native UX and reliable streaming execution pipeline for unattended and interactive security runs:
- **Self-Update & Release Verification (`cmd/ckb-whitehat/update.go` — `v0.1.2`, `v0.1.7`)**:
  - Added `ckb-whitehat update` with release-tag version stamping, HTTPS-only update enforcement, redirect validation, `sha256sums.txt` integrity checks, and explicit version rollback support.
- **Responsive Zero-Overflow Live TUI (`cmd/ckb-whitehat/tui.go`, `tui_state.go`, `tty_unix.go`, `tty_windows.go` — `v0.1.3`–`v0.1.8`)**:
  - Built a `no-mistakes`-inspired TTY dashboard with rounded-border **Pipeline** (spinner, elapsed/idle timers, 5-stage progression, fired count) and **Log / Stall Warning / Checkpoint Gate** panels, switching between 2-column (`>= 100` cols) and stacked (`< 100` cols) layouts on live `SIGWINCH` resizes.
  - Enforced strict display-width truncation (`<= cols`) and height budgeting (`<= rows - 1`) verified across `40..160 x 16..40` terminal geometries (`TestOverflowContract`), plus ANSI/OSC terminal escape sanitization (`internal/gates`).
- **Live NDJSON Agent Streaming & Deadlock Elimination (`internal/agent/stream.go`, `agent.go` — `v0.1.8`–`v0.1.10`)**:
  - Switched Claude invocations to `--verbose --output-format stream-json --permission-mode dontAsk --setting-sources user` and Codex to `--full-auto --json`, eliminating buffered-output stall kills and silent permission deadlocks.
  - Added `StreamParser` for real-time tool/assistant event streaming and fixed Claude's variadic `--add-dir` argument swallowing the prompt (`v0.1.9`, PR `#6`).

---

### 2. Read-Only AI-Assisted `init` & Docker CKB/Fiber Devnet Harness (`v0.2.0`, `v0.3.0`–`v0.3.1`, PRs `#9`–`#10`)
Eliminated manual testnet faucet setup and fragile host database dependencies:
- **Read-Only AI-Assisted `init` (`cmd/ckb-whitehat/init.go`, `internal/setup/setup.go` — `v0.2.0`)**:
  - Runs the agent in strict read-only mode to inspect polyglot target stacks (JS/TS, Rust, Go, Python, Solidity, monorepos), checks host prerequisites, flags shell/injection risks in suggested dependency commands (defaulting JS/TS installs to `--ignore-scripts`), prompts for per-command `[a]pprove / [d]eny / [s]kip all` on TTYs, and persists ground truth in `<workspace>/setup.json`.
- **Self-Contained Docker CKB/Fiber Devnet & Scratch Postgres (`cmd/ckb-whitehat/chain.go`, `internal/chain/chain.go`, `docker.go`, `postgres.go` — `v0.3.0`–`v0.3.1`)**:
  - Added `ckb-whitehat chain up|status|down` and automatic `--chain` lifecycle orchestration spinning up a local CKB devnet (`127.0.0.1:8114`) + 2 peered FNN nodes (`127.0.0.1:8227` / `8327`) with pre-funded **CKB and `TEST_XUDT` channels**, plus an isolated `postgres:16-alpine` scratch container (`127.0.0.1:5439`) with throwaway credentials.
  - Added an upfront **mainnet refusal guard** inspecting CKB `get_blockchain_info` and FNN `chain_hash` before any chain run.
- **Strict Post-Run RPC Verification & Reusable Invariant Packs (`internal/verify/verify.go`, `internal/packs/` — `v0.3.0`)**:
  - Independently re-queries every reported CKB tx/block hash and Fiber payment hash against local devnet RPCs after a `--chain` run so hallucinated hashes fail completeness.
  - Embedded reusable CKB/Fiber invariant packs materialized into `<workspace>/packs/`: `chain-client.mjs`, `pack-payment-idempotency.mjs`, `pack-hold-invoice-htlc.mjs`, `pack-udt-decimals.mjs`, and `pack-self-custody.mjs`.

---

### 3. Multi-Agent Runtime (`agy`, `claude`, `codex`) & Security Audit Hardening (`v0.4.0`–`v0.4.3`, PRs `#11`–`#15`)
Expanded agent portability and closed every Critical and High finding from a full internal audit of `main`:
- **Antigravity (`agy`) Agent Support & Unified Permission Policy (`v0.4.0`–`v0.4.2`, PRs `#11`–`#13`)**:
  - Added `agy` CLI support alongside `claude` and `codex` with `claude -> agy -> codex` auto-detection priority and `--agent claude|agy|codex` override.
  - Replaced fragile per-stack command allowlists with a broad local-execution allowlist (`Bash(*)` / `command(*)`) paired with a unified `DefaultDeniedCommands` denylist (`rm -rf`, `git push`, `git reset --hard`, `sudo`, `curl`, `wget`, `ssh`, `psql`, `env`, web, MCP, and writes to target repos) so polyglot PoCs (Node, Rust `cargo test`/`ckb-testtool`, Go, Python) run out of the box.
  - Reframed `SKILL.md` and prompt wording around offline pre-push defensive invariant verification while preserving `skill.TestDrift` parity.
- **Full Audit Remediation — `C1`–`C3` & `H1`–`H6` (`v0.4.3`, PR `#15` `fd83d65`)**:
  - **`C1`–`C3`**: Enforced `--disallowedTools` + `--strict-mcp-config` in Claude read-only `init` and denied `Write`/`Edit`/`MultiEdit`/`NotebookEdit` on target paths during `run`; printed untruncated sanitized setup commands and every risk warning above the approval box; closed `AnalyzeCommandRisk` bypasses (`--ignore-scripts=false`, comment spoofing, `&`, `rm -r`, `node --eval`, `npx`/`bunx`, `pip install`, `cargo build/test/install`) and blocked unprompted `InstallDeps` during `run`.
  - **`H1`–`H6`**: Sanitized untrusted file hints and paths against ANSI/OSC injection (`H1`); fixed `pack-hold-invoice-htlc.mjs` (`hashAlgorithm: 'sha256'`, `settle_invoice` retry, `waitPayment()`) and `os.homedir()`/`res.ok` guards (`H2`); tightened `verify.go` to require committed/proposed txs or `Success` payments, ignore manifest metadata hashes, and fail if only pre-bootstrapped channel hashes are echoed (`H3`); preserved `~/.ckb-whitehat/chain/` during workspace cleanup (`H4`); fixed `ScratchPostgresReady` initdb race and stopped `Harness.Up()` from tearing down `ckb-whitehat-pg` (`H5`); and wired manifest env vars + active `chainManifest` RPC endpoints into post-run verification (`H6`).

---

## Test & Verification Results

- **Go Test Suite (`go test -count=1 ./...` on `v0.4.3` `fd83d65`)**: **127/127 tests passing across all 11 packages** (up from 36 tests across 8 packages in Week 27):
  - `cmd/ckb-whitehat`: 58/58 passing (CLI flags, self-updater/SHA/redirect checks, live TUI overflow contract, `init`, `chain`, `compare`, fake-agent runs).
  - `internal/agent`: 22/22 passing (`claude`/`agy`/`codex` args & denylists, NDJSON `StreamParser`, stall/max-runtime/kill-race watchdogs).
  - `internal/workspace`: 10/10 passing (URL normalization, CWD-independent repo dirs, legacy fallback, `Clean` preserving `chain/`).
  - `internal/setup`: 7/7 passing (init prompt generation, `AnalyzeCommandRisk` bypass guards, setup command confinement).
  - `internal/verify`: 7/7 passing (marker/verdict enforcement, `chain-evidence.json` exclusion, strict RPC tx/payment/block verification).
  - `internal/chain`: 6/6 passing (mainnet refusal guard, CKB/Fiber RPC hash verification, scratch Postgres readiness).
  - `internal/gates`: 6/6 passing (ANSI/OSC/C0/C1 terminal sanitization, interactive/non-interactive prompt handling, decision store).
  - `internal/compare`: 5/5 passing (content-based finding matching, `C*` ID parsing, required sections).
  - `internal/detect`: 4/4 passing (service probing, Node version detection, malformed RPC rejection).
  - `internal/packs`: 1/1 passing (embedded pack extraction and integrity).
  - `internal/skill`: 1/1 passing (`TestDrift` confirming embedded `skill.md` matches canonical `.claude/skills/ckb-whitehat/SKILL.md`).
