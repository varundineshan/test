# Product Registry: epics and user stories (EP-4, EP-5, EP-6)

**Prepared for:** Varlock (BA/PO), ENT-19989 Data and Analytics Marketplace
**Date:** 7 December 2026
**Based on:** the Product Registry prototype (`ui-prototype/data_product_registry.html`), the end-to-end process diagram (`ui-prototype/end-to-end-process.png`), the Confluence Product Registry pages, and the defaults agreed on 7 December.
**Open points:** stories marked **⚠ PO** depend on an answer in `stories/product-registry-po-questions.pdf`. They use the suggested answer from that file until the PO confirms it.

---

## 1. Hierarchy at a glance

**[EP-4] Product Creation and Workspace** *(Sprint 4)*
- [US-27] - Create Product from Approved Request
- [US-28] - Retry Blocked or Failed Product Handoff
- [US-29] - My Products List
- [US-30] - Product Workspace Overview
- [US-31] - Upload ODPS and ODCS Files
- [US-32] - Bind Ports to Data Contracts
- [US-33] - Validate Product Draft
- [US-34] - Submit Frozen Package
- [US-35] - Respond to Registry Clarification or Rejection
- [US-36] - Product Activity Log

**[EP-5] Product Team and Ownership** *(Sprint 5)*
- [US-37] - Add Delegate
- [US-38] - Revoke Delegate and Automatic Expiry
- [US-39] - Hand Over Ownership
- [US-40] - Product Roles and Access Rules

**[EP-6] Registry Review** *(Sprint 5)*
- [US-41] - Registry Review Queue
- [US-42] - Start and Unassign Review
- [US-43] - View Frozen Package
- [US-44] - Record Review Findings
- [US-45] - Accept Package
- [US-46] - Reject Package
- [US-47] - Request Clarification on Package
- [US-48] - Package Revision History

**Backlog (later sprints)**
- [US-49] - Registry Notifications *(EP-3)*
- [US-50] - Update Existing Product for Reuse-Enhance *(EP-4, ⚠ PO Q13)*
- [US-51] - Catalogue Discovery View *(EP-6, ⚠ PO Q14)*
- [US-52] - Compare Package Revisions *(EP-6)*
- [US-53] - Submit Package from CI Pipeline *(EP-4)*
- [US-54] - Retire Product *(EP-4)*

### Sprint plan

2-week sprints, with 1 FE, 1 BE and 1 QA.

| Sprint 4: EP-4 Product Creation and Workspace | Sprint 5: EP-5 Team and EP-6 Review |
|---|---|
| US-27 Create Product from Approved Request *(start first)* | US-40 Product Roles and Access Rules *(start first)* |
| US-28 Retry Blocked or Failed Product Handoff | US-37 Add Delegate |
| US-29 My Products List | US-38 Revoke Delegate and Automatic Expiry |
| US-30 Product Workspace Overview | US-39 Hand Over Ownership |
| US-31 Upload ODPS and ODCS Files | US-41 Registry Review Queue |
| US-32 Bind Ports to Data Contracts | US-42 Start and Unassign Review |
| US-33 Validate Product Draft | US-43 View Frozen Package |
| US-34 Submit Frozen Package | US-44 Record Review Findings |
| US-36 Product Activity Log | US-45 Accept Package |
| | US-46 Reject Package |
| | US-47 Request Clarification on Package |
| | US-35 Respond to Registry Clarification or Rejection |
| | US-48 Package Revision History |

**Heads-up:** Sprint 5 has 13 stories. Estimate with the team first. If they don't fit, the easiest to move are US-39 (Hand Over Ownership) and US-48 (Package Revision History). US-35 sits in Sprint 5 because it needs the review stories to exist.

**Status lists used in these stories**
- **Product registry status:** Draft, Submitted, In Review, Needs Clarification, Accepted, Rejected.
- **Handoff state:** Created, Pending, Blocked, Failed.
- **Discovery:** Not eligible, Eligible (non-consumption).
- **Delegate state:** Scheduled, Active, Expired, Revoked.

---

## 2. [EP-4] Product Creation and Workspace: NEW

**Epic Name:** Product Creation and Workspace

**Epic description**
When a candidate request is Approved, create a draft data product automatically and give its owner and delegates one workspace to describe it with ODPS and ODCS files, bind its ports, validate it and submit an immutable package for registry review.

**Business value**
Approved demand turns into a registered product without manual set-up, every product is described in the same open standards, and reviewers always review a fixed, traceable package.

**Epic and User Story Context**

