# Sprint 2: complete epic and story updates

**For:** Varlock (BA/PO), ENT-19989 Data and Analytics Marketplace
**Date:** 7 December 2026
**Matches:** the signed-off prototype `marketplace-candidate-requests.html` (latest version, 95/95 tests passing), `status-lifecycle.png`, `request-history-timeline.png` and the developer diagrams in `ui-prototype/dev-diagrams/`.

**This is the only file you need for Sprint 2 in Jira.** It replaces `sprint2-new-user-stories.md` and sections B and C of `sprint2-jira-update-guide.md`. Sprint 3 (EP-3, US-18, backlog US-19 to US-26) is still in the guide.

**Action words**
- **NEW**: create the story in Jira.
- **UPDATE**: replace the description with the text given.
- **RENAME**: change only the title. The Jira key stays the same.
- **NO CHANGE + COMMENT / CLOSE / MOVE**: housekeeping only.

---

## 1. Contents

### 1.1 Epics

| # | Jira key | Epic | Action | Section |
|---|---|---|---|---|
| 1 | E19989-266 | [EP-1] Candidate Request Management | UPDATE (scope + DoD) | 2.1 |
| 2 | E19989-271 | [EP 2] - Governance Submitted Requests Landing Page → **[EP-2] Central Governance Hub** | RENAME + UPDATE | 2.2 |

### 1.2 Existing stories to UPDATE (Sprint 2)

| # | Jira key | Story | Epic | Action | Section |
|---|---|---|---|---|---|
| 3 | E19989-293 | [US-06] Marketplace Access… → **[US-12] - Marketplace Access Enablement and Governance Role Assignment** | EP-1 | RENAME + UPDATE | 4.1 |
| 4 | E19989-268 | [US-02] - Save and Manage Drafts | EP-1 | UPDATE | 4.2 |
| 5 | E19989-272 | [US-06] - View Governance Queue | EP-2 | UPDATE | 4.3 |
| 6 | E19989-273 | [US-07] - Request Detail Overview | EP-2 | UPDATE | 4.4 |
| 7 | E19989-312 | [US-08] - Reviewer Assignment → **[US-08] - Reviewer Self-Assignment** | EP-2 | RENAME + UPDATE | 4.5 |
| 8 | E19989-313 | [US-09] - Clarification Workflow | EP-2 | UPDATE | 4.6 |
| 9 | E19989-314 | [US-10] - Progress Timeline → **[US-10] - Request History** | EP-2 | RENAME + UPDATE | 4.7 |
| 10 | E19989-315 | [US-11] - Decision and Terminal States | EP-2 | UPDATE | 4.8 |

### 1.3 NEW stories (Sprint 2, all under EP-1)

| # | Story | Links | Section |
|---|---|---|---|
| 11 | **[US-15] - Align Request Status Lifecycle and Resubmission Rules** *(start first)* | relates to US-01, US-04 | 5.1 |
| 12 | **[US-16] - Update Candidate Request Form to Signed-off Design** | relates to US-01 | 5.2 |
| 13 | **[US-17] - Update Candidate Request Queue and Request Details** | relates to US-04 | 5.3 |
| 14 | **[US-13] - Withdraw Candidate Request** | relates to US-04, US-15 | 5.4 |
| 15 | **[US-14] - Respond to Clarification Request** | relates to US-04, US-09 | 5.5 |

### 1.4 Housekeeping (no new text)

| # | Jira key | Story | Action | Section |
|---|---|---|---|---|
| 16 | E19989-267 | [US-01] - Create and Submit Candidate Request | NO CHANGE + COMMENT, close as Done | 3 |
| 17 | E19989-270 | [US-04] - View and Edit Candidate Requests | NO CHANGE + COMMENT, close as Done | 3 |
| 18 | E19989-269 | [US-03] - Submit Candidate Request | CLOSE as duplicate of US-01 | 3 |
| 19 | E19989-292 | [US-05] - Update maturity score… | MOVE out of EP-1 | 3 |

### 1.5 What was added in this version (gaps closed against the UI)
- **US-02:** Delete draft (button on the draft form, pop-up, message), draft banner, save message, list row text. *Delete draft was missing in the prototype; it is now added there too.*
- **US-06:** tile counts ignore filters; a tile sets the filter; Reset clears it; empty-table text.
- **US-07:** governance banners and empty values.
- **US-08:** button position and messages.
- **US-09:** question box (placeholder, Remove, one per answer), Ask for clarification card text, "Send clarification request" label, "Ready to send" summary, "Round N · [reviewer] asked [date]", Needs Clarification banner for both views.
- **US-10:** full table of every history entry, actor and note.
- **US-11:** option-card layout, Existing product appears only for Reuse-Enhance, card texts, Decision card on both portals, Approved banner.
- **US-13:** pop-up title and buttons, message, closed-after-withdraw banner. *The prototype's closed banner now has this second wording.*
- **US-14:** answer card details, error and confirmation messages, history entries.
- **US-16:** Business domain is free text; full field table; header text; validation messages; editing banner.
- **US-17:** header and Quick guide, sort order, Action labels, empty values, status banners, buttons per status.
- **Messages reference** (section 6): every banner, pop-up and message in one table.
- Pagination is not mentioned anywhere.

---

## 2. Epics

### 2.1 [EP-1] Candidate Request Management (E19989-266): UPDATE

Keep **Epic description** and **Business value** as they are. Make these changes:

**Epic scope: add these lines at the end**
- Save, continue and manage draft requests.
- Withdraw a submitted request.
- Respond to Governance clarification questions and resubmit.
- One shared request status lifecycle with the Central Governance Hub (EP-2): Draft, Submitted, In Review, Needs Clarification, Approved, Reuse-Enhance Existing, Declined, Withdrawn, Closed - No Response.
- View Governance decisions, rationale and request history on the request details page.

**Epic 1 — Definition of Done: change one line**
- Replace: *New Request opens the form headed "Bring your idea to the table".*
- With: **New Request opens the form headed "Start with the business outcome".**

**Epic 1 — Definition of Done: add these lines**
- ☐ Requesters can save a draft, continue it later and delete it; drafts are visible only to their owner.
- ☐ Requesters can withdraw an undecided request and resubmit it within the configured period.
- ☐ Requesters can answer clarification questions and resubmit as a new version.
- ☐ Request statuses match the Central Governance Hub exactly.

