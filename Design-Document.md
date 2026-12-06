# County Tool Lending Library Design

## Overview

The county library is adding tool lending at a separate physical location, with room to add more tool branches. Patrons browse the public catalog and reserve a specific copy (referring an individual barcoded tool unit) for pickup. Clerks verify borrowers in person, check tools out, inspect returns, and maintain inventory. The system answers three operational questions for every copy: where it belongs, whether it can circulate, and who has it if it is on loan.

The repository contains a working browser prototype. Its public and staff screens share an in-browser model, seed fixtures, and `localStorage`. Staff screens open without sign-in, waiver signatures stay in browser storage, and hold expiration uses a browser timer and simulated notification outbox. The design below proposes a shared application service, transactional storage, and county integrations for deployment across desks and branches. [Prototype instructions](README.md) · [Browser model](prototype/dist/model.js) · [Seed data](prototype/dist/seed_data.json)

## Actors

| Actor                                 | Responsibilities                                                                                                                                                                                                              |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Patron                                | Search the catalog, review safety information, place or extend a hold, present a county card and photo ID at pickup, sign the current waiver when required, and return tools. A donor can offer tools for staff inspection.   |
| Clerk                                 | Verify eligibility, record authorized photo-ID exceptions, process loans and returns, handle loss, adjust tool borrowing restrictions, and add purchased or donated inventory with the appropriate permissions.               |
| Senior clerk                          | Perform clerk duties, reconcile flagged inventory entries, and retire tools with a recorded reason.                                                                                                                           |
| System timer                          | Trigger hold expiration, copy release, and follow-up notification processing.                                                                                                                                                 |
| County Library Card API               | Validate cards and provide the identity and contact data available to authorized staff and integrations.                                                                                                                      |
| Electronic waiver service and archive | Capture acceptance of a specific waiver version and preserve durable signature evidence.                                                                                                                                      |
| County notification service           | Deliver hold-expiration emails and report delivery or submission failures where supported.                                                                                                                                    |

## Goals/Non-Goals

### Goals

- **Catalog & safety:** Publish searchable tool availability by branch, including copy details, lending periods, and safety resources.
- **Holds & checkouts:** Support timed holds, eligible extensions, walk-in checkouts, and hold-to-loan conversion at pickup.
- **Loans, fees & history:** Enforce borrower eligibility and lending limits, track due dates and returns, calculate late fees, and preserve tool and patron history.
- **Inventory & restrictions:** Support barcode-based intake, donation inspections, audit reviews, maintenance, tool retirement, and patron borrowing restrictions.

### Non-goals

- **Existing county systems:** Do not rebuild book circulation, library card issuance/management, or a standalone notification service—the county already operates these.
- **Card scanning hardware:** Do not support barcode or RFID scanning of library cards; staff enter card numbers manually.
- **Automated categorization:** Do not auto-classify tools; staff assign categories and tiers manually.
- **ID scanning & storage:** Do not scan, store, or auto-verify photo IDs; staff inspect them in person at the desk.
- **Native mobile apps:** Deliver patron and staff experiences through a responsive website rather than dedicated mobile apps.

[Functional specification](Functional_Spec.md) · [Initial project description](Initial-Description.md)


## Constraints

| Area | Rule |
| --- | --- |
| Borrower eligibility | Requires a valid county card, age 18 or older (verified via photo ID by a clerk or authorized override), clearance of applicable tool restrictions and overdue loans, and a current signed waiver. Photo ID is checked in person or covered by a documented exception. |
| Loan terms | Up to five active tool loans per patron across branches. Standard and maximum loan period is 14 days, with shorter item-specific periods configurable by authorized staff and applied automatically at checkout. Tool limits and blocks are independent of book borrowing. |
| Holds | Available copies can be held for 24 hours. Active holds outside the top 20 most frequently borrowed tools may receive one 24-hour extension. Patron-specific limits and placement intervals apply, and pickup is at the recorded branch. |
| Standard late fees | Apply a grace period through closing on the next open day after the due date. After grace ends, charge $1 per billable day for standard tools or $3 per billable day for high-demand or large tools, capped at the lesser of $20 and the copy's replacement value. |
| Inventory and waivers | Every physical copy has a unique asset barcode. Staff inspect donations before intake and record their condition. A signed waiver covers future loans until a new version is required. |

