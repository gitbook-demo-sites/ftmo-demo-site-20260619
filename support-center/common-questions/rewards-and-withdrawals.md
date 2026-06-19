---
description: "Dummy reward withdrawal flow for FTMO support documentation."
icon: money-bill-transfer
---

# Rewards and withdrawals

## Dummy withdrawal flow

```mermaid
flowchart LR
    Eligible[Trader eligible] --> Request[Request reward withdrawal]
    Request --> Review[Ops review]
    Review --> Approved[Approved payment method]
    Approved --> Paid[Reward paid]
    Review --> NeedsInfo[Request more info]
```

## Support checklist

- Confirm FTMO Account status.
- Confirm identity and agreement completion.
- Confirm approved payment method.
- Confirm no open compliance hold.
- Confirm whether the request includes an initial-fee refund.

{% hint style="success" icon="circle-check" %}
Dummy case `RW-39281` was approved after the trader completed identity verification and confirmed bank details.
{% endhint %}
