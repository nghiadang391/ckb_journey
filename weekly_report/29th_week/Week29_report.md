## Builder Track Weekly Report — Week 29

**Name:** Vo Duy Tuan Ngoc  
**Week Ending:** 4 December 2026  

---

## Overview

Work during **Week 29** focused on **architecting and shipping `ZeroBreak` (`https://github.com/nghiadang391/ZeroBreak`), a programmable event pass and zero-breakage Fiber Network venue tab built for the *Show Me the Use Case: Fiber Network Product Hackathon* (Nervos CKB, Dec 4–18, 2026), implementing a 3-node (`Hub`, `Vendor 1`, `Vendor 2`) Fiber RPC and Fastify/Next.js monorepo, verifying Gate 1–3 protocol invariants including native hold-invoice `Received`-state cancellation and fault-injection recovery, and deploying a live 3-node `FNN v0.9.0-rc7` cluster on CKB Public Pudge Testnet with publicly verifiable `ChannelReady` funding transactions**.

---

## Key Achievements & Technical Milestones

### 1. `ZeroBreak` Monorepo Architecture (`packages/fiber-rpc`, `apps/hub-api`, `apps/web`)
Built a three-workspace TypeScript monorepo (`c7c6bd3` -> `1c3a9ee`) eliminating closed-loop event wristband breakage and T+7 to T+21 merchant settlement delays:
- **Typed FNN JSON-RPC Client (`packages/fiber-rpc/src/client.ts`)**:
  - Implemented `FnnClient` covering `node_info`, `list_channels`, `new_invoice`, `get_invoice`, `settle_invoice`, `cancel_invoice`, `send_payment`, and `get_payment`.
  - Added CKB `blake2b-256` payment-hash derivation (`blakejs`) and exact shannon/CKB unit conversions (`a812fb1`).
- **Scoped Venue Session & Settlement API (`apps/hub-api/src/server.ts`)**:
  - Built Fastify v5 orchestration managing bounded venue tabs (`max_budget`, `expires_at`, `revoked`, `per_tx_cap` enforced in-hub per Gate 2), instant off-chain Fiber HTLC payments to independent vendor nodes, native hold-invoice lock/settle/cancel flows with automatic attendee budget restoration, 1-tap exit refunds to external Fiber invoices or CKB addresses, fault injection, and off-chain reverse rebalancing (`ed5a825`, `a609b81`).
- **Split-Screen Judge Tour UI (`apps/web/src/app/page.tsx`)**:
  - Built a Next.js 15.1.3 App Router interface (`4cd139d`, `794b13a`) featuring Attendee Pass, Vendor POS, Judge Controls, and a Live Fiber Node Inspector displaying network badges and real-time channel balances.

---

### 2. Gate 1–3 Protocol Verification & Evidence (`scripts/spike/`, `docs/evidence/`)
Executed and recorded deterministic protocol verification gates against `FNN v0.9.0-rc7`:
- **Gate 1 — Live Fiber Protocol Proof (`scripts/spike/gate1-verify.ts`, `docs/evidence/gate1-fixtures.json`)**:
  - Verified 3 distinct peered nodes (`Hub`, `Vendor 1`, `Vendor 2`), regular off-chain HTLC payments (`hub_to_vendor1: Success`, `hub_to_vendor2: Success`), and native hold-invoice settlement (`Open -> Received -> Paid`).
  - Verified Issue #931 **`Received`-state cancellation** (`cancel_invoice` at `Received` -> `ACCEPTED`, `invoice=Cancelled`, `hub_payment=Failed/InvoiceCancelled`, `probe_tlc_cleared=true`, `channel_ready=true`) restoring attendee budget with zero breakage.
  - Verified fault-injection recovery (`peer-partition` -> `fault reset-all` restoring both `Hub` channels to `ChannelReady`) and observed reverse rebalancing (`vendor1 -> hub`).
- **Gate 2 & Gate 3 Decisions (`docs/evidence/gate2-session.json`, `docs/evidence/gate3-ticket.json`)**:
  - **Gate 2 (`PASS`)**: Pinned Hub-enforced scoped sessions (`max_budget`, `expires_at`, `revoked`, `per_tx_cap`) over external gateway dependencies.
  - **Gate 3 (`FALLBACK_STANDARD_SPORE`)**: Scoped MVP ticket assets to standard Spore DOB / CKB Testnet assets without fabricating script tx IDs, reserving custom resale-cap type scripts for Week 2 stretch scope.

---

### 3. Live CKB Public Pudge Testnet 3-Node Cluster (`scripts/topology/start-pudge-cluster.sh`, `docs/evidence/pudge-testnet-topology.json`)
Deployed and documented an isolated 3-node `FNN v0.9.0-rc7` cluster (`:8400`–`:8402` RPC, `:8410`–`:8412` P2P) on CKB Public Pudge Testnet (`https://testnet.ckb.dev/rpc`, currency `Fibt`):
- **Hub <-> Vendor 1 (`ChannelReady`, `901 CKB` spendable)**:
  - Channel ID: `0x4ebc1624b1316b8a37f054c1b5b569871f02137e3a550a94fb52f4cd2b4e3d06`
  - Funding Tx: `0x82269918d46aaaf16c08823a0ad6f2ccbef7579c04f9739122cf57b09c43d6d0`
- **Hub <-> Vendor 2 (`ChannelReady`, `901 CKB` spendable)**:
  - Channel ID: `0x8e81e06d4effff1db546e1f652ee992baaffda07672bed8aae68a40a5beb2f1f`
  - Funding Tx: `0x94649761d6f4697b309f41430ee29e09ba0e115bcdb5724a88285c8a6db0c7bf`
- **Automated Cluster Bootstrapper (`scripts/topology/start-pudge-cluster.sh`, `setup-testnet.sh`)**:
  - Automated node startup, peer connection, 1,000 CKB channel funding, and live topology recording with private keys isolated under gitignored `.testnet-data/`.

---

## Test & Verification Results

- **Workspace Unit Test Suite (`npm test`)**: **6/6 tests passing across 2 test suites** (`vitest run`):
  - `@zerobreak/fiber-rpc` (`packages/fiber-rpc/src/client.test.ts`): **2/2 passing** (verified FNN RPC array params/hex formats, CKB <-> shannons conversion).
  - `@zerobreak/hub-api` (`apps/hub-api/src/server.test.ts`): **4/4 passing** (scoped session spend cap and remaining balance, revoked session rejection, invalid budget rejection, registry population).
- **Production Build Verification (`npm run build`)**: Clean zero-error build across all 3 workspaces:
  - `@zerobreak/fiber-rpc`: `tsc -p tsconfig.json` clean.
  - `@zerobreak/hub-api`: `tsc -p tsconfig.json` clean.
  - `@zerobreak/web`: Next.js 15.1.3 compiled and prerendered all static routes cleanly with zero type or lint errors.
- **Gate 1 Live Protocol Verification (`docs/evidence/gate1-fixtures.json`)**: `status: PASS` across `three-distinct-nodes`, `regular-payments`, `hold-settle`, `received-cancel-zero-breakage`, `fault-recovery-reset`, and `pre-funded-channels` (`rebalance-reset-subsecond: OBSERVED`).
