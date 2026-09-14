# 01 · Glossary

**Previous:** [00 Requirements](00-requirements.md) · **Next:** [02 Business rules](02-business-rules.md)

Terms used consistently across the schema, Java, Python & tests.

---

## Core

| Term                  | Meaning                                                 |
| --------------------- | ------------------------------------------------------- |
| **Request**           | One unit of work — “ticket”                |
| **Requester / Agent** | User who raises / handles a request                     |
| **Category**          | Request type; drives routing and SLA                    |
| **Priority**          | Urgency level             |
| **Department**        | Team responsible for a category, assigned automatically |
| **Transition**        | Recorded change from one status to another              |

## SLA

| Term                 | Meaning                                                             |
| -------------------- | ------------------------------------------------------------------- |
| **SLA policy**       | Response and resolution targets for one `(category, priority)` pair |
| **Response clock**   | `created_at` → `first_response_at`                                  |
| **Resolution clock** | `created_at` → `resolved_at`                                        |
| **Due time**         | `created_at + target`            |
| **MET**              | Completed on or before due time                                     |
| **BREACHED**         | Completed late or still running after due time                      |
| **PENDING**          | Still running and not yet due                                       |
| **Compliance rate**  | `MET / (MET + BREACHED)`. `PENDING`  excluded                        |
| **Backlog**          | Requests in `OPEN`, `ASSIGNED` or `IN_PROGRESS`                     |

Three SLA outcomes are needed because a missing completion timestamp can mean either **PENDING** or **BREACHED**, depending on the due time.

**Resolved ≠ Closed:** `RESOLVED` means the work is complete; `CLOSED` means the request is formally closed.

## Analytics

| Term            | Meaning                                                                 |
| --------------- | ----------------------------------------------------------------------- |
| **Grain**       | What one row represents; `fact_service_request` has one row per request |
| **Cohort**      | Timestamp used to group a metric, e.g. `created_at` or `resolved_at`    |
| **Measured at** | Time at which an SLA status is evaluated                                |

---

## Naming conflicts to resolve

Use the brief's terminology as canonical.

| Concept       | Starter                                  | Canonical          |
| ------------- | ---------------------------------------- | ------------------ |
| First status  | `SUBMITTED`                              | `OPEN`             |
| IT category   | `IT`                                     | `IT_SUPPORT`       |
| HR category   | `HR`                                     | `HR_REQUEST`       |
| Admin role    | `MANAGER`                                | `ADMIN`            |
| Employee role | `EMPLOYEE`                               | `USER`             |
| Display name  | `name` / `fullName`                      | `full_name`        |
| SLA target    | `response_hours` / `response_time_hours` | `response_minutes` |

These  must be aligned across seed data, schema and pipeline code.

<!-- ## Avoid ambiguous terms

Avoid **ticket owner**, using **closed** to mean resolved, treating **SLA** as one number, confusing response time with resolution time, and out-of-scope terms such as **project**, **sprint** or **board**. -->
