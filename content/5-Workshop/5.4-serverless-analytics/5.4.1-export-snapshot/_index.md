---
title : "Export the Snapshot to S3"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.4.1. </b> "
---

RDS is private, so the export runs **on the EC2 instance**. You reach it with Session Manager and use a **read-only** database user.

##### Open a session on EC2

1. Open the **Systems Manager** console, choose **Session Manager**, then **Start session**.
2. Select the GamePulse EC2 instance and choose **Start session**.

If the instance is not listed, check that its role has `AmazonSSMManagedInstanceCore` (see 5.3.1).

##### Export 15 columns of `marts.game_summary` to CSV

3. Enter the read-only password without leaving it in the shell history:

```bash
read -rs -p "analytics_ro password: " PGPASSWORD; export PGPASSWORD
```

4. Export the CSV:

```bash
psql "host=<rds-endpoint> dbname=gamepulse user=analytics_ro sslmode=require" -c "\copy (
  SELECT game_id, steam_appid, name, release_date, is_free, tracking_group,
         currency, current_price, regular_price, discount_pct, historical_low,
         current_players, avg_players_7d, review_positive_ratio, data_as_of
  FROM marts.game_summary ORDER BY game_id
) TO '/tmp/game_summary.csv' WITH (FORMAT csv, HEADER true)"
unset PGPASSWORD
```

{{% notice note %}}
The column list above is an example of 15 columns that exist in `marts.game_summary`. The table definition in 5.4.2 **must list the same columns in the same order** as your CSV header. If you export different columns, change both.
{{% /notice %}}

5. Check the file: it should have the header plus 1,000 rows.

```bash
wc -l /tmp/game_summary.csv
ls -l /tmp/game_summary.csv
head -c 300 /tmp/game_summary.csv
```

Expected: `1001` lines. The verified run produced a file of 98,582 bytes.

##### Upload with the instance role

6. Upload to the snapshot prefix. No access key is configured: the CLI uses the instance role.

```bash
aws s3 cp /tmp/game_summary.csv \
  s3://gamepulse-data-prod/raw/athena/game_summary/game_summary.csv \
  --region ap-southeast-2
aws s3 ls s3://gamepulse-data-prod/raw/athena/game_summary/ --region ap-southeast-2
rm /tmp/game_summary.csv
```

7. Confirm the listing shows `game_summary.csv` with the expected size, then end the session.

{{% notice info %}}
Keep **only the CSV** under `raw/athena/game_summary/`. Athena reads every file in that prefix, so a stray file (an old copy, a README) would add rows or break parsing.
{{% /notice %}}

<!-- Screenshot to add: Session Manager terminal showing wc -l and aws s3 ls output -->
