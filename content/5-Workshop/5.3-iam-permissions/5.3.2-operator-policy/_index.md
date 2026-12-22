---
title : "Create the Analytics Operator Policy"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.3.2. </b> "
---

{{% notice note %}}
**Proposed policy.** It is not yet created in the account. It names workgroup `gamepulse`, which is also proposed (see 5.4.3). If you keep using `primary`, change the workgroup ARN to `workgroup/primary`.
{{% /notice %}}

This policy is for people who run Athena queries and maintain the Glue table. It allows only the `gamepulse` Athena workgroup, only the `gamepulse_analytics` Glue database, and only two S3 prefixes.

##### Create the policy

1. Open the IAM console, choose **Policies**, then **Create policy**.
2. Switch to the **JSON** tab and paste the policy below. Replace `<ACCOUNT_ID>` with your 12-digit account ID.
3. Choose **Next**, name it `GamePulseAnalyticsOperator`, and choose **Create policy**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AthenaRunQueriesInGamepulseWorkgroup",
      "Effect": "Allow",
      "Action": [
        "athena:StartQueryExecution",
        "athena:StopQueryExecution",
        "athena:GetQueryExecution",
        "athena:GetQueryResults",
        "athena:GetQueryResultsStream",
        "athena:ListQueryExecutions",
        "athena:BatchGetQueryExecution",
        "athena:GetWorkGroup"
      ],
      "Resource": "arn:aws:athena:ap-southeast-2:<ACCOUNT_ID>:workgroup/gamepulse"
    },
    {
      "Sid": "AthenaConsoleListing",
      "Effect": "Allow",
      "Action": [
        "athena:ListWorkGroups",
        "athena:ListDataCatalogs",
        "athena:ListDatabases",
        "athena:GetDatabase",
        "athena:ListTableMetadata",
        "athena:GetTableMetadata"
      ],
      "Resource": "*"
    },
    {
      "Sid": "GlueCatalogRead",
      "Effect": "Allow",
      "Action": [
        "glue:GetDatabase",
        "glue:GetDatabases",
        "glue:GetTable",
        "glue:GetTables",
        "glue:GetPartition",
        "glue:GetPartitions",
        "glue:BatchGetPartition"
      ],
      "Resource": [
        "arn:aws:glue:ap-southeast-2:<ACCOUNT_ID>:catalog",
        "arn:aws:glue:ap-southeast-2:<ACCOUNT_ID>:database/gamepulse_analytics",
        "arn:aws:glue:ap-southeast-2:<ACCOUNT_ID>:table/gamepulse_analytics/*"
      ]
    },
    {
      "Sid": "GlueDdlOnGamepulseAnalytics",
      "Effect": "Allow",
      "Action": [
        "glue:CreateDatabase",
        "glue:CreateTable",
        "glue:UpdateTable",
        "glue:DeleteTable"
      ],
      "Resource": [
        "arn:aws:glue:ap-southeast-2:<ACCOUNT_ID>:catalog",
        "arn:aws:glue:ap-southeast-2:<ACCOUNT_ID>:database/gamepulse_analytics",
        "arn:aws:glue:ap-southeast-2:<ACCOUNT_ID>:table/gamepulse_analytics/*"
      ]
    },
    {
      "Sid": "S3BucketLevel",
      "Effect": "Allow",
      "Action": ["s3:GetBucketLocation", "s3:ListBucketMultipartUploads"],
      "Resource": "arn:aws:s3:::gamepulse-data-prod"
    },
    {
      "Sid": "S3ListOnlyAnalyticsPrefixes",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::gamepulse-data-prod",
      "Condition": {
        "StringLike": { "s3:prefix": ["raw/athena/*", "athena-results/*"] }
      }
    },
    {
      "Sid": "S3ReadSnapshot",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::gamepulse-data-prod/raw/athena/*"
    },
    {
      "Sid": "S3ReadWriteQueryResults",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": "arn:aws:s3:::gamepulse-data-prod/athena-results/*"
    }
  ]
}
```

{{% notice info %}}
**Read-only analysts:** make a second copy of this policy without the `GlueDdlOnGamepulseAnalytics` statement. They can query the table but cannot change or drop it.
{{% /notice %}}

##### Attach it to a group

1. In IAM, choose **User groups**, then **Create group**.
2. Group name: `gamepulse-analytics-operators`.
3. In **Attach permissions policies**, select `GamePulseAnalyticsOperator`.
4. Add the people who run analytics, then choose **Create user group**.

{{% notice warning %}}
Give every person their own IAM user (with MFA). Do not share one login. CloudTrail then shows who ran which query.
{{% /notice %}}

<!-- Screenshot to add: IAM > Policies > GamePulseAnalyticsOperator (JSON tab) -->
