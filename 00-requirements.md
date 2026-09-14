# 00 · Requirements

**Next:** [01 Glossary](01-glossary.md)

What the data must store and answer, traced to the source requirements.


**Scope:** request creation, auto-routing, status workflow, dual SLA clocks, dashboard metrics and role-based visibility.

**Out of scope :**  

<!-- **Stretch:** status-change email and auto-escalation. -->

---

## Operational

| ID    | Requirement                                                                |
| ----- | -------------------------------------------------------------------------- |
| DR-01 | Raise a request with title and description                                 |
| DR-02 | Category: `IT_SUPPORT`, `FACILITIES`, `HR_REQUEST`                         |
| DR-03 | Priority: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`                              |
| DR-04 | Auto-route requests to a department from category                          |
| DR-05 | Status flow: `OPEN` → `ASSIGNED` → `IN_PROGRESS` → `RESOLVED` → `CLOSED`   |
| DR-06 | Reject invalid status transitions                          |
| DR-07 | Each **(category, priority)** pair has response and resolution SLA targets |
| DR-08 | Record when first responded to, distinctly from resolved                      |
| DR-09 | Record closure time separately from resolution                             |
| DR-10 | Requests may be assigned to an agent                                       |
| DR-11 | One role per user: `ADMIN`, `AGENT`, `USER`                                |
| DR-12 | `USER` sees own requests; `AGENT` sees their department's                  |
| DR-13 | Requests exceeding either SLA target are identifiable as **breached**      |
| DR-14 | Every transition recorded with who and when              |

¹ DR-14 supports DR-06 by making status-transition enforcement auditable.  

## Analytical

| ID       | Question the data must answer                               |
| -------- | ----------------------------------------------------------- |
| AR-01    | How many requests, by category, priority, status, department? |
| AR-02/03 | Response/resolution SLA compliance by category and priority |
| AR-04    | Typical resolution time — mean, median, p90?                       |
| AR-05    | Which requests breached SLA, and by how long?               |
| AR-06    | Weekly/monthly trends in resolution time and compliance     |
| AR-07    | How old is the backlog, and how much is already breaching?                |
| AR-08    | Agent workload and performance                              |
| AR-09    | Do dashboard figures match pipeline figures? ²              |


## Non-functional

| ID     | Requirement                                        | Why                                                       |
| ------ | -------------------------------------------------- | --------------------------------------------------------- |
| NFR-01 | Store timestamps in **UTC**                        | Prevent timezone-dependent SLA errors                     |
| NFR-02 | SLA targets use **minutes**                        | Supports targets such as 15-minute CRITICAL response      |
| NFR-03 | Database rejects contradictory rows                | Keeps invariants consistent across Java, Python and tests |
| NFR-04 | Separate analytics from application tables         |                             |
| NFR-05 | Demo data reproducible from a fixed seed           | Dashboard figures must be reproducible                    |
| NFR-06 | Historical SLA verdicts survive later policy edits |                                |



---

## Note

**DR-08 and DR-14 are currently unsupported:** the starter schema has neither a first-response timestamp nor a transition-history table.

Will be added later.

## Open questions

| #  | Question                                 | Proposed                                   | Owner  |
| -- | ---------------------------------------- | ------------------------------------------ | ------ |
| Q1 | Wall-clock or business-hours SLA?        | Wall-clock                                 |   |
| Q2 | What counts as first response?           | Entry into `IN_PROGRESS`                   |     |
| Q3 | Does reopening clear `resolved_at`?      | Yes; preserve prior resolution as an event |     |
| Q4 | Do SLA clocks pause?                     | No                                         |     |
| Q5 | Which default credentials are canonical? | Brief                                      |     |

 