**Attachments:** add `status-lifecycle.png` and the prototype HTML.

### 2.2 [EP-2] Central Governance Hub (E19989-271): RENAME + UPDATE

- **Rename** from "[EP 2] - Governance Submitted Requests Landing Page" to **"[EP-2] Central Governance Hub"**. It matches the Epic Name and the EP-1 naming style, and the epic covers much more than the landing page.
- Keep **Epic description** and **Business value**.
- **Epic and User Story Context table:** update these rows.

| Epic | User Story | Area | Primary Outcome |
|---|---|---|---|
| Central Governance | View Governance Queue *(US-06)* | Landing Page | Governance can view and filter submitted requests and see their age. |
| Central Governance | Request Detail Overview *(US-07)* | Detail Page | Governance can review the submitted request and qualification answers. |
| Central Governance | Reviewer Self-Assignment *(US-08)* | Detail Page | A reviewer can assign a request to themselves or unassign themselves. |
| Central Governance | Clarification Workflow *(US-09)* | Detail Page | Governance can ask questions, track responses and manage deadlines. |
| Central Governance | Request History *(US-10)* | Detail Page | Everyone can see all status changes, dates and actors. |
| Central Governance | Decision and Terminal States *(US-11)* | Detail Page | Governance can record Approved, Reuse-Enhance Existing or Declined, and view final requests read-only. |

- **Add an Epic scope** (in your EP-1 style):
  - Governance Portal navigation and Candidate Assessment Portal landing page.
  - Submitted Requests table with status and priority filters, summary tiles and age (SLA).
  - Request detail, reviewer self-assignment, clarification, decision and request history.
  - Shared status lifecycle with EP-1 (see US-15).
- **Add Epic 2 — Definition of Done:**
  - ☐ Governance reviewers can see every non-draft request.
  - ☐ Reviewers can assign and unassign themselves.
  - ☐ Reviewers can ask clarification questions on any of the six answers or a general question.
  - ☐ Reviewers can record Approved, Reuse-Enhance Existing or Declined with a mandatory rationale.
  - ☐ Statuses match EP-1 exactly.
  - ☐ QA passes and PO accepts.
- **Attachments:** replace `stateflow.png` with `status-lifecycle.png`. The old diagram shows statuses and arrows that are no longer used.

---

## 3. Housekeeping

**US-01 and US-04: no change + comment.** Don't edit these stories. Check them against their **current** DoD and move them to Done. Then add this comment to each:

> Design updated after UI sign-off on 2026-12-06. Changes to this story are tracked in US-15, US-16 and US-17 (US-01) / US-15 and US-17 (US-04). This story is accepted against its original acceptance criteria.

Then add the "relates to" links listed in section 1.3 and 1.4.

**US-05 and US-03: move / close.**

- **US-05** (E19989-292): change its Epic Link away from Candidate Request Management to the epic it belongs to, or close it as "Won't do in this epic". Add the comment: *Removed from EP-1 on 2026-12-06: serves a different purpose.*
- **US-03** (E19989-269): close it as **Duplicate**, and link it "duplicates" US-01. Add the comment: *Submitting is covered by US-01. Submitting a saved draft is covered by US-02.*

---

## 4. Updated stories

### 4.1 [US-12] - Marketplace Access Enablement and Governance Role Assignment (E19989-293): RENAME + UPDATE

**User story description**
As a Marketplace administrator, I want requesters and governance reviewers to get access based on their security group, so that each person sees only the pages and actions their role allows.

**Functional requirements and business rules**
1. **Roles**
   - Requester: any authorized Marketplace user. Sees Candidate Requests.
   - Governance reviewer: member of the governance security group. Sees Candidate Requests and Governance Portal.
2. **Identity**
   - The requester and reviewer names shown in the application come from the authenticated user (SSO). No placeholder names such as "Legacy sample".
3. **Navigation**
   - The left navigation shows Governance Portal only to governance reviewers.
   - Opening a Governance Portal page without the role shows an access denied message.
4. **Server-side checks**
   - Every governance action (assign, unassign, ask clarification, decide) checks the role on the backend.

**Frontend tasks**
- Show or hide the Governance Portal navigation item by role.
- Display the authenticated user's name left navigation.
- Add an access denied page.

**Backend tasks**
- Map the governance security group to the governance reviewer role.
- Expose the current user's identity and role to the frontend.
- Enforce the role on all governance endpoints.

**QA tasks**
- Verify a requester can't see or open the Governance Portal.
- Verify a governance reviewer sees both portals.
- Verify governance endpoints reject non-governance users.
- Verify names come from the signed-in identity.

**Definition of Done (DoD)**
- ☐ Navigation and pages follow the user's name.
- ☐ Governance actions are blocked on the backend for non-governance users.
- ☐ User names come from SSO.
- ☐ QA passes and PO accepts.

---

### 4.2 [US-02] - Save and Manage Drafts (E19989-268): UPDATE

**User story description**
As an authorized Marketplace requester, I want to save an incomplete request as a draft and continue later, so that I don't lose my work.

**Functional requirements and business rules**
1. **Save draft**
   - The intake form has a **Save draft** button. Saving is manual (no autosave).
   - Mandatory fields are not validated when saving a draft. Validation happens only on submit.
2. **Draft ID**
   - A draft gets its own ID, **DRF-####**, on first save. It gets a REQ-#### number only when submitted.
3. **Visibility**
   - Drafts appear in My requests with a **Draft** chip and a "Continue" action.
   - Drafts are visible only to their owner. Governance and other users never see them.
4. **Expiry**
   - A draft expires 14 days (configurable) after it was last saved, and is deleted.
   - The draft shows "Saved [date] · expires [date]".
5. **Submitting a draft**
   - Submitting runs the full US-01 validation, issues a REQ-#### number and sets the status to Submitted.
   - Draft saves never appear in Request history. History starts at "Submitted (V1)".
6. **Delete**
   - A saved draft's form shows **Delete draft** (left of Cancel).
   - Confirmation pop-up: *"Delete DRF-####? The draft is removed permanently. This can't be undone."* Buttons: Cancel / **Delete draft**.
   - After deleting: message *"DRF-#### deleted."* and the user returns to Candidate requests.
