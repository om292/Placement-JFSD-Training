# The Complete Workflow, Visually

> Trainer reference, like the rest of `final-project/`. Every diagram is drawn from this folder's code: the transition table in `workflow/policy/WorkflowPolicy.java`, `workflow/service/WorkflowService.java`, the jobs in `workflow/jobs/WorkflowJobs.java`, `security/SecurityConfig.java` and the React routes in `frontend/src/App.jsx`.

**Contents**
1. [The big picture: people, screens, server, database](#1-the-big-picture)
2. [The request lifecycle (state machine)](#2-the-request-lifecycle)
3. [Who may do what, and what each action changes](#3-who-may-do-what-and-what-each-action-changes)
4. [One request from start to finish (all four actors)](#4-one-request-from-start-to-finish)
5. [Inside SUBMIT: the rules, step by step](#5-inside-submit)
6. [Inside APPROVE / REJECT: the check order and its errors](#6-inside-approve--reject)
7. [The SYSTEM actor: SLA, escalation, auto-close, auto-archive](#7-the-system-actor)
8. [Login, a protected call, logout](#8-login-a-protected-call-logout)
9. [One HTTP call through the backend layers](#9-one-http-call-through-the-backend)
10. [The screens, by role](#10-the-screens-by-role)
11. [Which collections each action writes](#11-which-collections-each-action-writes)

Each diagram is an image in [workflow-diagrams/](workflow-diagrams/), so it shows in any Markdown viewer. Click **Open full size** under a diagram to zoom in, or use the SVG files directly in slides. Under each image, **Edit the diagram** holds its Mermaid source: to change a diagram, edit the code, paste it into https://mermaid.live, export it with **Actions → SVG**, and replace the file with the same name.

---

## 1. The big picture

Four actors use one system. Three are people who log in; the fourth is the server's own scheduler, which watches the clock.

![Architecture: the four actors, the React app, the Spring Boot layers and the MongoDB collections](workflow-diagrams/01-big-picture.svg)

[Open full size](workflow-diagrams/01-big-picture.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
flowchart LR
    subgraph People
        U["USER<br/>Asha, Karthik, Divya<br/>creates and submits requests"]
        R["REVIEWER<br/>Ravi, Meena<br/>approves or rejects assigned requests"]
        A["ADMIN<br/>Priya<br/>decides escalated requests, closes, archives,<br/>reassigns, manages users and settings"]
    end
    S(["SYSTEM<br/>scheduler, every 60 s<br/>escalates, auto-closes, auto-archives"])

    subgraph Browser["Browser: React 19 + Vite (port 5173)"]
        UI["Pages: Login, Dashboard, Requests,<br/>Request detail, Admin: Users, Settings, Audit"]
        AX["Axios client<br/>withCredentials, 401 → login page"]
    end

    subgraph Server["Spring Boot 4.1 (port 8080)"]
        SEC["Security filter<br/>JWT from HttpOnly cookie or Bearer header"]
        CTRL["Controllers<br/>/api/auth, /api/requests, /api/dashboard, /api/admin"]
        SVC["Services<br/>RequestService, WorkflowService + WorkflowPolicy,<br/>DashboardService, AdminUserService, AuditService"]
        JOBS["WorkflowJobs<br/>@Scheduled"]
    end

    subgraph DB["MongoDB: approval_workflow"]
        C1[("users")]
        C2[("requests")]
        C3[("audit_logs")]
        C4[("workflow_config")]
        C5[("counters")]
        C6[("revoked_tokens")]
    end

    U --> UI
    R --> UI
    A --> UI
    UI --> AX
    AX -- "/api/... via the Vite proxy,<br/>same origin, cookie sent" --> SEC
    SEC --> CTRL --> SVC
    SVC --> C1 & C2 & C3 & C4 & C5 & C6
    S --> JOBS --> C2
    JOBS --> C3
```

</details>

---

## 2. The request lifecycle

Six statuses, plus two flags (`archived`, `deleted`) that freeze a request. Each arrow is one row of the transition table in `WorkflowPolicy`, or one SYSTEM job.

![Request lifecycle state machine: DRAFT, PENDING, ESCALATED, APPROVED, REJECTED, CLOSED, archived and deleted](workflow-diagrams/02-request-lifecycle.svg)

[Open full size](workflow-diagrams/02-request-lifecycle.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
stateDiagram-v2
    direction LR
    state "DRAFT" as DRAFT
    state "PENDING" as PENDING
    state "ESCALATED" as ESCALATED
    state "APPROVED" as APPROVED
    state "REJECTED" as REJECTED
    state "CLOSED" as CLOSED
    state "CLOSED + archived (read-only)" as ARCHIVED
    state "DRAFT + deleted (hidden)" as DELETED

    [*] --> DRAFT : USER creates (requestNo from counters)
    DRAFT --> DRAFT : USER edits (EDIT)
    DRAFT --> DELETED : USER deletes (soft delete)
    DRAFT --> PENDING : USER submits (SUBMIT)<br/>reviewer auto-assigned, SLA clock starts
    PENDING --> PENDING : ADMIN reassigns reviewer
    PENDING --> APPROVED : assigned REVIEWER approves
    PENDING --> REJECTED : assigned REVIEWER rejects (reason required)
    PENDING --> ESCALATED : SYSTEM, SLA due time passed
    ESCALATED --> APPROVED : ADMIN approves
    ESCALATED --> REJECTED : ADMIN rejects
    APPROVED --> CLOSED : ADMIN closes, or SYSTEM after 7 days
    REJECTED --> CLOSED : ADMIN closes, or SYSTEM after 7 days
    CLOSED --> ARCHIVED : ADMIN archives, or SYSTEM after 30 days
    ARCHIVED --> [*]
    DELETED --> [*]
```

</details>

**Rules the diagram encodes** (Stage 1 business rules):

| Rule | Meaning in the diagram |
|---|---|
| BR-01 | only the arrows shown exist; anything else is `409 INVALID_TRANSITION` |
| BR-03 | only DRAFT can be edited or deleted (`409 NOT_EDITABLE`) |
| BR-05 | a decided request cannot be decided again (`409 REQUEST_FINALIZED`) |
| BR-06 | a USER may have at most `maxActiveRequestsPerUser` (default 1) requests in PENDING + ESCALATED |
| BR-08 | once ESCALATED, only an ADMIN decides; the reviewer gets `403` |
| BR-09 | `sla.breached` is set once and never goes back to `false` |
| BR-11 | archived requests are read-only (`409 REQUEST_ARCHIVED`), with no buttons at all |

---

## 3. Who may do what, and what each action changes

| Action | Who | From | To | Endpoint | Side effects |
|---|---|---|---|---|---|
| create | USER | (new) | DRAFT | `POST /api/requests` | next `requestNo` from `counters` (atomic `$inc`); history `CREATED`; audit |
| EDIT | USER, owner | DRAFT | DRAFT | `PUT /api/requests/{id}` | `version` + 1; audit |
| DELETE | USER, owner | DRAFT | DRAFT, `deleted: true` | `DELETE /api/requests/{id}` | soft delete; hidden from every list; audit |
| SUBMIT | USER, owner | DRAFT | PENDING | `POST /api/requests/{id}/submit` | reserves a slot (`activeRequestCount` + 1), assigns the least-loaded active reviewer, `sla.dueAt` = now + `slaHours[priority]`; history; audit |
| APPROVE | assigned REVIEWER | PENDING | APPROVED | `POST .../approve` | `decision`; frees the creator's slot (`activeRequestCount` − 1); history; audit |
| REJECT | assigned REVIEWER | PENDING | REJECTED | `POST .../reject` (reason required) | same as approve |
| APPROVE / REJECT | ADMIN | ESCALATED | APPROVED / REJECTED | same endpoints | same; `sla.breached` stays `true` |
| REASSIGN | ADMIN | PENDING | PENDING | `PATCH .../reviewer` | new `assignedReviewer` (must be an active REVIEWER); audit only, no history entry |
| CLOSE | ADMIN | APPROVED, REJECTED | CLOSED | `POST .../close` | `closedAt`; history; audit |
| ARCHIVE | ADMIN | CLOSED | CLOSED, `archived: true` | `POST .../archive` | `archivedAt`; history; audit |
| escalate | SYSTEM | PENDING past `sla.dueAt` | ESCALATED | job | `escalatedAt`, `sla.breached = true`; history by "System"; audit |
| auto-close | SYSTEM | decided ≥ `autoCloseAfterDays` (7) ago | CLOSED | job | as CLOSE |
| auto-archive | SYSTEM | closed ≥ `archiveAfterDays` (30) ago | archived | job | as ARCHIVE |

Every status change is a **guarded update**: the filter repeats the status and the `version` the server just checked, so two clicks at the same moment cannot both win (`409 CONCURRENT_MODIFICATION`). The frontend never decides which buttons to show: every response carries `allowedActions`, computed from the same table for the logged-in user.

---

## 4. One request from start to finish

The happy path of REQ-2026-000003 ("New laptop for data team"), plus the SYSTEM steps that follow later.

![Sequence: one request from creation to approval, then auto-close and auto-archive](workflow-diagrams/03-end-to-end.svg)

[Open full size](workflow-diagrams/03-end-to-end.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
sequenceDiagram
    autonumber
    actor Asha as Asha (USER)
    actor Ravi as Ravi (REVIEWER)
    participant UI as React app
    participant API as Spring Boot API
    participant DB as MongoDB
    participant SYS as SYSTEM jobs

    Asha->>UI: New request form
    UI->>API: POST /api/requests {title, description, category, priority}
    API->>DB: counters $inc seq → REQ-2026-000003
    API->>DB: insert request (DRAFT, history CREATED), audit REQUEST_CREATED
    API-->>UI: 201, allowedActions [EDIT, DELETE, SUBMIT]

    Asha->>UI: Submit for approval
    UI->>API: POST /api/requests/{id}/submit
    API->>DB: users: activeRequestCount +1 only if below the limit
    API->>DB: aggregate: active reviewer with the fewest PENDING → Ravi
    API->>DB: requests: DRAFT→PENDING, assignedReviewer Ravi, sla.dueAt = now + 48 h (MEDIUM)
    API->>DB: audit REQUEST_SUBMITTED
    API-->>UI: 200, status PENDING, allowedActions []

    Ravi->>UI: Opens his work list, then the request
    UI->>API: GET /api/requests/{id}
    API-->>UI: allowedActions [APPROVE, REJECT]
    Ravi->>UI: Approve, remark "Budget available"
    UI->>API: POST /api/requests/{id}/approve
    API->>DB: requests: PENDING→APPROVED, decision, history (guarded by status + version)
    API->>DB: users: Asha's activeRequestCount −1, audit REQUEST_APPROVED
    API-->>UI: 200, status APPROVED

    Note over SYS,DB: 7 days later
    SYS->>DB: APPROVED decided 7+ days ago → CLOSED, history by System, audit
    Note over SYS,DB: 30 days after closing
    SYS->>DB: CLOSED 30+ days ago → archived = true, audit
```

</details>

**If Ravi does not decide in time** (steps 16–20 never happen): when `sla.dueAt` passes, the escalation job moves the request to **ESCALATED** and sets `sla.breached = true`. From then on, Ravi's buttons are gone and Priya (ADMIN) sees APPROVE / REJECT.

---

## 5. Inside SUBMIT

`WorkflowService.submit`: two documents change (the user's counter and the request), kept consistent **without a transaction** by reserve → act → compensate (Stage 2, script 05).

![Flowchart of SUBMIT: every check, the slot reservation, reviewer assignment and compensation](workflow-diagrams/04-submit.svg)

[Open full size](workflow-diagrams/04-submit.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
flowchart TD
    A([POST /api/requests/id/submit]) --> B{Logged in?}
    B -- no --> E401[401 UNAUTHORIZED]
    B -- yes --> C{"Role USER?<br/>@PreAuthorize"}
    C -- no --> E403[403 FORBIDDEN_ACTION]
    C -- yes --> D{Request exists<br/>and not deleted?}
    D -- no --> E404[404 NOT_FOUND]
    D -- yes --> F{Own request?}
    F -- no --> EOWN[403 NOT_OWNER]
    F -- yes --> G{Archived?}
    G -- yes --> EARC[409 REQUEST_ARCHIVED]
    G -- no --> H{Status DRAFT?}
    H -- no --> ESTAT[409 INVALID_TRANSITION]
    H -- yes --> I["Reserve a slot, one atomic update:<br/>users.updateOne({ _id: me, activeRequestCount: { $lt: max } },<br/>{ $inc: { activeRequestCount: 1 } })"]
    I --> J{Modified?}
    J -- no --> ELIM[409 ACTIVE_REQUEST_LIMIT]
    J -- yes --> K{"Active reviewer available?<br/>pick the one with the fewest PENDING"}
    K -- no --> COMP
    K -- yes --> L["Guarded update of the request:<br/>filter _id + status DRAFT + version<br/>set PENDING, submittedAt, assignedReviewer, sla, push history, version + 1"]
    L --> M{Matched?}
    M -- no --> COMP["Compensate:<br/>activeRequestCount − 1"]
    COMP --> EERR["409 NO_REVIEWER_AVAILABLE<br/>or 409 CONCURRENT_MODIFICATION"]
    M -- yes --> N[audit REQUEST_SUBMITTED]
    N --> OK([200: the request, now PENDING])
```

</details>

---

## 6. Inside APPROVE / REJECT

`WorkflowPolicy.require` checks in the Stage 1 order: **role → scope → archived → status**. The first failing check decides the error, so a USER gets "wrong role" without ever learning whether the request exists in another state.

![Flowchart of APPROVE and REJECT: role, scope, archived and status checks with their errors](workflow-diagrams/05-approve-reject.svg)

[Open full size](workflow-diagrams/05-approve-reject.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
flowchart TD
    A(["POST .../approve or .../reject"]) --> B{"Role REVIEWER or ADMIN?<br/>@PreAuthorize"}
    B -- no --> E1[403 FORBIDDEN_ACTION]
    B -- yes --> C{Exists, not deleted?}
    C -- no --> E2[404 NOT_FOUND]
    C -- yes --> D{"REVIEWER: assigned to me?<br/>ADMIN: always in scope"}
    D -- no --> E3[403 NOT_ASSIGNED]
    D -- yes --> F{Archived?}
    F -- yes --> E4[409 REQUEST_ARCHIVED]
    F -- no --> G{Status allows it for my role?}
    G -- "REVIEWER and PENDING" --> OK
    G -- "ADMIN and ESCALATED" --> OK
    G -- "REVIEWER and ESCALATED" --> E5["403 FORBIDDEN_ACTION<br/>only an ADMIN can decide it now (BR-08)"]
    G -- "already APPROVED, REJECTED or CLOSED" --> E6["409 REQUEST_FINALIZED (BR-05)"]
    G -- "anything else, e.g. DRAFT" --> E7["409 INVALID_TRANSITION (BR-01)"]
    OK["Guarded update: status + version<br/>set decision, push history"] --> H{Matched?}
    H -- no --> E8[409 CONCURRENT_MODIFICATION]
    H -- yes --> I["Free the creator's slot: activeRequestCount − 1<br/>audit REQUEST_APPROVED / REQUEST_REJECTED"]
    I --> J([200: APPROVED or REJECTED])
```

</details>

A REJECT without a reason (10 to 500 characters) never gets this far: `RejectPayload` validation answers `400 VALIDATION_FAILED` first.

---

## 7. The SYSTEM actor

`JobScheduler` runs `WorkflowJobs.runAll()` every `app.jobs.interval-ms` (60 s by default; 20 s in the demo). An ADMIN can also run it at once from **Settings → Run jobs now** (`POST /api/admin/jobs/run`). All times are **server time**.

![The three SYSTEM jobs: escalate, auto-close, auto-archive](workflow-diagrams/06-system-jobs.svg)

[Open full size](workflow-diagrams/06-system-jobs.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
flowchart LR
    T(["Every 60 s,<br/>or ADMIN: Run jobs now"]) --> ESC

    subgraph ESC["1 · Escalate (FR-SLA-02)"]
        direction TB
        E1["find PENDING, not deleted,<br/>sla.dueAt is before now"] --> E2["guarded update on status + version<br/>→ ESCALATED, escalatedAt = now,<br/>sla.breached = true, breachedAt = now,<br/>history ESCALATED by System"]
        E2 --> E3["audit REQUEST_ESCALATED<br/>actor SYSTEM"]
    end

    subgraph CLO["2 · Auto-close (FR-SLA-03)"]
        direction TB
        C1["find APPROVED or REJECTED,<br/>decided more than autoCloseAfterDays ago"] --> C2["→ CLOSED, closedAt = now,<br/>history CLOSED by System"]
        C2 --> C3["audit REQUEST_CLOSED"]
    end

    subgraph ARC["3 · Auto-archive (FR-SLA-04)"]
        direction TB
        R1["find CLOSED, not archived,<br/>closed more than archiveAfterDays ago"] --> R2["→ archived = true, archivedAt = now,<br/>history ARCHIVED by System"]
        R2 --> R3["audit REQUEST_ARCHIVED"]
    end

    ESC -- then --> CLO
    CLO -- then --> ARC
    ARC --> REP(["JobReport: request numbers<br/>escalated, closed, archived"])
```

</details>

**The SLA clock**, from `workflow_config` (changeable by an ADMIN in Settings):

| Priority | Decide within | Demo mode (`sla-unit: MINUTES`) |
|---|---|---|
| CRITICAL | 8 hours | 8 minutes |
| HIGH | 24 hours | 24 minutes |
| MEDIUM | 48 hours | 48 minutes |
| LOW | 72 hours | 72 minutes |

`sla.dueAt` is fixed at SUBMIT. Changing the settings later affects only requests submitted afterwards.

---

## 8. Login, a protected call, logout

![Sequence: login, a protected call through the JWT filter, logout](workflow-diagrams/07-login-logout.svg)

[Open full size](workflow-diagrams/07-login-logout.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
sequenceDiagram
    autonumber
    actor User as Browser user
    participant UI as React app
    participant F as JwtAuthenticationFilter
    participant API as Controllers + services
    participant DB as MongoDB

    User->>UI: email + password
    UI->>API: POST /api/auth/login (public)
    API->>DB: users.findOne({ email })
    API->>API: BCrypt check, active? (403 ACCOUNT_INACTIVE)
    API->>DB: set lastLoginAt, audit LOGIN_SUCCESS (or LOGIN_FAILED)
    API-->>UI: 200 user + token, Set-Cookie access_token (HttpOnly, SameSite=Lax)

    UI->>F: GET /api/requests (cookie sent automatically)
    F->>F: verify signature, expiry, issuer
    F->>DB: revoked_tokens: is this jti logged out?
    F->>DB: users: still exists and active? role from the DATABASE, not the token
    F->>API: SecurityContext = CurrentUser
    API->>API: URL rule → @PreAuthorize → service checks (owner / assigned / status)
    API-->>UI: 200, list scoped to the user's role

    User->>UI: Log out
    UI->>API: POST /api/auth/logout
    API->>DB: revoked_tokens.insert({ jti, expiresAt }), audit LOGOUT
    API-->>UI: 200, cookie cleared
    Note over DB: the TTL index removes the revoked_tokens row when the token would have expired anyway
```

</details>

A missing, tampered, expired or revoked token never reaches a controller: the filter leaves the request anonymous and the API answers `401` in the common envelope. The React client's interceptor then sends the user back to the login page.

---

## 9. One HTTP call through the backend

What happens to every request, success or error. Example: `POST /api/requests/{id}/approve`.

![One HTTP call through the backend layers and where each error comes from](workflow-diagrams/08-backend-layers.svg)

[Open full size](workflow-diagrams/08-backend-layers.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
flowchart TB
    IN([HTTP request]) --> CORS[CORS check]
    CORS --> JWT["JwtAuthenticationFilter<br/>who is calling?"]
    JWT --> URL{"URL rules<br/>SecurityConfig"}
    URL -- "no token" --> E401["RestAuthenticationEntryPoint<br/>401 envelope"]
    URL -- "wrong role for /api/admin/**" --> E403["RestAccessDeniedHandler<br/>403 envelope"]
    URL -- ok --> CTRL["WorkflowController<br/>@PreAuthorize, @Valid body"]
    CTRL --> SVC["WorkflowService.decide"]
    SVC --> POL["WorkflowPolicy.require<br/>role → scope → archived → status"]
    POL --> MDB[("MongoDB<br/>guarded findAndModify,<br/>$inc slot, audit insert")]
    MDB --> MAP["RequestMapper<br/>+ allowedActions"]
    MAP --> OUT(["200 ApiResponse.ok<br/>{ success, status, message, data }"])
    CTRL -. "validation error" .-> GEH
    SVC -. "ApiException" .-> GEH
    POL -. "ApiException" .-> GEH
    MDB -. "duplicate key, version conflict,<br/>database down" .-> GEH
    GEH["GlobalExceptionHandler"] --> ERR(["4xx / 5xx ApiResponse.error<br/>{ success: false, code, message, errors }"])
```

</details>

Every answer, success or error, has the same envelope: `success, status, code, message, data, errors, timestamp, path`.

---

## 10. The screens, by role

The React routes from `App.jsx`. The menu hides pages from the wrong role, but that is only for a clean UI: the server checks every call again.

![The React screens and who can open them](workflow-diagrams/09-screens.svg)

[Open full size](workflow-diagrams/09-screens.svg)

<details>
<summary>Edit the diagram (Mermaid source)</summary>

```mermaid
flowchart TD
    L["/login<br/>demo accounts"] --> D
    REG["/register<br/>creates a USER"] --> L
    D["/  Dashboard<br/>numbers scoped to the role"]
    D --> RL["/requests  Request list<br/>search, filters, sort and page kept in the URL<br/>USER: own · REVIEWER: assigned · ADMIN: all"]
    RL --> RD["/requests/:id  Request detail<br/>buttons from allowedActions, approve and reject dialogs,<br/>history timeline, SLA badge"]
    RL --> NEW["/requests/new<br/>USER only"]
    RD --> EDIT["/requests/:id/edit<br/>USER only, DRAFT only"]
    NEW --> RD
    EDIT --> RD
    D --> AU["/admin/users<br/>change role, activate / deactivate"]
    D --> AS["/admin/settings<br/>SLA hours, limits, Run jobs now"]
    D --> AA["/admin/audit<br/>search the audit log"]

    classDef user fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef admin fill:#fce4ec,stroke:#ad1457,color:#880e4f
    classDef all fill:#f1f8e9,stroke:#558b2f,color:#33691e
    class NEW,EDIT user
    class AU,AS,AA admin
    class L,REG,D,RL,RD all
```

</details>

Green: everyone (after login, for the inner pages). Blue: USER only. Pink: ADMIN only.

What each role sees on the **Request detail** page, from `allowedActions`:

| Status | USER (owner) | REVIEWER (assigned) | ADMIN |
|---|---|---|---|
| DRAFT | Edit, Delete, Submit | — | — |
| PENDING | — | Approve, Reject | Reassign |
| ESCALATED | — | — (BR-08) | Approve, Reject |
| APPROVED / REJECTED | — | — | Close |
| CLOSED | — | — | Archive |
| archived or deleted | — | — | — |

---

## 11. Which collections each action writes

| Action | `requests` | `users` | `counters` | `audit_logs` | `revoked_tokens` |
|---|---|---|---|---|---|
| register | | insert | | `USER_REGISTERED` | |
| login | | `lastLoginAt` | | `LOGIN_SUCCESS` / `LOGIN_FAILED` | |
| logout | | | | `LOGOUT` | insert (TTL) |
| create request | insert | | `$inc seq` | `REQUEST_CREATED` | |
| edit / delete DRAFT | update | | | `REQUEST_UPDATED` / `REQUEST_DELETED` | |
| submit | DRAFT → PENDING | creator `activeRequestCount + 1` | | `REQUEST_SUBMITTED` | |
| approve / reject | → APPROVED / REJECTED | creator `activeRequestCount − 1` | | `REQUEST_APPROVED` / `REQUEST_REJECTED` | |
| reassign | `assignedReviewer` | | | `REQUEST_REASSIGNED` | |
| close / archive | → CLOSED / `archived` | | | `REQUEST_CLOSED` / `REQUEST_ARCHIVED` | |
| escalate (SYSTEM) | → ESCALATED, `sla.breached` | | | `REQUEST_ESCALATED` | |
| change role / status (ADMIN) | | `role` / `active` | | `USER_ROLE_CHANGED` / `USER_STATUS_CHANGED` | |
| change settings (ADMIN) | | | | `CONFIG_UPDATED` (+ `workflow_config` updated) | |

The collections and how they link are drawn in Stage 2, [docs/collections-diagram.md](../stage-02-mongodb-crud-aggregation-indexing/docs/collections-diagram.md).
