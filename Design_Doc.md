# Overview
This is the design document of a proposed system for the County Library Tool Library

## Actors
## Goals/Non-Goals
## Constraints
## Assumptions
## Non-Functional Requirements
## Component Diagram and Description
## Data Model

The data model separates **external authoritative records** (patron identity and standing from the County Library Card API) from **tool-library-owned state** (physical inventory, holds, loans, waivers, overrides, and notification outbox).

> **Prototype vs. Production Note:** In the prototype (`prototype/dist/model.js` and `prototype/dist/seed_data.json`), catalog metadata and physical copy state are combined in a single `tools` collection keyed by `barcode`, and `patrons` embeds both Card API fields and local restrictions. For a multi-branch production system, `Branch`, `Tool` (catalog description/safety/rank), and `ToolCopy` (barcode, branch, condition, status) can be normalized if multiple identical copies share catalog metadata, or kept 1:1 per barcoded asset as shown below.

### Entity Relationship Diagram

```mermaid
erDiagram
    BRANCH ||--o{ TOOL_COPY : houses
    BRANCH ||--o{ HOLD : "pickup location"
    PATRON_PROFILE ||--o{ WAIVER_SIGNATURE : signs
    WAIVER_VERSION ||--o{ WAIVER_SIGNATURE : defines
    PATRON_PROFILE ||--o{ HOLD : places
    PATRON_PROFILE ||--o{ LOAN : borrows
    PATRON_PROFILE ||--o{ ID_OVERRIDE : receives
    TOOL_COPY ||--o{ HOLD : "reserved by"
    TOOL_COPY ||--o{ LOAN : "checked out in"
    HOLD ||--o| NOTIFICATION_OUTBOX : triggers

    BRANCH {
        string branchId PK
        string name
        json openHours
    }

    TOOL_COPY {
        string barcode PK "e.g. T-104"
        string branchId FK
        string name
        string category
        string model
        string description
        int loanDays "1..14"
        decimal replacementValue ">= 0"
        int lateFeeRate "1 or 3 ($/day)"
        int popularityRank "nullable; <= 20 disables hold extension"
        string acquisitionSource "Purchased | Donated"
        boolean donationChecked
        string condition "Working | Fair | Worn | Damaged | Broken | Lost"
        string status "Available | On hold | Checked out | Maintenance | Retired"
        string safetyUrl
        string safetyNote
        string notes "intake, damage, audit, or retirement notes"
        boolean needsAudit
    }

    PATRON_PROFILE {
        string cardNumber PK "From County Library Card API"
        int holdLimit "default 5"
        int holdIntervalDays "default 0 (cooldown between holds)"
        boolean blocked "tool-library-only block"
        string blockReason
    }

    WAIVER_VERSION {
        string version PK "e.g. 1.0"
        string text
        datetime effectiveAt
    }

    WAIVER_SIGNATURE {
        string signatureId PK
        string cardNumber FK
        string waiverVersion FK
        string waiverTextSnapshot
        string electronicSignature
        datetime signedAt
        string storageUri "durable cloud storage reference"
    }

    HOLD {
        string holdId PK "e.g. H-EXT001"
        string cardNumber FK
        string barcode FK
        string branchId FK "snapshot of pickup branch"
        datetime createdAt
        datetime expiresAt "createdAt + 24h (or +48h if extended)"
        string status "Active | Picked up | Expired"
        boolean extended "true after 1st 24h extension"
    }

    LOAN {
        string loanId PK
        string cardNumber FK
        string barcode FK
        datetime checkedOutAt
        datetime dueAt "checkedOutAt + loanDays"
        int rateSnapshot "1 or 3 ($/day at checkout)"
        decimal valueSnapshot "replacementValue at checkout"
        datetime returnedAt "nullable"
        decimal lateFee "assessed on return or markLost"
        string returnCondition "Working | Damaged | Broken | Lost"
        string notes
        boolean lost
        boolean resolved "true once unreturned/lost tool is settled"
    }

    ID_OVERRIDE {
        string overrideId PK
        string cardNumber FK
        string staffId "authenticated clerk"
        string reason
        datetime createdAt
    }

    NOTIFICATION_OUTBOX {
        string notificationId PK
        string holdId FK
        string cardNumber FK
        string recipientEmail
        string message
        datetime createdAt
        string status "Pending | Sent | Failed | DeadLetter"
        int retryCount
    }
```

