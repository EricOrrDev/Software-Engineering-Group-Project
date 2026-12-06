# County Tool Lending Library Design

## Overview

The county library is adding tool lending at a separate physical location, with room to add more tool branches. Patrons browse the public catalog and reserve a specific copy for pickup. Clerks verify borrowers in person, check tools out, inspect returns, and maintain inventory. The system answers three operational questions for every copy: where it belongs, whether it can circulate, and who has it if it is on loan.

The repository contains a working browser prototype. Its public and staff screens share an in-browser model, seed fixtures, and `localStorage`. Staff screens open without sign-in, waiver signatures stay in browser storage, and hold expiration uses a browser timer and simulated notification outbox. The design below proposes a shared application service, transactional storage, and county integrations for deployment across desks and branches. [Prototype instructions](README.md) · [Browser model](prototype/dist/model.js) · [Seed data](prototype/dist/seed_data.json)

## Actors

| Actor | Responsibilities |
| --- | --- |
| Patron | Search the catalog, review safety information, place or extend a hold, present a county card and photo ID at pickup, sign the current waiver when required, and return tools. A donor can offer tools for staff inspection. |
| Clerk | Verify eligibility, record authorized photo-ID exceptions, process loans and returns, handle loss, adjust tool borrowing restrictions, and add purchased or donated inventory with the appropriate permissions. |
| Senior clerk | Perform clerk duties, reconcile flagged inventory entries, and retire tools with a recorded reason. |
| System timer | Trigger hold expiration, copy release, and follow-up notification processing. |
| County Library Card API | Validate cards and provide the identity and contact data available to authorized staff and integrations. |
| Electronic waiver service and archive | Capture acceptance of a specific waiver version and preserve durable signature evidence. |
| County notification service | Deliver hold-expiration emails and report delivery or submission failures where supported. |

## Goals/Non-Goals

### Goals

- Publish searchable tool availability by branch and show copy details, lending periods, and available safety resources.
- Support timed holds, eligible extensions, walk-in checkout, and conversion of a hold at pickup.
- Enforce borrower eligibility and lending limits, record due dates and returns, assess late fees, and retain tool and patron history.
- Support barcode-based inventory intake, donation inspection, audit review, maintenance, retirement, and patron restrictions.

### Non-goals

- Book circulation, issuance or management of county library cards, and a standalone notification service.
- Library card scanning and automated tool categorization. Staff enter card numbers manually and assign inventory classifications.
- Photo-ID scanning, image storage, and automated document verification. Staff inspect photo ID at the desk.
- Native mobile apps. A responsive website serves patrons and staff.

[Functional specification](Functional_Spec.md) · [Initial project description](Initial-Description.md)

## Constraints

| Area | Rule |
| --- | --- |
| Borrower eligibility | Checkout requires a valid county card, age 18 or older, clearance of applicable tool restrictions and overdue loans, and a current signed waiver. Photo ID is checked in person or covered by an authorized, documented exception. |
| Loan terms | A patron may have up to five active tool loans across branches. The standard loan is two weeks, with shorter periods configured per copy and a maximum of 14 days. Tool limits and blocks are independent of book borrowing. |
| Holds | An available copy can be reserved for 24 hours. An active hold outside the top 20 most frequently borrowed tools may receive one 24-hour extension. Patron-specific limits and placement intervals apply. Pickup is at the recorded branch. |
| Standard late fees | Apply a one-day grace period, with the next-open-day closing provision from the county Q&A. After grace, charge $1 per billable day for standard tools or $3 for high-demand or large tools. Cap the late fee at the lesser of $20 and the copy's replacement value. |
| Inventory and waivers | Each physical copy has a unique asset barcode. Staff inspect donations before intake and record their condition. A signed waiver covers future loans until a new version is required. |

[County Q&A](Initial-Questions.md) · [Use cases](Use-Cases.md) · [UX flow](UX-Flow.md)

## Assumptions

