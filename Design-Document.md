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
    BRANCH ||--o{ LOAN : "checkout branch"
    TOOL_CATALOG_ITEM ||--o{ TOOL_COPY : describes
    PATRON ||--o{ WAIVER_ACCEPTANCE : signs
    WAIVER_VERSION ||--o{ WAIVER_ACCEPTANCE : defines
    PATRON ||--o{ HOLD : places
    PATRON ||--o{ LOAN : borrows
    TOOL_COPY ||--o{ HOLD : "reserved by"
    TOOL_COPY ||--o{ LOAN : "checked out in"
    TOOL_COPY ||--o{ INVENTORY_REVIEW : "reviewed in"
    HOLD ||--o| LOAN : "converts to"
    HOLD ||--o| NOTIFICATION_OUTBOX : triggers
    LOAN ||--o{ FEE : incurs
    LOAN ||--o{ INCIDENT : records
    WAIVER_ACCEPTANCE ||--o{ LOAN : covers

    BRANCH {
        string branchId PK
        string name
        string pickupLocation
        string timeZone
        json openHoursCalendar
    }

    TOOL_CATALOG_ITEM {
        string catalogItemId PK
        string name
        string model
        string category
        string description
        string safetyUrl
        string safetyNote
        int popularityRank "nullable; ranking unit TBD"
    }

    TOOL_COPY {
        string copyId PK
        string barcode UK "e.g. T-104"
        string catalogItemId FK
        string branchId FK
        int loanDays "1..14"
        int lateFeeRateCents "100 or 300 ($1 or $3/day)"
        int replacementValueCents ">= 0"
        string acquisitionSource "Purchased | Donated"
        boolean donationInspected
        string condition "Working | Fair | Worn | Damaged | Broken | Lost"
        string status "Available | On hold | Checked out | Maintenance | Retired"
        string notes
        boolean needsAudit
        int version "optimistic concurrency"
    }

    PATRON {
        string patronId PK
        string cardNumber UK "County Library Card API ref"
        int holdLimit "default 5"
        int holdIntervalDays "default 0"
        boolean blocked "tool-library-only block"
        string blockReason
        int version "optimistic concurrency"
    }

    WAIVER_VERSION {
        string version PK "e.g. 1.0"
        string textOrDocRef
        datetime effectiveAt
    }

    WAIVER_ACCEPTANCE {
        string acceptanceId PK
        string patronId FK
        string waiverVersion FK
        string electronicSignature
        datetime signedAt
        string evidenceUri "durable cloud archive ref"
    }

    HOLD {
        string holdId PK
        string holdReference UK "high-entropy public ref"
        string patronId FK
        string copyId FK
        string pickupBranchId FK
        datetime createdAt
        datetime expiresAt "createdAt + 24h (or +48h)"
        datetime extendedAt "nullable"
        string status "Active | Picked up | Expired"
    }

    LOAN {
        string loanId PK
        string patronId FK
        string copyId FK
        string holdId FK "nullable"
        string checkoutBranchId FK
        string checkoutStaffId
        string waiverAcceptanceId FK
        datetime checkedOutAt
        datetime dueAt
        int loanDaysSnapshot
        int rateSnapshotCents "100 or 300 at checkout"
        int replacementValueSnapshotCents "at checkout"
        datetime returnedAt "nullable"
        string status "Open | Returned | Lost"
    }

    FEE {
        string feeId PK
        string loanId FK
        string feeType "Late | Damage | Loss"
        int amountCents
        datetime assessedAt
    }

    INCIDENT {
        string incidentId PK
        string loanId FK
        string condition "Damaged | Broken | Lost"
        string notes
        string recordedByStaffId
        boolean resolved
        datetime resolvedAt "nullable"
        string resolutionNotes
    }

    INVENTORY_REVIEW {
        string reviewId PK
        string copyId FK
        string flagNotes
        string createdByStaffId
        string resolvedByStaffId "nullable"
        datetime resolvedAt "nullable"
        string resolutionNotes
    }

    STAFF_AUDIT_EVENT {
        string eventId PK
        string staffId
        string action "IdOverride | RestrictionChange | LossResolution | Retirement"
        string targetType
        string targetId
        string reason
        datetime createdAt
    }

    NOTIFICATION_OUTBOX {
        string outboxId PK
        string holdId FK
        string noticeType "HoldExpired"
        string deliveryState "Pending | Sent | Failed | DeadLetter"
        int attemptCount
        datetime nextAttemptAt
        string providerRef "nullable"
    }
```

### External Read-Only Data (County Library Card API)
Queried on patron lookup, hold placement, and checkout; never authoritative in local storage:
- `cardNumber`, `valid` (card standing), `name`, `email`, `phone`, `address` 

### Key Design Choices in the Model
1. **Locking in Loan Terms & Tracking Fees Separately:** When a tool goes out on loan, we save its loan length, daily rate, and replacement value (in cents) on the `LOAN` so later catalog edits don't change open loans. Charges like late, damage, or loss fees are recorded as separate `FEE` entries in cents.
2. **Keeping Waiver Proof Tied to Loans:** Each `WAIVER_ACCEPTANCE` saves the waiver version, signature, timestamp, and archive link, and each `LOAN` points to the acceptance that covered it. That keeps historical proof intact and automatically asks patrons to sign when a new waiver version comes out.
3. **Separating Tool Rules from Book Rules & Logging Staff Actions:** `PATRON` tracks tool-only blocks, hold limits, and cooldowns without affecting book borrowing, while `STAFF_AUDIT_EVENT` logs who did what—and why—for overrides, blocks, loss resolutions, and retirements.
4. **Reliable Hold-Expiration Emails:** `NOTIFICATION_OUTBOX` (`deliveryState`, `attemptCount`, `nextAttemptAt`, `providerRef`) lets the system expire a hold and free up the tool right away, while email retries and dead-letter handling run in the background without blocking inventory.

## Interfaces
*These operations define the application and integration boundaries between the UI, core circulation logic, and external county services. The prototype calls browser functions directly. URL and provider contracts can be finalized during implementation.*
```markdown
### 1. searchCatalog()

```fsharp
type CatalogQuery = {
    SearchText: string option
    Category: string option
    BranchId: BranchId option
    AvailableOnly: bool
}

type CatalogEntry = {
    CatalogItemId: string
    Name: string
    BranchId: BranchId
    AvailableCopies: int
    LoanDays: int
    SafetyUrl: string option
    SafetyNote: string option
    ExpectedReturnAt: DateTime option
}

searchCatalog(query: CatalogQuery) -> CatalogEntry list

```

| Field | Details |
| --- | --- |
| **Purpose** | Searches tool availability by branch and returns catalog item details, copy availability, lending periods, and safety guidance |
| **Requires** | Valid filter parameters; copy `loanDays` within `1..14` |
| **Outcomes** | Returns matching `TOOL_CATALOG_ITEM` entries and branch copy availability snapshots |
| **Guarantees** | Excludes card/contact data, verification details, waiver evidence, and secret hold references from public responses |
| **Notes** | Served over a responsive website rather than a native mobile app; tool categorization is assigned manually by staff; `CatalogItemId` groups physical copies sharing catalog metadata |

### 2. placeHold()

```fsharp
type HoldResult =
    | Placed(holdId: HoldId, holdReference: string, pickupBranchId: BranchId, expiresAt: DateTime)
    | Conflict(currentStatus: CopyStatus)
    | Rejected(reason: HoldRejectionReason)

placeHold(cardNumber: CardNumber, copyId: CopyId) -> HoldResult

```

| Field | Details |
| --- | --- |
| **Purpose** | Reserves a specific barcoded tool copy for a patron at its recorded branch for 24 hours |
| **Requires** | Valid county card; patron not blocked (`PATRON.blocked = false`), no open/unresolved lost loan (`LOAN.status <> 'Lost'` / unresolved `INCIDENT`), and no active overdue loan; copy status `Available` and condition not `Damaged` or `Broken`; active hold count `< PATRON.holdLimit`; no prior hold within `PATRON.holdIntervalDays`; `expiresAt = createdAt + 24h` |
| **Outcomes** | *Placed*: Creates an `Active` `HOLD` with a `pickupBranchId` snapshot and transitions the `TOOL_COPY` to `On hold` |
|  | *Conflict*: Copy state or availability changed concurrently and is no longer `Available` |
|  | *Rejected*: Patron quota, cooldown interval, block/loss/overdue status, or copy eligibility failed |
| **Guarantees** | Executed inside an ACID transaction with row-level/conditional locking; `HOLD.pickupBranchId` matches `TOOL_COPY.branchId`; `holdReference` uses strong randomness and is excluded from logs/analytics |
| **Notes** | Patron-specific `holdLimit` defaults to 5 and `holdIntervalDays` defaults to 0 days unless adjusted |

### 3. lookupOrExtendHold()

```fsharp
type HoldView = {
    HoldReference: string
    PickupBranchId: BranchId
    Status: HoldStatus
    ExpiresAt: DateTime
    CanExtend: bool
}

type ExtensionResult =
    | Extended(newExpiresAt: DateTime)
    | Rejected(reason: ExtensionReason)

lookupHold(holdReference: string) -> HoldView option
extendHold(holdReference: string) -> ExtensionResult

```

| Field | Details |
| --- | --- |
| **Purpose** | Looks up minimal hold status/pickup details and grants one 24-hour extension on eligible active holds |
| **Requires** | Valid `holdReference` (throttled lookup); if `expiresAt <= now`, treats hold as expired; for extension, hold is `Active`, `extendedAt` is `None`, `expiresAt > now`, patron has no borrowing block or unresolved loss, and catalog `popularityRank` is `None` or `> 20` |
| **Outcomes** | *lookupHold*: Returns minimal pickup details, current status, expiration deadline, and extension eligibility |
|  | *Extended*: Adds 24 hours (`<= 48h` total from creation) and records `extendedAt` |
|  | *Rejected*: Hold expired, already extended, top-20 excluded, or patron is blocked/has unresolved loss |
| **Guarantees** | Atomic status- and deadline-guarded update (`WHERE status = 'Active' AND expiresAt > now()`) prevents races with hold expiration |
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
    ElectronicSignature: string
}

type VerificationRecord = {
    PatronId: PatronId
    CardNumber: CardNumber
    CardValid: bool
    AcceptanceId: AcceptanceId
    EvidenceUri: string
    AuditEventId: AuditEventId option
}

verifyPatronAndWaiver(input: VerificationInput) -> Result<VerificationRecord, VerificationError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Validates patron card standing, records age/photo-ID verification or override, and archives waiver acceptance |
| **Requires** | Authenticated staff session (`Clerk` or `SeniorClerk`); valid county card; patron aged 18+ (`AgeVerified = true`); `PhotoIdVerified = true` or non-empty `OverrideReason` with `StaffId`; waiver matches current `WAIVER_VERSION` |
| **Outcomes** | *Ok*: Persists immutable `WAIVER_ACCEPTANCE` with `evidenceUri` and logs `STAFF_AUDIT_EVENT` (including `IdOverride` when photo ID is bypassed) |
|  | *Error*: Card invalid/unavailable, waiver storage write failed, or verification/override requirements unmet |
| **Guarantees** | Never stores raw photo ID images or ID numbers; fails closed on waiver/cloud storage errors using idempotent request handling; logs staff action with actor, timestamp, and target IDs |
| **Notes** | A signed `WAIVER_ACCEPTANCE` covers future loans until a new `WAIVER_VERSION` is required |

### 5. checkoutTools()

```fsharp
type CheckoutReceipt = {
    RequestId: string
    PatronId: PatronId
    CardNumber: CardNumber
    CheckoutBranchId: BranchId
    LoanIds: LoanId list
    DueDates: (CopyId * DateTime) list
}

checkoutTools(requestId: string, cardNumber: CardNumber, checkoutBranchId: BranchId, copyIds: CopyId list) -> Result<CheckoutReceipt, CheckoutError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Checks out one or more tool copies to a verified patron and converts matching active holds |
| **Requires** | Authenticated staff session (`Clerk` or `SeniorClerk`); unique `requestId`; valid county card; patron aged 18+; photo ID verified or documented `IdOverride`; current `WAIVER_ACCEPTANCE`; no borrowing block (`PATRON.blocked = false`), open/unresolved loss, or active overdue loan; `activeLoans + count(copyIds) <= 5`; no duplicate `copyIds`; each copy eligible and either `Available` or `On hold` by this patron before deadline |
| **Outcomes** | *Ok*: Creates `LOAN` records (`status = 'Open'`) with `loanDaysSnapshot`, `rateSnapshotCents`, `replacementValueSnapshotCents`, `checkoutBranchId`, `checkoutStaffId`, `waiverAcceptanceId`, and `dueAt` (`1..14` days); transitions copies to `Checked out`; transitions matching holds to `Picked up` |
|  | *Error*: Eligibility/limit/waiver check failed, copy unavailable/conflicted, or transaction failed |
| **Guarantees** | Commits all loan, hold, and copy state changes in a single ACID transaction with consistent lock ordering; replaying a committed `requestId` returns the original receipt; receipt issued only after commit; tool limits/blocks stay independent of book borrowing |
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
    CopyId: CopyId
    LateFeeCents: int
    LoanStatus: LoanStatus
    CopyStatus: CopyStatus
    BorrowingBlocked: bool
}

previewReturn(barcode: Barcode, asOf: DateTime) -> Result<ReturnAssessment, ReturnError>
commitReturnOrLoss(requestId: string, loanId: LoanId, condition: ReturnCondition, notes: string option, staffId: StaffId) -> Result<ReturnAssessment, ReturnError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Previews and commits tool returns, assesses late fees, or records an unreturned tool as lost |
| **Requires** | Authenticated staff session (`Clerk` or `SeniorClerk`); unique `requestId` for commit; existing `Open` `LOAN` for the scanned barcode; non-empty `notes` when `condition` is `Damaged`, `Broken`, or `Lost`; `Lost` permitted only when `dueAt < now` |
| **Outcomes** | *Ok*: Calculates `Late` `FEE` (`min(lateDays * rateSnapshotCents, 2000, replacementValueSnapshotCents)`) after the next-open-day closing grace period; sets `returnedAt` and `status = 'Returned'` or marks `status = 'Lost'`, records an unresolved `INCIDENT`, and blocks further tool borrowing |
|  | *Error*: No matching `Open` loan, missing required notes, invalid loss timing, or persistence error |
| **Guarantees** | Uses snapshotted `rateSnapshotCents` and `replacementValueSnapshotCents` from checkout; closes a loan and records each fee type at most once; supports idempotent replay via `requestId`; rejects unmatched scans without closing active loans; records actor, time, action, and IDs |
| **Notes** | Next-open-day grace runs through closing on the next open day after `dueAt` using branch `openHoursCalendar` |

### 7. administerInventoryAndPatron()

```fsharp
type AdminAction =
    | UpsertCopy(copyId: CopyId, barcode: Barcode, expectedVersion: int)
    | FlagAudit(copyId: CopyId, needsAudit: bool, notes: string, expectedVersion: int)
    | RetireCopy(copyId: CopyId, notes: string, expectedVersion: int)
    | UpdatePatronRestriction(patronId: PatronId, blocked: bool, reason: string option, holdLimit: int option, holdIntervalDays: int option, expectedVersion: int)
    | ResolveLoss(loanId: LoanId, incidentId: IncidentId, nextCopyStatus: CopyStatus, notes: string, expectedVersion: int)

administerInventoryAndPatron(action: AdminAction, staffId: StaffId) -> Result<AdminOutcome, AdminError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Handles inventory intake/updates, audit flags/reviews, copy retirement, patron restrictions, and loss resolution |
| **Requires** | Authenticated staff session and RBAC role check (`Clerk` vs. `SeniorClerk` for audit review/retirement/loss resolution); matching optimistic concurrency `version`; `donationInspected = true` for donated copies; non-empty `notes` for audit flags, retirement, and loss resolution; no manual status change while `On hold` or `Checked out`, and no `branchId` change while `On hold` |
| **Outcomes** | *Ok*: Applies state or policy change, records `INVENTORY_REVIEW` or `INCIDENT` resolution as applicable, preserves historical records on retirement, and logs `STAFF_AUDIT_EVENT` |
|  | *Error*: Stale edit `version` conflict, barcode collision, insufficient role permission, missing required notes/checks, or invariant violation |
| **Guarantees** | Rejects stale edits with current state for review; enforces in-flight mutation locks, unresolved-loss locks, and history preservation |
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
archiveWaiver(acceptanceId: AcceptanceId, payload: WaiverPayload) -> Result<EvidenceUri, AdapterError>
sendExpirationNotice(outboxId: OutboxId, holdId: HoldId, recipientEmail: string, message: string) -> Result<DeliveryReceipt, AdapterError>

```

| Field | Details |
| --- | --- |
| **Purpose** | Isolates external County Library Card API lookups, waiver archival, and hold-expiration email delivery |
| **Requires** | Valid external adapter configuration and identifiers; `outboxId` for deduplication where supported by the notification provider |
| **Outcomes** | *Ok*: Returns card standing/contact fields, durable waiver archive URI (`evidenceUri`), or email submission/delivery status |
|  | *Error*: Upstream timeout, HTTP 5xx, storage failure, or SMTP/API bounce/failure |
| **Guarantees** | Card data is read-only and never authoritative in local storage; hold expiration commits `Expired` status, copy release, and `NOTIFICATION_OUTBOX` together, while retrying outbox notifications asynchronously with dead-letter fallback |
| **Notes** | Reuses the county's existing card and notification systems rather than building standalone replacements |


Use the established screens as interaction references. [Wireframes](Page-Wireframes.md) · [UX flow](UX-Flow.md)

## Invariants

1. **Unique Asset Identity & History Preservation:** Every `TOOL_COPY` has a unique `copyId` and a unique, non-empty uppercase `barcode` that is never reassigned. Retiring a copy (`status = 'Retired'`) removes it from public catalog availability while preserving all historical `LOAN`, `HOLD`, `FEE`, `INCIDENT`, and `INVENTORY_REVIEW` records.
2. **Single Claim & Status Bijection:** A `TOOL_COPY` has at most one `Active` `HOLD` or `Open` `LOAN` at a time, and never both simultaneously. `TOOL_COPY.status = 'On hold'` holds if and only if an `Active` `HOLD` exists for that `copyId`; `TOOL_COPY.status = 'Checked out'` holds if and only if an `Open` `LOAN` (`LOAN.status = 'Open'`) exists for that `copyId`. An unavailable copy cannot be claimed except through a valid pickup of that patron's hold.
3. **Hold Lifecycle & Extension Eligibility:** Hold placement commits the `HOLD` and `TOOL_COPY` state (`status = 'On hold'`) together with `HOLD.pickupBranchId = TOOL_COPY.branchId` and a non-loggable `holdReference`. A hold deadline starts at `createdAt + 24h` (`extendedAt = null`); an eligible extension adds 24 hours once (`expiresAt <= createdAt + 48h`, setting `extendedAt`) only if `status = 'Active'`, `extendedAt IS NULL`, `expiresAt > now`, the catalog item's `popularityRank` is `NULL` or `> 20`, and the patron has no borrowing block (`PATRON.blocked = false`) or unresolved loss. Placement checks `count(activeHolds) < PATRON.holdLimit`, cooldown (`PATRON.holdIntervalDays`), and block/loss status. Pickup consumes only the matching patron's hold while `expiresAt > now` and links the resulting `LOAN` to `holdId`; at or after `expiresAt`, lookup, extension, and checkout treat the hold as expired even if the worker has yet to run.
4. **Checkout Eligibility, Limits & Verification:** A checkout is atomic across the selected `copyIds` (no duplicate `copyIds` in a batch) and requires a valid county card, `age >= 18` (verified or overridden via `STAFF_AUDIT_EVENT`), `PATRON.blocked = false`, no `Open` or unresolved `Lost` loan, no active overdue loan, a `WAIVER_ACCEPTANCE` matching the current `WAIVER_VERSION` (linked via `LOAN.waiverAcceptanceId`), and at most 5 concurrent active tool loans. Checkout requires visual photo-ID confirmation or a staff-attributed `IdOverride` event with a non-empty reason; no photo-ID images or document numbers are ever stored. Tool blocks, limits, and fees never restrict county book borrowing.
5. **Loan Terms, Return Fees & Accountability:** Every `TOOL_COPY` enforces `0 < loanDays <= 14`, `replacementValueCents >= 0`, and `lateFeeRateCents` in `{100, 300}`. A return or loss applies only to the `Open` `LOAN` for the scanned `barcode`. Standard late `FEE` (`feeType = 'Late'`) is computed from the committed return time against the branch's `openHoursCalendar` and next-open-day closing grace period using `loanDaysSnapshot`, `rateSnapshotCents`, and `replacementValueSnapshotCents`, capped at `min(lateDays * rateSnapshotCents, 2000, replacementValueSnapshotCents)`. Each `LOAN` is closed at most once (`Returned` or `Lost`) and each `feeType` (`Late`, `Damage`, `Loss`) is assessed at most once per loan. Marking a copy `Damaged` or `Broken` on return, or `Lost` (permitted only after `dueAt < now`), requires non-empty explanatory `notes` and records an `INCIDENT`.
6. **Availability, Intake & Mutation Locks:** A `TOOL_COPY` with `condition IN ('Damaged', 'Broken')` or `status IN ('Maintenance', 'Retired')` or an unresolved `INCIDENT` / `LOAN.status = 'Lost'` cannot be `Available` or lent. Donated copies require `donationInspected = true` before intake/saving; flagging `needsAudit = true` creates an `INVENTORY_REVIEW` with non-empty notes, and setting `status = 'Retired'` requires non-empty notes and `SeniorClerk` authorization. While `TOOL_COPY.status IN ('On hold', 'Checked out')`, staff cannot manually alter `status`, and while `'On hold'`, cannot change `pickupBranchId` or erase history; resolving a loss (`resolved = true` on the `INCIDENT` and closing/settling the `LOAN`) transitions the copy to a valid post-resolution state (`Available`, `Maintenance`, or `Retired`) after inspection/settlement.
7. **Expiration Atomicity:** Expiration commits `HOLD.status = 'Expired'`, `TOOL_COPY.status = 'Available'`, and one `NOTIFICATION_OUTBOX` entry (`noticeType = 'HoldExpired'`, `deliveryState = 'Pending'`) together. A notification provider failure leaves the committed copy release in effect.

Serialize state-changing operations on the relevant `PATRON`, `HOLD`, `LOAN`, and `TOOL_COPY` records inside an ACID database transaction. For batch checkout, lock copies in a consistent order and enforce uniqueness for open loans and active holds. Use `requestId` (and `outboxId` for outbound notices) to replay or deduplicate operations safely after ambiguous network failures

Serialize state-changing operations on the relevant patron and copy records inside the database transaction. For batch checkout, lock copies in a consistent order and enforce uniqueness for open loans and active holds. Use request IDs to replay successful mutation results after ambiguous network failures.

## Failure Modes

| Failure | Handling and recovery |
| --- | --- |
| Two patrons claim the same `TOOL_COPY`, or two desks lend to the same `PATRON` near the limit | Serialize authoritative checks inside an ACID transaction using row locks (`SELECT ... FOR UPDATE`) or conditional status updates, and commit only requests that still meet availability and patron limits. Refresh the losing request's copy or patron view with a conflict error so it can be corrected. |
| Stale client or multi-tab staff UI | Never rely on client-side checks alone (the prototype's `app.js` skips re-rendering `#staff` on `storage` events to avoid interrupting active forms). Enforce all invariants server-side on commit and guard `TOOL_COPY` and `PATRON` updates with optimistic concurrency versions (`version` / ETag). |
| Pickup, extension, and expiration overlap | Guard every transition on current server time and hold status while holding the relevant record locks (`status = 'Active' AND expiresAt > now` for pickup/extension; `<= now` for expiration). A committed pickup preserves the `LOAN` and links `holdId`; an expired hold is released once and late requests receive an expired response. |
| Card service rejects a card or times out | Distinguish a rejected card from a temporary service failure. Fail closed on new online holds and unverified checkouts when validity cannot be confirmed (or follow an explicit staff override policy for walk-ins if approved), keeping the public catalog browsable. |
| Waiver signing or archival fails | Fail closed before checkout confirmation until the current `WAIVER_VERSION`'s archived acceptance (`WAIVER_ACCEPTANCE` / `evidenceUri`) is verified. Use idempotent signing request IDs to reconcile partial/lost responses before prompting the patron for another signature. |
| Unknown barcode, personal tool, or repeat return | Reject unmatched scans (e.g., a patron's personal unbarcoded tool) and keep open loans untouched. For damaged or missing library barcode labels, provide a Senior Clerk patron/tool lookup fallback to close the `LOAN` and reprint the label. Use `requestId` so retried return commits return the original receipt instead of failing or double-charging. |
| Tool is damaged or lost | Record the `INCIDENT` (`Damaged`, `Broken`, or `Lost`), condition, and required notes; transition `TOOL_COPY.status` out of circulation (`Maintenance` or `Retired`, or `Lost` on `LOAN` with `PATRON.blocked = true` for unresolved loss). Staff resolve the incident (`INCIDENT.resolved = true`) and inspect any recovered copy before returning it to circulation. |
| Mis-categorized intake or wrong fee tier | Allow clerks unsure of category, `loanDays`, or `lateFeeRateCents` to flag `needsAudit` (`INVENTORY_REVIEW`) with required notes for Senior Clerk reconciliation. Loan snapshots (`loanDaysSnapshot`, `rateSnapshotCents`, `replacementValueSnapshotCents`) isolate active loans from subsequent catalog or copy corrections, and `FEE` entries record assessed charges (`Late`, `Damage`, `Loss` in `amountCents`). |
| Expiration worker stops or falls behind | Check deadlines on access (lookup, extension, and pickup), resume from persisted records, and process overdue holds in batches. Monitor the age of the oldest overdue hold. |
| Notification provider rejects a request or gives an ambiguous response | Commit inventory release first and write to `NOTIFICATION_OUTBOX` (`deliveryState = 'Pending'`); retry with exponential backoff using `outboxId` and provider deduplication where supported, and move exhausted failures to `DeadLetter` for staff follow-up. |
| Database fails, storage write is masked, or desk loses the response | Never swallow persistence errors (unlike the prototype's `save()` catch block in `model.js`). Roll back incomplete transactions and generate receipts/confirmations only after commit succeeds. On retry, look up the original `requestId` so a committed `LOAN`, `FEE`, inventory record, or `HOLD` is not duplicated. |
| Intake barcode collision or conflicting inventory edit | Enforce `barcode` uniqueness in storage and allocate another barcode automatically if needed. Reject conflicting edits via optimistic `version` checks and surface the current record; keep flagged items in the `INVENTORY_REVIEW` queue until resolved. |
| Clock drift, timezone, or branch open-hours mismatch | Store all timestamps in UTC, synchronize nodes via NTP, and compute the next-open-day closing grace deadline against each branch's `openHoursCalendar` (and branch `timeZone` / holiday calendar) rather than a fixed `+24h` offset. |
| Unauthenticated or unauthorized staff actions | Replace the prototype's open staff workspace with SSO/session authentication, server-side RBAC (`Clerk` vs. `SeniorClerk`), and `STAFF_AUDIT_EVENT` logging on `IdOverride`, `RestrictionChange`, `LossResolution`, and `Retirement`. |