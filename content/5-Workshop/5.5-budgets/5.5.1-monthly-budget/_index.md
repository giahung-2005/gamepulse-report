---
title : "Create the Monthly Cost Budget"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.5.1. </b> "
---

1. In the search bar, search for **Billing and Cost Management** and open it. In the left menu, choose **Budgets**.
2. Choose **Create budget**.
3. Select **Customize (advanced)** and **Cost budget**, then choose **Next**.
4. **Details**
   - **Budget name:** `gamepulse-monthly`
   - **Period:** Monthly
   - **Budget renewal type:** Recurring budget
   - **Start month:** the current month
   - **Budgeting method:** Fixed
   - **Enter your budgeted amount:** `50` (USD). This is the USD 48.09 estimate rounded up; adjust it to your account.
5. Leave **Budget scope** as *All AWS services*, then choose **Next**.
6. **Configure alerts.** Add three alerts:

| Alert | Threshold | Based on |
|---|---|---|
| 1 | 50% of budgeted amount | Actual |
| 2 | 80% of budgeted amount | Actual |
| 3 | 100% of budgeted amount | Forecasted |

   For each alert, set **Notification preferences** to **Email recipients** and enter the team's shared mailbox (not a personal address that may be unmonitored).
7. Choose **Next**, skip **Attach actions** (not used), review, and choose **Create budget**.

{{% notice info %}}
Alert 3 is *forecasted*: it warns you when AWS predicts you will exceed the budget by month end, which is earlier than waiting for the money to be spent.
{{% /notice %}}

##### Optional: send alerts to the existing SNS topic

If you want alerts in the same SNS topic used by the CloudWatch alarms, choose **Amazon SNS Alert** and enter the topic ARN instead. The topic needs a statement that lets Budgets publish:

```json
{
  "Sid": "AllowBudgetsToPublish",
  "Effect": "Allow",
  "Principal": { "Service": "budgets.amazonaws.com" },
  "Action": "SNS:Publish",
  "Resource": "arn:aws:sns:<region>:<ACCOUNT_ID>:<topic-name>",
  "Condition": { "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" } }
}
```

Add it in **SNS console, Topics, your topic, Edit, Access policy**. Use the topic's own region in the ARN.

<!-- Screenshot to add: Budgets list showing gamepulse-monthly with its thresholds -->
