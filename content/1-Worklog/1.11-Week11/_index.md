---
title: "Week 11 Worklog"
date: 2026-12-25
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**19/12/2026 - 25/12/2026**

## Week objectives

- Run serverless analytics on the project data
- Check the Admin Dashboard and write the report

## Tasks completed during the week

| Date | Task | Reference / evidence |
| --- | --- | --- |
| 21/12 | Exported the 1,000-game snapshot (98,582 bytes) to S3, created the Glue table, ran the top-10 players and discount queries in Athena. | [Workshop 5.4](../../5-workshop/5.4-serverless-analytics/) |
| 22/12 | Read-only production checks of the Admin API and UI. | [Workshop 5.6.4](../../5-workshop/5.6-admin-access/5.6.4-verify-admin/) |
| 22/12 - 25/12 | Wrote the workshop, three blog posts and the Hugo report site. | [Blogs](../../3-blogsposted/) |

## Results

- Athena returned results from the 1,000-game snapshot.
- 25 admin integration tests pass locally.
- The IAM operator policy, Athena workgroup and budgets are written as proposals and not created yet.
