---
title: "Workshop"
date: 2026-12-22
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

This workshop extends the deployed **GamePulse** platform with permissions, serverless analytics and cost control on AWS, and documents the application's admin console. It uses:

- **AWS IAM** to separate the permissions of the EC2 instance (upload only) and of the people who run analytics.
- **Amazon S3** to hold the exported CSV snapshot and Athena query results.
- **AWS Glue Data Catalog** and **Amazon Athena** to query the snapshot with SQL, without a database server, crawler or ETL job.
- **AWS Budgets** to alert before spending, including Athena and Glue, grows unexpectedly.
- The **GamePulse Admin Dashboard**, with three roles, an audit log and its own restricted database user.

![GamePulse architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.webp)

## What is verified and what is proposed

| Part | Status |
|---|---|
| S3 snapshot, Glue table, Athena queries (Dec 21, 2026) | Verified, using the `primary` workgroup |
| Admin API and UI, read-only production checks (Dec 22, 2026) | Verified |
| 25 admin integration tests | Pass locally |
| Analytics operator policy, workgroup `gamepulse`, two budgets | **Proposed**, not created |
| End-to-end retry on production | Not verified |

The AWS console steps in sections 5.3 to 5.5 were written from the project evidence and AWS documentation; they were not executed while writing.

## Sections

1. [Introduction](5.1-workshop-overview/)
2. [Prerequisites](5.2-prerequisites/)
3. [AWS Permissions (IAM)](5.3-iam-permissions/)
4. [Serverless SQL Analytics](5.4-serverless-analytics/)
5. [Cost Control (AWS Budgets)](5.5-budgets/)
6. [Admin Dashboard and Access Control](5.6-admin-access/)
7. [Clean up resources](5.7-cleanup/)
8. [Evaluation and future directions](5.8-evaluation/)
