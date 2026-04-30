# CSP App — Break Detection Monitoring (P0)

**Owner:** Jaivin Prajapati  •  **Status:** Spec drafted, ready for PM review

---

## Context

Proactive break detection across all critical CSP app flows. Goal is to know when something is broken end-to-end — not growth, not efficiency, just *"is this flow working?"*

This work defines **exactly what to monitor**. Analytics will turn that into Snowflake streams and break-detection dashboards.

---

## Approach

End-to-end methodology, in order:

1. **Define flows from locked CSP OS YAMLs** — derive checkpoints (state/artifact + time window) and hard-break signals from OS state machines, events, and invariants.
2. **Add cross-system reconciliation flows** — consistency checks no single user-journey flow can catch (ledger drift, orphan states, missing signals).
3. **Get per-module PM signoff** — each flow has an owning PM who validates checkpoints and closes OS-silent items.
4. **Map each checkpoint to a source of truth in code / DB** — walk the codebase to identify the exact table / event / API that proves each checkpoint. Flag gaps for engineering instrumentation.
5. **Hand off to analytics for dashboards** — stream sources to Snowflake; analytics builds break-detection views (one per flow + a reconciliation dashboard).

---

## What's done

A flow monitoring spec, derived directly from the locked CSP OS YAMLs (steps 1–2 above):
- **8 user-journey flows** covering all 8 P0 modules
- **6 cross-system reconciliation flows** for consistency checks no single flow can catch
- Each flow has a trigger, checkpoints (state/artifact + time window), hard-break signals, and OS-silent items flagged for PM closure

### User-journey flows

| # | Flow | Modules | Owner |
|---|---|---|---|
| F1 | Lead allocation → Installation → First-light | Installation, Connection lifecycle | Ashish Raj + Akhil |
| F2 | ISP recharge → Wallet credit + Connection resume | ISP recharge, Wallet, Connection lifecycle | Varun |
| F3 | Customer deactivation → Asset recovery initiated | Connection lifecycle, Netbox recovery | Bhavin |
| F4 | Pickup task lifecycle (open → scan → reward) | Netbox recovery, Wallet | Bhavin |
| F5 | Wallet withdrawal | Wallet | Jaivin |
| F6 | Device order → Dispatch → Custody → App visibility | Netbox list | Bhavin |
| F7 | Service ticket / complaint lifecycle | Support resolution | Yash Rana |
| F8 | Per-device deposit ledger | Deposit ledger | Jaivin |

### Reconciliation flows (platform-level — owned by Jaivin)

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
| **1. PM review + signoff** | Get module PMs to validate their flows + close ~9 OS-silent items | Jaivin (drives) + module PMs | Locked spec |
| **2. Source-of-truth mapping** | For each checkpoint, walk code + DB to identify the exact table / event / API that proves it. Flag gaps where no event exists today — Eng to instrument | Jaivin + Eng counterpart | Checkpoint → source mapping per flow |
| **3. Analytics build** | Hand spec + mapping to analytics. Stream sources to Snowflake; build one break-detection dashboard per flow + a reconciliation dashboard | Analytics (consumes) | Live dashboards |

---

## What's not in scope

- Growth / conversion / unit-economics monitoring
- DAS (excluded per direction)
- Exit settlement, Enforcement, Visibility, Capacity & Coverage, FPV, Capability Intervention OSes
- Code-level event design — happens in Phase 2
