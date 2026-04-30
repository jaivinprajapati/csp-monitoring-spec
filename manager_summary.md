# CSP App — Break Detection Monitoring (P0)

**Owner:** Himanshu Kumawat  •  **Status:** Spec drafted, ready for PM review

---

## Context

Proactive break detection across all critical CSP app flows. Goal is to know when something is broken end-to-end — not growth, not efficiency, just *"is this flow working?"*

This work defines **exactly what to monitor**. Analytics will turn that into Snowflake streams and break-detection dashboards.

---

## What's done

A flow monitoring spec, derived directly from the locked CSP OS YAMLs:
- **8 user-journey flows** covering all 8 P0 modules
- **6 cross-system reconciliation flows** for consistency checks no single flow can catch
- Each flow has a trigger, checkpoints (state/artifact + time window), hard-break signals, and OS-silent items flagged for PM closure

### User-journey flows

| # | Flow | Modules | Owner |
|---|---|---|---|
| F1 | Lead allocation → Installation → First-light | Installation, Connection lifecycle | Installation PM |
| F2 | ISP recharge → Wallet credit + Connection resume | ISP recharge, Wallet, Connection lifecycle | ISP PM + me |
| F3 | Customer deactivation → Asset recovery initiated | Connection lifecycle, Netbox recovery | Recovery PM |
| F4 | Pickup task lifecycle (open → scan → reward) | Netbox recovery, Wallet | Recovery PM + me |
| F5 | Wallet withdrawal | Wallet | Me |
| F6 | Device order → Dispatch → Custody → App visibility | Netbox list | Me |
| F7 | Service ticket / complaint lifecycle | Support resolution | Support PM |
| F8 | Per-device deposit ledger | Deposit ledger | PM |

### Reconciliation flows (platform-level — owned by me)

| # | Check | Detects |
|---|---|---|
| R1 | Daily wallet ledger reconciliation | Money drift between entitlement, wallet, liability |
| R2 | Custody ↔ Connection binding integrity | Orphan ACTIVE connections, double-bound devices |
| R3 | Complaint resolution signal completeness | Closed complaints that never emit signal to Quality |
| R4 | Compensation credit emission completeness | Recharges without credits, credits without wallet posting |
| R5 | Connection state singularity + stuck-state sweep | Orphan / stuck connections beyond OS time bounds |
| R6 | Deposit ledger conservation | Per-device ledger drift, stuck PENDING_SETTLEMENT entries |

---

## Next steps

| Phase | Goal | Owner | Output |
|---|---|---|---|
| **1. PM review + signoff** | Get the 4 module PMs to validate their flows + close ~9 OS-silent items | Me (drives) + 4 PMs | Locked spec |
| **2. Source-of-truth mapping** | For each checkpoint, walk code + DB to identify the exact table / event / API that proves it. Flag gaps where no event exists today — Eng to instrument | Me + Eng counterpart | Checkpoint → source mapping per flow |
| **3. Analytics build** | Hand spec + mapping to analytics. Stream sources to Snowflake; build one break-detection dashboard per flow + a reconciliation dashboard | Analytics (consumes) | Live dashboards |

---

## What's not in scope

- Growth / conversion / unit-economics monitoring
- DAS (excluded per direction)
- Exit settlement, Enforcement, Visibility, Capacity & Coverage, FPV, Capability Intervention OSes
- Code-level event design — happens in Phase 2
