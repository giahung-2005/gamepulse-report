---
title : "Serverless SQL Analytics"
date : 2026-12-22
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

Goal: query the game data with SQL **without** running another database server, Glue ETL job or crawler.

```text
RDS PostgreSQL (marts.game_summary)
   │  psql \copy, read-only user, from EC2 via Session Manager
   ▼
S3  s3://gamepulse-data-prod/raw/athena/game_summary/game_summary.csv
   │  table definition (database + external table)
   ▼
AWS Glue Data Catalog  gamepulse_analytics.game_summary
   │  metadata + S3 location
   ▼
Amazon Athena (workgroup gamepulse)  ──►  s3://gamepulse-data-prod/athena-results/
```

| Step | What happens |
|---|---|
| Export | 15 columns of `marts.game_summary` (1,000 games) are written to CSV |
| Upload | The EC2 instance role uploads the CSV to the `raw/athena/game_summary/` prefix |
| Catalog | Athena DDL creates the Glue database and an external table over that prefix |
| Query | Athena scans the CSV and writes results to `athena-results/` |

{{% notice warning %}}
This is a **one-time, manual snapshot**. Re-run the export (5.4.1) whenever you need fresher data. Nothing synchronizes it automatically.
{{% /notice %}}

#### Content

1. [Export the snapshot to S3](5.4.1-export-snapshot/)
2. [Create the Glue database and table](5.4.2-glue-catalog/)
3. [Create the Athena workgroup](5.4.3-athena-workgroup/)
4. [Run and validate queries](5.4.4-run-queries/)