| Epic | User Story | Area | Primary Outcome |
|---|---|---|---|
| Product Creation | Create Product from Approved Request *(US-27)* | Governance decision | An Approved request creates a Draft product PRD-#### with an eligible owner. |
| Product Creation | Retry Blocked or Failed Product Handoff *(US-28)* | Governance detail | The reviewer can fix a blocked or failed handoff. |
| Product Workspace | My Products List *(US-29)* | My Products | Owners and delegates see their products and the next action. |
| Product Workspace | Product Workspace Overview *(US-30)* | Workspace | The owner sees the source request, journey status and next steps. |
| Product Workspace | Upload ODPS and ODCS Files *(US-31)* | Artifacts tab | The owner adds the product descriptor and data contracts. |
| Product Workspace | Bind Ports to Data Contracts *(US-32)* | Artifacts tab | Every output port has a contract. |
| Product Workspace | Validate Product Draft *(US-33)* | Validation tab | Errors block submit; warnings inform. |
| Product Workspace | Submit Frozen Package *(US-34)* | Submissions tab | The owner submits immutable package R1, R2 … |
| Product Workspace | Respond to Registry Clarification or Rejection *(US-35)* | Workspace | The owner fixes the draft and submits the next revision. |
| Product Workspace | Product Activity Log *(US-36)* | Activity tab | Everyone sees who did what and when. |

**Epic scope**
- Accountable owner selection on the Approved decision, and the automatic handoff.
- My Products page and the product workspace (Overview, Artifacts and bindings, Validation, Submissions, Team, Activity).
- Upload, checksum and security scan of ODPS and ODCS YAML files.
- Port-to-contract binding, validation and frozen package submission.
- Out of scope: certification, environments, release, publication and consumer access.

**Epic 4 — Definition of Done**
- ☐ An Approved request with an eligible owner creates exactly one Draft product.
- ☐ Owners and delegates can add files, bind ports, validate and submit packages.
- ☐ A submitted package can never change.
- ☐ All actions are recorded in the activity log.
- ☐ QA passes and PO accepts.

### [US-27] - Create Product from Approved Request: NEW

**Epic Link:** Product Creation and Workspace. **Links:** relates to US-11 (Decision and Terminal States).

**User story description**
As a governance reviewer, I want approving a candidate request to create the data product automatically with the right owner, so that the owner can start registering it straight away.

**Functional requirements and business rules**
1. **Owner on the decision**
   - When the reviewer chooses **Approved**, the decision form shows **Accountable owner for the new product** (mandatory).
   - It is prefilled with the proposed owner from the request, or the requester if there is none. Ineligible people are marked "(not eligible)".
   - Helper text: eligible → *"Approving creates product PRD-#### as a Draft owned by [name]."* Not eligible → *"The product handoff will be Blocked until an eligible owner is confirmed."*
2. **Eligibility** ⚠ PO Q1
   - An eligible owner holds the Product Owner entitlement. The source (entitlement or AD group) is to be confirmed.
3. **Handoff**
   - One Approved request creates exactly one product. ⚠ PO Q16
   - The product gets the next ID **PRD-####**, status **Draft**, Discovery **Not eligible**.
   - Name and domain are copied from the request and can be edited in the draft. ⚠ PO Q17
   - The product keeps a link to the source request, the approver, the approval date and the decision rationale.
   - The request detail shows a **Product registry handoff** card with the state (Created, Pending, Blocked, Failed) and, when Created, an **Open in Product Registry** link.
4. **No product for other outcomes**
   - Reuse-Enhance Existing and Declined create no product.

**Frontend tasks**
- Owner field on the Approved decision, with eligibility helper text.
- Handoff card on the request detail (requester and governance views).

**Backend tasks**
- Eligibility check against the entitlement source.
- Create the product and its source link in the same transaction as the decision, or queue it (Pending).
- Product ID sequence PRD-####.

**QA tasks**
- Approve with an eligible owner; verify the product, ID, status and link.
- Approve with an ineligible owner; verify Blocked and no product.
- Verify Reuse-Enhance and Declined create nothing.

**Definition of Done (DoD)**
- ☐ Approved + eligible owner creates one Draft product.
- ☐ Handoff card shows the correct state.
- ☐ QA passes and PO accepts.

### [US-28] - Retry Blocked or Failed Product Handoff: NEW

**Epic Link:** Product Creation and Workspace. **Links:** relates to US-27.

**User story description**
As the governance reviewer who approved a request, I want to fix a blocked or failed handoff, so that the approved product still gets created.

**Functional requirements and business rules**
1. **Blocked** (owner not eligible)
   - The handoff card explains why and shows **Eligible accountable owner** (dropdown of eligible people) and **Retry handoff**.
2. **Failed** (technical error)
   - The card shows **Retry handoff** with the same owner, or lets the reviewer pick another eligible owner.
3. **Pending**
   - The system retries automatically for 24 hours, then sets Failed and notifies the reviewer. No user action while Pending. ⚠ PO Q15
4. **Who can retry**
   - Only the reviewer who made the decision (or another governance reviewer if they have left the group).
5. **History**
   - Each retry adds "Product handoff retried" to the request history, with the result.

**Frontend tasks**
- Blocked, Failed and Pending versions of the handoff card.

**Backend tasks**
- Retry endpoint; automatic retry job for Pending; Failed after 24 hours.

