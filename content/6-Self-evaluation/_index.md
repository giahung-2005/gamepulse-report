---
title: "Self-Assessment"
date: 2026-12-22
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

{{% notice warning %}}
Draft limited to what the project evidence shows. Review it, add your own judgement of attitude and teamwork, and remove anything that does not match your experience.
{{% /notice %}}

## What I did

- Designed and implemented the GamePulse Admin Dashboard: database schema and migration, API, account command-line tool and the Vue interface, with Viewer, Operator and Admin roles.
- Wrote 25 integration tests and checked the interface by hand with demo data.
- Wrote the AWS workshop material for IAM permissions, Glue and Athena analytics, AWS Budgets and clean-up.

## What I learned

- Least privilege in practice: a database user that can write only to one schema, and an S3 policy limited to named prefixes.
- Checking permissions on the server, not only hiding buttons in the browser.
- Serverless SQL over a CSV file with Glue Data Catalog and Athena, and why Athena cost depends on data scanned and has a minimum per query.
- Separating what was verified (local tests, read-only production checks) from what is only proposed.

## Areas to improve

- I did not run the AWS console steps of the workshop myself; they must be executed and recorded.
- The retry flow was not tested end to end on production.
- Admin security still lacks multi-factor authentication.
