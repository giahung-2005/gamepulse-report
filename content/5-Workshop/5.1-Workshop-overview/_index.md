---
title : "Introduction"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

This workshop extends the deployed **GamePulse** platform (https://pjgamepulse.duckdns.org) with a serverless SQL analytics capability, cost controls and a permission model. GamePulse already runs on one EC2 instance (Docker Compose + Caddy) with a private RDS PostgreSQL database in the Sydney region (`ap-southeast-2`). The VPC, EC2, RDS and CI/CD parts are **not** repeated here.

![GamePulse architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.webp)

What you will build:

- **“AWS IAM”** gives each actor the smallest permission set it needs: the EC2 instance role (upload a CSV snapshot only) and a separate operator policy (run Athena queries, manage the Glue table).
- **“Amazon S3”** stores the exported CSV snapshot and the Athena query results under separate prefixes.
- **“AWS Glue Data Catalog”** holds the database `gamepulse_analytics` and the external table `game_summary`. No Glue crawler or ETL job is used.
- **“Amazon Athena”** runs serverless SQL directly over the CSV in S3, inside a dedicated workgroup with a per-query data limit.
- **“AWS Budgets”** sends alerts before monthly spending (and Athena/Glue spending) gets out of control.
- **“GamePulse Admin Dashboard”** is the application-level control panel. It has its own login, three roles (Viewer, Operator, Admin) and an audit log.

| Part | Where |
|---|---|
| AWS permissions | 5.3 |
| Serverless SQL analytics (Glue + Athena) | 5.4 |
| Cost control (Budgets) | 5.5 |
| Admin Dashboard and role-based access | 5.6 |
| Clean up | 5.7 |

{{% notice warning %}}
The Athena dataset is a **manually exported snapshot** of `marts.game_summary`, not a live or scheduled copy of RDS. The values you see in Athena are snapshot values, not live market measurements.
{{% /notice %}}

{{% notice note %}}
Not part of this workshop: Glue crawlers or ETL jobs, scheduled exports (EventBridge), AWS Lake Formation, and a high-availability setup. The platform runs on one EC2 instance and a Single-AZ RDS database.
{{% /notice %}}