**QA tasks**
- Retry from Blocked with an eligible owner; verify the product is created.
- Simulate Pending and Failed; verify the automatic retry and the move to Failed.

**Definition of Done (DoD)**
- ☐ Blocked and Failed handoffs can be retried; Pending retries on its own.
- ☐ QA passes and PO accepts.

### [US-29] - My Products List: NEW

**Epic Link:** Product Creation and Workspace.

**User story description**
As a product owner or delegate, I want to see all products I own or help manage, so that I know what needs my attention.

**Functional requirements and business rules**
1. **Navigation**
   - Left navigation shows **Product Registry → My Products** for users who own or are an active delegate on at least one product.
2. **New product banner**
   - When a product was just created for me: *"Candidate handoff: product created. REQ-#### was Approved, so PRD-#### [name] was created with you as accountable owner."* with **Open workspace** and **Dismiss**.
3. **Table**
   - Columns: **Product** (name, with "domain · from REQ-####" underneath), **Product ID**, **My role** (Owner or Delegate), **Registry status** (with "Package Rn" underneath once submitted), **Next action** (link).
   - Next action examples: "Add ODPS and ODCS", "Bind contracts to ports", "Resolve validation errors", "Submit package R1", "Waiting for registry review", "Answer clarification", "None. Discoverable (non-consumption)".
   - Newest first. Empty state: *"No products yet. They appear here when a request you own is Approved."*
4. **Side panel**
   - "What this feature needs" steps and the note *"Registry acceptance is not certification."*

**Frontend tasks**
- Page, banner, table, empty state and side panel.

**Backend tasks**
- API: products where I am owner or active delegate, with next action.

**QA tasks**
- Verify owner and delegate see their products; others do not.
- Verify each next action text against status and validation.

**Definition of Done (DoD)**
- ☐ List, banner and next actions work as described.
- ☐ QA passes and PO accepts.

### [US-30] - Product Workspace Overview: NEW

**Epic Link:** Product Creation and Workspace.

**User story description**
As a product owner or delegate, I want one workspace page for my product, so that I can see where it is and what to do next.

**Functional requirements and business rules**
1. **Header**
   - Product name, status chip, PRD-####, owner, and the primary button **Submit package Rn** (see US-34).
   - Tabs: **Overview, Artifacts & bindings, Validation (n), Submissions, Team, Activity**.
2. **Overview tab**
   - **Approved candidate:** source request (link), approved by, approved on, product created, decision rationale.
   - **Next actions:** 1 Add ODPS and ODCS, 2 Bind contracts to ports, 3 Resolve validation errors, 4 Submit package. Each shows ✓ when done and links to its tab.
   - **Journey status:** Registry review (status), Discovery, Certification "later · separate process", Consumer access "later · separate process".
   - **Product:** Product ID, Domain, Accountable owner.
3. **Banners**
   - Read-only if I am not owner or delegate; "Your delegate permissions do not include editing" for submit-only delegates.
   - Frozen package banners while Submitted or In Review (draft stays editable), clarification, rejected and accepted banners (see US-35, US-45).
   - *"N validation errors must be fixed before you can submit."* with a link to Validation.

**Frontend tasks**
- Workspace layout, tabs, Overview cards, banners.

**Backend tasks**
- Product detail API including source request, journey status and next-step flags.

**QA tasks**
- Verify each card, banner and next-step tick for each status.

**Definition of Done (DoD)**
- ☐ Overview shows correct data and next steps for every status.
- ☐ QA passes and PO accepts.

### [US-31] - Upload ODPS and ODCS Files: NEW

**Epic Link:** Product Creation and Workspace.

**User story description**
As a product owner or delegate with edit rights, I want to upload the product descriptor (ODPS) and data contracts (ODCS), so that the product is described in the bank's standard format.

**Functional requirements and business rules**
1. **Order**
   - **Upload ODPS YAML** first (one per product). After that, **Upload ODCS YAML** (one or more).
2. **On upload**
   - Accept YAML only. Record file name, standard and version, uploaded by and date.
   - Calculate a **SHA-256 checksum** and show its first 12 characters (full value on hover).
   - Run a **security scan**. Result Passed or Failed. ⚠ PO Q2 (tool and checks)
3. **Ports**
   - Output ports (name and type, e.g. Snowflake table, REST API, Kafka topic) are read from the ODPS file. There is no manual "add port".
4. **Table**
   - Columns: File (kind · by · date), Standard, Version, SHA-256, Scan, Action (**View**, **Replace**).
   - **Replace** uploads a new version of the same file; the old one is kept only in earlier frozen packages.
5. **Storage** ⚠ PO Q3
   - Files are stored in the registry's artifact store. Retention to be confirmed.

**Frontend tasks**
- Upload buttons and modal, artifact table, View and Replace.

**Backend tasks**
- File upload API, YAML parse, checksum, scan call, port extraction from ODPS.