7. **Screen text**
   - Banner at the top of a saved draft's form: *"DRF-#### is a draft. Only you can see it. It expires on [date] unless you save or submit it. Required fields are checked only when you submit."*
   - Message after Save draft: *"Draft DRF-#### saved. It stays private to you until [date]."*
   - List row: name (or *"Untitled draft"*), second line *"DRF-#### · Saved [date] · expires [date]"*, Requester / reviewer shows *"Only you can see this"*, Priority *"Not set"* if empty, Submitted *"Not yet"*, Status chip **Draft**, Action **Continue** (opens the form).
   - Drafts are listed first in the owner's list.

**Frontend tasks**
- Add the Save draft button, Draft chip, Continue action, Delete draft button with confirmation, banner, messages and the expiry text.

**Backend tasks**
- Draft storage with the DRF-#### ID and owner-only access.
- Expiry job (configurable period).
- Convert a draft to a submitted request on submit.

**QA tasks**
- Save with missing mandatory fields; reopen and continue.
- Verify other users and governance can't see drafts.
- Verify expiry and that drafts never show in history.
- Delete a draft: confirm the pop-up, the message, and that it is gone from the list.

**Definition of Done (DoD)**
- ☐ Drafts can be saved, continued, submitted and deleted.
- ☐ Drafts are owner-only and expire as configured.
- ☐ QA passes and PO accepts.

---

### 4.3 [US-06] - View Governance Queue (E19989-272): UPDATE

**Description**
As an authorized governance reviewer, I want to view and filter submitted candidate requests, so that I can identify the requests requiring review.

**Functional requirements**
- The left navigation shall include Governance Portal (governance reviewers only, see US-12).
- The landing page shall show the **Candidate Assessment Portal** heading with the line *"Review submitted candidate requests and take decision."*
- Four summary tiles shall show counts and act as quick filters:
  - **Waiting for reviewer assignment** (Submitted)
  - **Being reviewed** (In Review)
  - **Waiting on requester** (Needs Clarification)
  - **Assigned to you** (my In Review and Needs Clarification requests)
  - Counts include every request except drafts and **don't change with the filters**.
  - Selecting a tile sets the matching Status filter; **Assigned to you** shows only my In Review and Needs Clarification requests. **Reset** clears it.
- The page shall display a **Submitted Requests** table showing every request except drafts.
- Table columns: **Request / business need** (name, with "Request ID · domain" underneath), **Requester / reviewer** (reviewer name or "Unassigned"), Priority, Submitted, **Age (SLA)**, Status, Action (**Review**).
- **Age (SLA)**: business days since submission (restarts from the resubmission date after a Declined or Reuse-Enhance Existing resubmission), shown as "N days" ("1 day"). Paused during Needs Clarification, with "paused" on a second line. For final statuses, "completed" on a second line. Green up to 5 days, amber over 5, red over 10.
- The Status filter shall include All statuses, then grouped options: **Open** (Submitted, In Review, Needs Clarification), **Decided** (Approved, Reuse-Enhance Existing, Declined), **Closed** (Withdrawn, Closed - No Response).
- The Priority filter shall include All priorities, Low, Medium and High.
- Default order: Submitted first, then In Review, Needs Clarification, Withdrawn, decided and closed; oldest first within each.
- Selecting Reset shall restore all records. Selecting Review shall open the selected request detail page.
- **There is no "Assign to me" on this page.** Assignment happens on the detail page (US-08).

**Acceptance criteria**
- The landing page loads for authorized governance users only.
- Tiles show correct counts and filter the table when selected.
- Status and priority filters work independently and together.
- Reset restores All statuses and All priorities.
- Drafts never appear.
- Age shows days, paused and completed correctly.
- When no records match, the table shows *"No requests match these filters."*
- Review opens the correct request.

---

### 4.4 [US-07] - Request Detail Overview (E19989-273): UPDATE

**Description**
As an authorized governance reviewer, I want to review the submitted request information and six qualification answers, so that I can assess the request.

**Functional requirements**
The detail page shall display:
- Back link **"← Review queue"**, request name, status chip, "Submission Vn", priority, and "Last resubmitted [date]" from V2 onward.
- **Request intake** card: Request ID, Domain, Requester, Assigned reviewer, Proposed accountable owner, Business sponsor, Intended consumers, Existing alternative, Business need and desired outcomes, Existing alternatives and known gaps.
- **Six qualification answers** card with each answer (Yes / No / Partial / Unknown) and its additional details.
- **Reviewer assignment** card: reviewer name or Unassigned, Age (business days) and Submitted date.
- **Request history** card (US-10).
- **Decision** card when decided (US-11).
- The reviewer always sees the **latest submitted version** only.
- Status banners at the top of the page (exact text in the Messages reference at the end of this file):
  - Submitted and unassigned: *"Unassigned. Assign it to yourself to start the review; the status moves to In Review."*
  - Assigned to another reviewer (not decided or closed): *"Assigned to [name]. You can view it, but only the assigned reviewer can act on it."*
  - Needs Clarification: see US-09. Withdrawn, Approved, Closed - No Response: same banners as the requester sees (US-17), worded for a non-owner.
- Empty values: Assigned reviewer *"Unassigned"*, owner and sponsor *"Not provided"*, Existing alternative *"None linked"*.
- Decided, Withdrawn and Closed requests shall display this information read-only.

**Acceptance criteria**
- The correct request detail loads.
- Request ID and Domain are the first fields in Request intake.
- All six qualification answers are shown in approved order.
- Only the assigned reviewer sees action controls.
- The right banner shows for each status and role.
- Decided and Closed records do not allow edits.
- Back navigation returns to the Submitted Requests page.

---

### 4.5 [US-08] - Reviewer Self-Assignment (E19989-312): RENAME + UPDATE

**Description**
As an authorized governance reviewer, I want to assign a submitted request to myself, or unassign myself, so that ownership is clear throughout the workflow.

**Functional requirements**
- Reviewers can **only assign themselves**. Assigning another reviewer comes later (US-25, Sprint 3).
- The detail page of a Submitted, unassigned request shows **Assign to me**. Selecting it sets me as reviewer and changes the status to **In Review**.
- The assigned reviewer sees **Unassign me** while the request is **In Review**. Selecting it clears the reviewer and changes the status back to **Submitted**.
- Unassigning is not available in Needs Clarification, decided or closed states.
- Decided, Withdrawn and Closed requests display the reviewer read-only.
- Each assign and unassign is recorded in Request history ("Assigned to [name]", "[name] unassigned").
- The button sits at the top right of the detail page, next to the title.
- Messages: after Assign to me *"REQ-#### assigned to you and moved to In Review."*; after Unassign me *"REQ-#### is back in the unassigned queue."*

