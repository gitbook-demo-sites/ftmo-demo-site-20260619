---
description: "A suggested GitBook operating model for FTMO's public and support-facing knowledge."
icon: diagram-project
---

# Recommended operating model

## Content ownership

{% columns %}
{% column %}
### Public education

Owned by marketing and academy teams. Focuses on challenge paths, platform choices, learning resources, and trader success stories.
{% endcolumn %}

{% column %}
### Support knowledge

Owned by support operations. Focuses on rule interpretation, account changes, reward requests, and escalation playbooks.
{% endcolumn %}
{% endcolumns %}

## Suggested review flow

```mermaid
sequenceDiagram
    participant Author as Content owner
    participant Reviewer as Legal / risk reviewer
    participant Support as Support ops
    participant GitBook as GitBook
    Author->>GitBook: Draft or edit article
    GitBook->>Reviewer: Request review for rules-sensitive pages
    Reviewer-->>GitBook: Approve or request changes
    Support->>GitBook: Add feedback from recurring tickets
    GitBook-->>Author: Publish with changelog note
```

## Governance checklist

{% stepper %}
{% step %}
## Classify the page

Choose whether the page is marketing, education, support, legal/risk-sensitive, or internal-only.
{% endstep %}

{% step %}
## Assign the reviewer

Route trading rules and rewards pages through a risk reviewer before publication.
{% endstep %}

{% step %}
## Add AI-safe phrasing

Use consistent definitions for simulated capital, equity, balance, profit target, maximum loss, and rewards.
{% endstep %}

{% step %}
## Publish with a note

For material changes, add a short release note so support and traders can see what changed.
{% endstep %}
{% endstepper %}