**QA tasks**
- Upload ODPS then ODCS; verify checksum, scan result and ports.
- Upload a non-YAML file; verify it is rejected.
- Replace a file; verify the new checksum.

**Definition of Done (DoD)**
- ☐ Files upload with checksum and scan; ports appear from ODPS.
- ☐ QA passes and PO accepts.

### [US-32] - Bind Ports to Data Contracts: NEW

**Epic Link:** Product Creation and Workspace. **Links:** relates to US-31.

**User story description**
As a product owner or delegate with edit rights, I want to link each output port to the data contract it follows, so that consumers will know what each port promises.

**Functional requirements and business rules**
1. **Bindings table** ("Port to contract bindings")
   - Columns: Port, Type ("Output port · Snowflake table"), Data contract (dropdown of uploaded ODCS files, or "Not bound"), Binding (Bound / Not bound chip).
   - Note: *"Ports come from the ODPS descriptor. Every output port needs an ODCS contract."*
2. **Changing a binding**
   - Selecting a contract binds it immediately; selecting "Not bound" removes it. Each change is logged.
3. **Read-only**
   - Users without edit rights see the bindings but cannot change them.

**Frontend tasks**
- Bindings table with dropdowns and chips.

**Backend tasks**
- Save binding; re-run validation after each change.

**QA tasks**
- Bind and unbind; verify chips, validation and activity log.

**Definition of Done (DoD)**
- ☐ Every port can be bound to an uploaded contract.
- ☐ QA passes and PO accepts.

### [US-33] - Validate Product Draft: NEW

**Epic Link:** Product Creation and Workspace.

**User story description**
As a product owner or delegate, I want the system to check my draft, so that I only submit a complete package.

**Functional requirements and business rules**
1. **When it runs**
   - Automatically on every change, and on **Run validation**. Shows "last manual run" date.
2. **Errors (block submit)**
   - No ODPS product descriptor.
   - No ODCS data contract.
   - A file failed the security scan ("Replace the file").
   - A port has no contract bound.
   - A file does not match the ODPS or ODCS schema, or IDs and names don't match across files *(real build only; not in prototype)*.
3. **Warnings (do not block)**
   - Pre-release version (below 1.0.0).
   - No data quality rules in a contract.
   - No active delegate.
4. **Display**
   - Validation tab shows "Errors: block submit (n)" and "Warnings: do not block (n)". Tab label shows the error count.

**Frontend tasks**
- Validation tab and counts; Run validation button.

**Backend tasks**
- Validation service with the rules above, including ODPS/ODCS schema checks.

**QA tasks**
- Trigger each error and warning; verify submit is blocked only by errors.

**Definition of Done (DoD)**
- ☐ All rules work and block submit correctly.
- ☐ QA passes and PO accepts.

### [US-34] - Submit Frozen Package: NEW

**Epic Link:** Product Creation and Workspace. **Links:** relates to US-33, US-41.

**User story description**
As a product owner or delegate with submit rights, I want to submit my product as a frozen package, so that the registry reviewer reviews exactly what I sent.

**Functional requirements and business rules**
1. **When available**
   - **Submit package Rn** is enabled when status is Draft, Needs Clarification or Rejected and there are no validation errors.
2. **Confirmation**
   - *"This freezes the current N files, N port bindings and validation result as immutable package Rn. Reviewers see exactly this package. The draft stays editable."*
3. **After submit**
   - Package Rn stores the files, bindings, validation result, submitted by and date, and a **package checksum**. It can never change.
   - Status: first submit or after Rejected → **Submitted**; after Needs Clarification → **In Review** with the same reviewer.
   - The draft stays editable. Changes go into the next revision.
4. **Withdraw**
   - The owner cannot withdraw a submitted package. ⚠ PO Q7
5. **Submissions tab**
   - One card per package: Rn, status, submitted, reviewer, package checksum, findings.
   - "Coming later": Compare revisions, Submit from CI pipeline (disabled).

**Frontend tasks**
- Submit button, confirmation, Submissions tab.

**Backend tasks**
- Freeze endpoint: copy files and bindings, compute package checksum, set status.

**QA tasks**
- Submit R1; verify it can't be changed after editing the draft.
- Verify the status after first submit, after clarification and after rejection.

**Definition of Done (DoD)**
- ☐ Packages are frozen and immutable; status moves correctly.
- ☐ QA passes and PO accepts.

### [US-35] - Respond to Registry Clarification or Rejection: NEW

**Epic Link:** Product Creation and Workspace. **Links:** relates to US-46, US-47.

**User story description**
As a product owner, I want to see what the reviewer needs and submit a corrected package, so that my product can be accepted.

**Functional requirements and business rules**
1. **Needs Clarification**
   - Banner lists each Clarify finding (area and rationale). The owner updates the draft and submits R(n+1), which goes back to **In Review** with the same reviewer.
   - No reply deadline for now. ⚠ PO Q6
