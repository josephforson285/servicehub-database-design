# 05 · Physical Design

**Previous:** [04 Logical model](04-logical-model.md) · **Next:** [06 Metric definitions](06-metrics-definitions.md)

PostgreSQL 16 implementation of the operational model and analytics star.  

---

## 1. Types and constraints

| Logical concept  | PostgreSQL type           |
| ---------------- | ------------------------- |
| Surrogate key    | `BIGSERIAL`               |
| Closed value set | `VARCHAR(n)` + `CHECK`    |
| SLA duration     | `INTEGER` minutes         |
| Timestamp        | `TIMESTAMP` stored in UTC |
| Rate             | `NUMERIC(5,4)`            |

`TIMESTAMP` is retained for compatibility with the starter `LocalDateTime` entities, so all containers must write UTC.

Important temporal checks:

```sql
CHECK (first_response_at IS NULL OR first_response_at >= created_at)
CHECK (resolved_at IS NULL OR resolved_at >= created_at)
CHECK (closed_at IS NULL OR resolved_at IS NULL OR closed_at >= resolved_at)
```

Indexes cover common filters and foreign keys. The main operational partial index is:

```sql
CREATE INDEX idx_requests_open_due
ON service_requests (resolution_due_at)
WHERE status IN ('OPEN', 'ASSIGNED', 'IN_PROGRESS');
```

---

## 2. Schema and loading

| Schema      | Contains                                    |
| ----------- | ------------------------------------------- |
| `public`    | Operational tables                          |
| `analytics` | Star schema, serving views and pipeline log |


---

## 3. Analytics star

**Grain:** one row per request in `fact_service_request`.

**Type:** accumulating snapshot, updated as the request reaches lifecycle milestones.

![ServiceHub analytics star — six conformed dimensions around fact_service_request](img/analytics-star.png)

*Eleven foreign keys. `dim_date` is referenced five times, once per milestone;
`dim_user` twice, as requester and agent.*

The star uses six conformed dimensions:

* `dim_date`
* `dim_user`
* `dim_department`
* `dim_category`
* `dim_priority`
* `dim_status`

`dim_date` is role-playing across request milestones, while `dim_user` is used for requester and agent roles.

All fact dimension keys are `NOT NULL`; unavailable values use the `-1` member.

The design remains a **star** schema.

Useful dimension attributes include:

| Attribute        | Purpose                                  |
| ---------------- | ---------------------------------------- |
| `priority_rank`  | Correct business sorting                 |
| `is_open`        | Central definition of backlog            |
| `is_working_day` | Supports future business-hours SLA logic |

<!-- ### Not included

* No SLA-policy dimension: historical targets are frozen on the fact.
* No request-count column: one row per request means `COUNT(*)` is sufficient.

### Generated columns

Date keys, elapsed durations and simple derived values are generated from stored timestamps.

SLA outcome logic remains in the tested pipeline implementation rather than being duplicated in SQL. -->

---

## 4. Serving views

| View                         | Purpose                               |
| ---------------------------- | ------------------------------------- |
| `v_headline_kpis`            | Overall KPIs                          |
| `v_sla_compliance`           | Response and resolution SLA grid      |
| `v_volume_by_category`       | Request volume by category/department |
| `v_volume_by_status`         | Workflow counts                       |
| `v_arrival_trend_weekly`     | Weekly arrivals                       |
| `v_resolution_trend_weekly`  | Weekly resolution metrics             |
| `v_resolution_trend_monthly` | Monthly resolution metrics            |
| `v_backlog_aging`            | Open-request ageing and breaches      |
| `v_agent_workload`           | Agent workload and performance        |
| `v_breached_open_requests`   | Current overdue queue                 |

Views keep metric definitions centralized and avoid a second serving-layer load.

