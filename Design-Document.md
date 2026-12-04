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

The proposed relational model uses stable IDs and gives every physical copy its own lifecycle. The prototype stores catalog metadata directly on each copy. Separating shared catalog metadata from copy-level policy allows a model to have multiple copies with independent barcodes, branches, and conditions.

| Entity | Key fields and relationships |
| --- | --- |
| Branch | ID, name, pickup location, time zone, and operating calendar. A branch houses many copies. |
| Tool catalog item | ID, name, model, category, description, safety links and notes. One item describes one or more copies. Checkout history supports demand ranking once county policy defines the ranking unit. |
| Tool copy | ID, unique barcode, catalog item ID, branch ID, loan duration, late-fee tier, replacement value, acquisition source, donation inspection or condition rating, current condition, and status. |
| Patron and tool restrictions | Internal patron ID linked to a unique county card reference, active-hold limit, minimum time between placements, restriction status, and reason. County card data remains authoritative for card validity and contact information. |
| Hold | ID, unique public reference, patron ID, copy ID, pickup branch ID, placement and expiration timestamps, extension timestamp if used, and status. A picked-up hold links to the resulting loan. |
| Loan | ID, patron ID, copy ID, checkout branch and clerk, checkout and due timestamps, status, return timestamp when applicable, and waiver acceptance ID. Snapshot the lending duration, daily rate, and replacement value at checkout. |
| Waiver version and acceptance | Immutable version ID and text or document reference. An acceptance links the patron to the exact version, signed timestamp, and archived signature evidence. |
| Fee and incident | Fee records reference the loan, type, amount in integer cents, and assessment time. Incident records reference the loan, condition, notes, actor, and any loss-resolution details. |
| Inventory review and staff audit | An inventory review references the affected copy, note, reviewer, and resolution. Staff audit events record author, time, action, target, and reason for sensitive changes such as ID overrides, restrictions, and retirements. |
| Notification outbox entry | ID, hold ID, notice type, delivery state, attempt count, next attempt time, and provider reference when available. One expiration notice is queued per expired hold. |

Copy statuses are `Available`, `On hold`, `Checked out`, `Maintenance`, and `Retired`. Holds move from `Active` to `Picked up` or `Expired`. Loans move from `Open` to `Returned` or `Lost`; a lost loan also records whether its incident was resolved. Working returns release the copy, damaged returns move it to maintenance or retirement, and a lost copy leaves circulation. Inventory review is tracked independently of copy availability.

## Interfaces

These operations describe the proposed boundary. The prototype calls browser functions directly. URL and provider contracts can be finalized during implementation.

| Interface | Inputs and results |
| --- | --- |
| Public catalog | Search text, category, branch, and availability filters return matching catalog items and copy availability. Copy details include loan duration, safety resources, and the expected return date if available. |
| Public hold placement | Copy identifier and county card number return a hold reference, pickup branch, and deadline. A stale availability result returns a conflict with the current copy status. |
| Public hold lookup and extension | Hold reference returns minimal pickup details, status, deadline, and extension eligibility. An accepted extension returns the updated deadline. |
| Staff verification and waiver | Authorized patron lookup returns account standing and tool history. Staff record ID and age verification and an override reason when applicable. The waiver service returns acceptance evidence for the exact version presented. |
| Staff checkout | Verified patron, selected copy barcodes, and a unique request ID produce a receipt with one due date per copy. Revalidate eligibility, waiver, limits, and copy state before committing. |
| Staff return and loss | Barcode lookup previews the active loan and late fee. Confirmation submits condition and notes and returns the committed assessment and copy status. A loss action records the incident and tool borrowing block. |
| Staff inventory and patron administration | Authorized staff create or update copy records, resolve audit flags, retire copies, and manage restrictions or loss resolution. Reject stale edits and return the current record for review. |
| Card, waiver, and notification adapters | Card lookup validates a supplied card and retrieves authorized patron details. The waiver adapter archives signed evidence and returns its reference. The notification adapter submits an expiration email using an outbox identifier for deduplication where supported. |