**Acceptance criteria**
- Assign to me moves Submitted to In Review with me as reviewer.
- Unassign me moves In Review back to Submitted.
- Other reviewers can't assign or act on a request assigned to someone else.
- Assign to me is not shown on the landing page.
- Decided and Closed reviewer fields are read-only.

---

### 4.6 [US-09] - Clarification Workflow (E19989-313): UPDATE

**Description**
As an authorized governance reviewer, I want to ask clarification questions and view requester responses, so that missing information can be resolved before a decision.

**Functional requirements**
- Only the assigned reviewer can ask, and only while the request is **In Review**.
- **Question per answer**
  - Under each of the six qualification answers there is a link **"+ Ask a question about this answer"**.
  - Selecting it hides the link and opens a question box under that answer, with the placeholder *"Your question to the requester about answer N"* and a **Remove** link. Only one box per answer.
  - **Remove** clears the text, closes the box and shows the link again. Nothing is sent for that answer.
- **Ask for clarification card** (right column, top, above Reviewer assignment)
  - Heading **Ask for clarification** and the help text *"Use + Ask a question about this answer under any of the six answers, or ask a general question here. All questions go together in one request."*
  - **General question (optional)** box with the placeholder *"Anything not tied to one answer"*.
  - Summary line: *"No questions yet."*, or *"Ready to send: Answer 1, Answer 4, General"* listing every box that has text. Empty boxes are not counted.
  - One button. With no questions it reads **"Send clarification request"** and is disabled. With questions it reads **"Send 1 question"**, **"Send 2 questions"**…
  - Footer text: *"The requester gets 14 days to reply. The SLA clock pauses meanwhile."* (uses the configured period).
  - The card shows only to the assigned reviewer while the request is In Review.
- After sending: message *"Clarification sent. REQ-#### is now Needs Clarification."* History entry: *"Needs Clarification · N questions, reply by [date]"*.
- All questions are sent together as **one round**. Multiple rounds are supported.
- Sent questions are shown under the related qualification answer (or under **General clarification**), on **both portals**, read-only:
  - First line: *"Round N · [reviewer] asked [date]"*. Round numbers start at 1 and go up by one each time questions are sent.
  - The question in bold.
  - The requester's answer with *"Answered [date and time]"*, or *"Waiting for the requester"* if not answered yet.
- **Needs Clarification banner** at the top of the detail page:
  - Reviewer / non-owner: *"**Waiting on the requester.** Reply by [date] ([n] days left) or the request closes as Closed - No Response. The SLA clock is paused."*
  - Requester (owner): *"**The reviewer needs your answers.** Reply by [date] ([n] days left) or the request closes as Closed - No Response. You'll get a reminder 3 days before."*
  - The reminder sentence depends on US-18 (Sprint 3). Hide it until US-18 is live.
- Clarification lifecycle:
  - Reviewer sends questions: status becomes **Needs Clarification**; the reply-by date is set (default 14 days, configurable); the SLA clock pauses.
  - Requester responds and resubmits (US-14): status becomes **In Review** (there is no "Updated" status).
  - No reply by the reply-by date: status becomes **Closed - No Response**.
  - An in-app reminder is sent 3 days before expiry (US-18).
- The decision card is hidden while waiting on the requester.

**Acceptance criteria**
- Questions can be asked on any answer and as a general question, in one round.
- Remove closes a question box and its text is not sent.
- The button reads "Send clarification request" (disabled) with no questions, and the summary lists the questions ready to send.
- Each sent question shows "Round N · [reviewer] asked [date]" on both portals.
- The Needs Clarification banner shows the reply-by date and days left, worded for the requester or the reviewer.
- Send is disabled until a question is written and shows the number of questions.
- Questions and answers are visible together, with pending ones clearly identified.
- The requester's reply moves the request to In Review.
- A 14-day unanswered clarification closes the request as Closed - No Response.
- Closed clarification details remain read-only.

---

### 4.7 [US-10] - Request History (E19989-314): RENAME + UPDATE

**Description**
As an authorized governance reviewer or requester, I want to view the request history, so that I can understand the review progress and accountability.

**Functional requirements**
- A **Request history** card is shown on the request detail page in **both** portals.
- Events are listed **newest first**.
- Each event shall show the status or action, date/time, actor (or System), and a short note where relevant (for example "Assigned to Michael Wong", "2 questions, reply by 2026-12-15", "DP-104").
- **Every possible entry** (attach `request-history-timeline.png` as the visual reference):

| Group | Entry (label) | Written when | Actor | Note |
|---|---|---|---|---|
| Submission | Submitted (V1) | Requester submits a new request or a draft | Requester | "Draft DRF-#### became REQ-####" (only if it was a draft) |
| Assignment | In Review | Reviewer selects Assign to me | Reviewer | "Assigned to [reviewer]" |
| Assignment | Submitted | Assigned reviewer selects Unassign me | Reviewer | "[reviewer] unassigned" |
| Clarification | Needs Clarification | Reviewer sends clarification questions | Reviewer | "N questions, reply by [date]" |
| Clarification | Reminder sent *(event, Sprint 3 with US-18)* | 3 days before the reply-by date | System | "Closes in 3 days" |
| Clarification | Clarification answered *(event)* | Requester sends answers | Requester | "N answers" |
| Clarification | In Review | Same action: the answers resubmit the request | Requester | "Resubmitted as Vn (was Needs Clarification)" |
| Decision | Approved | Reviewer submits the decision | Reviewer | none |
| Decision | Reuse-Enhance Existing | Reviewer submits the decision | Reviewer | Existing product ID, e.g. "DP-104" |
| Decision | Declined | Reviewer submits the decision | Reviewer | none |
| Resubmission | Submitted | Requester edits while Submitted (no reviewer yet) | Requester | "Resubmitted as Vn" |
| Resubmission | In Review | Requester edits while In Review | Requester | "Resubmitted as Vn" |
| Resubmission | In Review | Requester resubmits after Declined or Reuse-Enhance Existing (same reviewer) | Requester | "Resubmitted as Vn (was Declined)" / "(was Reuse-Enhance Existing)" |
| Resubmission | In Review | Requester resubmits a Withdrawn request that had a reviewer | Requester | "Resubmitted as Vn (was Withdrawn)" |
| Resubmission | Submitted | Requester resubmits a Withdrawn request with no reviewer, or any resubmission whose reviewer has left the governance group | Requester | "Resubmitted as Vn (was [previous status])" |
| Withdraw and close | Withdrawn | Requester withdraws | Requester | "Closes automatically on [date] unless resubmitted" |
| Withdraw and close | Closed - No Response | Reply-by date passes with no answer | System | "No reply within 14 days" |
| Withdraw and close | Closed - No Response | 14 days pass after Withdrawn | System | "Not resubmitted within 14 days" |