### External Read-Only Data (County Library Card API)
Queried on patron lookup, hold placement, and checkout; never authoritative in local storage:
- `cardNumber`, `valid` (card standing), `name`, `email`, `phone`, `address`, `dateOfBirth` / `age` (note: `Initial-Questions.md` lists name, phone, address, email, and card number; `seed_data.json` also includes `age` for 18+ checks).

### Key Design Choices in the Model
1. **Fee Snapshotting on `LOAN`:** `rateSnapshot` and `valueSnapshot` are copied from `TOOL_COPY` at checkout time (as implemented in `prototype/dist/model.js`) so later inventory edits or fee-tier reclassifications do not retroactively change fees on open loans.
2. **Immutable Waiver Snapshots:** Each `WAIVER_SIGNATURE` records both `waiverVersion` and the exact text/signature timestamp (stored in durable cloud storage per `Functional_Spec.md`) so updating the active waiver version preserves prior legal proof and automatically triggers re-signing on next checkout.
3. **Tool-Scoped Privileges:** `PATRON_PROFILE.blocked`, `holdLimit`, and `holdIntervalDays` isolate tool-lending restrictions from county book-borrowing privileges (`Initial-Questions.md`).
4. **Transactional Outbox for Notifications:** `NOTIFICATION_OUTBOX` decouples hold expiration from external Email Service availability (`Functional_Spec.md` UC-04 4a).

## Interfaces
## Invariants

These invariants must hold at rest and across every committed transaction.

### 1. Inventory & Circulation State Consistency
- **Unique Asset Identity:** Every `TOOL_COPY` has a unique, non-empty uppercase `barcode`.
- **Single Active Loan per Copy:** At most one `LOAN` with `returnedAt IS NULL AND lost = false` may exist for a given `barcode`.
- **Single Active Hold per Copy:** At most one `HOLD` with `status = 'Active'` may exist for a given `barcode`.
- **Status-to-Record Bijection:**
  - `TOOL_COPY.status = 'Checked out'` $\iff$ there exists an open non-lost `LOAN` for that `barcode`.
  - `TOOL_COPY.status = 'On hold'` $\iff$ there exists an `Active` `HOLD` for that `barcode`.
  - A copy cannot simultaneously have an `Active` `HOLD` and an open `LOAN`.
- **Condition vs. Availability:** A copy with `condition IN ('Damaged', 'Broken', 'Lost')` or `status = 'Retired'` must **never** have `status = 'Available'` or be eligible for holds/checkouts.
- **In-Flight Mutation Lock:** While `TOOL_COPY.status IN ('On hold', 'Checked out')`, staff cannot manually change `status`, and while `'On hold'`, cannot change `branchId`.
- **Unresolved Loss Lock:** A copy linked to a `LOAN` with `lost = true AND resolved = false` must remain `status = 'Retired'` until the loss is resolved.
- **History Preservation:** Retiring a tool (`status = 'Retired'`) removes it from public catalog search/holds while preserving all historical `LOAN`, `HOLD`, and damage records.