## Assumptions

| Topic | Design assumption or open decision |
| --- | --- |
| Branch and staff records | Branch and staff records exist in the county's book circulation system and will be loaded into the tool library system. |
| Age and manual override | The county Q&A lists name, contact info, and card number on the card, without a date of birth. The service records a staff age-eligibility attestation and verification method, plus an authorized override with reason and staff ID when photo ID is not used. Confirm acceptable age evidence when a patron lacks photo ID. The demo uses fixture ages. |
| Hold policy | Start with prototype defaults of five simultaneous holds and a zero-day minimum placement interval, subject to county approval. Existing holds keep their pickup deadline if a clerk lowers a limit. Evaluate the latest published ranking at extension time; confirm the ranking window, refresh cadence, tie handling, and whether ranking is by catalog item or copy. The demo uses seeded copy ranks. |
| Damage and loss charges | Show damage and loss history to staff. The county Q&A describes a replacement-value charge for unreturned tools, while the demo caps charges at the lesser of $20 and replacement value. Confirm loss amounts, damage charges, and stacking with late fees before enabling those assessments. An unresolved loss blocks further tool borrowing. |
| County integrations and operations | Confirm staff sign-in, manual card lookup/search, waiver capture/storage, and notification interfaces, along with demand, retention, and recovery targets, before launch. |

## Non-Functional Requirements

| Quality | Requirement and verification |
| --- | --- |
| Data integrity | Enforce inventory and patron limits across desks and branches. Verify concurrent copy claims, checkouts at the loan limit, and hold pickup racing expiration so every race produces a consistent committed state. |
| Authorization and privacy | Require authenticated staff sessions and server-side role checks for staff actions. Encrypt data in transit and at rest, exclude card/contact data, verification details, and signatures from public responses, and treat hold references as secrets (strong randomness, lookup throttling, and exclusion from logs and analytics). |
| Durability and recovery | Persist circulation records and archived waiver evidence. Back up both stores and verify restores preserve the link from each loan to its waiver and underlying evidence. |
| Accessibility and usability | Provide keyboard navigation, labeled controls, visible focus, clear validation errors, and non-color-dependent status text. Test public flows on narrow viewports and staff barcode flows with keyboard input. |
| Performance | Index catalog search and filters, barcodes, patron activity, and active hold deadlines. Verify response times under concurrent desk load and expiration backlogs against county targets. |
| Observability | Log staff mutations with actor, timestamp, action, and record IDs. Monitor integration errors, failed transactions, expiration lag, and notification backlogs while keeping sensitive values out of logs. |


## Component Diagram and Description

The proposed deployment uses one application service with separate public and staff routes. Both use the same circulation rules and database.

```mermaid
flowchart LR
    Patron["Patron"] --> Public["Public catalog and holds"]
    Staff["Clerk and senior clerk"] --> Desk["Staff workspace"]
    Public --> App["Application service"]
    Desk --> App
    Desk --> Identity["Staff identity provider"]
    App --> Identity
    App --> Cards["County Library Card API"]
    App --> Waiver["Waiver service and evidence archive"]
    App --> DB[("Circulation database and notification outbox")]
    Timer["System timer"] --> Worker["Expiration and delivery worker"]
    Worker --> App
    Worker --> DB
    Worker --> Notify["County notification service"]
```

| Component                         | Responsibility                                                                                                                                                                                                                                |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------                     |
| Public catalog and holds          | Renders catalog search and filters, copy details, hold placement, and hold lookup or extension; surfaces availability snapshots and server validation results.                                                                                |
| Staff workspace                   | Provides patron lookup, age/ID/waiver verification prompts, barcode entry, loan receipts, return/loss workflows, borrowing restrictions, and inventory or audit forms.                                                                        |
| Application service               | Authenticates staff, enforces role permissions and circulation rules, and executes state-changing transactions across patrons, holds, loans, and copies using consistent deadline checks for both live requests and scheduled expiration.     |
| Circulation database              | Store inventory, patron references, circulation history, waiver metadata, fees, staff audit events, and outgoing expiration notices. Use foreign keys and uniqueness constraints alongside transactional rule checks.                         |
| Expiration and delivery worker    | Request expiration of due holds and process committed outbox entries. Retry delivery separately from releasing copies, and surface persistent delivery errors for staff follow-up.                                                            |
| County integration adapters       | Isolates external calls to the County Library Card API, staff identity provider, waiver archival store, and county notification service from internal circulation models.                                                                     |

