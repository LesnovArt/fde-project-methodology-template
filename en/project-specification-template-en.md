# Project Specification and Business Analysis Plan

**Project** — [name]  
**Document owner** — [name / role]  
**Version and date** — [version / date]  
**Progress** — [current steps and next decisions by project part](#workflow-by-project-part)\
**Priority scale** — [one scale for the project and what each level means, e.g. MoSCoW levels Must / Should / Could / Won’t for the scope under review]

This template takes the project from the initial request to tasks ready for implementation. Square brackets mark fields to fill in. Copy table rows as needed. For anything unknown, open a question and note how to get an answer. Allowed values for the Status field are listed under [Record Statuses](#record-statuses).

| Step | Expected output |
|---|---|
| 1. Initial brief | Initial request, preliminary goal, and discovery scope |
| 2. Preparation for evidence collection | Preparation plan with participants, materials, and the expected outcome of each action |
| 3. Evidence collection and validation | Discovery plan, confirmed findings, and a decision on how to proceed |
| 4. Requirements and business review | Approved scope, requirements, and acceptance criteria |
| 5. Architecture analysis and review | Accepted technical decisions, constraints, and dependencies |
| 6. Work breakdown | Epics, features, and tasks linked to requirements and verification methods |
| 7. Implementation handoff | Specification version and reviewed task package |
| Ongoing process | Assessment and approval of changes to the agreed scope |

## Workflow by Project Part

Use steps 1–7 for each project part that can be clarified and handed off for implementation independently. A part may be a process, a specific scenario, or a proposed feature. One row is enough to start. Add rows when parts differ in scope, upcoming decisions, or handoff dates.

| ID | Part and scope | Owner | Current steps and status | Next decision | Related records |
|---|---|---|---|---|---|
| PART-[№] | [name / what is in scope] | [name / role] | [active step numbers / status] | [what to decide / who decides / by when] | [IDs of questions, decisions, requirements, epics, or features as they become available] |

- Work on parts in parallel where dependencies allow. Within one part, you can collect evidence and assess technical feasibility at the same time. Record architecture decisions in step 5.
- Return to the relevant step when new evidence calls for a finding, requirement, or decision to be revisited. Use the change request process when the agreed scope changes.
- Keep shared materials and results in the existing registers. Reuse the same IDs when a source, finding, or decision applies to multiple parts.
- Check readiness and hand off each part for implementation separately. If one part depends on a decision or work in another part, reference that dependency by ID.

### Minimum Path

For a small part, a short brief, findings and open questions, a decision at the end of step 3, requirements with acceptance criteria, linked features and tasks, and the step 7 checklist are enough. You can link to an existing epic. Use PREP for shared preparation and plan ELI activities when more evidence is needed. Create an ADR for a significant technical decision and a CR for a change to an agreed commitment.

Even on the minimum path, record the decision at the end of step 3, fill in the “What it blocks” field for every open question, and give the basis for every requirement. Keep links to the evidence. If a separate source register is unnecessary, include the link and exact source location directly in the finding.

## 1. Initial Brief

Start with the initial request and its source. Fill in the remaining fields as information is confirmed.

| Field | Entry |
|---|---|
| Initial request | [requester’s wording / ID and source link] |
| Problem or opportunity | [what is known / who reported it / what needs validation] |
| Desired outcome | [what change is expected and for whom] |
| Success criteria | [how to recognize improvement / what to measure before the change] |
| Discovery scope | [which processes, teams, or systems to investigate] |
| Implementation scope | [what has been agreed / what remains to be decided] |
| Stakeholders and decision rights | [who knows the process / who confirms findings / who approves scope / who makes architecture decisions] |
| Next decision and unknowns | [what needs to be decided / what information is missing / question IDs] |

## 2. Preparation Plan for Evidence Collection

Use this section to plan preparation shared across multiple evidence collection activities. Identify the owner and the relevant participant or material owner. Link each action to the question or decision it supports. Record preparation specific to one session in its ELI row.

| ID | Who owns it | Who to work with | What to prepare | Question or decision supported | Expected outcome / due date | Status and link |
|---|---|---|---|---|---|---|
| PREP-[№] | [owner] | [system owner] | [get access to the system for discovery] | [Q-ID or decision] | [access for the relevant participants / due date] | [status / link] |
| PREP-[№] | [owner] | [process or data owner] | [collect a sample of cases for interviews and comparison with the data] | [Q-ID or decision] | [sample and selection criteria / due date] | [status / link] |
| PREP-[№] | [owner] | [process owner or related team] | [identify the dataset owner and agree how to obtain the data] | [Q-ID or decision] | [contact and method for obtaining the data / due date] | [status / link] |

## 3. Evidence Collection and Validation Plan

Record in advance **who will do what, with whom, and what information they need to collect**. Add one row per interview, workshop, observation, or research activity. In the Preparation field, note what that specific activity needs and link to PREP if it has a shared dependency. After the activity, record the date, status, and a link to the result.

| ID | Who leads | Participant or source | Method and specific activity | Preparation | Information needed / question IDs | Date / status | Actual outcome |
|---|---|---|---|---|---|---|---|
| ELI-[№] | [interviewer] | [participant and role] | [interview / situation to discuss] | [questions and cases / who prepares them / due date or PREP-ID] | [open question / information expected] | [date / status] | [link to the record / finding IDs] |
| ELI-[№] | [observer] | [person performing the work and their role] | [observation / task to observe as it is performed] | [observation plan / who prepares it / due date or PREP-ID] | [open question / information expected] | [date / status] | [link to the record / finding IDs] |
| ELI-[№] | [analyst] | [document, data, or its owner] | [analysis / claim to verify] | [materials and validation criteria / who prepares them / due date or PREP-ID] | [open question / information expected] | [date / status] | [source link / finding IDs] |
| ELI-[№] | [facilitator] | [participants and roles] | [workshop / what to validate or agree on] | [agenda and materials / who prepares them / due date or PREP-ID] | [questions, findings, or decisions to discuss] | [date / status] | [link to meeting notes / decision IDs] |

You can also add unplanned material to the source register. If it raises a new question, add an ELI row to investigate it.

### Source Register

| ID | Material and type | Author or owner | Date / version | Link to original | Related activity |
|---|---|---|---|---|---|
| SRC-[№] | [interview / document / research / monitoring snapshot] | [name / role / website] | [date / version] | [link] | [ELI-ID, if applicable] |

### Findings Register

| ID | Finding | Source and exact location | Status | What it affects |
|---|---|---|---|---|
| FIND-[№] | [one verifiable statement] | [SRC-ID or link to the original / timestamp, section, or dashboard panel with time range and filters] | [status] | [Q-ID, REQ-ID, or decision] |

### Open Questions Register

| ID | Question | Where it came from | How and with whom to validate it | Owner / due date | What it blocks | Status and answer |
|---|---|---|---|---|---|---|
| Q-[№] | [what is unknown] | [SRC-ID or FIND-ID] | [ELI activity / participant or source] | [name / date] | [PART-ID, REQ-ID, FEAT-ID, TASK-ID, pending decision, or “blocks nothing”] | [status / answer and supporting link if closed] |

### Decision After Discovery

Copy this block for each project part (PART). Before approving requirements, record what discovery established and which next step was chosen. If a project-wide decision already covers the part, record its DEC-ID and explain why it applies.

| Field | Entry |
|---|---|
| Project part | [PART-ID] |
| Problem or opportunity statement | [what has been confirmed / links to FIND / what still needs validation] |
| Significance | [who is affected / scale and consequences / links to FIND or open Q records] |
| Options considered | [process or product options / expected impact and constraints / keeping the current process / options that require no development, where applicable] |
| Decision and rationale | [proceed to requirements and specify the direction / continue discovery / reframe / close / DEC-ID] |

## 4. Requirements and Business Review

Describe the current and target processes in enough detail to approve requirements. Give the basis for each requirement. After the review, record what is in the initial scope, what is deferred, and which questions remain open.

- **Current process** — [brief description or link to a diagram and sources].
- **Target process and exceptions** — [scenarios, business rules, and links to findings].
- **Implementation scope** — [goal of the phase or release / in scope, deferred, or out of scope / DEC-ID].

For the target process, check what triggers each scenario, which preconditions and business rules apply, how entities move between states, and who has permission to act. Clarify what happens when there are errors, missing data, repeated attempts, duplicates, or concurrent actions.

### Actors and Roles

| Actor / role | Goal | Actions in the process | Permissions and access restrictions |
|---|---|---|---|
| [user role or external system] | [what they want to achieve] | [what they do or initiate] | [what they can view, change, or approve] |

### Requirements Register

Use the chosen priority scale. In the Scope field, specify which phase or release includes the requirement or why it is deferred or out of scope. Use task dependencies to record implementation order.

For non-functional requirements (NFRs), check relevant categories such as security, data and privacy, performance, observability, and compatibility. Provide a verifiable criterion with conditions and a measurable threshold where applicable.

| ID | Type | Requirement | Basis | Acceptance criterion | Priority | Scope | Status / decision |
|---|---|---|---|---|---|---|---|
| REQ-[№] | [functional / NFR and category] | [expected behavior or constraint] | [FIND-ID, SRC-ID, or DEC-ID] | [observable result and conditions] | [level on the project scale] | [included in phase or release / deferred / out of scope] | [status / DEC-ID] |

**Business review record** — [date / participants / decision maker / REQ records reviewed / DEC records agreed / open Q records and owners].

## 5. Architecture Analysis and Review

Determine how to implement the approved requirements and which constraints affect the choice. If a technical finding changes a business rule or scope, link it to a question or decision for business review. For a cross-cutting NFR addressed by architecture, record the related REQ-ID and verification method in the ADR.

| ID | Decision to make / related requirements | Options and trade-offs | Choice and rationale | Constraints, dependencies, and risks | Status and approver |
|---|---|---|---|---|---|
| ADR-[№] | [question / REQ-ID] | [options and their impact] | [decision / rationale] | [what to account for in tasks and verification / link to verification of the cross-cutting NFR] | [status / name and date] |

**Architecture review record** — [date / participants / ADR-IDs reviewed / items requiring renewed approval / links].

## 6. Work Breakdown into Tasks

Organize work using the **Epic → Feature → Task** hierarchy. Each feature has one parent epic, and each task has one parent feature. Link the requirements from section 4 to these records by ID. One requirement may apply to multiple features.

Where possible, identify a first feature that delivers a minimal end-to-end outcome and can be verified against a target scenario.

### 6.1 Epics — Shared Goals

Group one or more approved requirements around a shared goal. Record the expected outcome and scope for each epic. After the work breakdown, derive requirements coverage from the links to features and tasks. If the epic’s scope was approved before the breakdown, record the DEC-ID.

| ID | Name and shared goal | Expected outcome and success criterion | Scope / status |
|---|---|---|---|
| EPIC-[№] | [name / shared goal that ties the work together] | [expected change / link to success criterion in the brief] | [what is in scope / DEC-ID if available / status] |

### 6.2 Features — Parts of an Epic

Describe each feature as a specific capability or change. Identify its parent epic and the requirements it implements fully or partially.

| ID | Parent epic | Feature and expected outcome | Related requirements | Feature acceptance | Status |
|---|---|---|---|---|---|
| FEAT-[№] | [one EPIC-ID] | [capability to be added or change to be made] | [REQ-ID / what is covered] | [acceptance criteria from section 4 or a link to verification] | [status] |

### 6.3 Tasks — Specific Work for a Feature

Break each feature into tasks with verifiable outcomes. A technical task can be based on an accepted architecture decision linked to a requirement or constraint. Several tasks may fulfill one requirement. One task may support several requirements.

If estimates and progress are maintained in an issue tracker, link to the task there.

| ID | Parent feature | Task and expected outcome | Basis | Dependencies and sequence | How to verify | Status |
|---|---|---|---|---|---|---|
| TASK-[№] | [one FEAT-ID] | [action and outcome / issue tracker link, if available] | [REQ-ID or ADR-ID] | [other TASK-IDs / external dependencies] | [acceptance criterion, test, or manual scenario] | [status] |

## 7. Readiness Check and Implementation Handoff

- [ ] Each feature has a parent epic, and each task has a parent feature.
- [ ] The decision to proceed to requirements is recorded for the part being handed off, with a link to the DEC record.
- [ ] Each requirement in the handoff scope has a basis, an acceptance criterion, and a verification method. Coverage is traceable through features and tasks or, for a cross-cutting NFR, through an accepted ADR and the associated verification.
- [ ] Each task links to a REQ or ADR. The ADR states which need or constraint it addresses. Tasks for new work required by the ADR link to it. For an existing solution, the handoff specifies how to verify that it applies to the scope being handed off.
- [ ] Tasks have verifiable outcomes, and the work sequence reflects dependencies.
- [ ] The Q register shows what each open question blocks. The handoff scope has no open blockers. Any affected items are removed from the handoff where needed.
- [ ] All changes to the handoff scope are approved and incorporated into the specified version.
- [ ] Recipients can open the links, and the handoff states the specification version and agreed scope.

**Handoff package** — [specification version / PART-ID and handoff scope / EPIC-IDs, FEAT-IDs, and TASK-IDs / related REQ and ADR records / verification / constraints / contact for questions].

## Change Requests

Use this process once scope or requirements have been approved, even if only in part. Before approval, make clarifications in the draft. Create a `CR` when a proposal changes agreed scope, behavior, acceptance criteria, technical constraints, timelines, or other commitments. For a typo or a wording change that preserves the meaning, a note in the document history is enough.

### Process

1. **Register the request.** Assign a `CR-ID` and record the requester and source. Briefly describe the current situation, proposed change, reason, and decision deadline.
2. **Assess the impact.** Record the approved specification version and the affected `PART`, `REQ`, `EPIC`, `FEAT`, `TASK`, and `ADR` records as applicable. Assess the impact on work in progress, acceptance criteria, dependencies, timelines, and effort. Involve the owners of the affected parts and record any information still missing.
3. **Record the decision.** The owner of the affected commitment approves, rejects, or defers the request. If an architecture decision is affected, involve its owner. Record the outcome and rationale in the `DEC` log and link to the `CR`. For a deferred request, specify when or under what conditions to revisit it.
4. **Incorporate the approved change.** Update the affected records and work plan, retaining existing record IDs and links to the `CR` and `DEC`. Record the version that incorporates the change and notify the people affected. Update the agreed scope after the decision. The Incorporated status means the specification and plan have been updated. Track implementation in the tasks.

| ID | Requester / source / date | Proposed change and reason | Baseline version and affected records | Impact and options | Decision owner / due date | Status / decision / version |
|---|---|---|---|---|---|---|
| CR-[№] | [name / SRC-ID or link / date] | [current → proposed / reason] | [version / PART, REQ, EPIC, FEAT, TASK, ADR] | [scope, timelines, effort, dependencies, verification] | [decision maker / date] | [status / DEC-ID / version] |

## Decision Log

Use DEC to record business decisions and change request outcomes. Record the technical choice, rationale, and status in the ADR. Record the change request, impact assessment, and version that incorporates it in the CR. When a decision affects multiple records, list their IDs. In the review notes, list the records discussed and the decisions made by ID.

| ID | Date / review | Decision and rationale | Approved by | Affected records |
|---|---|---|---|---|
| DEC-[№] | [date / link to review] | [what was decided and on what basis] | [name / role] | [PART-ID, FIND-ID, Q-ID, REQ-ID, ADR-ID, EPIC-ID, FEAT-ID, TASK-ID, CR-ID] |

## Glossary

Add to the glossary from any step whenever a term matters to the project.

| Term | Definition in this project | Source |
|---|---|---|
| [term] | [agreed meaning] | [FIND-ID or DEC-ID] |

## Record Statuses

| Record | Allowed statuses |
|---|---|
| PART | In progress / blocked / handed off / closed |
| PREP | Planned / in progress / blocked / completed |
| ELI | Planned / in preparation / blocked / conducted / canceled |
| FIND | Observation / assumption / confirmed / discrepancy identified |
| Q | Open / closed |
| REQ | Draft / under review / approved / rejected |
| ADR | Proposed / accepted / rejected / deferred / superseded |
| EPIC | Draft / approved / deferred / completed |
| FEAT | Draft / approved / deferred / completed |
| TASK | Draft / ready to start / in progress / blocked / deferred / completed |
| CR | Proposed / under assessment / approved / rejected / deferred / incorporated |

## Update and Traceability Rules

1. **When material arrives**, link to the original in the source register or directly in the finding when using the minimum path. For each finding, identify the exact location of the supporting evidence. Link the result to the ELI activity if one was planned.
2. **When new evidence or a discrepancy emerges**, identify the records to review or update and the questions to open. If sources disagree, retain links to both.
3. **When confirming a finding or approving a decision**, record who confirmed or decided it, when, and on what basis. Use the change request process for changes to agreed commitments and link the update to the request and decision in the log.
4. **Before breaking down the work**, check the links from sources and findings to decisions and requirements. **Before handoff**, trace each requirement to its verification through features and tasks or through an ADR for a cross-cutting NFR. From a task, you can trace the hierarchy back to its feature and epic and trace its basis separately through a requirement or ADR. Use these links to build a traceability matrix.
5. **When working with an AI agent**, the agent proposes new records and edits with links to sources and exact supporting passages, flags discrepancies, and opens questions. The responsible person confirms findings, approves requirements and decisions, and authorizes edits to approved records. Changes to agreed commitments follow the change request process.
