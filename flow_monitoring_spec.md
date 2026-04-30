# CSP App — End-to-End Flow Monitoring Spec (P0)

**Audience:** Analytics — for streaming events/tables to Snowflake and building break-detection dashboards
**Scope:** 25 partners on the new CSP app (rollout cohort)
**Goal:** Detect *hard breaks* in end-to-end flows — state/artifact mismatches, missing handoffs, OS invariant violations. **Not** monitoring growth, conversion, or efficiency.
**Source of truth:** `csp-os-yaml/os/` (CL v1.6+v1.7, ACS v1.9+v1.10, PS v3.4, SR v1.5+amend, CS v2.3, CAEO v1.2, D&A v1.9, QS v1.14)
**Skipped per user:** Enforcement, Exit, Visibility, Capacity & Coverage, Capability Intervention OSes

---

## How to read this

Every flow has:
- **Trigger** — the originating event
- **Modules covered** — which of the 8 P0 modules it spans
- **Checkpoints** — each is an expected state/artifact/event with a time window. If the checkpoint is not satisfied within the window, treat as a hard break.
- **Break signals** — the specific things that, if true, mean the flow has broken. These are what dashboards alert on.
- **OS-silent — confirm** — checkpoints proposed by us where the OS doesn't specify the step (mostly app surfaces and reward credits). These need Jaivin/owners to confirm before analytics implements.

Reconciliation flows are at the end, separately tagged. They're not user-journey breaks — they're cross-system consistency checks that surface bugs no single flow can catch.

---

## Module → flow map

| Module | Primary flow(s) |
|---|---|
| 1. Wallet | **F2** (credit), **F4** (reward credit), **F5** (withdrawal) |
| 2. Netbox list | **F6** |
| 3. Netbox recovery | **F3** (deactivation → idle), **F4** (pickup task) |
| 4. ISP / Connection recharge | **F2** |
| 5. Installation (excl. DAS) | **F1** |
| 6. Support resolution / service tickets | **F7** |
| 7. Deposit ledger | **F8** |
| 8. Connection lifecycle | **F1** (entry), **F2** (pause/resume), **F3** (exit) |

---

# USER-JOURNEY FLOWS

---

## F1. Lead allocation → Installation → First-light

**Trigger:** Connection request created in CL OS (state=`REQUESTED`)
**Modules:** Installation, Connection lifecycle (entry), Netbox list (binding)
**OSes:** D&A → CL → Custody → Quality → CAEO
**Success end-state:** CL=`ACTIVE`, Custody device=`DEPLOYED` with `current_connection_id` set, `CL_INSTALLATION_QUALITY_SIGNAL` emitted to Quality OS, CAEO instantiated

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | CL state = `REQUESTED` | t=0 (at intake) | CL OS | — |
| 2 | D&A allocation: `ALLOCATION_ACCEPTED` emitted; CL T1 → `PENDING_INSTALL` | within P75 = 7 days; expect minutes for active demand | D&A OS, CL OS | — |
| 3 | Install task visible in CSP App task list with connection_id + serviceability info | within minutes of T1 | CSP App | **OS-silent — confirm** task surface + sync window |
| 4 | CSP submits `INSTALLATION_COMPLETE` from app | within P74 = 72 hours of T1 | CSP App → CL OS | — |
| 5 | `CUSTOMER_INSTALLATION_CONFIRMED` received from Customer App | within P74 of T1 | Customer App → CL OS | — |
| 6 | Custody binding verified: device row has `current_connection_id` = this connection AND custody state = `DEPLOYED` | within P_BINDING_WAIT = 60 sec of T2 attempt | Custody OS (`DEVICE_BOUND_TO_CONNECTION`) | — |
| 7 | CL T2 → `ACTIVE` | within P79 = 4 hours of `CUSTOMER_INSTALLATION_CONFIRMED` | CL OS | — |
| 8 | `CL_INSTALLATION_QUALITY_SIGNAL` emitted exactly once with `install_completed_on_time`, `rework_required`, `retry_count` | at T2 INITIAL only | CL OS → Quality OS | — |
| 9 | CAEO record entered: state = `ENABLED` (if customer has valid recharge) or `BLOCKED` (T1-edge, no recharge) | at T2 ACTIVE | CAEO OS | — |

