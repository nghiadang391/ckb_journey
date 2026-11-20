## Builder Track Weekly Report — Week 27

**Name:** Vo Duy Tuan Ngoc  
**Week Ending:** 20 November 2026  

---

## Overview

Work during **Week 27** focused on **porting the `ckb-whitehat` CLI (`https://github.com/nghiadang391/ckb-whitehat`) to a zero-dependency, single-binary Go implementation with multi-platform releases (`PR #3`, `v0.1.0`, `v0.1.1`), remediating audit findings across the CLI and `Dular` PoC suites (`PR #2`), and expanding the `tapfiber` deterministic exploit suite from 7 to 14 verified findings (`F1`–`F14`)**.

---

## Key Achievements & Technical Milestones

### 1. Zero-Dependency Static Go CLI Port & Release Pipeline (`PR #3` `1f8d173`, `015c00c`, `v0.1.0` `813f742`, `v0.1.1` `47062b5`)
Replaced the Node.js CLI with a standalone, stdlib-only Go binary to eliminate package-manager supply-chain surface and ship verifiable single-hash binaries:
- **Architecture & Parity Port (`docs/go-port-spec.md`, `cmd/ckb-whitehat/`, `internal/`)**:
  - Implemented the full CLI in pure Go stdlib (`go.mod` with zero third-party dependencies) across 8 packages: `cmd/ckb-whitehat` (subcommands `init`, `run`, `status`, `report`, `compare`, `version`, `help`), `internal/workspace` (slugs, URL target detection, legacy fallback), `internal/agent` (process-group watchdog with stall/max-runtime limits and Unix/Windows build-tagged kills in `kill_unix.go` / `kill_windows.go`), `internal/detect`, `internal/gates` (interactive approval gates), `internal/skill` (embedded canonical `SKILL.md` with `TestDrift` sync guard), `internal/verify`, and `internal/compare`.
  - Validated byte-for-byte behavioral parity against the Node CLI using a temporary Node-Go parity harness and CI gate (`a8695bf`, `4c30e84`), then deleted the legacy Node CLI (`cli/bin/*.mjs`, `015c00c`) once parity was locked.
- **Cross-Platform Release & Prerequisite Diagnostics (`.github/workflows/release.yml`, `install.sh`, `v0.1.0`–`v0.1.1`)**:
  - Added tag-driven GitHub Actions release builds (`CGO_ENABLED=0`, `-trimpath -ldflags='-s -w'`) publishing static binaries and `sha256sums.txt` for Linux, macOS, and Windows (`amd64`/`arm64`), alongside a `curl | sh` installer (`install.sh`).
  - Tagged `v0.1.0` (fixing Windows cross-compile process-group termination) and `v0.1.1` (adding non-blocking `prerequisites:` diagnostics to `init`, probing Node, Postgres `pg_isready`, and FNN `node_info` on `8227`/`8327`/`8386`/`8387`).

---

### 2. Audit Remediation & `Dular` PoC Suite Hardening (`PR #2` `003fd20` — `fix/audit-a5836dc`)
Addressed audit-flagged protocol, isolation, and PoC reliability gaps across the CLI and `Dular` challenge suites:
- **CLI Isolation, Exit Codes & Repo Hygiene (`178ae6a`, `0b7aa85`)**:
  - Hardened cwd isolation, per-agent flag handling, exit-code semantics (`0` clean, `1` findings/error, `2` usage), and `FINDING <id>` verdict-line verification; expanded `.gitignore` to block accidental commits of secrets, keys, and local DB files.
  - Added `dular/agent-run/poc4-pilot-disclosure.mjs` so the agent-discovered `/api/verification/pilot` recon leak is backed by a standalone executable PoC.
- **Hardened `Dular` Baseline PoC & On-Chain Harness (`06284a1`)**:
  - Added `dular/poc/target.mjs` for consistent target repo/server resolution and isolated scratch Postgres DB setup/teardown seeded from `schema.sql`.
  - Extended `dular/poc/f2-ledger-race.mjs` and `dular/poc/fixed-ledger.js` to verify atomicity even when nested inside an outer `withTransaction`.
  - Switched `c4-onchain.mjs`, `c4-openchannel2.mjs`, and `c4-finalize2.mjs` to safe-by-default hash-based re-verification (gating fresh on-chain RUSD sends behind `C4_FIRE=1`, removing masked RPC errors, and preserving historical entries via key-level merges in `c4-record.json`).

---

### 3. `tapfiber` Security Challenge Expansion (`3bf9691`)
Rebuilt `tapfiber/FINDINGS.md` and `tapfiber/poc/attack.mjs` to the current `SKILL.md` proof template and expanded deterministic coverage from 7 to 14 findings:
- **Corrected `F5` Analysis**: Replaced the `2^32` collision estimate with an `O(1)` active-tampering proof showing an attacker can rewrite `amountShannons` (`100000000 -> 999999999`) and recompute the unkeyed 8-hex SHA-256 prefix trivially.
- **7 New Deterministic Findings (`F8`–`F14`)**:
  - **`F8`**: `undefined` `paidAt` in canonical receipt body verifies in-memory but breaks signature verification after `JSON.stringify` round-trip.
  - **`F9`**: Empty `expectedPublicKey: ""` (e.g. empty key file in CLI) silently disables Ed25519 issuer pinning.
  - **`F10`–`F12`**: Non-numeric `event.at`/`event.now` accepted in `applyEvent`, invalid `amountShannons` (`0`, `-100`, `NaN`, `undefined`, `1.5`) reaching `PAID`, and `{ now: NaN }` / CLI `tapfiber decode` bypassing payload expiry.
  - **`F13`–`F14`**: Unvalidated receipt body schema, missing keypair correspondence check in `issueReceipt`, and loose `validate()` accepting `expiresAt <= 0`, array amounts, and falsy required fields.

---

## Test & Verification Results

- **Go CLI Test Suite (`go test -count=1 ./...`)**: **36/36 tests passing across 8 packages**:
  - `cmd/ckb-whitehat`: 12/12 passing (flag parsing, exit codes, `compare`, fake-agent firing/clean runs).
  - `internal/agent`: 5/5 passing (args, env, stall-kill, max-runtime kill, stall reset on output).
  - `internal/compare`: 3/3 passing (content matching, ID overlap threshold, required sections).
  - `internal/detect`: 4/4 passing (service detection, Node version checks, RPC error/malformed probe handling).
  - `internal/gates`: 4/4 passing (parsing, non-interactive deny, interactive choices, store round-trip).
  - `internal/skill`: 1/1 passing (`TestDrift` confirming embedded `skill.md` matches canonical `.claude/skills/ckb-whitehat/SKILL.md`).
  - `internal/verify`: 3/3 passing (marker extraction, clean-run bypass, verdict-line enforcement).
  - `internal/workspace`: 4/4 passing (stable slugs, URL detection, legacy fallback, `init` config).
- **`tapfiber` Exploit PoC & Upstream Unit Suite**:
  - **Attack PoC (`node tapfiber/poc/attack.mjs`)**: **14/14 findings (`F1`–`F14`) reproduced (`14 FIRED, 0 UNPROVEN`)** with machine-readable `FINDING F<n> FIRED` verdict lines.
  - **Upstream Baseline Tests (`npm --prefix tapfiber test`)**: **6/6 unit tests passing** (`test/core.test.js`).