| Topic | Design assumption or open decision |
| --- | --- |
| Branches and time | Use branch records from launch. Store timestamps in UTC and display them in the branch's local time. Measure hold windows as elapsed 24-hour periods. Confirm which branch calendar governs fee grace, and how a partial billable day is rounded. The demo uses exactly 24 hours of grace and rounds any partial late day up. |
| Age and manual override | The county Q&A lists contact and card fields, with no birth date. The deployed service records a staff age-eligibility attestation and the verification method. An authorized override covers the photo-ID step, with a reason and staff identity recorded. Confirm acceptable evidence of age when a patron lacks photo ID. The demo uses fixture ages. |
| Hold policy | Start with the prototype defaults of five simultaneous holds and no minimum interval between placements, subject to county approval. Existing holds retain their pickup deadline if a clerk lowers a limit. Evaluate the latest published ranking at extension time. The ranking window, refresh cadence, tie handling, and whether ranking is by catalog item or copy need confirmation. The demo uses seeded copy ranks. |
| Damage and loss charges | Show damage and loss history to staff. The county Q&A describes a replacement-value charge for unreturned tools, while the demo caps the charge at the lesser of $20 and replacement value. Confirm the loss amount, the damage charge, and any stacking with late fees before enabling those assessments. A recorded unresolved loss blocks further tool borrowing. |
| County integrations and operations | Confirm the available staff sign-in, card lookup and search, waiver capture and storage, and notification interfaces. Confirm demand, retention, and recovery targets with the county before launch. |

## Non-Functional Requirements

| Quality | Requirement and verification |
| --- | --- |
| Data integrity | Inventory and patron limits apply across desks and branches. Test two patrons claiming the same copy, two desks checking out to the same patron at the limit, and pickup racing expiration. Every race must yield a consistent committed outcome. |
| Authorization and privacy | Require authenticated staff sessions and server-side role checks for staff operations. Use encrypted transport and storage. Keep card/contact data, verification details, and signatures off public responses. Treat a hold reference as a secret by generating it with strong randomness, throttling lookup attempts, and excluding it from logs and analytics. |
| Durability and recovery | Persist shared circulation records and archived waiver evidence. Back up both stores and verify that a restore preserves the link from a loan to its waiver and underlying evidence. |
| Accessibility and usability | Support keyboard operation, labeled controls, visible focus, understandable validation errors, and status text that does not rely on color. Verify the public flows on a narrow viewport and the staff barcode flows with keyboard input. |
| Performance | Index catalog search and filters, barcodes, patron activity, and active hold deadlines. Verify response times during concurrent desk use and an expiration backlog against county-agreed targets. |
| Observability | Log staff mutations with actor, time, action, and record identifiers. Monitor integration errors, failed transactions, expiration lag, and notification backlog. Keep sensitive values out of operational logs. |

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

| Component | Responsibility |
| --- | --- |
| Public catalog and holds | Render catalog filters, copy details, hold placement, and hold lookup or extension. Show availability snapshots and display the result of server-side validation when a patron attempts to reserve. |
| Staff workspace | Present patron lookup, verification and waiver prompts, barcode entry, loan receipts, return assessment, restrictions, and inventory/audit forms. |
| Application service | Authenticate staff, enforce permissions and circulation rules, and own the transactions that change patron, hold, loan, and copy state. Apply the same deadline checks on interactive requests and scheduled expiration. |
| Circulation database | Store inventory, patron references, circulation history, waiver metadata, fees, staff audit events, and outgoing expiration notices. Use foreign keys and uniqueness constraints alongside transactional rule checks. |
| Expiration and delivery worker | Request expiration of due holds and process committed outbox entries. Retry delivery separately from releasing copies, and surface persistent delivery errors for staff follow-up. |
| County integration adapters | Isolate card lookups, staff identity, waiver capture and archival, and notification submission from internal circulation records. |

In the prototype, [app.js](prototype/dist/app.js) renders public screens and routes, [staff.js](prototype/dist/staff.js) renders the staff workspace, [model.js](prototype/dist/model.js) owns browser-local state and rules, and [seed.js](prototype/dist/seed.js) loads and hydrates fixtures. The proposed server and worker replace the browser as the authority for shared state and time.

## Data Model