Use the established screens as interaction references. [Wireframes](Page-Wireframes.md) · [UX flow](UX-Flow.md)

## Invariants

1. A barcode identifies one physical copy and is never reassigned. Retiring a copy keeps its loan and incident history.
2. A copy has at most one active hold or open loan at a time. An active hold requires `On hold` status and an open loan requires `Checked out`. An unavailable copy cannot be claimed except through a valid pickup of that borrower's hold.
3. Hold placement commits the hold and copy state together. Pickup can consume only the same patron's hold while the deadline is in the future. At or after the deadline, lookup, extension, and checkout treat the hold as expired even if the worker has yet to run.
4. A hold deadline starts at placement plus 24 hours, and an eligible extension adds exactly 24 hours once. Placement checks the patron's active hold count and interval for new holds.
5. A checkout is atomic across the selected copies. It preserves the five-tool limit and links each resulting loan to current waiver evidence. An ID override has a reason and a staff author. Store no photo ID images or document numbers.
6. A return or loss applies only to the active loan for the scanned barcode. Recompute fees at return confirmation from the committed return time and the loan's rate and replacement-value snapshots. A loan is closed only once and its assessment is recorded once per fee type.
7. A copy in maintenance, retirement, or unresolved loss cannot be offered as available. Inventory edits cannot bypass an active claim, move an active hold's pickup location, or erase circulation history.
8. Expiration commits the hold status, copy release, and one outbox entry together. A provider failure leaves the committed copy release in effect.

Serialize state-changing operations on the relevant patron and copy records inside the database transaction. For batch checkout, lock copies in a consistent order and enforce uniqueness for open loans and active holds. Use request IDs to replay successful mutation results after ambiguous network failures.

## Failure Modes

| Failure | Handling and recovery |
| --- | --- |
| Two patrons claim the same copy, or two desks lend to the same patron near the limit | Serialize the authoritative checks and commit only requests that still meet availability and patron limits. Refresh the losing request's copy or patron view so it can be corrected. |
| Pickup, extension, and expiration overlap | Apply the current server time and hold status while holding the relevant record locks. A committed pickup preserves the loan. An expired hold is released once, and a late pickup or extension receives an expired response. |
| Card service rejects a card or times out | Distinguish a rejected card from a temporary service failure. Keep the catalog accessible and leave the attempted hold or checkout uncommitted when validity cannot be confirmed. |
| Waiver signing or archival fails | Keep checkout pending until the current version's archived acceptance can be verified. If the archive succeeds but the response is lost, reconcile using the signing request ID before asking for another signature. |
| Unknown barcode, personal tool, or repeat return | Report that the barcode has no matching active loan. Preserve circulation state. A retry of the same committed request can retrieve the original receipt. |
| Tool is damaged or lost | Record the incident, condition, and notes. Move the copy out of circulation and apply the tool borrowing block for unresolved loss. Staff resolve the incident and inspect any recovered copy before it can circulate again. |
| Expiration worker stops or falls behind | Check deadlines on access, resume from persisted records, and process overdue holds in batches. Monitor the age of the oldest overdue hold. |
| Notification provider rejects a request or gives an ambiguous response | Retry using the same outbox identifier and provider deduplication when available. Surface failures that exhaust retries for review. Track delivery uncertainty if the provider cannot confirm acceptance. |
| Database fails or the desk loses the response | Roll back incomplete changes. On retry, look up the original request ID so a committed loan, fee, inventory record, or hold is not created twice. Confirm authoritative state before handing over a tool. |
| Intake barcode collision or conflicting inventory edit | Enforce barcode uniqueness in storage and allocate another barcode if necessary. Reject conflicting edits and show the current record. Keep flagged items in the audit queue until a reviewer resolves them. |
