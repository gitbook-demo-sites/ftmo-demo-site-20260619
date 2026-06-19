---
description: "Dummy examples for FTMO trading objectives and risk controls."
icon: bullseye
---

# Trading objectives

FTMO objectives help traders demonstrate consistent and responsible simulated trading.

## Core rule concepts

<table data-view="cards">
  <thead><tr><th></th><th></th><th></th></tr></thead>
  <tbody>
    <tr><td><strong>Profit target</strong></td><td>Required profit above initial simulated capital. Public FTMO examples use `10%` for a Challenge phase and `5%` for Verification.</td><td></td></tr>
    <tr><td><strong>Maximum daily loss</strong></td><td>Daily equity cannot drop below the day's allowed loss threshold.</td><td></td></tr>
    <tr><td><strong>Maximum loss</strong></td><td>Total equity cannot drop below the overall drawdown limit for the selected account.</td><td></td></tr>
    <tr><td><strong>Consistency</strong></td><td>Some paths require a healthy distribution of positive days rather than one outsized result.</td><td></td></tr>
  </tbody>
</table>

## Dummy calculation

| Metric | Dummy value |
| --- | ---: |
| Initial simulated capital | `$100,000` |
| Challenge profit target | `$10,000` |
| Verification profit target | `$5,000` |
| Maximum daily loss example | `$5,000` |
| Maximum loss example | `$10,000` |

<details>
<summary>Support explanation for confused traders</summary>

Balance tracks closed results. Equity includes open positions, swaps, and commissions. When explaining a loss-limit question, support should always clarify whether the trader is asking about balance, equity, open P/L, or the daily reset time.
</details>
