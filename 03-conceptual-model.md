# 03 · Conceptual Model

**Previous:** [02 Business rules](02-business-rules.md) · **Next:** [04 Logical model](04-logical-model.md)

Core business entities and their relationships. 
---

## Entities

| Entity           | Purpose                                                  |
| ---------------- | -------------------------------------------------------- |
| **Person**       | Represents requesters and agents                         |
| **Department**   | Team responsible for requests                            |
| **Request**      | Core service request                                     |
| **Status Event** | Records each status change                               |
| **SLA Policy**   | Defines targets for a `(category, priority)` combination |
| **Routing Rule** | Maps a category to a department                          |

`Status Event` is separate because a request's status changes over time and its history must remain auditable.

 
---

## Diagram

```mermaid
erDiagram
    DEPARTMENT ||--o{ PERSON : staffs
    DEPARTMENT ||--o{ REQUEST : owns
    DEPARTMENT ||--o{ ROUTING_RULE : targeted_by

    PERSON ||--o{ REQUEST : raises
    PERSON |o--o{ REQUEST : handles
    PERSON |o--o{ STATUS_EVENT : performs

    REQUEST ||--|{ STATUS_EVENT : has

    SLA_POLICY ||--o{ REQUEST : governs

    PERSON {
        string email
        string full_name
        string role
    }

    DEPARTMENT {
        string name
    }

    ROUTING_RULE {
        string category
    }

    SLA_POLICY {
        string category
        string priority
        duration response_target
        duration resolution_target
    }

    REQUEST {
        string title
        string category
        string priority
        string status
        datetime created_at
        datetime first_response_at
        datetime resolved_at
        datetime closed_at
    }

    STATUS_EVENT {
        string from_status
        string to_status
        datetime occurred_at
    }
```

## Relationships

| Relationship              | Rule                                                                       |
| ------------------------- | -------------------------------------------------------------------------- |
| Person → Request          | A person may raise many requests; each request has one requester           |
| Agent → Request           | An agent may handle many requests; a request has at most one current agent |
| Department → Request      | A department may own many requests                                         |
| Department → Person       | A department may have many staff; membership is optional                   |
| Routing Rule → Department | Each category routes to one department                                     |
| SLA Policy → Request      | Each request uses one policy matching both category and priority           |
| Request → Status Event    | Each request has one or more events                                        |
| Person → Status Event     | An event may record the person who performed it                            |

The critical relationship is **SLA Policy → Request** using both `category` and `priority`.

---

## Request timeline (Temporal)

```mermaid
timeline
    title Request lifecycle
    created_at : SLA clocks start
    assigned_at : agent assigned
    first_response_at : response SLA stops
    resolved_at : resolution SLA stops
    closed_at : request closed
```

| Timestamp           | Meaning                    |
| ------------------- | -------------------------- |
| `created_at`        | Starts both SLA clocks     |
| `assigned_at`       | Records assignment time    |
| `first_response_at` | Stops the response clock   |
| `resolved_at`       | Stops the resolution clock |
| `closed_at`         | Records final closure      |

These timestamps remain separate because they answer different operational and SLA questions.

---

## Differences from the starter

| Concept               | Starter       | Proposed            |
| --------------------- | ------------- | ------------------- |
| Status history        | None          | `STATUS_EVENT`      |
| SLA policy            | Priority only | Category + priority |
| First response        | Missing       | `first_response_at` |
| Resolution / closure  | Combined      | Separate timestamps |
| Routing               | Embedded      | `ROUTING_RULE`      |
| Department membership | Free text     | Relationship / FK   |

## Assumptions

1. One category per request.
2. Each category routes to one department.
3. One active agent per request at a time.
4. Requests and reference records are retained rather than physically deleted.