### 2. Patron Eligibility, Verification & Limits
- **Valid Card & Age Gate:** Only patrons with a verified valid County Library card and `age >= 18` may sign waivers or check out tools. *(Open question: confirm whether patrons under 18 should also be blocked from placing online holds in UC-03.)*
- **In-Person Identity Verification:** Checkout requires either visual photo ID confirmation (`photoId = true`) or a non-empty `ID_OVERRIDE.reason` logged with timestamp. Photo ID images/numbers are **never** stored.
- **Waiver Currency:** Checkout requires a `WAIVER_SIGNATURE` matching the current `WAIVER_VERSION`.
- **Borrowing Block & Overdue Gate:** Patrons with `blocked = true`, any unresolved lost loan (`lost = true AND resolved = false`), or any active overdue loan (`dueAt < now`) cannot check out tools. Blocked/unresolved-loss patrons also cannot place or extend holds.
- **Book System Isolation:** Tool blocks, hold limits, and tool late/lost fees never restrict county book borrowing.
- **5-Tool Concurrent Loan Cap:** For every patron, `count(activeLoans) <= 5` at all times, with no duplicate barcodes within a single checkout batch.

### 3. Holds & Extensions
- **Default Hold Window:** Every newly created hold has `expiresAt = createdAt + 24 hours` and `extended = false`.
- **At-Most-Once Extension & Top-20 Exclusion:** A hold can be extended only if `status = 'Active'`, `extended = false`, `popularityRank IS NULL OR popularityRank > 20`, and the patron has no borrowing block. Extension adds exactly 24 hours (`<= 48 hours` total).
- **Patron Hold Quotas:** At hold placement, `count(activeHolds) < patron.holdLimit` and no prior hold for that patron has `createdAt + holdIntervalDays * 24h > now`.
- **Hold Pickup Consistency:** Only the patron who owns an `Active` hold on a copy may check out that `'On hold'` copy; completing checkout transitions the hold to `'Picked up'`.

### 4. Fees, Intake & Audit Rules
- **Loan Term & Tier Bounds:** `0 < loanDays <= 14`, `replacementValue >= 0`, and `lateFeeRate IN {1, 3}`.
- **Late Fee Bound:** On return, `lateFee = min(lateDays * rateSnapshot, 20, valueSnapshot)` where `lateDays` counts full/partial days past the grace period. *(Open question: resolve whether unreturned/lost tools are capped at `$20` as in the prototype or charged full `replacementValue` as stated in `Initial-Questions.md`.)*
- **Damage/Loss Accountability:** Returning a copy as `Damaged` or `Broken`, or marking it `Lost` (permitted only after `dueAt < now`), requires non-empty explanatory `notes`.
- **Donation & Audit Gates:** Donated tools require `donationChecked = true` before saving; flagging `needsAudit = true` or setting `status = 'Retired'` requires non-empty `notes`.

## Failure Modes

### 1. External Dependency Failures

| Failure Mode | Trigger / Cause | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- | :--- |
| **County Library Card API unavailable or timing out** | Network outage, rate limiting, or upstream maintenance | Cannot verify patron card standing/contact info during walk-in checkout (UC-01) or online hold placement (UC-03) | HTTP 5xx / timeout on Card API calls | **Fail closed** on new online holds and unverified checkouts with a clear retry message. For walk-ins, optionally surface a bounded read-only cache with explicit staff override policy, or pause checkouts until API recovers. |
| **Electronic Waiver / Cloud Storage write failure** | Cloud storage outage, permission error, or interrupted request during S3 waiver signing | Checkout cannot legally proceed without durable proof of signature | Non-2xx response or checksum mismatch from object/DB store | **Fail closed** before checkout confirmation (UC-01 step 8). Use idempotent request IDs so clerks can retry safely without creating duplicate waiver records. |
| **Email Service failure during hold expiration** | SMTP/API outage, invalid patron email, or bounce (UC-04 4a) | Patron is not notified that their hold expired; naive synchronous coupling would roll back inventory release and lock the tool | Delivery error / bounce callback from Email Service | **Decouple via transactional outbox:** commit `Hold.status = 'Expired'` and `ToolCopy.status = 'Available'` first so inventory is immediately freed, write to `NOTIFICATION_OUTBOX`, retry with exponential backoff, and move permanent failures to a dead-letter queue for staff review. |

### 2. Concurrency & Race Conditions
*(Critical when moving from the single-browser `localStorage` prototype to a multi-client server.)*