2. **Rejected**
   - Banner: *"Rn was rejected by [reviewer]:"* with each Gap finding. The owner fixes the draft and submits R(n+1), which goes to **Submitted** (any reviewer).
   - No limit on resubmissions. ⚠ PO Q8
3. **Earlier packages** stay unchanged.

**Frontend tasks**
- Clarification and rejection banners with findings.

**Backend tasks**
- Status routing on resubmit (same reviewer vs queue).

**QA tasks**
- Resubmit after each outcome; verify status and reviewer.

**Definition of Done (DoD)**
- ☐ Owner can see findings and resubmit; routing is correct.
- ☐ QA passes and PO accepts.

### [US-36] - Product Activity Log: NEW

**Epic Link:** Product Creation and Workspace.

**User story description**
As anyone who can open a product, I want to see its full history, so that I know who did what and when.

**Functional requirements and business rules**
1. **Events logged**
   - Product created, file uploaded or replaced, contract bound or unbound, validation run, package submitted, review started, clarification requested, rejected, accepted, delegate added or revoked, ownership handover sent or accepted.
2. **Each entry** shows label, note, date and time, and who did it (or "Registry" for system events).
3. Newest first. Entries can't be edited or deleted.

**Frontend tasks**
- Activity tab list.

**Backend tasks**
- Append-only activity records for every event above.

**QA tasks**
- Perform each action; verify the entry.

**Definition of Done (DoD)**
- ☐ All events are logged and read-only.
- ☐ QA passes and PO accepts.

---

## 3. [EP-5] Product Team and Ownership: NEW

**Epic Name:** Product Team and Ownership

**Epic description**
Let the accountable owner share the work with delegates for a limited time, hand ownership to someone else, and enforce who may edit, submit and review.

**Business value**
Work continues when the owner is away, access is time-limited and auditable, and nobody reviews their own product.

**Epic and User Story Context**

| Epic | User Story | Area | Primary Outcome |
|---|---|---|---|
| Product Team | Add Delegate *(US-37)* | Team tab | Owner adds a delegate with rights and dates. |
| Product Team | Revoke Delegate and Automatic Expiry *(US-38)* | Team tab | Delegate access ends on revoke or expiry. |
| Product Team | Hand Over Ownership *(US-39)* | Team tab | Ownership moves to another eligible owner who accepts. |
| Product Team | Product Roles and Access Rules *(US-40)* | All registry pages | Each role sees and does only what it is allowed to. |

**Epic scope**
- Team tab: owner, delegates table, add, revoke, handover.
- Permissions for owner, delegate (Edit, Submit), registry reviewer and read-only users.
- Out of scope: leaver process when an owner leaves the bank (⚠ PO Q4).

**Epic 5 — Definition of Done**
- ☐ Delegates can be added, expire and be revoked.
- ☐ Ownership handover works with acceptance.
- ☐ Role and conflict rules are enforced in the UI and the API.
- ☐ QA passes and PO accepts.

### [US-37] - Add Delegate: NEW

**Epic Link:** Product Team and Ownership.

**User story description**
As a product owner, I want to add a delegate to my product, so that someone can work on it with me or while I'm away.

**Functional requirements and business rules**
1. **Add a delegate** (owner only)
   - Fields: Person, Permissions (**Edit**, **Submit**; at least one), Effective from (default today), Expires on (default today + 90 days). ⚠ PO Q11
2. **Rules**
   - Can't add the owner, an existing active or scheduled delegate, or the product's registry reviewer.
   - Delegates can't add other delegates.
3. **Delegates table**
   - Columns: Delegate (name and team), Permissions, Effective, Expires, Status (Scheduled, Active, Expired, Revoked), Action (Revoke).
4. **Control boundary note**
   - *"Delegates can edit the draft and, if allowed, submit packages. They get no review, certification or access-approval rights."*

**Frontend tasks**
- Team tab, add-delegate form, delegates table.

**Backend tasks**
- Delegate records with permissions and dates; validation of rules.

**QA tasks**
- Add with each permission; verify rules and the activity log.

**Definition of Done (DoD)**
- ☐ Owner can add delegates within the rules.
- ☐ QA passes and PO accepts.

### [US-38] - Revoke Delegate and Automatic Expiry: NEW

**Epic Link:** Product Team and Ownership. **Links:** relates to US-37.

**User story description**
As a product owner, I want delegate access to end when I revoke it or when it expires, so that access never lasts longer than needed.

**Functional requirements and business rules**
1. **Revoke**
   - **Revoke** on an Active or Scheduled delegate, with confirmation *"[Name] loses access to this product straight away."*
2. **Expiry**
   - On the expiry date the status becomes Expired and access ends automatically. A Scheduled delegate becomes Active on the effective date.
3. Revoked and Expired entries stay in the table for audit.
4. Both are logged in the activity log.

**Frontend tasks**
- Revoke button and confirmation; status chips.

**Backend tasks**
- Revoke endpoint; daily job for Scheduled → Active → Expired.

