---
title : "Create the Analytics Budget"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.5.2. </b> "
---

The account-wide budget can hide a small leak: Athena charges by data scanned, so a runaway query loop would barely move a USD 50 budget. A separate, small budget for Athena and Glue shows it quickly.

1. In **Budgets**, choose **Create budget**, then **Customize (advanced)**, **Cost budget**, **Next**.
2. **Details**
   - **Budget name:** `gamepulse-analytics`
   - **Period:** Monthly, **Recurring budget**, **Fixed**
   - **Budgeted amount:** `5` (USD)
3. Under **Budget scope**, choose **Filter specific AWS cost dimensions**, then **Add filter**:
   - **Dimension:** Service
   - **Values:** `Amazon Athena` and `AWS Glue` (Glue Data Catalog charges are listed under AWS Glue)
   - Apply the filter, then choose **Next**.
4. **Configure alerts**: add two alerts, **80%** (Actual) and **100%** (Actual), both sent to the team mailbox.
5. Review and choose **Create budget**.

{{% notice note %}}
Cost data can take up to about 24 hours to appear, so a new budget shows USD 0 at first. Budgets are checked several times a day, not in real time. The workgroup's per-query data limit (5.4.3) is the real-time guard; the budget is the monthly safety net.
{{% /notice %}}

##### What is not covered

- S3 storage for the snapshot and query results is small but is not in this filter (S3 is shared with the application's data, so filtering by service would mix both).
- The budget does not stop anything. If an alert fires, check **Cost Explorer** grouped by service, then the Athena **Recent queries** list.

##### Review

| Budget | Verify |
|---|---|
| `gamepulse-monthly` | Status shows *OK*, 3 alert thresholds |
| `gamepulse-analytics` | Filter shows Athena and Glue, 2 alert thresholds |

<!-- Screenshot to add: gamepulse-analytics budget detail with the Service filter -->
