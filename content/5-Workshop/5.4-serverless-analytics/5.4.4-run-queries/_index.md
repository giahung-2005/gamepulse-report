---
title : "Run and Validate Queries"
date : 2026-12-22
weight : 4
chapter : false
pre : " <b> 5.4.4. </b> "
---

In the Athena **Query editor**, select workgroup `gamepulse`, data source `AwsDataCatalog`, database `gamepulse_analytics`.

##### 1. Count the rows

```sql
SELECT COUNT(*) AS games FROM gamepulse_analytics.game_summary;
```

Expected: `1000`. A result of `1001` means the header row is being read as data: check `skip.header.line.count` in 5.4.2.

##### 2. Top 10 games by current players

```sql
SELECT name, TRY_CAST(current_players AS BIGINT) AS players
FROM gamepulse_analytics.game_summary
WHERE TRY_CAST(current_players AS BIGINT) > 0
ORDER BY players DESC
LIMIT 10;
```

In the verified run (December 21, 2026) the top rows were Counter-Strike 2 (700,975 players) and Dota 2 (465,781 players). These are **snapshot values**, not live market measurements.

##### 3. Top 10 discounts

```sql
SELECT name,
       TRY_CAST(discount_pct AS INTEGER)       AS discount,
       TRY_CAST(current_price AS DECIMAL(10,2)) AS price
FROM gamepulse_analytics.game_summary
WHERE TRY_CAST(discount_pct AS INTEGER) > 0
ORDER BY discount DESC, name
LIMIT 10;
```

The verified run returned 10 rows with discounts of up to 95%.

##### Read the cost of a query

4. After a query finishes, open the **Query stats** tab (or the **Recent queries** list) and note **Data scanned**. For this dataset it is well under 1 MB, but Athena bills at least 10 MB per query, so many tiny queries still add up. Prefer a few well-written queries.
5. Select only the columns you need; with a CSV, Athena still reads the whole file, but this habit matters when the data grows.

##### Check the result files

6. In S3, open `athena-results/`. Each query leaves a `.csv` and a `.csv.metadata` file. These are query outputs, not source data, and can be deleted when no longer needed (lifecycle rule or manual cleanup, see 5.7).

| Check | Expected |
|---|---|
| Row count | 1,000 |
| Player query | 10 rows |
| Discount query | 10 rows |
| Result files | Written under `athena-results/` |

<!-- Screenshot to add: Athena query editor with the top-10 players result -->