The proposed relational model uses stable IDs, separates **external authoritative patron identity** (County Library Card API) from **tool-library-owned state**, and gives every physical copy its own lifecycle. The prototype (`prototype/dist/model.js` and `prototype/dist/seed_data.json`) stores catalog metadata directly on each copy; separating shared catalog metadata from copy-level policy allows a model to have multiple copies with independent barcodes, branches, and conditions.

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

| Entity | Key fields and relationships |
| --- | --- |
| Branch | ID, name, pickup location, time zone, and operating calendar. A branch houses many copies. |
| Tool catalog item | ID, name, model, category, description, safety links and notes. One item describes one or more copies. Checkout history supports demand ranking once county policy defines whether ranking is tracked per catalog item or per copy. |
| Tool copy | ID, unique barcode, catalog item ID, branch ID, loan duration (`1..14` days), late-fee tier, replacement value, acquisition source, donation inspection flag and condition rating, current condition, status, audit flag, and concurrency version. |
| Patron and tool restrictions | Internal patron ID linked to a unique county card reference, active-hold limit, minimum days between placements, tool-only restriction status, and reason. The County Library Card API remains authoritative for card validity, age/eligibility attributes, and contact information (name, email, phone, address). |
| Hold | ID, unique high-entropy public reference, patron ID, copy ID, pickup branch ID, placement and expiration timestamps, extension timestamp if used, and status. A picked-up hold links to the resulting loan. |
| Loan | ID, patron ID, copy ID, optional hold ID, checkout branch and clerk, checkout and due timestamps, status, return timestamp when applicable, and waiver acceptance ID. Snapshots the lending duration, daily rate, and replacement value at checkout so later catalog edits do not alter open loans. |
| Waiver version and acceptance | Immutable version ID and text or document reference. An acceptance links the patron to the exact version, signed timestamp, and archived signature evidence. |
| Fee and incident | Fee records reference the loan, type, amount in integer cents, and assessment time. Incident records reference the loan, condition, notes, actor, and any loss-resolution details. |
| Inventory review and staff audit | An inventory review references the affected copy, note, reviewer, and resolution. Staff audit events record author, time, action, target, and reason for sensitive changes such as photo-ID overrides, restrictions, loss resolutions, and retirements. |
| Notification outbox entry | ID, hold ID, notice type, delivery state, attempt count, next attempt time, and provider reference when available. One expiration notice is queued per expired hold. |

Copy statuses are `Available`, `On hold`, `Checked out`, `Maintenance`, and `Retired`. Holds move from `Active` to `Picked up` or `Expired`. Loans move from `Open` to `Returned` or `Lost`; a lost loan also records whether its incident was resolved. Working returns release the copy, damaged returns move it to maintenance or retirement, and a lost copy leaves circulation. Inventory review is tracked independently of copy availability.

### Key Design Choices
- **Fee and Term Snapshotting on `Loan`:** Lending duration, daily rate, and replacement value are copied at checkout so inventory edits or fee-tier reclassifications never retroactively alter open loans.
- **Immutable Waiver Evidence:** Each `Waiver acceptance` pins the exact `Waiver version` and archived signature reference so updating the active waiver version preserves historical proof and triggers re-signing on the next checkout.
- **Tool-Scoped Privileges:** Tool borrowing restrictions, hold limits, and overdue/loss blocks are stored separately and never affect county book borrowing.
- **Transactional Notification Outbox:** Writing expiration notices to `Notification outbox` in the same database transaction as releasing the hold prevents external email outages from locking inventory.

## Interfaces

These operations describe the proposed boundary. The prototype calls browser functions directly. URL and provider contracts can be finalized during implementation.

