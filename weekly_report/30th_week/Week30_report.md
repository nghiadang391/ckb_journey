## Builder Track Weekly Report — Week 30

**Name:** Vo Duy Tuan Ngoc  
**Week Ending:** 11 December 2026  

---

## Overview

Work during **Week 30** focused on **taking `ZeroBreak` (`https://github.com/nghiadang391/ZeroBreak`) from a local prototype to a live public HTTPS hackathon demo on CKB Public Pudge Testnet (`https://homeserver.tail361061.ts.net:8443`), implementing real on-chain Event Pass minting via `@ckb-ccc/core` (`ZB-MX9VAW1X`), upgrading the Judge Tour UI with Pickup QR and live node telemetry, hardening multi-judge API resilience and session-scoped fault isolation, and replacing fixed 1-second RPC polling with traffic-aware adaptive backoff, in-flight coalescing, and an IRQ wake-up hook**.

---

## Key Achievements & Technical Milestones

### 1. Live CKB Pudge Testnet Event Pass Minting & Public Judge Demo (`5a5c6f8`, `baf5d37`, `a0f8dd0`, `398a327`)
Connected the Event Pass workflow to real CKB Public Pudge Testnet state and exposed the live 3-node cluster for zero-Docker hackathon judging:
- **Real CCC Pudge Ticket Minter (`scripts/testnet/mint-event-ticket.ts`, `docs/evidence/pudge-ticket.json`)**:
  - Implemented on-chain Event Pass cell minting using `@ckb-ccc/core` on CKB Pudge Testnet (`zerobreak/event-pass/v1`, policy `refundable-fiber-venue-tab`).
  - Minted and recorded live Event Pass **`ZB-MX9VAW1X`** (`tx_hash: 0x2ca78186f6ca51c6b3b551cd69196af44843d183e8236fd1917a108cb825c5a9`, verifiable on `pudge.explorer.nervos.org`).
- **Runtime Hub API Proxy & Public HTTPS Deployment (`apps/web/src/app/api/[...path]/route.ts`, `health/route.ts`, `scripts/deploy/expose-public.sh`)**:
  - Replaced static Next.js rewrites with a runtime API proxy route and `/health` endpoint, plus `.env.pudge.example` for Pudge cluster configuration.
  - Added Tailscale Funnel deployment (`expose-public.sh`) serving the live 30-second Judge Tour UI at `https://homeserver.tail361061.ts.net:8443` backed 24/7 by the 3 independent `FNN v0.9.0-rc7` nodes (`Hub`, `Vendor 1`, `Vendor 2`).

---

### 2. Judge Tour UI, Pickup QR & Multi-Judge Resilience (`2aeae8b`, `e2e140d`)
Upgraded the frontend UX and backend API isolation so concurrent judges can run independent tours safely:
- **Judge Tour UI & Pickup QR (`apps/web/src/app/page.tsx`, `PickupQr.tsx`, `globals.css`)**:
  - Rebuilt the split-screen Judge Tour interface with a dedicated `PickupQr` component for hold-invoice pickup scanning, live node/channel telemetry, and `sessionStorage` persistence across reloads.
- **API Error Mapping & Session-Scoped Fault Isolation (`apps/hub-api/src/server.ts`)**:
  - Mapped validation errors and missing resources cleanly to HTTP `400` / `404` / `409` responses and accepted empty `POST` bodies safely.
  - Isolated demo fault injection per `sessionId` so one judge triggering a route-failure demo does not disrupt concurrent judge sessions.
  - Hardened `/api/nodes/live` and `/api/topology` to return HTTP `200` with degraded per-node telemetry when an individual node is offline.

---

### 3. Adaptive RPC Backoff, IRQ Wake-Up & System Architecture Docs (`ce8346d`, `e7001c7`, `9174907`)
Eliminated polling latency bottlenecks and documented the full system architecture:
- **Traffic-Aware Adaptive Backoff & In-Flight Coalescing (`packages/fiber-rpc/src/client.ts`)**:
  - Replaced fixed `1000ms` polling with traffic-aware adaptive backoff (settling fast `<150ms` in low contention and scaling dynamically under concurrent load) plus in-flight coalescing so multiple waiters on the same `payment_hash` share a single poll sequence.
  - Added an embedded-style `notifyInterrupt` IRQ wake-up hook and opt-in `FNN_PUBSUB_ENABLED=1` WebSocket `subscribe_store_changes` support with a stall-detection watchdog (defaulting `false` on `fnn v0.9.0-rc7` to avoid upstream Issue #1717 `OutputPort` subscriber drops after >16 burst store changes).
- **System Architecture & Boundary Documentation (`docs/ARCHITECTURE.md`)**:
  - Added full sequence diagrams, Fiber protocol findings (Issues `#931` & `#1717`), API specifications, deployment architecture, and explicit refund preflight / `sessionStorage` persistence boundaries.

---

## Test & Verification Results

- **Workspace Unit Test Suite (`npm test`)**: **14/14 tests passing across 2 test suites** (`vitest run`, up from 6/6 in Week 29):
  - `@zerobreak/fiber-rpc` (`packages/fiber-rpc/src/client.test.ts`): **7/7 passing** (FNN RPC array/hex formats, CKB <-> shannons conversion, environment currency selection, `<150ms` adaptive backoff settlement, in-flight waiter coalescing, concurrent traffic scaling, and `notifyInterrupt` IRQ wake-up).
  - `@zerobreak/hub-api` (`apps/hub-api/src/server.test.ts`): **7/7 passing** (scoped session spend caps, revoked session/invalid budget rejection, registry population, `400`/`404`/`409` error mapping, session-scoped fault isolation, and `200` degraded telemetry when a node is offline).
- **Production Build Verification (`npm run build`)**: Clean zero-error build across all 3 workspaces:
  - `@zerobreak/fiber-rpc`: `tsc -p tsconfig.json` clean.
  - `@zerobreak/hub-api`: `tsc -p tsconfig.json` clean.
  - `@zerobreak/web`: Next.js 15.1.3 compiled static (`/`, `/_not-found`) and dynamic (`/api/[...path]`, `/health`) routes cleanly with zero type or lint errors.