### Hard breaks

- `ALLOCATION_ACCEPTED` emitted but CL never transitions to `PENDING_INSTALL`
- CSP App task list missing the install task (orphan in backend, invisible to partner)
- `INSTALLATION_COMPLETE` received but no `CUSTOMER_INSTALLATION_CONFIRMED` within P74 → should auto-fail T3; if it doesn't, break
- T2 attempted but binding not verified within P_BINDING_WAIT → should fail with `BINDING_MISSING`; track that this code path actually fires
- **CL = `ACTIVE` but no `DEPLOYED` device with matching `current_connection_id`** (INV-CLO-NEW + INV-ACO-22 violation — orphan ACTIVE)
- CL = `ACTIVE` but no `CL_INSTALLATION_QUALITY_SIGNAL` emitted to Quality (INV-CLO-04)
- Retry count ≥ P78 = 3 → T12 auto-deactivation should fire; track that it does
- CL stuck in `PENDING_INSTALL` > P74 + retry budget P78 with no terminal outcome

---

## F2. ISP recharge → Connection resume + Wallet credit

**Trigger:** CSP-side ISP recharge confirmed by `RECHARGE_VALIDATOR` (`RECHARGE_CONFIRMED` emitted)
**Modules:** ISP recharge, Wallet (credit side), Connection lifecycle (T5 if PAUSED)
**OSes:** RECHARGE_VALIDATOR → CL → Compensation → Payment → CAEO
**Success end-state:** CL=`ACTIVE`, wallet credited C01=₹300 (BASE_PAYOUT), CAEO refreshed

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | CSP App: ISP recharge attempt logged with connection_id + plan | t=0 | CSP App / partner-isp-integration-service | **OS-silent — confirm** app event |
| 2 | `RECHARGE_CONFIRMED` event published with `recharge_event_ref` | within recharge automation cycle (saga) | RECHARGE_VALIDATOR | **OS-silent on max latency — propose 15 min** |
| 3 | If CL was `PAUSED`: T5 → `ACTIVE`; if CL was `ACTIVE`: no state change, only emission | same transaction as `RECHARGE_CONFIRMED` | CL OS | — |
| 4 | CAEO recomputes: customer entitlement gate; state may flip to `ENABLED` if customer recharge also valid | same window as T5 | CAEO OS | — |
| 5 | `COMP_CONNECTION_CREDIT_ISSUED` emitted (credit_type=`CONNECTION_ENTITLEMENT`, amount=C01=₹300, `recharge_event_ref` set) | immediate, no batching (INV-PAY-12) | Compensation OS → Payment OS | — |
| 6 | Wallet ledger: `BASE_PAYOUT` entry posted; balance += ₹300 | same execution window as #5 | Payment OS | — |
| 7 | Wallet balance + new transaction visible in CSP App | within app sync cycle | CSP App | **OS-silent — confirm** sync SLA |

### Hard breaks

