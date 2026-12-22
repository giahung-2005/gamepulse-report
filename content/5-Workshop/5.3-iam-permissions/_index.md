---
title : "AWS Permissions (IAM)"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

GamePulse separates **who uploads data** from **who queries it**. Nobody gets more than the job needs, and no long-lived access keys are stored on the server.

| Actor | Identity | Can do | Cannot do |
|---|---|---|---|
| EC2 instance (export job) | Instance role | Write the CSV snapshot to `raw/*`, write dumps to `dumps/*` | Run Athena, change Glue, touch `athena-results/` |
| Analytics operator | IAM group `gamepulse-analytics-operators` | Run queries in workgroup `gamepulse`, read the Glue table, read the snapshot, write query results | Delete objects, access other S3 prefixes, use other workgroups |
| GitHub Actions | OIDC role (already exists, separate smoke test) | Obtain temporary credentials for the SSM smoke test | Production deployment (still done over SSH) |

The instance role already exists. The analytics operator group and policy are **proposed** and have not been created.

There are two permission layers in GamePulse. This section covers the **AWS layer** (IAM). The **application layer** (Viewer, Operator, Admin in the dashboard) is in section 5.6.

#### Content

1. [Review the EC2 instance role](5.3.1-instance-role/)
2. [Create the analytics operator policy](5.3.2-operator-policy/)
3. [Verify permissions](5.3.3-verify-permissions/)