| Interface | Inputs and results |
| --- | --- |
| Public catalog | Search text, category, branch, and availability filters return matching catalog items and copy availability. Copy details include loan duration, safety resources, and the expected return date when checked out. |
| Public hold placement | Copy identifier and county card number return a hold reference, pickup branch, and deadline. A stale availability result returns a conflict with the current copy status. |
| Public hold lookup and extension | Hold reference returns minimal pickup details, status, deadline, and extension eligibility. An accepted extension returns the updated deadline. |
| Staff verification and waiver | Authorized patron lookup returns account standing and tool history. Staff record ID and age verification and an override reason when applicable. The waiver service returns acceptance evidence for the exact version presented. |
| Staff checkout | Verified patron, selected copy barcodes, and a unique request ID produce a receipt with one due date per copy. Revalidate eligibility, waiver, limits, and copy state before committing. |
| Staff return and loss | Barcode lookup previews the active loan and late fee. Confirmation submits condition and notes and returns the committed assessment and copy status. A loss action records the incident and tool borrowing block. |
| Staff inventory and patron administration | Authorized staff create or update copy records, resolve audit flags, retire copies, and manage restrictions or loss resolution. Reject stale edits and return the current record for review. |
| Card, waiver, and notification adapters | Card lookup validates a supplied card and retrieves authorized patron details. The waiver adapter archives signed evidence and returns its reference. The notification adapter submits an expiration email using an outbox identifier for deduplication where supported. |

Use the established screens as interaction references. [Wireframes](Page-Wireframes.md) · [UX flow](UX-Flow.md)

## Invariants

1. **Unique Asset Identity & History Preservation:** Every `Tool copy` has a unique, non-empty uppercase `barcode` that is never reassigned. Retiring a copy (`Retired`) removes it from public catalog availability while preserving all historical loan, hold, and incident records.
2. **Single Claim & Status Bijection:** A copy has at most one `Active` hold or `Open` loan at a time, and never both simultaneously. `On hold` status holds if and only if an `Active` hold exists; `Checked out` status holds if and only if an `Open` loan exists. An unavailable copy cannot be claimed except through a valid pickup of that borrower's hold.
3. **Hold Lifecycle & Extension Eligibility:** Hold placement commits the hold and copy state together. A hold deadline starts at placement plus 24 hours; an eligible extension adds exactly 24 hours once (`<= 48` hours total) only if the hold is `Active`, unextended, outside the top 20 most borrowed tools, and the patron has no tool borrowing block or unresolved loss. Placement checks the patron's active hold count (`< holdLimit`), placement cooldown (`holdInterval`), and block status. Pickup consumes only the same patron's hold while the deadline is in the future; at or after the deadline, lookup, extension, and checkout treat the hold as expired even if the worker has yet to run.
4. **Checkout Eligibility, Limits & Verification:** A checkout is atomic across the selected copies (no duplicate barcodes in a batch) and requires a valid county card, `age >= 18`, no tool borrowing block, no unresolved lost loan, no active overdue loan, current waiver acceptance, and at most 5 concurrent active tool loans. Checkout requires visual photo-ID confirmation or a staff-attributed `ID override` with a non-empty reason; no photo-ID images or document numbers are ever stored. Tool blocks, limits, and fees never restrict county book borrowing.
5. **Loan Terms, Return Fees & Accountability:** Every copy enforces `0 < loanDays <= 14`, `replacementValue >= 0`, and `lateFeeRate` in `{$1, $3}`. A return or loss applies only to the active loan for the scanned barcode. Fees are recomputed at return confirmation from the committed return time and the loan's rate and replacement-value snapshots (capped at the lesser of `$20` and replacement value for standard late fees). A loan is closed only once and its assessment is recorded once per fee type. Marking a copy `Damaged`, `Broken`, or `Lost` (only permitted after `dueAt < now`) requires non-empty explanatory notes.
6. **Availability, Intake & Mutation Locks:** A copy with `condition IN ('Damaged', 'Broken', 'Lost')` or status in `Maintenance`, `Retired`, or unresolved `Lost` cannot be `Available` or lent. Donated copies require recorded working-condition inspection before saving; flagging `needsAudit` or setting `Retired` requires non-empty notes. While `On hold` or `Checked out`, staff cannot manually alter copy status, and while `On hold`, cannot change pickup branch or erase circulation history.
7. **Expiration Atomicity:** Expiration commits the hold status (`Expired`), copy release (`Available`), and one outbox entry together. A notification provider failure leaves the committed copy release in effect.

