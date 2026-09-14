# 06 · Metric Definitions

**Previous:** [05 Physical design](05-physical-design.md)

Definitions for every dashboard metric. If implementations disagree, these rules are authoritative.

 
---

## 1. SLA clocks

Both clocks start at `created_at` and are measured independently.

| Clock      | Stops at            | Target               |
| ---------- | ------------------- | -------------------- |
| Response   | `first_response_at` | `response_minutes`   |
| Resolution | `resolved_at`       | `resolution_minutes` |

Targets come from the matching `(category, priority)` SLA policy.

`due_at = created_at + target`

Due times are stored at creation and not recomputed.

## 2. SLA outcome

| Outcome    | Condition                                      |
| ---------- | ---------------------------------------------- |
| `MET`      | Completed on or before due time                |
| `BREACHED` | Completed late or still running after due time |
| `PENDING`  | Still running and not yet due                  |

A request completed exactly at due time is `MET`. A request still running exactly at due time remains `PENDING`.

`PENDING` is required to distinguish requests that are not yet due from overdue requests with no completion timestamp.

## 3. Compliance rate

```text
compliance_rate = MET / (MET + BREACHED)
```

`PENDING` is excluded.

If no requests have a final verdict, compliance is `NULL`, not `0`.

Compliance is reported separately for response and resolution SLA, overall and by category/priority.

## 4. Resolution time

Calculated only for resolved requests:

`resolved_at - created_at`

Reported as:

* mean
* median
* p90
* maximum

Resolution time should be interpreted alongside SLA compliance and backlog because unresolved requests are excluded.

## 5. Backlog ageing

Backlog includes requests in:

`OPEN`, `ASSIGNED`, `IN_PROGRESS`

Age is:

`measured_at - created_at`

Buckets:

* `<1d`
* `1–3d`
* `3–7d`
* `7–30d`
* `>30d`

Each bucket also reports how many requests are already breaching SLA.

## 6. Trends

| Series      | Grouped by    | Purpose            |
| ----------- | ------------- | ------------------ |
| Arrivals    | `created_at`  | Requests received  |
| Resolutions | `resolved_at` | Requests completed |

`backlog_trend` tracks arrivals, closures and the resulting backlog.

Weeks start on Monday and must be bucketed consistently between Python and PostgreSQL.

## 7. Headline KPIs

The dashboard reports:

* `total_requests`
* `open_requests`
* `resolved_requests`
* `closed_requests`
* `avg_resolution_hours`
* `response_sla_compliance_rate`
* `resolution_sla_compliance_rate`
* `breached_requests`

Response and resolution compliance remain separate because they measure different SLA clocks.

## 8. Simplifications

| Simplification          | Rule                       |
| ----------------------- | -------------------------- |
| Wall-clock SLA          | Nights and weekends count  |
| SLA clocks do not pause | Waiting time still counts  |
| First response          | Entry into `IN_PROGRESS`   |
| Reopened requests       | Keep original `created_at` |

These assumptions remain fixed unless the open SLA-policy questions are changed.
