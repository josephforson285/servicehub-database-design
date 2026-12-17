# ServiceHub · Database Design

**Joseph Adu-Gyamfi Forson** — Data Engineer, Team 3

**Status:** B4 Day 1 proposal, open to team review.

ServiceHub is an internal service desk: staff raise IT, facilities and HR requests, which are routed to a department and tracked against response and resolution targets (SLAs). This repository holds the database design only. There is no application code or SQL to run here.

![Operational database schema](img/oltp-schema.png)

![Analytics star schema](img/analytics-star.png)

---

## Documentation

| #  | Document                                        | Purpose                                    |
| -- | ----------------------------------------------- | ------------------------------------------ |
| 00 | [Requirements](00-requirements.md)              | Data requirements and analytical questions |
| 01 | [Glossary](01-glossary.md)                      | Canonical terminology                      |
| 02 | [Business rules](02-business-rules.md)          | Rules and enforcement                      |
| 03 | [Conceptual model](03-conceptual-model.md)      | Entities and relationships                 |
| 04 | [Logical model](04-logical-model.md)            | Relations, keys and columns                |
| 05 | [Physical design](05-physical-design.md)        | PostgreSQL design and analytics star       |
| 06 | [Metric definitions](06-metrics-definitions.md) | Dashboard metric formulas                  |

 