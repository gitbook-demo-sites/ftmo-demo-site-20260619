---
description: "Help prospects choose between a 1-Step and 2-Step FTMO Challenge path."
icon: arrows-split-up-and-left
---

# Choose a Challenge path

FTMO presents both a 1-Step Challenge and a 2-Step Evaluation Process. The right path depends on trader confidence, preferred validation style, and risk-control maturity.

{% tabs %}
{% tab title="1-Step" %}
Use the 1-Step path when the trader wants one evaluation phase before FTMO Account review.

Dummy example:

- Account size: `$50,000`
- Target: pass all objectives in one phase
- Best fit: experienced trader with a tested strategy
- Watch closely: consistency and drawdown behavior
{% endtab %}

{% tab title="2-Step" %}
Use the 2-Step path when the trader wants a staged evaluation with a second verification phase.

Dummy example:

- Account size: `$100,000`
- Phase 1 target: `10%`
- Verification target: `5%`
- Best fit: trader who wants structured proof of consistency
{% endtab %}
{% endtabs %}

## Decision guide

```mermaid
flowchart TD
    A[Do you have a tested strategy?] -->|Yes| B[Can you manage rules in one phase?]
    A -->|Not yet| C[Start Free Trial]
    B -->|Yes| D[Consider 1-Step]
    B -->|Prefer staged validation| E[Consider 2-Step]
    C --> F[Review metrics and try again]
```
