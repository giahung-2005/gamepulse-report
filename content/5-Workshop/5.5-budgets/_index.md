---
title : "Cost Control (AWS Budgets)"
date : 2026-12-22
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

GamePulse is planned to cost about **USD 48.09 per month** before Athena and Glue Data Catalog were added. That is a planning estimate, not an invoice. AWS Budgets watches the real spending and emails you **before** the month ends.

| Budget | Scope | Amount | Alerts |
|---|---|---|---|
| `gamepulse-monthly` | Whole account | USD 50 | 50% actual, 80% actual, 100% forecasted |
| `gamepulse-analytics` | Athena and Glue only | USD 5 | 80% actual, 100% actual |

Budgets only **notify**; they do not stop resources. Acting on an alert (for example stopping an unused workload) is still a manual decision.

#### Content

1. [Create the monthly cost budget](5.5.1-monthly-budget/)
2. [Create the analytics budget](5.5.2-analytics-budget/)