In the prototype, [app.js](prototype/dist/app.js) renders public screens and routes, [staff.js](prototype/dist/staff.js) renders the staff workspace, [model.js](prototype/dist/model.js) owns browser-local state and rules, and [seed.js](prototype/dist/seed.js) loads and hydrates fixtures. The proposed server and worker replace the browser as the authority for shared state and time.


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
        string acquisitionSource "Purchased | Donated
        boolean donationChecked
        string condition "Working | Fair | Worn | Damaged | Broken"
        string status "Available | On hold | Checked out | Maintenance | Retired | Lost"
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
        string branchId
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
- `cardNumber`, `valid` (card standing), `name`, `email`, `phone`, `address` 

### Key Design Choices in the Model
1. **Fee Snapshotting on `LOAN`:** `rateSnapshot` and `valueSnapshot` are copied from `TOOL_COPY` at checkout time (as implemented in `prototype/dist/model.js`) so later inventory edits or fee-tier reclassifications do not retroactively change fees on open loans.
2. **Immutable Waiver Snapshots:** Each `WAIVER_SIGNATURE` records both `waiverVersion` and the exact text/signature timestamp (stored in durable cloud storage per `Functional_Spec.md`) so updating the active waiver version preserves prior legal proof and automatically triggers re-signing on next checkout.
3. **Tool-Scoped Privileges:** `PATRON_PROFILE.blocked`, `holdLimit`, and `holdIntervalDays` isolate tool-lending restrictions from county book-borrowing privileges (`Initial-Questions.md`).
4. **Transactional Outbox for Notifications:** `NOTIFICATION_OUTBOX` decouples hold expiration from external Email Service availability (`Functional_Spec.md` UC-04 4a).

## Interfaces
*These operations define the application and integration boundaries between the UI, core circulation logic, and external county services. The prototype calls browser functions directly. URL and provider contracts can be finalized during implementation.*
### 1. searchCatalog()
```fsharp
type CatalogQuery = {
    SearchText: string option
    Category: string option
    BranchId: BranchId option
    AvailableOnly: bool
}

type CatalogEntry = {
    ItemId: string
    Name: string
    BranchId: BranchId
    AvailableCopies: int
    LoanDays: int
    SafetyResources: string list
    ExpectedReturnAt: DateTime option
}

searchCatalog(query: CatalogQuery) -> CatalogEntry list

```

| Field | Details |
| --- | --- |
| **Purpose** | Searches tool availability by branch and returns copy details, lending periods, and safety resources |
| **Requires** | Valid filter parameters; `LoanDays` within `1..14` |
| **Outcomes** | Returns matching catalog entries and copy availability snapshots |
| **Guarantees** | Excludes card/contact data, verification details, signatures, and secret hold references from public responses |
| **Notes** | Served over a responsive website rather than a native mobile app; tool categorization is assigned manually by staff |

### 2. placeHold()

```fsharp
type HoldResult =
    | Placed(holdId: HoldId, pickupBranchId: BranchId, expiresAt: DateTime)
    | Conflict(currentStatus: CopyStatus)
    | Rejected(reason: HoldRejectionReason)

placeHold(cardNumber: CardNumber, barcode: Barcode) -> HoldResult

```

| Field | Details |
| --- | --- |
| **Purpose** | Reserves a specific barcoded tool copy for a patron at its recorded branch for 24 hours |
| **Requires** | Valid county card; patron not blocked and has no unresolved lost loan; copy not `Damaged`, `Broken`, `Lost`, or `Retired`; active hold count below patron's `holdLimit`; no prior hold within `holdIntervalDays`; `expiresAt = createdAt + 24h` |
| **Outcomes** | *Placed*: Creates an `Active` hold and transitions the copy to `On hold` |
|  | *Conflict*: Copy state changed concurrently and is no longer `Available` |
|  | *Rejected*: Patron quota, cooldown interval, block/loss status, or copy eligibility failed |
| **Guarantees** | Executed inside an ACID transaction with row-level/conditional locking; `HOLD.branchId` matches `TOOL_COPY.branchId`; hold reference uses strong randomness and is excluded from logs/analytics |
| **Notes** | Patron-specific hold limit defaults to 5 and placement cooldown defaults to 0 days unless adjusted |

