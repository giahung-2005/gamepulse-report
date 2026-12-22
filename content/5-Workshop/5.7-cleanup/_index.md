---
title : "Clean up resources"
date : 2026-12-22
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

{{% notice warning %}}
Only clean up after the demonstration ends and after approval. Keep the database backups and the evidence you need for the report first. **Do not delete the bucket `gamepulse-data-prod` or the EC2 and RDS resources here**: the running application and its data depend on them.
{{% /notice %}}

##### Athena and Glue

1. Open the Athena console, select workgroup `gamepulse` and run:

```sql
DROP TABLE IF EXISTS gamepulse_analytics.game_summary;
DROP DATABASE IF EXISTS gamepulse_analytics;
```

   This removes only the catalog metadata; the CSV remains in S3.
2. In **Workgroups**, select `gamepulse`, choose **Delete**, and confirm. Tick the option to delete saved queries if you want them removed too.

##### S3 objects

3. Open the S3 console, bucket `gamepulse-data-prod`.
4. Delete the folder `athena-results/` (query outputs).
5. Delete the folder `raw/athena/` (the CSV snapshot). Leave every other prefix untouched.

##### AWS Budgets

6. In **Billing and Cost Management, Budgets**, select `gamepulse-analytics`, choose **Delete**, and confirm.
7. Keep `gamepulse-monthly` while the platform is running. Delete it only at the final teardown.

##### IAM

8. In **IAM, User groups**, remove users from `gamepulse-analytics-operators`, then delete the group.
9. In **IAM, Policies**, delete `GamePulseAnalyticsOperator` (detach it first if prompted).
10. Keep the EC2 instance role: the application still needs it for S3.

##### Admin Dashboard accounts

11. Disable the accounts that are no longer needed (command in 5.6.2): `disable-user <username>`. Accounts are disabled rather than deleted so that the audit log still makes sense.

##### Final teardown (end of the project)

Remove unused EC2 and EBS, RDS, S3 objects, catalog metadata, monitoring resources and the monthly budget **only after** the required database backups and project evidence are saved and the team has agreed.
