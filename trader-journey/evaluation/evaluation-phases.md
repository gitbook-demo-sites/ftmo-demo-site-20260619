---
description: "Explain the major stages from Challenge through FTMO Account review."
icon: timeline
---

# Evaluation phases

## 2-Step journey

```mermaid
stateDiagram-v2
    [*] --> FTMOChallenge
    FTMOChallenge --> Verification: objectives met
    Verification --> AccountReview: verification target met
    AccountReview --> FTMOAccount: approved
    FTMOChallenge --> Reset: rule breached
    Verification --> Reset: rule breached
```

## 1-Step journey

```mermaid
stateDiagram-v2
    [*] --> Challenge
    Challenge --> AccountReview: all objectives met
    AccountReview --> FTMOAccount: approved
    Challenge --> Reset: rule breached
```

{% hint style="info" icon="circle-info" %}
A GitBook version of this page gives support and education teams one canonical place to explain phase differences without duplicating the same wording across FAQ answers.
{% endhint %}