### 3. lookupOrExtendHold()

```fsharp
type HoldView = {
    HoldId: HoldId
    PickupBranchId: BranchId
    Status: HoldStatus
    ExpiresAt: DateTime
    CanExtend: bool
}

type ExtensionResult =
    | Extended(newExpiresAt: DateTime)
    | Rejected(reason: ExtensionReason)

lookupHold(holdId: HoldId) -> HoldView option
extendHold(holdId: HoldId) -> ExtensionResult

```

| Field | Details |
| --- | --- |
| **Purpose** | Looks up minimal hold status/pickup details and grants one 24-hour extension on eligible active holds |
| **Requires** | Valid `holdId` (throttled lookup); for extension, hold is `Active`, `extended = false`, `expiresAt > now`, patron has no borrowing block/unresolved loss, and `popularityRank` is `None` or `> 20` |
| **Outcomes** | *lookupHold*: Returns minimal pickup details, status, deadline, and extension eligibility |
|  | *Extended*: Adds 24 hours (`<= 48h` total from creation) and sets `extended = true` |
|  | *Rejected*: Hold expired, already extended, top-20 excluded, or patron is blocked |
| **Guarantees** | Atomic status-guarded update (`WHERE status = 'Active' AND expiresAt > now()`) prevents races with hold expiration |
| **Notes** | Evaluates the latest published popularity ranking at extension time |

### 4. verifyPatronAndWaiver()

```fsharp
type VerificationInput = {
    CardNumber: CardNumber
    StaffId: StaffId
    PhotoIdVerified: bool
    AgeVerified: bool
    OverrideReason: string option
    WaiverVersion: string
    WaiverTextSnapshot: string
    ElectronicSignature: string
}

type VerificationRecord = {
    CardNumber: CardNumber
    CardValid: bool
    SignatureId: SignatureId
    StorageUri: string
    OverrideId: OverrideId option
}

verifyPatronAndWaiver(input: VerificationInput) -> Result<VerificationRecord, VerificationError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Validates patron card standing, records age/photo-ID verification or override, and archives waiver acceptance |
| **Requires** | Authenticated staff session; valid county card; patron aged 18+; `PhotoIdVerified = true` or non-empty `OverrideReason` with `StaffId`; waiver matches current `WaiverVersion` |
| **Outcomes** | *Ok*: Persists immutable waiver snapshot/archive reference and optional `ID_OVERRIDE` record |
|  | *Error*: Card invalid/unavailable, waiver storage write failed, or verification/override requirements unmet |
| **Guarantees** | Never stores raw photo ID images or ID numbers; fails closed on waiver/cloud storage errors using idempotent request handling; logs staff action with actor, timestamp, and IDs |
| **Notes** | A signed waiver covers future loans until a new waiver version is required |

### 5. checkoutTools()

```fsharp
type CheckoutReceipt = {
    RequestId: string
    CardNumber: CardNumber
    BranchId: BranchId
    LoanIds: LoanId list
    DueDates: (Barcode * DateTime) list
}

checkoutTools(requestId: string, cardNumber: CardNumber, branchId: BranchId, barcodes: Barcode list) -> Result<CheckoutReceipt, CheckoutError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Checks out one or more barcoded tool copies to a verified patron and converts matching active holds |
| **Requires** | Authenticated staff session; unique `requestId`; valid county card; patron aged 18+; photo ID verified or documented override; current signed waiver; no borrowing block, unresolved loss, or active overdue loan; `activeLoans + count(barcodes) <= 5`; no duplicate barcodes; each copy eligible and either `Available` or `On hold` by this patron |
| **Outcomes** | *Ok*: Creates `LOAN` records with `rateSnapshot`, `valueSnapshot`, and `dueAt` (`1..14` days); transitions copies to `Checked out`; transitions matching holds to `Picked up` |
|  | *Error*: Eligibility/limit/waiver check failed, copy unavailable/conflicted, or transaction failed |
| **Guarantees** | Commits all loan, hold, and copy state changes in a single ACID transaction; receipt/confirmation issued only after commit; tool limits/blocks stay independent of book borrowing |
| **Notes** | Supports both walk-in checkouts and hold conversions at pickup |

