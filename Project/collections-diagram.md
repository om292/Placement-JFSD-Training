# Collections and Relations (the project's "ER diagram")

The approval workflow stores everything in **6 collections** in the `approval_workflow` database. This page shows each collection's fields, what is **embedded** inside a document, and how collections **refer** to each other. It is the MongoDB version of an ER diagram. The design and the reasons behind it are in Stage 1, [03-database-design.md](../../stage-01-requirements-db-design/docs/03-database-design.md).

| Collection | Sample documents | Loaded from | What it holds |
|---|---|---|---|
| `users` | 7 | `data/users.json` | accounts: 1 ADMIN, 2 REVIEWERs, 4 USERs |
| `requests` | 13 | `data/requests.json` | approval requests, each with its own history |
| `audit_logs` | 61 | `data/audit_logs.json` | who did what and when (append-only) |
| `workflow_config` | 1 | `data/workflow_config.json` | settings: SLA hours, limits, auto-close days |
| `counters` | 1 | `data/counters.json` | the last request number used per year |
| `revoked_tokens` | 0 | (none) | logged-out login tokens; filled at logout (Stage 5), deleted automatically by a TTL index |

`revoked_tokens` has no sample file on purpose: it starts empty. Stage 2 creates it in `scripts/07-indexes.js` (its indexes) and in the delete examples of [00-crud-basics.md](00-crud-basics.md).

## Why each collection exists

Each collection answers one question the application must answer. If you removed it, something would break or become impossible.

| Collection | Why it exists (its job) | Without it | Written when | Read when |
|---|---|---|---|---|
| `users` | Knows **who** can log in, with which **role**, and whether the account is active. Also keeps each USER's count of open requests (the active-request limit). | No login, no roles, no way to say who created or decided a request. | register; ADMIN changes role or status; login (`lastLoginAt`); submit / decide (`activeRequestCount`) | every API call (the security filter re-reads the role); login; choosing a reviewer |
| `requests` | The **heart of the system**: the thing being approved, its current status, and its whole story (SLA, decision, history) in one document. | There is nothing to approve. | create, edit, delete, submit, approve, reject, close, archive; the SYSTEM jobs | every list, the detail page, the dashboard, the jobs |
| `audit_logs` | A permanent, **never-changing** record of who did what and when, across the whole system: requests, logins, user changes, settings. | Nobody can answer "who changed this, and when?". Logins and settings changes would leave no trace at all, because they are not part of any request. | after every important action (append-only: never updated, never deleted) | the ADMIN audit page; investigations |
| `workflow_config` | **Settings an ADMIN can change without a new release**: SLA hours per priority, the active-request limit, auto-close and archive days. | These numbers would be hard-coded in Java, and every change would need a developer and a redeploy. | ADMIN saves Settings | every SUBMIT (SLA and limit); every job run (close and archive days) |
| `counters` | Gives **short, sequential, readable request numbers** (`REQ-2026-000014`) without duplicates. MongoDB has no auto-increment. | Numbers from `countDocuments() + 1` would repeat when two users create at the same moment; `ObjectId`s are unique but unreadable for people. | each new request (atomic `$inc`) | each new request |
| `revoked_tokens` | Makes **logout** work. A JWT stays valid until it expires, so the server keeps a short list of tokens that were logged out. A TTL index deletes each entry when its token would have expired anyway. | A stolen or logged-out token would keep working until it expires. | logout | every API call (the security filter checks it) |

**Why `history` is not a collection of its own** but `audit_logs` is: `history` holds only status changes of one request, is small (at most 6 entries) and is always shown with that request, so it lives inside it. `audit_logs` covers everything (also logins and settings), grows forever and must never change, so it gets its own collection.

---

## The diagram

**How to read it**

- A **box** is a collection (UPPER CASE) or an object embedded inside a document (lower case, e.g. `request_history_entry`).
- A **solid line** means **embedded**: the data is stored *inside* the parent document. No join is needed.
- A **dashed line** means **reference**: a field holds the `_id` (or another key) of a document in another collection. Reading the other side needs a second query or a `$lookup`.
- The symbols at the line ends are the counts: `||` exactly one, `o|` zero or one, `|{` one or more, `o{` zero or more.
- Each line's label starts with its **type**: `1:1` or `1:M`. The one **M:M** relation (users ↔ requests) is the pair of lines that meet at `request_history_entry`; see [the M:M explanation](#11-1m-and-mm-in-this-project).
- `PK` = primary key (`_id`), `FK` = holds a reference, `UK` = unique index.


