---
title : "Prerequisites"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

This workshop assumes GamePulse is already deployed:

| Item | Value used in this workshop |
|---|---|
| Region | Asia Pacific (Sydney) `ap-southeast-2` |
| Website | https://pjgamepulse.duckdns.org |
| EC2 | One `t3.small` instance running Docker Compose (Caddy, Catalog, Analytics, Admin) |
| Database | Private RDS PostgreSQL, database `gamepulse`, schema `marts` populated (1,000 games) |
| S3 bucket | `gamepulse-data-prod` |
| Access to EC2 | AWS Systems Manager Session Manager (no SSH needed for this workshop) |

Replace `<ACCOUNT_ID>`, `<rds-endpoint>` and similar placeholders with your own values. **Never paste real passwords, access keys or the full database URL into screenshots or reports.**

#### IAM permissions for the person following the workshop

In a lab account you can attach the `AdministratorAccess` managed policy. Alternatively, attach this inline policy, which covers only the services used in sections 5.3 to 5.6:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GamePulseWorkshopPermissions",
      "Effect": "Allow",
      "Action": [
        "athena:*",
        "glue:*",
        "s3:*",
        "budgets:*",
        "sns:*",
        "iam:*",
        "ssm:StartSession",
        "ssm:TerminateSession"
      ],
      "Resource": "*"
    }
  ]
}
```

{{% notice warning %}}
`iam:*` and `s3:*` on `*` are acceptable only in a lab account. In production, scope them to the resources named in section 5.3.
{{% /notice %}}

IAM users of an older account may also need the account owner to turn on **IAM user and role access to Billing information** (Account settings) before they can open AWS Budgets.

#### Tools

- A browser signed in to the AWS Management Console, with the region set to **Asia Pacific (Sydney)**. AWS Budgets and Billing are global pages, so the region selector does not matter there.
- On the EC2 instance (reached through Session Manager): `psql` and the AWS CLI. The CLI uses the **instance role**; do not configure access keys on the instance.
- A read-only database account for exports: `analytics_ro` (can read `marts` and `ops` only).
- Optional, for checking permissions from your own machine: AWS CLI v2 configured with your IAM user.