### 6. processReturnOrLoss()

```fsharp
type ReturnCondition =
    | Working
    | Damaged
    | Broken
    | Lost

type ReturnAssessment = {
    LoanId: LoanId
    Barcode: Barcode
    LateFee: decimal
    CopyStatus: CopyStatus
    BorrowingBlocked: bool
}

previewReturn(barcode: Barcode, asOf: DateTime) -> Result<ReturnAssessment, ReturnError>
commitReturnOrLoss(loanId: LoanId, condition: ReturnCondition, notes: string option, staffId: StaffId) -> Result<ReturnAssessment, ReturnError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Previews and commits tool returns, assesses late fees, or records an unreturned tool as lost |
| **Requires** | Authenticated staff session; existing open loan; non-empty `notes` when `condition` is `Damaged`, `Broken`, or `Lost`; `Lost` permitted only when `dueAt < now` |
| **Outcomes** | *Ok*: Calculates `lateFee = min(lateDays * rateSnapshot, 20, valueSnapshot)` after the next-open-day grace period; sets `returnedAt` or marks `lost = true, resolved = false` and blocks further tool borrowing |
|  | *Error*: No matching active loan, missing required notes, invalid loss timing, or persistence error |
| **Guarantees** | Uses snapshotted `rateSnapshot` and `valueSnapshot` from checkout; rejects unmatched scans without closing active loans; records actor, time, action, and IDs |
| **Notes** | Next-open-day grace runs through closing on the next open day after the due date |

### 7. administerInventoryAndPatron()

```fsharp
type AdminAction =
    | UpsertCopy(barcode: Barcode, expectedVersion: int)
    | FlagAudit(barcode: Barcode, needsAudit: bool, notes: string, expectedVersion: int)
    | RetireCopy(barcode: Barcode, notes: string, expectedVersion: int)
    | UpdatePatronRestriction(cardNumber: CardNumber, blocked: bool, reason: string option, holdLimit: int option, holdIntervalDays: int option, expectedVersion: int)
    | ResolveLoss(loanId: LoanId, nextCopyStatus: CopyStatus, notes: string, expectedVersion: int)

administerInventoryAndPatron(action: AdminAction, staffId: StaffId) -> Result<AdminOutcome, AdminError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Handles inventory intake/updates, audit flags, copy retirement, patron restrictions, and loss resolution |
| **Requires** | Authenticated staff session and RBAC role check (`Clerk` vs. `SeniorClerk` for audit/retirement/loss resolution); matching concurrency version; `donationChecked = true` for donated tools; non-empty `notes` for audit flags, retirement, and loss resolution; no manual status change while `On hold` or `Checked out` |
| **Outcomes** | *Ok*: Applies state or policy change, preserves historical records on retirement, and logs the staff audit entry |
|  | *Error*: Stale edit version conflict, insufficient role permission, missing required notes/checks, or invariant violation |
| **Guarantees** | Rejects stale edits and returns current state for review; enforces in-flight mutation locks and unresolved-loss locks |
| **Notes** | Inventory classifications are assigned manually by staff |

### 8. invokeCountyAdapters()