- ISP recharge attempt completed in app but no `RECHARGE_CONFIRMED` within proposed 15 min → automation/saga failure (high risk per current architecture)
- `RECHARGE_CONFIRMED` but CL stays `PAUSED` (T5 didn't fire)
- `RECHARGE_CONFIRMED` but no `COMP_CONNECTION_CREDIT_ISSUED` emitted (INV-CS-07 violation)
- `COMP_CONNECTION_CREDIT_ISSUED` but no wallet ledger entry within same window (INV-PAY-12 violation)
- Duplicate `COMP_CONNECTION_CREDIT_ISSUED` for same `recharge_event_ref` (INV-CS-08 idempotency violation)
- `CL_RECHARGE_CONFIRMED` count > 1 per connection per 30-day window (INV-CLO-15 violation)
- Wallet posture is `HOLD`/`FROZEN` but credit was emitted → expected; **but** withdrawal allowed in this state would be a separate break (see F5)

---

## F3. Customer deactivation → Asset recovery initiated

**Trigger:** `USER_DEACTIVATION_REQUEST` or `SYSTEM_DEACTIVATION` (CL T6/T7/T10/T11) — this matches user's example flow #1
**Modules:** Connection lifecycle (exit), Netbox recovery, Deposit ledger (touch)
**OSes:** CL → Custody → CAEO → Payment
**Success end-state:** CL=`PENDING_DEACTIVATION` then `DEACTIVATED` (within P77), Custody=`IDLE` (or onward), CAEO archived, idle counter started, pickup task visible to CSP

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | CL T6/T7/T10/T11 → `PENDING_DEACTIVATION`; `CL_DEACTIVATION_INITIATED` emitted | t=0 | CL OS | — |
| 2 | If a device was `DEPLOYED` for that connection: Custody T → `IDLE`; `last_connection_id` preserved (INV-ACO-20); `current_connection_id` = null | within seconds of #1 | Custody OS | — |
| 3 | CAEO record closed/archived (T8) | at #1 | CAEO OS | — |
| 4 | Idle counter starts on the device | at #2 | Custody OS | — |
| 5 | CSP App "to be picked up" / "idle" surface displays the device with serial + connection metadata | within app sync cycle | CSP App | **OS-silent — confirm** surface name + SLA (this is the partner-facing artifact in user's example #1) |
| 6 | After P19 idle threshold elapses: `CUSTODY_CARRY_FEE_ACCRUED` daily emission → wallet `CARRY_FEE` debit (floor ₹0, overflow → liability) | daily P_ACO_EMISSION_CADENCE | Custody → Payment OS | — |
| 7 | CSP initiates retrieval (transitions Flow F4): `IDLE` → `RETRIEVAL_PENDING` | before P_ACO_WRITE_OFF_WINDOW (TBD) | Custody OS | — |
| 8 | T8 (P77 = 30 days from #1): `DEACTIVATION_COMPLETE` → CL `DEACTIVATED` (terminal) | within P77 | CL OS | — |

### Hard breaks

- `CL_DEACTIVATION_INITIATED` emitted but the previously DEPLOYED device still has `current_connection_id` set (orphan binding — INV-ACO-22 violation)
- Device IDLE in backend but CSP App pickup surface doesn't show it (or shows wrong device)
- Idle counter not started after deactivation
- Carry fee not accruing after P19 idle days
- CL stuck in `PENDING_DEACTIVATION` beyond P77 with no `DEACTIVATED` transition
- More than one device flips IDLE for the same single deactivation (cardinality bug — INV-ACO-21)
- `DEACTIVATED` connection still has open SR complaints not transitioned to `UNRESOLVABLE` (cross-OS handshake failure)

---

## F4. Pickup task lifecycle (open → ack → scan → close + reward)

**Trigger:** Device enters `RETRIEVAL_PENDING` (or CSP opens the pickup task in app) — this matches user's example flow #2
**Modules:** Netbox recovery (operational), Wallet (reward credit)
**OSes:** Custody → (Compensation?) → Payment
**Success end-state:** Device=`RETURNED`, deposit ledger entry created, reward credit posted to wallet

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | Device state = `RETRIEVAL_PENDING` | t=0 | Custody OS | — |
| 2 | CSP App: pickup task visible with device_id, scan CTA, scan-help info | within app sync cycle | CSP App | **OS-silent — confirm** surface |
| 3 | CSP opens task → "acknowledged" event logged | t < P20 | CSP App | **OS-silent — confirm** ack event exists; OS doesn't track an ack substate |
| 4 | CSP scans device QR/barcode → app submits scan → backend matches device_id to the pickup task | t < P20 | CSP App + backend | **OS-silent — confirm** scan endpoint + match logic |
| 5 | Custody T: `RETRIEVAL_PENDING` → `RETURNED` (or `DAMAGED` after inspection); `CUSTODY_STATE_CHANGED` + `CUSTODY_CONDITION_CLASSIFIED` emitted | within P20 of #1 | Custody OS → Payment OS | — |
| 6 | Deposit ledger entry: `DEVICE_RETURN_CREDIT` (cash_status=`PENDING_SETTLEMENT`) created; `DEPOSIT_BALANCE_UPDATED` emitted | same transaction as #5 | Payment OS | — |
| 7 | Reward credit (e.g., user's example "Rs. 50") emitted as `COMP_CONNECTION_CREDIT_ISSUED` (credit_type likely `PROGRAM_CREDIT`) → wallet credit | within reward processing window | Compensation OS → Payment OS | **OS-silent — confirm** credit type + amount; new OS doesn't list a `ROUTER_PICKUP` reason |
| 8 | Wallet balance + reward txn visible in CSP App | within sync cycle | CSP App | **OS-silent — confirm** sync SLA |

### Hard breaks

- Pickup task displayed in app but no matching device in `RETRIEVAL_PENDING` backend state (orphan UI)
- Scan submitted but device never transitions out of `RETRIEVAL_PENDING`
- `RETURNED` reached but no `DEVICE_RETURN_CREDIT` ledger entry (INV-PS-08 violation)
- `RETURNED` reached but no reward credit posted (assuming reward exists in new OS — must confirm)
- Device remains in `RETRIEVAL_PENDING` > P_ACO_WRITE_OFF_WINDOW → auto-write-off (`DEVICE_WRITE_OFF_TRIGGERED` → `DEVICE_WRITE_OFF_CONFIRMED`) should fire; if not, break (INV-ACO-16 — deterministic, no override)
- Two scans of same device produce two reward credits (idempotency break)
- Device flagged `DAMAGED` but no `DAMAGE_CLAIM` deposit entry

---

## F5. Wallet withdrawal

**Trigger:** CSP requests withdrawal in app — matches user's example flow #3
**Modules:** Wallet
**OSes:** Payment OS
**Success end-state:** Wallet debited atomically, bank credited, `WITHDRAWAL_COMPLETED` emitted, daily count incremented

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | CSP submits withdrawal request from app | t=0 | CSP App | — |
| 2 | Pre-checks all pass: wallet posture = `ACTIVE` (not `HOLD`/`FROZEN`/`SETTLING`/`CLOSED`); today ∈ P175 days; today's withdrawal count < P176 (default 1); exactly 1 `ACTIVE` bank account exists (INV-PS-22, INV-PS-23) | synchronous | Payment OS | — |
| 3 | Withdrawal executed atomically (no `INITIATED` state — INV-PS-17) | same request | Payment OS | — |
| 4 | Exactly one terminal event: `WITHDRAWAL_COMPLETED` OR `WITHDRAWAL_FAILED` (INV-PS-21) | within bank confirmation window | Payment OS | — |
| 5 | If `COMPLETED`: wallet ledger has `WITHDRAWAL` debit entry, balance reduced by exact amount; daily withdrawal count incremented | same transaction | Payment OS | — |
| 6 | If `FAILED`: rollback applied, no debit persisted, balance unchanged | same transaction | Payment OS | — |
| 7 | CSP App reflects new balance + transaction in history | within sync cycle | CSP App | **OS-silent — confirm** sync SLA |
| 8 | Daily withdrawal counter for this CSP visible to CSP / analytics | — | Payment OS | **OS-silent — confirm** counter is exposed (user's example #3 explicitly calls this out) |

### Hard breaks

- Withdrawal succeeded despite wallet posture in `HOLD` / `FROZEN` / `SETTLING` (INV-PAY-03)
- Withdrawal succeeded with no `ACTIVE` bank account (INV-PS-23)
- Withdrawal succeeded on non-P175 day or beyond P176 daily cap (INV-PS-16)
- **Wallet balance went negative** at any point (INV-PAY-02 violation — must floor at ₹0)
- Withdrawal initiated but neither `WITHDRAWAL_COMPLETED` nor `WITHDRAWAL_FAILED` emitted (INV-PS-21 violation — silent failure)
- `WITHDRAWAL_FAILED` but balance not restored (rollback failure → real money loss)
- Daily withdrawal count not incremented after `WITHDRAWAL_COMPLETED`
- Withdrawal amount in app ≠ amount in `WITHDRAWAL_COMPLETED` payload ≠ wallet ledger debit (3-way mismatch)

---

## F6. Device order → Dispatch → Custody → App visibility (Netbox list)

**Trigger:** CSP submits device order in app
**Modules:** Netbox list
**OSes:** Custody (+ Capacity for cap check)
**Success end-state:** Device(s) `CUSTODIED`, count visible in CSP App "My Devices"

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | Order submitted → ordering state = `REQUESTED`; `DEVICE_ORDER_REQUESTED` emitted | t=0 | Custody OS | — |
| 2 | Capacity OS cap check (vs P60 zone-specific) → `APPROVED` (≤ cap) or `REJECTED` (cap exceeded / ineligible / duplicate) | synchronous-to-near-real-time | Custody OS + Capacity OS | **OS-silent — propose** max latency 5 min |
| 3 | If `APPROVED`: Wiom Ops dispatches → state = `DISPATCHED`; `DEVICE_ORDER_DISPATCHED` emitted | variable (operational) | Custody OS + Wiom Ops | — |
| 4 | CSP receives device physically → confirms → state = `CUSTODIED`; idle counter starts | within P-ACO-01 = 72 hours of `DISPATCHED` | Custody OS | — |
| 5 | If 72h elapses without confirmation → state auto-flips to `REJECTED`; `DEVICE_ORDER_TIMEOUT` emitted | exactly at P-ACO-01 | Custody OS | — |
| 6 | CSP App "My Devices" displays new device count + serial(s) under "Free / In Office" | within app sync cycle | CSP App | **OS-silent — confirm** surface + SLA |

### Hard breaks

- `REQUESTED` stuck > 5 min with no `APPROVED`/`REJECTED` outcome
- `APPROVED` but Wiom Ops never dispatches (ageing > operational SLA — flag for review)
- `DISPATCHED` but neither `CUSTODIED` nor auto-`REJECTED` at P-ACO-01 (timer didn't fire — INV-ACO-12 / 72h determinism)
- Device count in CSP App ≠ count of `CUSTODIED` rows for that CSP in backend
- More than one active ordering record per CSP (INV-ACO-13 violation)
- Cap bypassed: count of `CUSTODIED`+`DEPLOYED`+`IDLE` for CSP > P60 cap (INV-ACO-14)
- Device entered `CUSTODIED` without going through `REQUESTED → APPROVED → DISPATCHED` (INV-ACO-12 violation — back-door insert)

---

## F7. Service ticket / complaint lifecycle

**Trigger:** Customer-raised or system-detected complaint enters SR OS (`INTAKE`)
**Modules:** Support resolution / service tickets
**OSes:** SR → CAEO (input) → Quality (output) → Custody (if DEVICE_SWAP)
**Success end-state:** Complaint terminal at `CLOSED` / `UNRESOLVABLE` / `REDIRECTED`, with `COMPLAINT_RESOLUTION_SIGNAL` emitted exactly once to Quality OS (except REDIRECTED, which is silent)

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | `COMPLAINT_RECEIVED` → state `INTAKE` | t=0 | SR OS | — |
| 2 | Classification engine produces `primary_class` + `secondary_subtype`; CAEO context (`CAEO_ACCESS_STATE_CHANGED`) attached as input → state `CLASSIFIED` | within P89 = 5 minutes | SR OS + CAEO OS | — |
| 3 | If `primary_class=REQUEST` → state `REDIRECTED` (terminal, no signal) | at #2 | SR OS | — |
| 4 | Else translation engine creates task → state `ASSIGNED`; `COMPLAINT_TASK_CREATED` emitted | within P90 = 10 minutes of #2 | SR OS | — |
| 5 | Task acknowledged by executor (CSP/Platform) — else Tier 0 escalation fires (`FIRST_RESPONSE_MISSED`) | within P_SR_RESPONSE_WINDOW = 1 hour | SR OS | — |
| 6 | Resolution within SLA: Tier 1 escalation fires if breached | P91 = 4h (SERVICE_ISSUE/SYSTEM_ANOMALY) or P92 = 24h (INSTALLATION_DEFECT) | SR OS | — |
| 7 | Executor confirms resolution → state `PENDING_VERIFICATION` | — | SR OS | — |
| 8 | Verification: telemetry `SYSTEM_VERIFIED` (P98=15min) → `RESOLVED`; OR customer `CUSTOMER_CONFIRMED` (P97=2h) → `RESOLVED`; OR `TIMEOUT_AUTO_RESOLVED` after P97 expiry | per timer | SR OS | — |
| 9 | `RESOLVED` → `CLOSED`; **`COMPLAINT_RESOLUTION_SIGNAL` emitted exactly once** to Quality OS with full payload (INV-SR-04, INV-SR-12) | at terminal | SR OS → Quality OS | — |
| 10 | If resolution = `DEVICE_REPLACED`: `DEVICE_SWAP` emitted to Custody only after G6-G11 guards (connection ACTIVE, complaint in ASSIGNED/ESCALATED, etc. — INV-SR-NEW-1, NEW-2) | within P_SWAP_COMPLETION_TIMEOUT = 120 sec | SR OS → Custody OS | — |

### Hard breaks

- `INTAKE` > P89 without `CLASSIFIED` (classification engine stalled)
- `CLASSIFIED` > P90 without `ASSIGNED` (no task created — INV-SR-03 violation)
- `ASSIGNED` > P_SR_RESPONSE_WINDOW (1h) without ack and **no Tier 0 escalation fired** (INV-SR-22 violation)
- Resolution SLA breached but no Tier 1 escalation event emitted
- `CLOSED` or `UNRESOLVABLE` reached but **no `COMPLAINT_RESOLUTION_SIGNAL` emitted** (INV-SR-04 — flagship break) OR more than one emitted (idempotency break)
- Reopen on same connection_id+primary_class within P_SR_REOPEN_WINDOW (48h) creates a new lineage instead of attaching to original (INV-SR-21)
- `CL_CONNECTION_DEACTIVATED` received but open complaints on that connection not transitioned to `UNRESOLVABLE` (cross-OS handshake)
- `DEVICE_SWAP` emitted without G6-G11 guards passed
- Escalation count > P95 = 2 without transitioning to `UNRESOLVABLE`

---

## F8. Per-device deposit ledger (collect → carry fee → return / forfeit)

**Trigger:** Device transitions to `CUSTODIED` (deposit collection event)
**Modules:** Deposit ledger
**OSes:** Custody → Payment OS → Compensation (FPV instrument selection at exit)
**Success end-state:** Per-device ledger entries balanced, carry fees bounded, return/loss reconciled, exit Tranche 2 release on exit

### Checkpoints

| # | Expected state / artifact / event | Time window | Source | OS-silent? |
|---|---|---|---|---|
| 1 | Device → `CUSTODIED`; `CUSTODY_STATE_CHANGED` emitted to Payment OS | t=0 | Custody OS | — |
| 2 | Deposit ledger entry: `DEVICE_ISSUED` (debit, locks deposit) created; `DEPOSIT_BALANCE_UPDATED` emitted | same transaction (INV-PS-08) | Payment OS | — |
| 3 | `cash_status` = `SETTLED` if `INITIAL_DEPOSIT` covers, else `PENDING_SETTLEMENT` | at #2 | Payment OS | — |
| 4 | After P19 idle threshold (in `CUSTODIED` or `IDLE`): daily `CUSTODY_CARRY_FEE_ACCRUED` emitted; wallet `CARRY_FEE` debit posted; if wallet at floor ₹0, overflow → liability auto-adjust | daily, per P_ACO_EMISSION_CADENCE | Custody → Payment OS | — |
| 5 | Per-device cumulative carry fee ≤ P_ACO_MAX_CARRY_CAP (mandatory hard cap — INV-ACO-15) | continuously | Payment OS | — |
| 6 | On `RETURNED`: deposit ledger entry `DEVICE_RETURN_CREDIT` (cash_status=`PENDING_SETTLEMENT`) created | at custody T → RETURNED | Payment OS | — |
| 7 | On `DAMAGED`: `CUSTODY_CONDITION_CLASSIFIED` → `DAMAGE_CLAIM` ledger entry; on `LOST`: `ASSET_LIABILITY_SETTLED` → `LOSS_RECOVERY` + `DEPOSIT_FORFEITURE` entries | at custody terminal | Payment OS | — |
| 8 | On `WRITTEN_OFF` (deterministic at P_ACO_WRITE_OFF_WINDOW): `DEVICE_WRITE_OFF_CONFIRMED` → ledger reflects forfeiture / liability | per timer | Custody → Payment OS | — |
| 9 | At Exit S5 / Tranche 2: `SETTLEMENT_RELEASE` entry posted; all `PENDING_SETTLEMENT` entries flip to `SETTLED` | at exit, dual-gated by Custody confirm + Payment confirm | Payment OS | — |

### Hard breaks

- Device `CUSTODIED` but no `DEVICE_ISSUED` ledger entry (INV-PS-08 — every state change emits a ledger entry)
- Carry fee accrued but no wallet debit OR debit > P_ACO_MAX_CARRY_CAP (INV-ACO-15)
- Wallet went negative due to carry fee (INV-PAY-02 — should overflow to liability instead)
- `RETURNED` but no `DEVICE_RETURN_CREDIT` entry
- `LOST`/`DAMAGED` but no corresponding loss/damage ledger entry
- Device `RETRIEVAL_PENDING` > P_ACO_WRITE_OFF_WINDOW but no `WRITTEN_OFF` (INV-ACO-16 — must be deterministic)
- Sum of per-device deposit entries for a CSP ≠ CSP's deposit balance (covered in R6 reconciliation)
- `cash_status=PENDING_SETTLEMENT` entries older than expected window with no resolution

---

# RECONCILIATION FLOWS *(separately tagged — not user journeys, but cross-system consistency checks)*

These detect breaks no single flow can catch on its own. Run on a schedule, alert on any non-zero delta or violation.

---

## R1. Daily wallet ledger reconciliation *(reconciliation)*

**Spec:** INV-PAY-01
**Run:** Daily at P202 = 02:00 IST
**For each CSP:**
- `entitlement_total` (sum of `COMP_CONNECTION_CREDIT_ISSUED` amounts) − `wallet_total` (sum of credits − debits) − `liability_total` (sum of liability auto-adjusts) = **0**

**Break:** any non-zero delta on any CSP

---

## R2. Custody ↔ Connection binding integrity *(reconciliation)*

**Spec:** INV-CLO-NEW (v1.7), INV-ACO-18, INV-ACO-21, INV-ACO-22
**Run:** Continuous / hourly
**Checks:**
- For every `CL.state=ACTIVE` connection: exactly one Custody device with `current_connection_id` = that connection_id AND `custody_state=DEPLOYED`
- For every Custody device with `current_connection_id` set: `custody_state=DEPLOYED` (INV-ACO-18)
- No `connection_id` appears in `current_connection_id` of more than one device (INV-ACO-21)
- No `custody_state=DEPLOYED` device has `current_connection_id=null`

**Break:** any orphan ACTIVE connection without a bound device, or any double-bound device, or any DEPLOYED device with null binding

---

## R3. Complaint resolution signal completeness *(reconciliation)*

**Spec:** INV-SR-04, INV-SR-12
**Run:** Daily
**Check:**
- `count(complaints with state ∈ {CLOSED, UNRESOLVABLE} closed today)` == `count(COMPLAINT_RESOLUTION_SIGNAL emitted today)`
- Schema check: every emitted signal has all locked fields (INV-SR-12)

**Break:** any delta, any schema-incomplete signal

---

## R4. Compensation credit emission completeness *(reconciliation)*

**Spec:** INV-CS-07, INV-CS-08, INV-PAY-12
**Run:** Daily
**Checks:**
- Every distinct CSP-side `recharge_event_ref` confirmed today → exactly one `COMP_CONNECTION_CREDIT_ISSUED` with `credit_type=CONNECTION_ENTITLEMENT` (no missing, no duplicate)
- Every `COMP_CONNECTION_CREDIT_ISSUED` today → exactly one wallet ledger `BASE_PAYOUT` entry with matching amount within same execution window
- C02 cycle close: every CSP with `COMPLIANT` composite + `Service Stability COMPLIANT` → exactly one `BONUS_CREDIT` emission per cycle

**Break:** any orphan recharge (no credit), any orphan credit (no recharge), any missing wallet posting

---

## R5. Connection state singularity + stuck-state sweep *(reconciliation)*

**Spec:** INV-CLO-01, INV-CLO-02, INV-CLO-04, P74-P77 timeouts
**Run:** Continuous / hourly
**Checks:**
- Every connection has exactly one canonical state row (no orphans, no duplicates)
- No connection in `REQUESTED` > P75 = 7 days without `REQUEST_EXPIRED` transition (T9)
- No connection in `PENDING_INSTALL` > P74 = 72h × P78 = 3 retries without terminal outcome
- No connection in `PAUSED` > P76 = 90 days without `PAUSE_DURATION_EXCEEDED` (T7)
- No connection in `PENDING_DEACTIVATION` > P77 = 30 days without `DEACTIVATED` (T8)
- Every state transition has an emitted `CL_STATE_CHANGED` signal (INV-CLO-04 — no silent transitions)

**Break:** any state row violating the rules above

---

## R6. Deposit ledger conservation *(reconciliation)*

**Spec:** INV-PS-08, deposit ledger entry-type table
**Run:** Daily
**Checks:**
- For every CSP: `sum(deposit ledger entries by sign) == current_deposit_balance`
- For every device with terminal Custody state (RETURNED/DAMAGED/LOST/WRITTEN_OFF): the matching deposit ledger entry exists
- `cash_status=PENDING_SETTLEMENT` entries with `entry_age > expected_window` flagged for review (settlement stuck)

**Break:** any ledger sum mismatch, any terminal device without matching ledger entry, any aged-PENDING_SETTLEMENT entry

---

# OPEN ITEMS — confirmation needed before analytics implements

These are the **OS-silent — confirm** flags called out above, consolidated:

| Flow | Item | Why it matters |
|---|---|---|
| F1 #3 | Install task surface in CSP App + sync SLA | Used to detect "task in backend, not visible to partner" |
| F2 #1 | App-side ISP recharge attempt event | Without this, can't detect recharge attempts that never reach `RECHARGE_VALIDATOR` |
| F2 #2 | Max acceptable latency from CSP recharge attempt → `RECHARGE_CONFIRMED` | OS doesn't bound this; proposing 15 min for monitoring |
| F2 #7, F4 #8, F5 #7, F6 #6 | App-sync SLA for wallet balance / pickup task / device list / withdrawal txn | Common — needs one canonical answer for the app refresh window |
| F3 #5 | Pickup-task / idle-device CSP App surface name | User's example flow #1 explicitly requires this — must confirm exact surface |
| F4 #3, #4 | Pickup task acknowledged event + scan submission endpoint | New OS doesn't model "ack" or scan endpoint. Confirm new system equivalents |
| F4 #7 | Pickup reward credit type + amount | User's example #2 says "Rs. 50 reward" but new OS doesn't list a `ROUTER_PICKUP` reason. Confirm whether reward exists and how it's emitted |
| F5 #8 | Daily withdrawal counter exposure | User's example #3 requires monitoring daily count incrementation — confirm where it lives |
| F8 | P_ACO_MAX_CARRY_CAP, P_ACO_DEVICE_VALUE, P_ACO_WRITE_OFF_WINDOW values | OS marks these "team proposes value" — must finalize before threshold-based monitors can fire |

---

# What is NOT covered (and why)

- **Customer-side flows beyond CAEO** (recharge UX, captive portal experience) — out of CSP-app scope
- **Quality OS calibration / pattern detection** — Quality is downstream of these flows; if F1-F8 are healthy, Quality has clean inputs. Quality-internal calibration drift is a separate problem
- **Enforcement / Exit / Capacity / Visibility / FPV / Capability Intervention OSes** — per user's instruction (incomplete or out-of-scope at this stage)
- **DAS (Device Activation System)** — explicitly excluded from Installation flow per user
- **Growth / efficiency / unit economics** — explicitly out of scope; this spec is breakage-only
- **Code-level events** — explicitly deferred to later phase

---

**Next step:** Walk through this with Jaivin, close the open items, then hand to analytics for streaming/dashboard build.
