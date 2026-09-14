# 02 · Business Rules

**Previous:** [01 Glossary](01-glossary.md) · **Next:** [03 Conceptual model](03-conceptual-model.md)

Rules that must always hold.

---

| ID    | Rule                                                | Enforced by                        |
| ----- | --------------------------------------------------- | ---------------------------------- |
| BR-01 | User emails are unique                              | `UNIQUE users.email`               |
| BR-02 | Role is `ADMIN`, `AGENT` or `USER`                  | `CHECK`                            |
| BR-03 | Department names are unique                         | `UNIQUE departments.name`          |
| BR-04 | Each category maps to one department                | PK on `category_routing.category`  |
| BR-05 | Every `(category, priority)` pair has an SLA policy | Composite FK + load validation     |
| BR-06 | Response target < resolution target                 | `CHECK`                            |
| BR-07 | Departments are deactivated, not deleted            | `is_active` + `ON DELETE RESTRICT` |


## Raising a request

| ID    | Rule                                                     | Enforced by       |
| ----- | -------------------------------------------------------- | ----------------- |
| BR-08 | Department is derived from category                      | App               |
| BR-09 | New requests start in `OPEN`                             | Default + `CHECK` |
| BR-10 | Requester, category, priority and title are required     | `NOT NULL`        |
| BR-11 | Response and resolution due times are stored at creation | App + `NOT NULL`  |
| BR-12 | Agent is optional until assignment                       | Nullable FK       |

---

## Workflow

| ID    | Rule                                                            | Enforced by |
| ----- | --------------------------------------------------------------- | ----------- |
| BR-13 | Only valid status transitions are allowed                       | App         |
| BR-14 | Every transition records old status, new status, actor and time | App         |
| BR-15 | Request timestamps must remain chronologically valid            | `CHECK`     |

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> ASSIGNED
    ASSIGNED --> IN_PROGRESS
    IN_PROGRESS --> RESOLVED
    RESOLVED --> CLOSED
    IN_PROGRESS --> ASSIGNED: reassigned
    RESOLVED --> IN_PROGRESS: reopened
```

<!-- All other transitions are rejected, including `OPEN → CLOSED`. -->

| Transition               | Timestamp / Effect                            |
| ------------------------ | --------------------------------------------- |
| Creation                 | `created_at`            |
| `OPEN → ASSIGNED`        | `assigned_at`                                 |
| `ASSIGNED → IN_PROGRESS` | `first_response_at`     |
| `IN_PROGRESS → RESOLVED` | `resolved_at`         |
| `RESOLVED → CLOSED`      | `closed_at`                                   |
| `IN_PROGRESS → ASSIGNED` | Reassignment, clocks do not restart           |
| `RESOLVED → IN_PROGRESS` | Clear `resolved_at`, resolution clock resumes |

---

## SLA

| ID    | Rule                                                                 |
| ----- | -------------------------------------------------------------------- |
| BR-16 | Due times are fixed at creation                                      |
| BR-17 | Response and resolution SLAs are measured separately                 |
| BR-18 | Reopening clears `resolved_at` but keeps the original due time       |
| BR-19 | Reassignment does not restart SLA clocks                             |
| BR-20 | Completed exactly at due time is `MET`; still running is `PENDING`   |
| BR-21 | Still running after due time is `BREACHED`                           |
| BR-22 | Compliance = `MET / (MET + BREACHED)`; `PENDING` excluded            |
| BR-23 | SLA uses wall-clock time, including nights and weekends   |

Open requests must still be evaluated against SLA due times, otherwise overdue unresolved requests disappear from compliance reporting.

## Access

| ID    | Rule                                       |
| ----- | ------------------------------------------ |
| BR-24 | `USER` sees only their own requests        |
| BR-25 | `AGENT` sees requests for their department |
| BR-26 | `ADMIN` sees all requests                  |
| BR-27 | Only `AGENT` or `ADMIN` may change status  |

`users.department_id` should be a foreign key rather than free text to avoid access-control errors.

## Analytics

| ID    | Rule                                                            |
| ----- | --------------------------------------------------------------- |
| BR-28 | Aggregates derive from `fact_service_request`                   |
| BR-29 | Arrivals use `created_at`; resolution metrics use `resolved_at` |
| BR-30 | Resolution-time metrics use resolved requests only              |
| BR-31 | Compliance with no decided requests is `NULL`, not `0`          |
| BR-32 | Each pipeline run records status and row counts                 |

Resolution-time metrics should be shown with backlog/SLA metrics so unresolved slow requests are not hidden.

---

## Not implemented

<!-- SLA clock pausing · auto-escalation · status-change email · priority changes mid-flight · duplicate-request merging. -->