| Failure Mode | Trigger / Cause | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- | :--- |
| **Double-booking / Hold-vs-Checkout race** | Two patrons place a hold on the last `Available` copy simultaneously, or a patron holds a copy while a clerk scans it for walk-in checkout | Two active holds or simultaneous hold + loan on the same physical barcode (violates single-active-hold/loan invariant) | Unique partial index violation or 0-row conditional update | Execute hold placement and checkout inside an ACID transaction using row-level locking (`SELECT ... FOR UPDATE`) or conditional state transitions (`UPDATE tool_copies SET status = 'On hold' WHERE barcode = $1 AND status = 'Available'`). Return a conflict error to the second caller. |
| **Hold expiration vs. pickup/extension race** | System Timer expires a hold at `t = 24h` while the patron clicks "Extend" or a clerk scans the item at the desk | Hold could be marked `Expired` after checkout began, or extended after inventory was released | 0 rows affected on status-guarded update | Guard every transition on current state (`WHERE status = 'Active' AND expiresAt > now()` for extensions/pickups; `WHERE status = 'Active' AND expiresAt <= now()` for expiration). |
| **Stale client / multi-tab staff UI** | Two staff desks (or two tabs) open the same patron or inventory item; in the prototype, `app.js` skips re-rendering `#staff` on `storage` events to avoid interrupting active forms | Clerk sees outdated loan count (`< 5`), outdated hold status, or stale tool fields | Server rejects stale submission via version/ETag or state check | Never rely on client-side checks alone; enforce all invariants server-side on commit and include an optimistic concurrency version (`updatedAt` / `version`) on `TOOL_COPY` and `PATRON_PROFILE` edits. |

### 3. Data Integrity, Operational & Security Failures

| Failure Mode | Trigger / Cause | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- | :--- |
| **Persistence failure silently masked** | DB write error or quota failure (the prototype's `save()` in `model.js` catches `localStorage` errors silently) | Staff hands physical tool and receipt to patron while loan is never persisted (lost asset tracking) | DB transaction error / write exception | In production, **never** swallow storage errors. Generate receipts and display confirmation **only after** transaction commit succeeds. |
| **Unrecognized / personal tool returned** | Patron returns their own unbarcoded tool (Roy scenario) or barcode label is damaged/missing | Risk of checking in a non-library item or leaving real loan open | Barcode lookup finds no matching active loan (UC-02 2a) | Reject unmatched scans and keep loan open. For damaged library labels, provide a Senior Clerk search-by-patron/tool-name lookup to close the loan and reprint/re-affix the asset barcode. |
| **Mis-categorized intake or wrong fee tier** | Inexperienced clerk guesses category, loan days, or `$1` vs `$3` rate (Daryl scenario) | Incorrect catalog visibility or inaccurate late fees | Clerk sets `needsAudit = true` with notes; Senior Clerk reviews audit queue | Require `notes` whenever `needsAudit` is set; snapshot `rate`/`value` onto existing `LOAN`s so audit corrections affect future loans cleanly without corrupting active loan math. |
| **Clock drift / timezone / open-hours mismatch** | Server clock skew, DST transition, or library closed on due+1 day (`Initial-Questions.md`: *"1 day grace period (or until closing on the next open day)"*) | Holds expire prematurely or late fees are overcharged on closed holidays/weekends | NTP drift monitor; fee audit reports | Store all timestamps in UTC, synchronize nodes via NTP, and compute grace deadlines against a per-branch `openHours` / holiday calendar rather than a flat `+ 24h`. |
| **Unauthenticated or unauthorized staff actions** | Prototype has no authentication (`README.md`), whereas UC-01/05/06 require Clerk vs. Senior Clerk roles | Unauthorized manual ID overrides, restriction removals, or audit/retirement changes | Auth/RBAC audit logs | Enforce SSO/session authentication and RBAC (`Clerk` vs. `SeniorClerk`), and record `staffId` on every `ID_OVERRIDE`, restriction change, loss resolution, and `Retired` transition. |