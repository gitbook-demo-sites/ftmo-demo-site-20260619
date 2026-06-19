---
description: "Compare FTMO platform options for dummy trader scenarios."
icon: desktop
---

# Trading platforms

FTMO publicly describes support for major trading platforms such as MetaTrader 5, MetaTrader 4, and cTrader.

{% tabs %}
{% tab title="MT5" %}
Best for traders who want deeper market tools, more order types, and improved strategy testing.

Dummy setup: `Maya` uses MT5 desktop during London session and web as fallback.
{% endtab %}

{% tab title="MT4" %}
Best for traders with existing MT4 indicators, expert advisors, or workflows.

Dummy setup: `Jonas` keeps MT4 for a familiar scalping template.
{% endtab %}

{% tab title="cTrader" %}
Best for traders who prefer a modern interface and depth-of-market workflows.

Dummy setup: `Ari` uses cTrader web during travel and desktop at home.
{% endtab %}
{% endtabs %}

## Credential handling

{% hint style="danger" icon="lock" %}
Never document real credentials. Use variables or dummy placeholders such as `TRADER_LOGIN_ID` and `PLATFORM_SERVER` in support examples.
{% endhint %}