![Collections and relations of the approval workflow: users, requests, audit_logs, workflow_config, counters, revoked_tokens](collections-diagram.svg)

The picture above is the file [collections-diagram.svg](collections-diagram.svg) next to this page. Open it on its own and zoom in to read the field names; it works in any browser or image viewer.

<details>
<summary><b>Edit the diagram</b> (Mermaid source)</summary>

The image was made from this Mermaid code. To change the diagram: edit the code, paste it into https://mermaid.live, then use <b>Actions → SVG</b> to download it and replace <code>collections-diagram.svg</code>. Viewers with Mermaid support (GitHub, IntelliJ, VS Code with the "Markdown Preview Mermaid Support" extension) also draw it directly from the code below.

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        string name
        string email UK "stored lowercase"
        string passwordHash "BCrypt, never returned"
        string role "USER, REVIEWER, ADMIN"
        bool active
        int activeRequestCount "PENDING + ESCALATED"
        date lastLoginAt
        date createdAt
        date updatedAt
        long version
    }

    REQUESTS {
        ObjectId _id PK
        string requestNo UK "REQ-2026-000001"
        string title
        string description
        string category "FINANCE, IT, HR, PROCUREMENT, GENERAL"
        string priority "LOW, MEDIUM, HIGH, CRITICAL"
        string status "DRAFT ... CLOSED"
        object createdBy FK "embedded user_ref"
        object assignedReviewer FK "embedded user_ref, null for DRAFT"
        date submittedAt
        object sla "embedded"
        date escalatedAt
        object decision "embedded, null until decided"
        date closedAt
        bool archived
        date archivedAt
        bool deleted "soft delete"
        date deletedAt
        array history "embedded entries"
        date createdAt
        date updatedAt
        long version
    }

    user_ref {
        ObjectId userId FK "users._id"
        string name "copy of users.name"
    }

    request_sla {
        date dueAt "submittedAt + slaHours"
        bool breached
        date breachedAt
    }

    request_decision {
        string outcome "APPROVED, REJECTED"
        object by FK "userId, name, role"
        string reason
        date at
    }

    request_history_entry {
        string action "CREATED, SUBMITTED, APPROVED ..."
        string fromStatus
        string toStatus
        object performedBy FK "userId, name, role; userId null for SYSTEM"
        string remarks
        date at
    }

    AUDIT_LOGS {
        ObjectId _id PK
        string action "REQUEST_APPROVED, LOGIN_SUCCESS ..."
        object actor FK "userId, email, role"
        string entityType "USER, REQUEST, CONFIG, AUTH"
        string entityId "requestNo, user id or WORKFLOW"
        object details "free-form"
        date at
    }

    WORKFLOW_CONFIG {
        string _id PK "WORKFLOW"
        object slaHours "CRITICAL 8, HIGH 24, MEDIUM 48, LOW 72"
        int maxActiveRequestsPerUser
        int autoCloseAfterDays
        int archiveAfterDays
        int escalationCheckMinutes
        object updatedBy FK "userId, name"
        date updatedAt
        long version
    }

    COUNTERS {
        string _id PK "requestNo-2026"
        long seq "last number used"
    }

    REVOKED_TOKENS {
        ObjectId _id PK
        string jti UK "token id"
        ObjectId userId FK "users._id"
        date revokedAt
        date expiresAt "TTL index deletes the row"
    }

    REQUESTS ||--|| user_ref : "1:1 · createdBy (embedded)"
    REQUESTS ||--o| user_ref : "1:1 · assignedReviewer (embedded)"
    REQUESTS ||--o| request_sla : "1:1 · sla (embedded)"
    REQUESTS ||--o| request_decision : "1:1 · decision (embedded)"
    REQUESTS ||--|{ request_history_entry : "1:M · history[] (embedded)"

    USERS ||..o{ user_ref : "1:M · createdBy / assignedReviewer userId"
    USERS |o..o{ request_decision : "1:M · decision.by.userId"
    USERS |o..o{ request_history_entry : "1:M · performedBy.userId"
    USERS |o..o{ AUDIT_LOGS : "1:M · actor.userId"
    REQUESTS ||..o{ AUDIT_LOGS : "1:M · entityId = requestNo"
    USERS ||..o{ REVOKED_TOKENS : "1:M · userId"
    USERS |o..o{ WORKFLOW_CONFIG : "1:1 in practice · updatedBy.userId"
    WORKFLOW_CONFIG ||..o{ REQUESTS : "1:M · slaHours copied at SUBMIT"
    COUNTERS ||..o{ REQUESTS : "1:M · seq gives requestNo"
```

</details>

---

## Every relation, one row each

**Type** is the cardinality: **1:1** (one to one), **1:M** (one to many) or **M:M** (many to many), read from left to right in the "Relation" column. The next section explains each type with an example.

| # | Relation | Type | Field | Kind | Count | Example in the data |
|---|---|---|---|---|---|---|
| 1 | users → requests (creator) | **1:M** | `requests.createdBy` `{ userId, name }` | **extended reference** (id + a copy of the name) | each request has exactly 1 creator; a user has 0..many | Asha created 5 requests; reviewers and the admin created none |
| 2 | users → requests (reviewer) | **1:M** | `requests.assignedReviewer` `{ userId, name }` | extended reference, `null` while DRAFT | a request has 0..1 reviewer at a time; a reviewer has 0..many | Ravi 5, Meena 5; the 3 DRAFTs have none |
| 3 | users → requests (decider) | **1:M** | `requests.decision.by.userId` | reference inside an embedded object | a request is decided 0..1 times; a person decides 0..many | 000008 was decided by Priya (ADMIN) |
| 4 | requests → SLA | **1:1** | `requests.sla` | **embedded** object | 0..1: `null` until SUBMIT | |
| 5 | requests → decision | **1:1** | `requests.decision` | **embedded** object | 0..1: `null` until decided | 7 of 13 requests are decided |
| 6 | requests → history entries | **1:M** | `requests.history[]` | **embedded** array | 1..6 entries per request (always at least CREATED) | 000001 has 5 entries |
| 7 | users → history entries | **1:M** | `history[].performedBy.userId` | reference inside an embedded array; `null` for SYSTEM | an entry has 0..1 user; a user performs 0..many | 000001: 2 of its 5 entries were done by SYSTEM |
| 8 | users ↔ requests (who worked on what) | **M:M** | through `history[].performedBy` | the embedded array acts as the "junction table" | a request is handled by many people; a person handles many requests | 000012 was handled by Asha, Meena and Priya; Asha appears in 5 requests |
| 9 | users → audit entries | **1:M** | `audit_logs.actor.userId` | reference; `null` for SYSTEM and failed logins | an entry has 0..1 user; a user has 0..many entries | 8 entries have no user |
| 10 | requests → audit entries | **1:M** | `audit_logs.entityType` + `entityId` | **polymorphic** link: `entityType` says which collection (`REQUEST` + requestNo, `USER` + user id as text, `CONFIG` + `"WORKFLOW"`) | an entry points to 0..1 record; a request has 1..many entries | 000008 has 5 audit entries |
| 11 | users → revoked tokens | **1:M** | `revoked_tokens.userId` | reference | a token belongs to 1 user; a user has 0..many | (empty until Stage 5) |
| 12 | users → settings | **1:M in the model, 1:1 in practice** | `workflow_config.updatedBy.userId` | extended reference | there is only one settings document | last changed by Priya |
| 13 | settings → requests | **1:M, value copied** | `requests.sla.dueAt` from `workflow_config.slaHours` | **value copied** at SUBMIT, no stored link | one config sets the deadline of many requests | changing the config later does not move existing deadlines |
| 14 | counter → requests | **1:M, value generated** | `requests.requestNo` from `counters.seq` | **value generated** by an atomic `$inc`, no stored link | one counter per year numbers many requests | counter at 13 = last number REQ-2026-000013 |

---

## 1:1, 1:M and M:M in this project

| Type | Meaning | Example here | How MongoDB stores it | In the diagram (line ends) |
|---|---|---|---|---|
| **1:1** | one A has at most one B, and one B belongs to one A | a request and its **decision** | **embedded object** inside the request (`decision: {...}`): no second collection, no join | `\|\|` on one side, `o\|` (zero or one) on the other |
| **1:M** | one A has many B; each B belongs to one A | a user and the requests they **created** | a **reference** on the "many" side: each request stores `createdBy.userId` | `\|\|` on the "one" side, `o{` (zero or more) or `\|{` (one or more) on the "many" side |
| **1:M** (embedded) | one A has many small B that are always read with A | a request and its **history** entries | an **embedded array** inside the "one" side (`history: [...]`) | `\|{` on the entries' side |
| **M:M** | one A has many B, and one B has many A | **users and requests**: a request is handled by several people, a person handles several requests | no separate collection: the embedded `history` array pairs one request with one user per entry, exactly like a junction table in SQL | not drawn as one line: it is the combination of lines 6 and 7 (request → history entries ← users) |

**Rules of thumb you can reuse in your own FSD project**

- **1:1** → embed it, unless the part is big or read on its own.
- **1:M with few "many"** (a handful, always shown with the parent) → embed an array: `history`.
- **1:M with many or unbounded "many"** → store a reference on the "many" side: `requests.createdBy.userId`, `audit_logs.actor.userId`.
- **M:M** → in SQL you need a junction table. In MongoDB, either store an array of ids on one side (e.g. a course with `studentIds: [...]`), or, as here, an array of small objects that also carry details of the link (who, what, when).

**Why reviewer ↔ request is 1:M, not M:M:** a request has **one** reviewer at a time. Reassigning replaces it, and only the audit log remembers the previous one. If a request could have several reviewers at once (a panel), it would become M:M and `assignedReviewer` would become an array.

---

## Embed or reference: why each choice

| Data | Choice | Why |
|---|---|---|
| a request's `history` | **embed** | small (at most 6 entries), always shown with the request, changes together with the status in one atomic update |
| a request's `sla` and `decision` | **embed** | one per request, part of its state |
| the creator and the reviewer | **extended reference** (`userId` + `name`) | lists show the name without a join; the `userId` is the real link, used for filters ("my requests") and joins |
| audit entries | **separate collection** | they grow forever, cover users, logins and config too, and must never change: embedding them would make request documents grow without limit |
| revoked tokens | **separate collection with a TTL index** | they must disappear by themselves when the token expires |
| the request-number sequence | **counters collection** | MongoDB has no auto-increment; one document with `$inc` gives unique, ordered numbers |

**SQL comparison.** In SQL the same design needs 7 tables (`users`, `requests`, a separate `request_history` with a foreign key to `requests`, `audit_logs`, `workflow_config`, `counters`, `revoked_tokens`) and joins to show one request with its history and people. In MongoDB, one `findOne` on `requests` returns the request **with** its SLA, decision, history and the people's names.

---

## Check the relations yourself

Load the data (`mongosh scripts/00-reset-data.js`), then `use approval_workflow`.

**Follow a reference by hand** (two queries): a request, then its creator's account.
```js
const r = db.requests.findOne({ requestNo: "REQ-2026-000003" }, { createdBy: 1 })
db.users.findOne({ _id: r.createdBy.userId }, { _id: 0, name: 1, email: 1, active: 1 })
```
**Result:** `{ name: 'Asha Nair', email: 'asha@approvalflow.test', active: true }`

**Follow it with `$lookup`** (one query, the "join"):
```js
db.requests.aggregate([
  { $match: { requestNo: "REQ-2026-000003" } },
  { $lookup: { from: "users", localField: "assignedReviewer.userId", foreignField: "_id", as: "reviewer" } },
  { $project: { _id: 0, requestNo: 1, reviewerEmail: { $first: "$reviewer.email" } } }
])
```
**Result:** `{ requestNo: 'REQ-2026-000003', reviewerEmail: 'ravi.reviewer@approvalflow.test' }`

**One-to-many, from the "one" side:** how many requests each user created (users with none show 0).
```js
db.users.aggregate([
  { $lookup: { from: "requests", localField: "_id", foreignField: "createdBy.userId", as: "created" } },
  { $project: { _id: 0, name: 1, role: 1, requests: { $size: "$created" } } },
  { $sort: { requests: -1, name: 1 } }
])
```
**Result:** Asha Nair 5, Karthik Raj 4, Divya Menon 3, Suresh Babu 1, then Meena Iyer, Priya Sharma and Ravi Kumar with 0 (they review; they do not create).

**The polymorphic audit link:** the audit trail of one request, matched by `requestNo`.
```js
db.audit_logs.find({ entityType: "REQUEST", entityId: "REQ-2026-000003" }, { _id: 0, action: 1, "actor.email": 1, at: 1 }).sort({ at: 1 })
```
**Result:** `REQUEST_CREATED` and `REQUEST_SUBMITTED`, both by asha@approvalflow.test.

**Integrity check: no broken references.** Every `createdBy.userId` must exist in `users`:
```js
db.requests.aggregate([
  { $lookup: { from: "users", localField: "createdBy.userId", foreignField: "_id", as: "u" } },
  { $match: { u: { $size: 0 } } },
  { $count: "brokenCreatorLinks" }
])
```
**Result:** no output: there are no broken links. (MongoDB does not enforce foreign keys like SQL does, so this kind of check, and careful application code, is how references stay correct. That is also why users are **deactivated**, never deleted: deleting Asha would break 5 requests.)
