---
title : "Tạo policy cho người vận hành analytics"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.3.2. </b> "
---

{{% notice note %}}
**Policy đề xuất.** Chưa được tạo trong tài khoản. Nó dùng workgroup `gamepulse`, cũng là đề xuất (xem 5.4.3). Nếu bạn vẫn dùng `primary`, hãy đổi ARN workgroup thành `workgroup/primary`.
{{% /notice %}}

Policy này dành cho người chạy truy vấn Athena và bảo trì bảng Glue. Nó chỉ cho phép workgroup Athena `gamepulse`, database Glue `gamepulse_analytics` và hai prefix S3.

##### Tạo policy

1. Mở IAM console, chọn **Policies**, rồi **Create policy**.
2. Chuyển sang tab **JSON** và dán policy bên dưới. Thay `<ACCOUNT_ID>` bằng account ID 12 chữ số của bạn.
3. Chọn **Next**, đặt tên `GamePulseAnalyticsOperator`, rồi chọn **Create policy**.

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
**Analyst chỉ đọc:** tạo bản sao thứ hai của policy này, bỏ statement `GlueDdlOnGamepulseAnalytics`. Họ truy vấn được bảng nhưng không sửa hay xoá được.
{{% /notice %}}

##### Gắn vào group

1. Trong IAM, chọn **User groups**, rồi **Create group**.
2. Tên group: `gamepulse-analytics-operators`.
3. Ở **Attach permissions policies**, chọn `GamePulseAnalyticsOperator`.
4. Thêm những người chạy analytics, rồi chọn **Create user group**.

{{% notice warning %}}
Mỗi người một IAM user riêng (có MFA). Không dùng chung một tài khoản. Khi đó CloudTrail cho biết ai đã chạy truy vấn nào.
{{% /notice %}}

<!-- Cần thêm ảnh chụp: IAM > Policies > GamePulseAnalyticsOperator (tab JSON) -->