**QA tasks**
- Revoke; verify immediate loss of access.
- Verify activation and expiry on the dates.

**Definition of Done (DoD)**
- ☐ Revoke and expiry end access; history is kept.
- ☐ QA passes and PO accepts.

### [US-39] - Hand Over Ownership: NEW

**Epic Link:** Product Team and Ownership.

**User story description**
As a product owner, I want to hand my product to another eligible owner, so that it always has an accountable owner.

**Functional requirements and business rules**
1. **Request**
   - **Hand over ownership** (owner only) opens a pop-up: New accountable owner (eligible people only) and **Send handover request**.
   - Text: *"The new owner must be eligible and must accept. Until then you stay the accountable owner."*
2. **Waiting**
   - Team tab shows *"Handover to [name] is waiting for their acceptance."*
3. **Accept**
   - The new owner sees the request and accepts it. Ownership changes then. The previous owner loses owner rights.
4. **Expiry**
   - If not accepted within 14 days, the request expires. ⚠ PO Q12
5. **Leaver** ⚠ PO Q4: what happens when the owner leaves the bank is to be confirmed.

**Frontend tasks**
- Handover pop-up, waiting message, accept action for the new owner.

**Backend tasks**
- Handover request, accept, expiry job.

**QA tasks**
- Send, accept, and let one expire; verify the owner each time.

**Definition of Done (DoD)**
- ☐ Ownership changes only on acceptance.
- ☐ QA passes and PO accepts.

### [US-40] - Product Roles and Access Rules: NEW

**Epic Link:** Product Team and Ownership. **Links:** relates to US-12 (Marketplace Access and Governance Role Assignment).

**User story description**
As the Marketplace, I want to enforce who can see and do what on a product, so that the registry is safe and reviews are independent.

**Functional requirements and business rules**
1. **Roles**
   - **Owner:** everything on the product, including Team.
   - **Delegate:** Edit and/or Submit as granted; no Team changes.
   - **Registry reviewer:** member of the registry reviewer group (separate from governance reviewers; one person can be in both). Sees Registry Review.
   - **Requester of the source request:** read-only view of the product, with a link on their request. ⚠ PO Q10
   - **Anyone else:** read-only (banner).
2. **Conflict rules**
   - Nobody can review a product they own or are a delegate on.
   - A product's reviewer can't be added as its delegate.
3. Enforced in the API, not only the UI.

**Frontend tasks**
- Show or hide actions and banners by role.

**Backend tasks**
- Permission checks on every registry endpoint; registry reviewer group set-up.

**QA tasks**
- Test each action as each role; verify the conflict rules.

**Definition of Done (DoD)**
- ☐ Every role can do only its allowed actions.
- ☐ QA passes and PO accepts.

---

## 4. [EP-6] Registry Review: NEW

**Epic Name:** Registry Review

**Epic description**
Give independent registry reviewers a queue of frozen product packages, let them record findings, and accept, reject or ask for clarification. Acceptance makes the product discoverable but not consumable.

**Business value**
Every registered product is checked against the standard by someone independent, with reasons recorded, before anyone can find it.

**Epic and User Story Context**

| Epic | User Story | Area | Primary Outcome |
|---|---|---|---|
| Registry Review | Registry Review Queue *(US-41)* | Queue | Reviewers see packages waiting and in progress. |
| Registry Review | Start and Unassign Review *(US-42)* | Review detail | A reviewer takes or releases a package. |
| Registry Review | View Frozen Package *(US-43)* | Review detail | The reviewer sees exactly what was submitted. |
| Registry Review | Record Review Findings *(US-44)* | Findings tab | The reviewer records Pass, Gap or Clarify with reasons. |
| Registry Review | Accept Package *(US-45)* | Review detail | The product becomes Accepted and discoverable. |
| Registry Review | Reject Package *(US-46)* | Review detail | The owner gets the gaps to fix. |
| Registry Review | Request Clarification on Package *(US-47)* | Review detail | The owner gets questions to answer. |
| Registry Review | Package Revision History *(US-48)* | Review detail | Earlier packages and findings stay visible. |

**Epic scope**
- Registry Review page and review detail (Artifacts, Bindings, Validation, Findings, Candidate provenance).
- Findings and the three outcomes.
- Out of scope: certification, publication, consumer access, catalogue view (US-51).

**Epic 6 — Definition of Done**
- ☐ Reviewers can take, review and decide on packages.
- ☐ Outcome rules are enforced by findings.
- ☐ Accepted sets Discovery to Eligible (non-consumption).
- ☐ QA passes and PO accepts.

### [US-41] - Registry Review Queue: NEW

**Epic Link:** Registry Review.

**User story description**
As a registry reviewer, I want to see all submitted product packages, so that I can pick up the next one to review.

**Functional requirements and business rules**
1. **Navigation**
   - **Product Registry → Registry Review**, for registry reviewers only.
   - Line: *"Review frozen product packages. You can't review a product you own or help manage as a delegate."*