Serialize state-changing operations on the relevant patron and copy records inside the database transaction. For batch checkout, lock copies in a consistent order and enforce uniqueness for open loans and active holds. Use request IDs to replay successful mutation results after ambiguous network failures.

## Failure Modes

| Failure | Handling and recovery |
| --- | --- |
| Two patrons claim the same copy, or two desks lend to the same patron near the limit | Serialize authoritative checks inside an ACID transaction using row locks (`SELECT ... FOR UPDATE`) or conditional status updates, and commit only requests that still meet availability and patron limits. Refresh the losing request's copy or patron view with a conflict error so it can be corrected. |
| Stale client or multi-tab staff UI | Never rely on client-side checks alone (the prototype's `app.js` skips re-rendering `#staff` on `storage` events to avoid interrupting active forms). Enforce all invariants server-side on commit and guard `Tool copy` and `Patron` updates with optimistic concurrency versions (`version` / ETag). |
| Pickup, extension, and expiration overlap | Guard every transition on current server time and hold status while holding the relevant record locks (`status = 'Active' AND expiresAt > now` for pickup/extension; `<= now` for expiration). A committed pickup preserves the loan; an expired hold is released once and late requests receive an expired response. |
| Card service rejects a card or times out | Distinguish a rejected card from a temporary service failure. Fail closed on new online holds and unverified checkouts when validity cannot be confirmed (or follow an explicit staff override policy for walk-ins if approved), keeping the public catalog browsable. |
| Waiver signing or archival fails | Fail closed before checkout confirmation until the current version's archived acceptance is verified. Use idempotent signing request IDs to reconcile partial/lost responses before prompting the patron for another signature. |
| Unknown barcode, personal tool, or repeat return | Reject unmatched scans (e.g., a patron's personal unbarcoded tool) and keep open loans untouched. For damaged or missing library barcode labels, provide a Senior Clerk patron/tool lookup fallback to close the loan and reprint the label. Use request IDs so retried return commits return the original receipt instead of failing or double-charging. |
| Tool is damaged or lost | Record the incident, condition, and required notes; move the copy out of circulation (`Maintenance` or `Retired`); and apply a tool-only borrowing block for unresolved loss. Staff resolve the incident and inspect any recovered copy before returning it to circulation. |
| Mis-categorized intake or wrong fee tier | Allow clerks unsure of category, loan days, or fee tier to flag `needsAudit` with required notes for Senior Clerk reconciliation. Loan snapshots (`loanDays`, `rate`, `replacementValue`) isolate active loans from subsequent catalog corrections. |
| Expiration worker stops or falls behind | Check deadlines on access (lookup, extension, and pickup), resume from persisted records, and process overdue holds in batches. Monitor the age of the oldest overdue hold. |
| Notification provider rejects a request or gives an ambiguous response | Commit inventory release first and write to `Notification outbox`; retry with exponential backoff using the outbox ID and provider deduplication where supported, and move exhausted failures to a dead-letter queue for staff follow-up. |
| Database fails, storage write is masked, or desk loses the response | Never swallow persistence errors (unlike the prototype's `save()` catch block in `model.js`). Roll back incomplete transactions and generate receipts/confirmations only after commit succeeds. On retry, look up the original request ID so a committed loan, fee, inventory record, or hold is not duplicated. |
| Intake barcode collision or conflicting inventory edit | Enforce barcode uniqueness in storage and allocate another barcode automatically if needed. Reject conflicting edits via optimistic concurrency checks and surface the current record; keep flagged items in the audit queue until resolved. |
| Clock drift, timezone, or branch open-hours mismatch | Store all timestamps in UTC, synchronize nodes via NTP, and compute the next-open-day closing grace provision against each branch's `openHoursCalendar` rather than a fixed `+24h` offset. |
| Unauthenticated or unauthorized staff actions | Replace the prototype's open staff workspace with SSO/session authentication, server-side RBAC (`Clerk` vs. `SeniorClerk`), and `Staff audit event` logging on ID overrides, restriction changes, loss resolutions, and retirements. |
