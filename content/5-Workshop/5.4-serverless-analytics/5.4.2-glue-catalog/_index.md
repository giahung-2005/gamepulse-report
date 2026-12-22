---
title : "Create the Glue Database and Table"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.4.2. </b> "
---

The AWS Glue Data Catalog stores *metadata only*: a database, a table, its columns and the S3 location. We create it by running Athena DDL, so **no Glue crawler and no Glue job** are needed (and none are billed).

All columns are declared as `string`. The CSV serde (OpenCSVSerde) reads everything as text, and the queries convert values with `TRY_CAST`. A value that cannot be converted becomes `NULL` instead of failing the whole query.

1. In the search bar, search for **Athena** and open the Athena console (region **Sydney**).
2. Choose **Query editor**. In the top-right **Workgroup** selector, pick `gamepulse` (created in 5.4.3). If you have not created it yet, do 5.4.3 first.
3. Create the database:

```sql
CREATE DATABASE IF NOT EXISTS gamepulse_analytics;
```

4. Create the external table. Keep the columns in the same order as the CSV header:

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS gamepulse_analytics.game_summary (
  game_id               string,
  steam_appid           string,
  name                  string,
  release_date          string,
  is_free               string,
  tracking_group        string,
  currency              string,
  current_price         string,
  regular_price         string,
  discount_pct          string,
  historical_low        string,
  current_players       string,
  avg_players_7d        string,
  review_positive_ratio string,
  data_as_of            string
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES ('separatorChar' = ',', 'quoteChar' = '"')
STORED AS TEXTFILE
LOCATION 's3://gamepulse-data-prod/raw/athena/game_summary/'
TBLPROPERTIES ('skip.header.line.count' = '1');
```

Points to check:

- `LOCATION` is the **folder** (prefix, ending with `/`), not the file.
- `skip.header.line.count` = `1` removes the CSV header row. Without it, the header becomes a data row and `COUNT(*)` returns 1001.

5. Verify in the Glue console: search for **AWS Glue**, choose **Databases**, open `gamepulse_analytics`, then **Tables in gamepulse_analytics**. You should see `game_summary` with the S3 location above and 15 columns.

{{% notice info %}}
Athena shows the database and table from the Glue Data Catalog. When you drop the table later, only the metadata is removed. The CSV stays in S3 until you delete it (see 5.7).
{{% /notice %}}

<!-- Screenshot to add: Glue console > Tables > game_summary (schema + location) -->