- Each entry shows: label (bold), then *"[date time] · [actor] · [note]"*.
- Every status change writes **exactly one** status entry. "Clarification answered" and "Reminder sent" are events that don't change the status.
- Entries are never edited or deleted. "System" is the actor for automatic changes and reminders.
- Outcome events show the outcome as the status (for example "Reuse-Enhance Existing"), not "Decided (…)".
- **"New" and "Updated" are not used.** A clarification reply appears as "Clarification answered" followed by In Review.
- Draft saves never appear.

**Acceptance criteria**
- Events appear newest first with date, actor and note.
- Every entry in the table is written with the right label, actor and note.
- Both portals show the same history.
- No New, Updated, Decided or Draft events appear.
- Closed - No Response appears after the clarification or withdraw period ends.

---

### 4.8 [US-11] - Decision and Terminal States (E19989-315): UPDATE

**Description**
As an authorized governance reviewer, I want to record a governance decision and view terminal requests read-only, so that final outcomes remain controlled and auditable.

**Functional requirements**
- Only the assigned reviewer can decide, and only while the request is **In Review**.
- Available decision outcomes shall include:
  - **Approved** (final, no resubmission)
  - **Reuse-Enhance Existing** (Reuse Existing and Enhance Existing are now one outcome)
  - **Declined** (requester may revise and resubmit)
- **Layout of the Decision card** (shown to the assigned reviewer while In Review, below the six qualification answers):
  - Heading **Decision** and the text *"Choose the outcome and explain it. The requester sees both."*
  - The three outcomes are **three option cards side by side**, each with a radio button and a one-line hint: Approved *"Final. No resubmission."*, Reuse-Enhance Existing *"Point to an existing product."*, Declined *"Requester may revise and resubmit."* The selected card is highlighted.
  - **Existing product** (mandatory) appears **only after Reuse-Enhance Existing is selected**. It is a dropdown with the default *"Select a product"*, listing existing Marketplace products (for example DP-104 Treasury Positions Daily).
  - **Rationale** (mandatory) box with the placeholder *"Why this outcome? Required for every decision."*
  - **Submit decision** button at the bottom right.
  - Footer text: *"To ask questions instead, use the clarification fields above."*
- For Reuse-Enhance Existing, the reviewer must select the **existing product**.
- A decision rationale shall be mandatory for every outcome.
- **Submit decision** shall remain disabled until an outcome is selected, a rationale is provided and, for Reuse-Enhance Existing, a product is selected.
- When decided:
  - Status becomes the **selected outcome** (there is no "Decided" status).
  - Decision, existing product, reviewer, rationale and date/time are persisted.
  - Message: *"Decision recorded: [outcome]. The requester has been notified."*
  - Both portals show a read-only **Decision** card at the top: heading, outcome chip, *"Existing product: [product]"* (Reuse-Enhance Existing only), *"Rationale: [text]"*, *"[reviewer] · [date time]"*.
  - For Declined and Reuse-Enhance Existing the requester's card adds: *"You can edit and resubmit; it goes back to [reviewer] In Review."*
  - Approved banner: *"Approved. This is the final step and the request can no longer be edited or resubmitted."*
- After Declined or Reuse-Enhance Existing, the requester may edit and resubmit. It returns to the **same reviewer, In Review** (US-15), or to Submitted if that reviewer has left the governance group. It can be resubmitted at any time; these statuses never close automatically.
- Approved is final: no edit, resubmit or withdraw.
- Closed - No Response requests remain read-only and show the closed status, the unanswered clarification questions, the closed message and Request history.

**Acceptance criteria**
- All three outcomes are available as side-by-side option cards with their hints.
- Existing product appears only for Reuse-Enhance Existing.
- Rationale is mandatory; product is mandatory for Reuse-Enhance Existing.
- Submit is disabled until required fields are complete.
- The status shows the exact outcome.
- The Decision card shows outcome, product, rationale, reviewer and date.
- Approved and Closed requests are read-only and can't be reassigned or edited.

---

## 5. New stories (all under EP-1)

### 5.1 [US-15] - Align Request Status Lifecycle and Resubmission Rules: NEW

**Epic Link:** Candidate Request Management. **Links:** relates to US-01, US-04. Blocks US-06, US-08, US-11.

**User story description**
As an authorized Marketplace requester and governance reviewer, I want both portals to use one request status lifecycle, so that everyone sees the same status for a request and knows what can happen next.

**Functional requirements and business rules**
1. **Status list (same labels in both portals)**
   Draft, Submitted, In Review, Needs Clarification, Approved, Reuse-Enhance Existing, Declined, Withdrawn, Closed - No Response.
   - "New", "Updated" and "Decided" are not statuses and must not appear anywhere.
2. **Allowed status changes**

   | From | To | Who / what triggers it |
   |---|---|---|
   | Draft | Submitted | Requester submits |
   | Submitted | In Review | Reviewer assigns the request to themselves |
   | In Review | Submitted | Assigned reviewer unassigns themselves |
   | In Review | Needs Clarification | Assigned reviewer sends clarification questions |
   | Needs Clarification | In Review | Requester sends answers and resubmits |
   | Needs Clarification | Closed - No Response | System, when the clarification period (default 14 days) ends |
   | In Review | Approved / Reuse-Enhance Existing / Declined | Assigned reviewer records the decision |
   | Submitted, In Review, Needs Clarification | Withdrawn | Requester withdraws |
   | Withdrawn | In Review (if it had a reviewer) or Submitted | Requester resubmits within the withdraw period (default 14 days) |
   | Withdrawn | Closed - No Response | System, when the withdraw period ends |
   | Declined, Reuse-Enhance Existing | In Review (same reviewer) | Requester edits and resubmits |

   Any other change is rejected by the backend.
