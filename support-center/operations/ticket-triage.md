---
description: "Dummy support triage queues and priority logic."
icon: ticket
---

# Ticket triage

## Dummy queues

| Queue | Ownership | SLA target |
| --- | --- | --- |
| New trader questions | Tier 1 support | 4 hours |
| Rule interpretation | Tier 2 support | 8 hours |
| Reward withdrawal | Payments ops | 1 business day |
| Account access | Identity and platform ops | 4 hours |
| Legal or compliance | Risk review | 2 business days |

## Priority logic

```mermaid
flowchart TD
    A[New ticket] --> B{Account blocked?}
    B -->|Yes| P1[P1 access or compliance]
    B -->|No| C{Rule breach dispute?}
    C -->|Yes| P2[P2 rule escalation]
    C -->|No| D{General question?}
    D -->|Yes| P3[P3 standard support]
```