```fsharp
type CardLookupResult = {
    CardNumber: CardNumber
    Valid: bool
    Name: string option
    Email: string option
    Phone: string option
    Address: string option
}

lookupCard(cardNumber: CardNumber) -> Result<CardLookupResult, AdapterError>
archiveWaiver(signatureId: SignatureId, payload: WaiverPayload) -> Result<StorageUri, AdapterError>
sendExpirationNotice(outboxId: OutboxId, holdId: HoldId, recipientEmail: string, message: string) -> Result<DeliveryReceipt, AdapterError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Isolates external County Library Card API lookups, waiver archival, and hold-expiration email delivery |
| **Requires** | Valid external adapter configuration and identifiers; `outboxId` for deduplication where supported by the notification provider |
| **Outcomes** | *Ok*: Returns card standing/contact fields, durable waiver archive URI, or email submission/delivery status |
|  | *Error*: Upstream timeout, HTTP 5xx, storage failure, or SMTP/API bounce/failure |
| **Guarantees** | Card data is read-only and never authoritative in local storage; expiration releases the hold/copy first and retries outbox notifications asynchronously with dead-letter fallback |
| **Notes** | Reuses the county's existing card and notification systems rather than building standalone replacements |

Use the established screens as interaction references. [Wireframes](Page-Wireframes.md) · [UX flow](UX-Flow.md)

## Invariants

These invariants must hold at rest and across every committed transaction.

### 1. Inventory & Circulation State Consistency
- **Unique Asset Identity:** Every `TOOL_COPY` has a unique, non-empty uppercase `barcode`.
- **Single Active Loan per Copy:** At most one `LOAN` with `returnedAt IS NULL AND lost = false` may exist for a given `barcode`.
- **Single Active Hold per Copy:** At most one `HOLD` with `status = 'Active'` may exist for a given `barcode`.
- **Status-to-Record Bijection:**
  - `TOOL_COPY.status = 'Checked out'` $\iff$ there exists an open non-lost `LOAN` for that `barcode`.
  - `TOOL_COPY.status = 'On hold'` $\iff$ there exists an `Active` `HOLD` for that `barcode`.
  - `TOOL_COPY.status = 'Lost'` $\iff$ there exists a `LOAN` with `lost = true AND resolved = false` for that `barcode`.
  - A copy cannot simultaneously have an `Active` `HOLD` and an open `LOAN`.
- **Condition vs. Availability**: A copy with `condition IN ('Damaged', 'Broken')` or `status IN ('Lost', 'Retired')` must never have `status = 'Available'` or be eligible for holds/checkouts.
- **In-Flight Mutation Lock:** While `TOOL_COPY.status IN ('On hold', 'Checked out')`, staff cannot manually change `status`, and while `'On hold'`, cannot change `branchId`.
- **Unresolved Loss Lock:** When `lost = true AND resolved = true` on a loan, the associated copy's `status` field may either transition to `Retired`, `Maintenance` or `Available` depending on if it was returned undamaged or cleared.
- **History Preservation:** Retiring a tool (`status = 'Retired'`) removes it from public catalog search/holds while preserving all historical `LOAN`, `HOLD`, and damage records.
- **Hold Branch Equivalence:** For every `HOLD`, `HOLD.branchId` *must equal* `TOOL_COPY.branchId`.

### 2. Patron Eligibility, Verification & Limits
- **Valid Card & Age Gate:** Only patrons with a verified valid County Library card and who provided a valid photo ID proving they are 18+ may sign waivers or check out tools.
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
- **Late Fee Bound:** On return, `lateFee = min(lateDays * rateSnapshot, 20, valueSnapshot)` where `lateDays` counts full/partial days past the grace period.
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
| **Clock skew / timezone mismatch** | Server clock drift across nodes or incorrect local/DST conversion during expiration checks | Hold deadlines or timestamps evaluated off by drift/offset, causing premature or delayed expiration | NTP drift alerts and integration/expiration time-skew tests | Synchronize nodes with NTP, store timestamps in UTC, evaluate deadlines from a single authoritative time source, and convert to branch local time only for display. |
| **Open-hours / holiday / grace-period miscalculation** | Library branch closed on due + 1 or ambiguous grace/rounding rules for late fees | Late fees assessed too early or miscalculated across weekends, holidays, or partial days | Fee calculation unit/integration tests and late-fee audit reports | Define explicit branch openHours/holiday calendar rules and exact grace/rounding logic before launch; calculate grace deadlines and fee days from those rules rather than flat offsets. |
| **Unauthenticated or unauthorized staff actions** | Prototype has no authentication (`README.md`), whereas UC-01/05/06 require Clerk vs. Senior Clerk roles | Unauthorized manual ID overrides, restriction removals, or audit/retirement changes | Auth/RBAC audit logs | Enforce SSO/session authentication and RBAC (`Clerk` vs. `SeniorClerk`), and record `staffId` on every `ID_OVERRIDE`, restriction change, loss resolution, and `Retired` transition. |