3. **Final statuses**
   - Approved: final. No edit, no resubmit, no withdraw.
   - Closed - No Response: final. The requester must create a new request. Withdrawn requests that aren't resubmitted in time also end here.
   - Declined and Reuse-Enhance Existing **never close automatically**. The requester can edit and resubmit them at any time.
4. **Edit eligibility (replaces the table in US-04 §3)**

   | Request ownership | Status | Available action |
   |---|---|---|
   | Own request | Submitted, In Review, Needs Clarification | View / Edit / Withdraw |
   | Own request | Declined, Reuse-Enhance Existing, Withdrawn | View / Edit |
   | Own request | Approved, Closed - No Response | View only |
   | Another user's request | Any | View only |

5. **Resubmission**
   - Keeps the Request ID, increments the version (V2, V3…) and records a history entry showing the new status with the note "Resubmitted as Vn (was [previous status])".
   - The new status follows the table in point 2. A Submitted request with no reviewer stays Submitted.
   - Rejected if the request became Approved or Closed - No Response while the requester was editing.
   - If the previous reviewer is no longer in the governance group, the resubmission goes to **Submitted (unassigned)** instead of In Review.
   - After a resubmission from Declined or Reuse-Enhance Existing, the **SLA age restarts** from the resubmission date.
   - A reviewer can't cancel a clarification request once it is sent (accepted limitation).
6. **Configurable periods (backend)**
   - Clarification reply period: 14 days. Withdraw resubmit period: 14 days. Draft expiry: 14 days.
7. **Existing data**
   - Any Sprint 1 records stored with a status outside this list are migrated (for example "Decided" becomes the actual outcome).

**Frontend tasks**
- Use the shared status list and status chip colours in both portals.
- Show Edit and Withdraw buttons according to the edit eligibility table.
- Show "Resubmit as Vn" on the form when editing a submitted request.

**Backend tasks**
- Define the status enumeration and the allowed transitions.
- Reject invalid transitions with a clear error.
- Implement resubmission routing (same reviewer, In Review / Submitted).
- Add configuration for the three periods.
- Migrate existing records to the new status list.

**QA tasks**
- Test every allowed transition and confirm invalid ones are rejected.
- Verify Approved and Closed - No Response can't be edited.
- Verify resubmission after Declined returns to the same reviewer in In Review.
- Verify both portals show identical status labels.

**Definition of Done (DoD)**
- ☐ One status list used in both portals; no "New", "Updated" or "Decided".
- ☐ Only the allowed transitions are possible, enforced on the backend.
- ☐ Edit eligibility follows the table.
- ☐ Existing records migrated.
- ☐ QA passes and PO accepts.

---

### 5.2 [US-16] - Update Candidate Request Form : NEW

**Epic Link:** Candidate Request Management. **Links:** relates to US-01.

**User story description**
As an authorized Marketplace requester, I want the intake form to match the signed-off design, so that my request has clear request numbers and the same buttons and messages as the prototype.

**Functional requirements and business rules**
1. **Business domain**
   - **No change from US-01 §2:** stays a mandatory **free-form text** box. There is no dropdown and no reference list.
2. **Request number format**
   - Submitted requests: **REQ-####** (for example REQ-0421).
   - Drafts: **DRF-####** until submitted (see US-02).
3. **Form buttons**
   - **Save draft** (see US-02) and **Submit request**. When editing a submitted request the submit button reads **Resubmit as Vn**.
   - **Cancel** discards unsaved changes and returns to the previous page.
4. **Form layout and text (create and edit)**
   - Back link *"← Candidate requests"*, eyebrow **CANDIDATE INTAKE**, heading **"Start with the business outcome"**, line *"No YAML or Product Owner role needed. Submitted requests go to the governance team for review."*
   - Fields, two columns, in this order (\* = mandatory):

   | Field | Type | Default / placeholder | Mandatory |
   |---|---|---|---|
   | Proposed product name | Text | empty | Yes |
   | Proposed accountable owner | Text | empty, label shows "(optional)" | No |
   | Business domain | **Free text** | empty | Yes |
   | Proposed business sponsor | Text | empty, "(optional)" | No |
   | Intended consumers | Text | empty | Yes |
   | Priority | Dropdown: Low / Medium / High | "Select priority" | Yes |
   | Existing alternative | Dropdown of existing products | "No linked alternative", "(optional)" | No |
   | Business need and desired outcomes | Multi-line text | empty | Yes |
   | Existing alternatives and known gaps | Multi-line text | empty | Yes |

   - **Six qualification questions** box with the text *"Choose one response per question and add detail if it helps. Unknown is a valid answer but the reviewer may follow up on it."* Each question: response dropdown (default *"Select a response"*, options Yes / No / Partial / Unknown, mandatory) and **Additional details (optional)** box.
   - Buttons at the bottom right: **Cancel** (back to Candidate requests, nothing saved), **Save draft**, **Submit request**. When editing a submitted request only **Cancel** and **Resubmit as Vn**.
5. **Validation (on submit only)**
   - Missing mandatory fields get a red border and a message under the field: *"[Field label] is required."*; unanswered questions: *"Choose a response."*
   - Banner at the top: *"**N required items are missing.** Fill the highlighted fields to submit, or save as a draft and finish later."* and message *"Fill the highlighted fields to submit."*
6. **Editing a submitted request**
   - Banner: *"**Editing REQ-#### (currently Vn, [status]).** Resubmitting saves Vn+1 and [stays Submitted / goes to In Review]. The ID stays the same and the reviewer sees the latest version."*
   - After resubmitting: *"REQ-#### resubmitted as Vn. Status: [status]."*
7. **Submission confirmation**
   - Message: *"REQ-#### submitted. Governance has been notified."* Then the user goes to Candidate Requests.
8. Everything else in US-01 stays the same: nine business fields, six qualification prompts, answer options Yes / No / Partial / Unknown, priority default "Select priority", validation and duplicate prevention.

**Frontend tasks**
- Update the header text, field order, defaults, button labels, banners, validation messages and confirmation message.

**Backend tasks**
- Keep domain as mandatory free text (no reference list).
- Generate REQ-#### numbers.

**QA tasks**
- Verify Business domain is a free-text box and is mandatory on submit.
- Verify the REQ-#### format and the confirmation message.
- Verify field order, defaults, validation messages and the editing banner.
- Regression test the US-01 create and submit flow.

**Definition of Done (DoD)**
- ☐ Domain stays mandatory free text.
- ☐ Request numbers use REQ-####.
- ☐ Buttons and messages match the prototype.
- ☐ US-01 regression passes and PO accepts.