2. **Tiles** (counts and quick filters)
   - **Waiting for a reviewer** (Submitted), **Being reviewed** (In Review), **Waiting on the owner** (Needs Clarification). "Show all" resets.
3. **Table** ("Submitted packages")
   - Columns: Product (name, "PRD-#### · domain"), Owner, Package (Rn), Submitted, Reviewer (or "Unassigned"), Status, Action (**Review**).
   - Order: Submitted, In Review, Needs Clarification, then decided; oldest first.
   - **Age (SLA)** column like the governance queue: amber over 5 days, red over 10. ⚠ PO Q18
4. Drafts never appear.

**Frontend tasks**
- Page, tiles, table, filters.

**Backend tasks**
- Queue API with counts and age.

**QA tasks**
- Verify tiles, filters, order and age; non-reviewers can't open the page.

**Definition of Done (DoD)**
- ☐ Queue shows the right packages in the right order.
- ☐ QA passes and PO accepts.

### [US-42] - Start and Unassign Review: NEW

**Epic Link:** Registry Review.

**User story description**
As a registry reviewer, I want to take a package for review, or give it back, so that each package has one clear reviewer.

**Functional requirements and business rules**
1. **Start review**
   - On a Submitted package: banner *"Unassigned. Start the review to take it; the status moves to In Review."* and **Start review**.
   - Sets me as reviewer and status to **In Review**.
2. **Unassign**
   - **Unassign me** while In Review and before any finding is added. Status goes back to Submitted. ⚠ PO Q19
3. **Others**
   - Other reviewers see *"Assigned to [name]. You can view it, but only they can act on it."*
4. **Conflict**
   - Owner or delegate: *"You can't review this product. You are its owner/delegate, so another registry reviewer must take it."* No actions shown.

**Frontend tasks**
- Start review and Unassign buttons; banners.

**Backend tasks**
- Assign and unassign endpoints with conflict checks.

**QA tasks**
- Start, unassign, and try as owner or delegate.

**Definition of Done (DoD)**
- ☐ One reviewer per package; conflicts blocked.
- ☐ QA passes and PO accepts.

### [US-43] - View Frozen Package: NEW

**Epic Link:** Registry Review.

**User story description**
As a registry reviewer, I want to see exactly what the owner submitted, so that my review is based on a fixed package.

**Functional requirements and business rules**
1. **Header**
   - Product name, status, PRD-####, "Package Rn · frozen", owner.
2. **Frozen package snapshot**
   - Package (Rn, and earlier ones kept), Frozen at and by, Package checksum.
3. **Tabs**
   - **Artifacts:** files with standard, version, SHA-256, scan, View.
   - **Bindings:** ports and contracts as frozen.
   - **Validation:** result frozen with Rn.
   - **Findings:** see US-44.
   - **Candidate provenance:** source request (link), decision Approved, approved by and on, accountable owner, product created, decision rationale.
4. Everything is read-only, even if the owner has changed the draft since.

**Frontend tasks**
- Review detail page with snapshot and tabs.

**Backend tasks**
- API returning the frozen package (not the live draft).

**QA tasks**
- Change the draft after submit; verify the review page still shows the frozen package.

**Definition of Done (DoD)**
- ☐ Reviewer always sees the frozen content.
- ☐ QA passes and PO accepts.

### [US-44] - Record Review Findings: NEW

**Epic Link:** Registry Review.

**User story description**
As the assigned registry reviewer, I want to record findings with reasons, so that my decision is explained.

**Functional requirements and business rules**
1. **Add a finding** (assigned reviewer, In Review only)
   - Area: ODPS descriptor, ODCS contract, Port bindings, Validation, Candidate provenance.
   - Outcome: **Pass** (meets the standard), **Gap** (must be fixed; supports Reject), **Clarify** (owner must explain or change).
   - Rationale (mandatory): *"Why this outcome? The owner sees it."*
2. **Display**
   - List of findings with area, outcome, rationale, reviewer and date. Tab shows the count.
3. **Guidance banner**
   - *"Accept needs at least one finding and no Gap or Clarify. Request clarification sends the Clarify findings to the owner. Reject needs at least one Gap."*

**Frontend tasks**
- Findings form and list.

**Backend tasks**
- Store findings against the package revision.

**QA tasks**
- Add each outcome; verify the mandatory rationale.

**Definition of Done (DoD)**
- ☐ Findings are stored and shown to the owner.
- ☐ QA passes and PO accepts.

### [US-45] - Accept Package: NEW

**Epic Link:** Registry Review.

**User story description**
As the assigned registry reviewer, I want to accept a package that meets the standard, so that the product can be found in the Marketplace.

**Functional requirements and business rules**
1. **When enabled**
   - At least one finding, and no Gap or Clarify findings.
2. **Confirmation**
   - *"The product becomes Accepted and Discovery becomes Eligible (non-consumption). Certification and consumer access stay separate."*
