# 04 · Logical Model

**Previous:** [03 Conceptual model](03-conceptual-model.md) · **Next:** [05 Physical design](05-physical-design.md)

Logical relations, attributes, keys, nullability and integrity rules. PostgreSQL types are defined.

**PK** = primary key · **AK** = alternate key · **FK** = foreign key.
All timestamps are stored in **UTC**.

---

## Relations

### `departments`

 
### `category_routing`

 

### `sla_policies`
 

### `users`

### `service_requests`
 
### `request_events`
 
---

## Diagram

![ServiceHub operational schema — six tables, eight foreign keys](img/oltp-schema.png)

*`service_requests` reaches its SLA policy by composite foreign key on
`(category, priority)` — no extra column, and the pair cannot drift.*

---

## Normalisation

The operational model is **3NF**.

---

## Deliberate denormalisation

`response_due_at` and `resolution_due_at` are stored even though they can be calculated.

This preserves the SLA policy that applied when the request was created. Later policy changes must not alter historical SLA results.

Therefore, due times are calculated once at creation and never recomputed.

---

## Key decisions

* Surrogate keys are used except for `category_routing`, where `category` is the natural key.
* `service_requests` references `sla_policies` through the composite `(category, priority)` key.
* A separate `sla_policy_id` is unnecessary because category and priority already identify the policy.

---

## Nullability

| Column                           | Null means                    |
| -------------------------------- | ----------------------------- |
| `department_id`                  | Not yet routed                |
| `assigned_to_id` / `assigned_at` | Not yet assigned              |
| `first_response_at`              | No response yet               |
| `resolved_at`                    | Not resolved or reopened      |
| `closed_at`                      | Not closed                    |
| `users.department_id`            | User belongs to no department |
| `from_status`                    | Creation event                |
| `actor_id`                       | System-generated transition   |

A null `first_response_at` is evaluated with `response_due_at` to distinguish **PENDING** from **BREACHED**.

---

## Referential integrity

`request_events → service_requests` uses `CASCADE` because events have no meaning without their request.

Other relationships use `RESTRICT`. Requests are closed rather than deleted, while users and departments are deactivated.

---

## Conceptual-to-logical mapping

| Conceptual entity | Relation           |
| ----------------- | ------------------ |
| Person            | `users`            |
| Department        | `departments`      |
| Routing Rule      | `category_routing` |
| SLA Policy        | `sla_policies`     |
| Request           | `service_requests` |
| Status Event      | `request_events`   |

Roles remain in one `users` table because they differ in permissions, not stored identity attributes.

---