---

### 5.3 [US-17] - Update Candidate Request Queue and Request Details: NEW

**Epic Link:** Candidate Request Management. **Links:** relates to US-04.

**User story description**
As an authorized Marketplace requester, I want the request queue and request details to match the signed-off design, so that I can find requests quickly and see Governance outcomes on my request.

**Functional requirements and business rules**
1. **Candidate Request Queue (changes US-04 §1)**
   - Heading **Candidate requests**, line *"Find, review and follow request progress. Only the request owner can edit or resubmit."* and the **New candidate request** button at the top right.
   - Right column: **Quick guide** panel (eyebrow "HOW IT WORKS", steps 1 Share intent, 2 Assess options, 3 Record outcome) and a note *"**Review is not certification.** A request decision does not certify a product or guarantee delivery."*
   - Filters: Request ownership (All requests / My requests), Status, Priority. **The business domain filter is removed.**
   - Status filter options are grouped: **Open** (Draft, Submitted, In Review, Needs Clarification), **Decided** (Approved, Reuse-Enhance Existing, Declined), **Closed** (Withdrawn, Closed - No Response).
   - Columns: **Request / business need** (product name with "Request ID · domain" underneath), **Requester / reviewer** (reviewer name or "Unassigned"), Priority, Submitted, Status, Action.
   - Proposed owner and Requester ID are no longer list columns (they are on the detail page).
   - The owner's drafts appear in their list with a Draft chip (row text in US-02).
   - Order: the owner's drafts first, then most recent activity first.
   - Empty values: reviewer *"Unassigned"*, priority *"Not set"* (drafts), Submitted *"Not yet"* (drafts).
   - **Action** column: **Continue** (own draft), **Respond** (own Needs Clarification), **View** (everything else).
   - When nothing matches: *"No requests match these filters. Reset filters"*.
2. **View Candidate Request (changes US-04 §2)**
   - No ID or domain line under the back link.
   - **Request intake** card starts with Request ID, Domain, Requester, Assigned reviewer, followed by Proposed accountable owner, Business sponsor, Intended consumers, Existing alternative, then Business need and Existing alternatives and known gaps.
   - **Six qualification answers** card.
   - Version shown as **"Submission Vn"**, plus "Last resubmitted [date]" from V2 onward.
   - **Decision** card when decided: outcome, existing product (for Reuse-Enhance Existing), rationale, reviewer and date.
   - **Request history** card (see EP-2 US-10).
   - Clarification questions and answers shown under the related qualification answer.
   - Users who don't own the request see everything, read-only.
   - Empty values: Assigned reviewer *"Unassigned"*, owner and sponsor *"Not provided"*, Existing alternative *"None linked"*.
   - Clarification questions show *"Round N · [reviewer] asked [date]"* (see US-09).
   - **Status banners** at the top (exact text in the Messages reference):
     - Needs Clarification: requester wording from US-09.
     - Withdrawn: see US-13.
     - Approved: *"Approved. This is the final step and the request can no longer be edited or resubmitted."*
     - Closed - No Response: *"Closed because the clarification wasn't answered in time."* or *"Closed because it wasn't resubmitted within 14 days of being withdrawn."*, followed by *"Closed requests can't be reopened; start a new request to continue."*
3. **Actions**
   - Buttons at the top right of the detail page (owner only):
     - Submitted, In Review, Needs Clarification: **Withdraw** and **Edit**.
     - Declined, Reuse-Enhance Existing, Withdrawn: **Edit**.
     - Closed - No Response: **Start a new request** (opens a blank form).
     - Approved: no button.
   - The edit button is labelled **Edit** in every status where editing is allowed (see US-15).

**Frontend tasks**
- Remove the domain filter and group the status filter.
- Rebuild the queue columns.
- Rebuild the detail page layout with the Decision and Request history cards.

**Backend tasks**
- Return decision, reviewer, history and clarification data with the request details.

**QA tasks**
- Verify filters, grouped status options and columns.
- Verify the detail page layout and that decided requests show the Decision card.
- Verify non-owners get a read-only view.
- Verify the Quick guide, empty values, Action labels, banners and buttons for each status.

**Definition of Done (DoD)**
- ☐ Queue and details match the prototype.
- ☐ Decision, history and clarifications are visible to all users, read-only for non-owners.
- ☐ US-04 regression passes and PO accepts.

---

### 5.4 [US-13] - Withdraw Candidate Request: NEW

**Epic Link:** Candidate Request Management. **Links:** relates to US-04, US-15.

**User story description**
As an authorized Marketplace requester, I want to withdraw a request I no longer need, so that Governance stops reviewing it.

**Functional requirements and business rules**
1. **When available**
   - Only the owner, and only while the status is Submitted, In Review or Needs Clarification.
2. **Confirmation**
   - A confirmation pop-up titled *"Withdraw REQ-####?"* with the text *"The review stops and [reviewer] is notified. You can resubmit it until [date]. If it is not resubmitted by then, it will close automatically."* ("and [reviewer] is notified" only if it has a reviewer). Buttons: Cancel / **Withdraw request**.
   - After confirming: message *"REQ-#### withdrawn."*
3. **After withdrawing**
   - Status becomes Withdrawn. If it was in Needs Clarification, the SLA clock stays paused correctly.
   - Banner on the request: *"This request was withdrawn on [date]. You can resubmit it until [date]. If it is not resubmitted by then, it will close automatically."* (Others see "The requester can resubmit it…")
   - History entry: "Withdrawn · Closes automatically on [date] unless resubmitted".
4. **Resubmit and auto-close**
   - Within the withdraw period (default 14 days), Edit and resubmit returns it to In Review with the previous reviewer, or to Submitted if it had none.
   - After the period, the system sets the status to Closed - No Response. The banner then reads *"Closed because it wasn't resubmitted within 14 days of being withdrawn. Closed requests can't be reopened; start a new request to continue."*

**Frontend tasks**
- Withdraw button, confirmation pop-up and banner.

**Backend tasks**
- Withdraw endpoint with ownership and status checks.
- Auto-close job.

**QA tasks**
- Withdraw from each allowed status; verify it's not offered elsewhere.
- Resubmit within the period; verify auto-close after it.

**Definition of Done (DoD)**
- ☐ Withdraw, resubmit and auto-close work as described.
- ☐ QA passes and PO accepts.

