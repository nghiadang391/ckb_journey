# CKB Builder's Journey

> A developer log and learning repository for the **[Nervos CKB Builders' Track](https://docs.google.com/document/d/1aFHXU1ZL1MyIbBAIVRjG6stqdWwPUPyHV90O1QNwY-M/)** — documenting my journey from embedded engineer to blockchain developer.

---

## Track Progress

| Level | Status | Topics |
|---|---|---|
| **Intro** | Done | CKB concepts, OffCKB setup, CKB Academy Lessons 1 & 2 |
| **Beginner** | Done | Transfer CKB, Store Data on Cell, Fungible Tokens (xUDT), Simple Lock |
| **Intermediate** | Done | Molecule Serialization, Spore DOBs, JS-VM scripts, Rust sUDT contracts |
| **Advanced** | Done | SSRI protocol (Done), xUDT Extensions (Done), iCKB (Done), RGB++ (Done) |
| **Capstone** | Done | **ToyTrade**: 2-of-2 RISC-V Escrow, Spore DOB Passports, Fiber L2, JoyID Passkey |

---


## Development Environment

| Tool | Version | Purpose |
|---|---|---|
| **Node.js** | v26+ | JavaScript runtime for dApps and Jest tests |
| **npm** | v11+ | Package manager |
| **OffCKB** | ≥ v0.4.0 | Local CKB Devnet & dev tooling |
| **CCC SDK** | ≥ v0.0.14 | JavaScript/TypeScript SDK for CKB dApps |
| **Rust** | stable | Smart contract (Script) development |
| **RISC-V Target** | `riscv64imac-unknown-none-elf` | Rust compilation target for CKB-VM |
| **`riscv64-elf-gcc`** | GCC cross-compiler | GNU cross-linker for RISC-V build bindings |

### Quick Start — Local Devnet

```bash
# Install OffCKB globally
npm install -g @offckb/cli

# Start the local CKB blockchain node
offckb node

# In a separate terminal, view pre-funded test accounts
offckb accounts

# Reset the chain if needed
offckb clean
```

The local devnet runs at: `http://127.0.0.1:28114`

---

## Repository Structure

```
CKB/
├── README.md                     # Overview and progress tracker
├── ckb_journey/
│   ├── README.md                 # Journey-specific log and structures
│   ├── study_Rust/               # Rust basics study track (analogies & CLI projects)
│   ├── weekly_report/            # Weekly developer reports
│   │   ├── 1st_week/
│   │   ├── 2nd_week/
│   │   ├── 3rd_week/
│   │   ├── 4th_week/
│   │   ├── 5th_week/
│   │   ├── 6th_week/
│   │   └── 7th_week/
│   ├── implementation_plans/     # Implementation plan markdown records
│   ├── walkthroughs/             # Walkthrough guides and transaction logs
│   │   └── logs/
│   └── projects/                 # Hands-on dApp and script projects
│       ├── 02_simple_transfer/   # Lesson 02: Transfer CKB between accounts
│       ├── 03_store_data_on_cell/ # Lesson 03: Store data on a Cell
			├── 04_fungible_tokens/   # Lesson 04: Create custom xUDT assets
│       ├── 05_simple_lock/       # Lesson 05: Cryptographic custom lock script
│       ├── 06_molecule_serialization/ # Lesson 06: Molecule codecs and entities
│       ├── 07_create_spore_dob/  # Lesson 07: Mint Spore digital objects (DOBs)
│       ├── 08_ts_hello_world_script/ # Lesson 08: TypeScript smart contract (ckb-js-vm)
│       ├── 09_ts_sudt_script/    # Lesson 09: TypeScript sUDT contract (ckb-js-vm)
│       ├── 10_rust_sudt_script/  # Lesson 10: On-Chain Rust sUDT contract (RISC-V)
│       ├── 11_nervos_dao/        # Lesson 11: Nervos DAO interaction (Deposit/Prepare/Claim)
│       ├── 12_ssri_sudt/         # Lesson 12: SSRI-compliant UDT contract in Rust
│       ├── 13_xudt_extensions/   # Lesson 13: xUDT pausable extension contract in Rust
│       ├── 14_ickb/              # Lesson 14: iCKB liquid staking transaction simulation
│       └── 15_rgbpp/             # Lesson 15: RGB++ Protocol isomorphic binding simulation
```

---

## Weekly Developer Logs

Weekly logs are maintained in the [`weekly_report/`](./weekly_report/) directory, published every week as required by the CKB Builders' Track:

| Phase | Weeks | Highlights | Report Links |
|---|---|---|---|
| **Foundations** | Weeks 1–7 | CKB Cell model, OffCKB setup, xUDT, and Molecule serialization | [`1st_week`](./weekly_report/1st_week/) – [`7th_week`](./weekly_report/7th_week/) |
| **Advanced Protocols** | Weeks 8–15 | Rust contracts, SSRI, xUDT extensions, iCKB, and RGB++ binding | [`8th_week`](./weekly_report/8th_week/) – [`15th_week`](./weekly_report/15th_week/) |
| **Capstone Initiation** | Weeks 16–18 | ToyTrade dApp architecture, 2-of-2 RISC-V escrow lock, JoyID auth | [`16th_week`](./weekly_report/16th_week/) – [`18th_week`](./weekly_report/18th_week/Week18_report.md) |
| **Fiber L2 Network** | Week 19 | Fiber Network node integration and instant invoice settlement | [`19th_week`](./weekly_report/19th_week/Week19_report.md) |
| **Spore DOB Passports** | Week 20 | Digital Toy Passport provenance and multi-currency pricing | [`20th_week`](./weekly_report/20th_week/Week20_report.md) |
| **UX & Reactive State** | Week 21 | Handover role separation, notification engine, <50ms cache, reactive sync | [`21st_week`](./weekly_report/21st_week/Week21_report.md) |
| **Fallback & Settlement** | Week 22 | Fiber L2 fallback hardening and live on-chain Spore DOB settlement minting | [`22nd_week`](./weekly_report/22nd_week/Week22_report.md) |
| **Production Resilience**| Week 23 | PR #5 merge, public testnet RPC resilience, and headless Playwright verification | [`23rd_week`](./weekly_report/23rd_week/Week23_report.md) |
| **x402 Agent Payments** | Week 24 | `x402-facilitator` & `@x402-fiber` SDK (`exact` scheme, `upto` capability math, FNN v0.9.1 spike) | [`24th_week`](./weekly_report/24th_week/Week24_report.md) |
| **CKB Whitehat Security** | Week 25 | `ckb-whitehat` CLI/skill & deterministic security audits of `Dular` (F1–F9, on-chain C4.1–C4.5) and `tapfiber` (S1–S7) | [`25th_week`](./weekly_report/25th_week/Week25_report.md) |
| **Whitehat Eval & On-Chain CLI** | Week 26 | `ckb-whitehat` unattended CLI (`PR #1`), `SKILL.md` proof bar, `compare-runs.mjs` scorer & `dular/agent-run` benchmark | [`26th_week`](./weekly_report/26th_week/Week26_report.md) |
| **Whitehat Go CLI & v0.1.1** | Week 27 | `ckb-whitehat` static Go CLI port (`PR #3`, `v0.1.0`/`v0.1.1`), audit remediation (`PR #2`) & `tapfiber` F1–F14 expansion | [`27th_week`](./weekly_report/27th_week/Week27_report.md) |
| **Whitehat Devnet & v0.4.3** | Week 28 | `ckb-whitehat` `v0.1.2`–`v0.4.3`: live TUI, read-only `init`, Docker CKB/Fiber devnet, `agy` support & `C1`–`C3`/`H1`–`H6` hardening | [`28th_week`](./weekly_report/28th_week/Week28_report.md) |
| **ZeroBreak Fiber Venue Tab** | Week 29 | `ZeroBreak` 3-node Fiber hackathon MVP (`fiber-rpc`, `hub-api`, `web`), Gate 1 hold-cancel proof & live Pudge Testnet channels | [`29th_week`](./weekly_report/29th_week/Week29_report.md) |
| **ZeroBreak Live Demo & Perf** | Week 30 | `ZeroBreak` live HTTPS demo, Pudge Event Pass (`ZB-MX9VAW1X`), Pickup QR, session-scoped faults & adaptive RPC backoff | [`30th_week`](./weekly_report/30th_week/Week30_report.md) |

---

## Key Resources

| Resource | Link |
|---|---|
| CKB Builders' Track Handbook | [Google Doc](https://docs.google.com/document/d/1aFHXU1ZL1MyIbBAIVRjG6stqdWwPUPyHV90O1QNwY-M/) |
| Official Nervos Docs | [docs.nervos.org](https://docs.nervos.org) |
| CKB Academy | [academy.ckb.dev](https://academy.ckb.dev) |
| CCC SDK (JavaScript) | [GitHub](https://github.com/ckb-devrel/ccc) |
| OffCKB CLI | [npm](https://www.npmjs.com/package/@offckb/cli) |
| CKB Explorer (Testnet) | [pudge.explorer.nervos.org](https://pudge.explorer.nervos.org) |

---

## Key Concepts (TL;DR for Embedded Engineers)

- **Blockchain** = A globally distributed, append-only database (like a ROM shared across thousands of machines)
- **Smart Contract** = A RISC-V binary deployed on-chain, executed by every node (CKB-VM)
- **Wallet/Address** = SSH key pair — private key signs transactions, public key derives your address
- **Transaction** = A state transition: destroy old Cells → create new Cells
- **Cell** = CKB's memory model. Like `malloc`/`free` — you own chunks of on-chain storage

---

## Contact & Programme

- **Programme Director:** Neon
- **Funding:** [Spark Programme](https://ckbgrants.com/) / [CKB Community Fund DAO](https://dao.ckb.community/)
- **Discord Help:** [discord.gg/4Jcw8MwEEv](https://discord.gg/4Jcw8MwEEv)