3. **After accept**
   - Product and package status **Accepted**. Discovery **Eligible (non-consumption)**.
   - Owner banner: *"Package Rn accepted. People can find this product, but nobody can consume it until certification and access approval, which are separate processes."*
4. **Changes after Accepted**
   - The owner can still edit the draft and submit R(n+1). The product stays Accepted on Rn until R(n+1) is accepted. ⚠ PO Q9
5. Who can find it and which catalogue fields are shown: ⚠ PO Q14 (US-51).

**Frontend tasks**
- Accept button, confirmation, banners.

**Backend tasks**
- Accept endpoint; set Discovery flag.

**QA tasks**
- Verify the button is enabled only under the rule; verify status and Discovery.

**Definition of Done (DoD)**
- ☐ Accept works under the rule and sets Discovery.
- ☐ QA passes and PO accepts.

### [US-46] - Reject Package: NEW

**Epic Link:** Registry Review. **Links:** relates to US-35.

**User story description**
As the assigned registry reviewer, I want to reject a package that has gaps, so that the owner knows what to fix.

**Functional requirements and business rules**
1. **When enabled**
   - At least one Gap finding.
2. **Confirmation**
   - *"The Gap findings are sent to the owner as the reason. The owner can fix the draft and submit a new revision."*
3. **After reject**
   - Status **Rejected**. The owner's resubmission goes to the queue as Submitted (US-35).

**Frontend tasks**
- Reject button and confirmation.

**Backend tasks**
- Reject endpoint.

**QA tasks**
- Verify the rule, status and owner banner.

**Definition of Done (DoD)**
- ☐ Reject works and the owner sees the gaps.
- ☐ QA passes and PO accepts.

### [US-47] - Request Clarification on Package: NEW

**Epic Link:** Registry Review. **Links:** relates to US-35.

**User story description**
As the assigned registry reviewer, I want to ask the owner to explain or change something, so that I can finish the review.

**Functional requirements and business rules**
1. **When enabled**
   - At least one Clarify finding.
2. **Confirmation**
   - *"N Clarify findings go to [owner]. They update the draft and submit R(n+1). Rn stays unchanged."*
3. **After sending**
   - Status **Needs Clarification**. Banner: *"Waiting for the owner to submit R(n+1)."*
   - The owner's R(n+1) comes back to me as In Review (US-35).

**Frontend tasks**
- Request clarification button, confirmation, banner.

**Backend tasks**
- Clarification endpoint.

**QA tasks**
- Verify the rule, status and return to the same reviewer.

**Definition of Done (DoD)**
- ☐ Clarification round trip works.
- ☐ QA passes and PO accepts.

### [US-48] - Package Revision History: NEW

**Epic Link:** Registry Review.

**User story description**
As a registry reviewer or owner, I want to see earlier packages and their findings, so that I understand what changed over time.

**Functional requirements and business rules**
1. **Findings tab**
   - Section "Earlier revisions (unchanged)": each earlier Rn with status, date and its findings.
2. **Submissions tab (owner)**
   - One card per package, newest first.
3. Earlier packages and findings can never change.
4. Side-by-side comparison is a later story (US-52).

**Frontend tasks**
- Earlier revisions section and Submissions cards.

**Backend tasks**
- API for all revisions with findings.

**QA tasks**
- Create R1, R2, R3 through clarify and reject; verify each is shown unchanged.

**Definition of Done (DoD)**
- ☐ All earlier packages and findings are visible and read-only.
- ☐ QA passes and PO accepts.

---

## 5. Backlog stories (later sprints)

Create these with a one-line description now. Write the full description during refinement.

| Story | Epic | One-line description |
|---|---|---|
| [US-49] - Registry Notifications | EP-3 | In-app notifications: product created, package submitted (reviewers), clarification requested, rejected, accepted, handover request, handoff Failed. |
| [US-50] - Update Existing Product for Reuse-Enhance | EP-4 | ⚠ PO Q13. When a request is Reuse-Enhance Existing, the existing product's owner is told and updates it on My Products as a new revision. |
| [US-51] - Catalogue Discovery View | EP-6 | ⚠ PO Q14. Accepted products appear in a searchable catalogue (non-consumption). |
| [US-52] - Compare Package Revisions | EP-6 | Side-by-side comparison of Rn and R(n+1). |
| [US-53] - Submit Package from CI Pipeline | EP-4 | Submit files and freeze a package from a CI pipeline instead of manual upload. |
| [US-54] - Retire Product | EP-4 | ⚠ PO Q5. Retire a product instead of deleting it. |

---

## 6. Checklist when you're done

- ☐ EP-4, EP-5 and EP-6 created.
- ☐ US-27 to US-48 created under their epics, with the links shown.
- ☐ US-49 to US-54 created in the backlog.
- ☐ `end-to-end-process.png` attached to EP-4.
- ☐ PO questions sent; stories marked ⚠ PO updated after the answers.