---

### 5.5 [US-14] - Respond to Clarification Request: NEW

**Epic Link:** Candidate Request Management. **Links:** relates to US-04 and EP-2 US-09.

**User story description**
As an authorized Marketplace requester, I want to answer Governance's clarification questions on my request, so that the review can continue.

**Functional requirements and business rules**
1. **Answer card**
   - When my request is Needs Clarification, the detail page shows **"Answer N questions from [reviewer]"** at the top.
   - Each question shows which qualification question it relates to (or "General"), the question, *"Asked [date]"* and a **Your answer** box.
   - The list shows a **Respond** button for this request (US-17).
2. **Changing the form as well**
   - A link "Need to change the form too? Edit everything" opens the full form, with a card **"Answer the reviewer's questions"** at the top and the note *"Your answers and any form changes are sent together when you resubmit."*
3. **Sending**
   - **Send answers and resubmit as Vn** saves the answers, increments the version and moves the status to **In Review** with the same reviewer.
   - Every open question must have an answer before sending. Empty answer boxes turn red and the message reads *"Answer every question before resubmitting."*
   - After sending: *"REQ-#### resubmitted as Vn. Status: In Review."* History gets "Clarification answered · N answers" and "In Review · Resubmitted as Vn (was Needs Clarification)" (US-10).
4. **Deadline**
   - The Needs Clarification banner (requester wording in US-09) shows the reply-by date and days left. If no reply arrives within the clarification period (default 14 days), the request becomes Closed - No Response.

**Frontend tasks**
- Answer card, Edit everything link, validation and send button.

**Backend tasks**
- Save answers against each question; resubmit and change status in one transaction.

**QA tasks**
- Answer one and several questions; verify the status and version change.
- Verify unanswered questions block sending.

**Definition of Done (DoD)**
- ☐ Requester can answer and resubmit; reviewer sees the answers.
- ☐ QA passes and PO accepts.

---

## 6. Messages reference (every banner, pop-up and message in the UI)

Use this table to check the build against the prototype. [ ] = value filled in by the system.

### 6.1 Banners (top of the page)

| Where | When | Who sees it | Text | Story |
|---|---|---|---|---|
| Form | Editing a saved draft | Owner | **DRF-#### is a draft.** Only you can see it. It expires on [date] unless you save or submit it. Required fields are checked only when you submit. | US-02 |
| Form | Editing a submitted request | Owner | **Editing REQ-#### (currently Vn, [status]).** Resubmitting saves Vn+1 and [next status wording]. The ID stays the same and the reviewer sees the latest version. | US-16 |
| Form | Submit with missing fields | Owner | **N required items are missing.** Fill the highlighted fields to submit, or save as a draft and finish later. | US-16 |
| Detail | Needs Clarification | Owner | **The reviewer needs your answers.** Reply by [date] ([n] days left) or the request closes as Closed - No Response. You'll get a reminder 3 days before. *(hide the last sentence until US-18)* | US-09, US-14 |
| Detail | Needs Clarification | Everyone else | **Waiting on the requester.** Reply by [date] ([n] days left) or the request closes as Closed - No Response. The SLA clock is paused. | US-09 |
| Detail | Withdrawn | Owner / others | This request was withdrawn on [date]. You can / The requester can resubmit it until [date]. If it is not resubmitted by then, it will close automatically. | US-13 |
| Detail | Closed - No Response (clarification) | Everyone | Closed because the clarification wasn't answered in time. Closed requests can't be reopened; start a new request to continue. | US-17 |
| Detail | Closed - No Response (withdrawn) | Everyone | Closed because it wasn't resubmitted within 14 days of being withdrawn. Closed requests can't be reopened; start a new request to continue. | US-13, US-17 |
| Detail | Approved | Everyone | Approved. This is the final step and the request can no longer be edited or resubmitted. | US-11 |
| Detail (governance) | Submitted, no reviewer | Governance | Unassigned. Assign it to yourself to start the review; the status moves to In Review. | US-07, US-08 |
| Detail (governance) | Assigned to someone else, not decided or closed | Governance | Assigned to [name]. You can view it, but only the assigned reviewer can act on it. | US-07 |
| Decision card | Declined or Reuse-Enhance Existing | Owner | You can edit and resubmit; it goes back to [reviewer] In Review. | US-11 |

### 6.2 Pop-ups

| Trigger | Title | Text | Buttons | Story |
|---|---|---|---|---|
| Withdraw | Withdraw REQ-####? | The review stops and [reviewer] is notified. You can resubmit it until [date]. If it is not resubmitted by then, it will close automatically. | Cancel / Withdraw request | US-13 |
| Delete draft | Delete DRF-####? | The draft is removed permanently. This can't be undone. | Cancel / Delete draft | US-02 |

### 6.3 Short messages (shown for a few seconds after an action)

| After | Text | Story |
|---|---|---|
| Save draft | Draft DRF-#### saved. It stays private to you until [date]. | US-02 |
| Delete draft | DRF-#### deleted. | US-02 |
| Submit with errors | Fill the highlighted fields to submit. | US-16 |
| Submit | REQ-#### submitted. Governance has been notified. | US-16 |
| Resubmit | REQ-#### resubmitted as Vn. Status: [status]. | US-15, US-16 |
| Withdraw | REQ-#### withdrawn. | US-13 |
| Send answers with a blank answer | Answer every question before resubmitting. | US-14 |
| Assign to me | REQ-#### assigned to you and moved to In Review. | US-08 |
| Unassign me | REQ-#### is back in the unassigned queue. | US-08 |
| Send clarification | Clarification sent. REQ-#### is now Needs Clarification. | US-09 |
| Submit decision | Decision recorded: [outcome]. The requester has been notified. | US-11 |

### 6.4 Empty and default values

| Place | Text | Story |
|---|---|---|
| Reviewer (list, detail, queue) | Unassigned | US-07, US-17 |
| Owner, sponsor (detail) | Not provided | US-07, US-17 |
| Existing alternative (detail) | None linked | US-07, US-17 |
| Draft name / priority / submitted (list) | Untitled draft / Not set / Not yet | US-02 |
| Requester list, no matches | No requests match these filters. Reset filters | US-17 |
| Governance queue, no matches | No requests match these filters. | US-06 |
| Ask for clarification card, nothing typed | No questions yet. | US-09 |
| Unanswered clarification question | Waiting for the requester | US-09 |
