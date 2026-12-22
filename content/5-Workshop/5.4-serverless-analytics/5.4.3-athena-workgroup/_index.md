---
title : "Create the Athena Workgroup"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.4.3. </b> "
---

{{% notice note %}}
**Proposed step.** The verified run on December 21, 2026 used the default `primary` workgroup. The dedicated workgroup `gamepulse` and its 100 MB limit are a recommendation and have not been created.
{{% /notice %}}

A workgroup keeps query results in one place, applies the same settings to every user, and can **cap how much data one query may scan**. This is the cost guard for Athena, which bills by data scanned (with a 10 MB minimum per query).

1. Open the Athena console and choose **Workgroups** in the left menu, then **Create workgroup**.
2. **Name:** `gamepulse`. **Description:** `GamePulse analytics (snapshot of marts.game_summary)`.
3. Under **Query result configuration**:
   - **Location of query result:** `s3://gamepulse-data-prod/athena-results/`
   - Turn on **Override client-side settings** so every user writes results to this location.
4. Under **Data usage controls**, enable **Per-query data usage control** and set **Maximum data scanned per query** to `100` MB. The snapshot is about 96 KiB, so a normal query scans a tiny fraction of this. A mistake (for example pointing the table at a huge prefix) is stopped instead of billed.
5. Turn on **Publish query metrics to CloudWatch** (optional; it lets you see query counts and data scanned over time).
6. Choose **Create workgroup**.

{{% notice note %}}
If you already ran queries in the `primary` workgroup, nothing is lost: the Glue table is shared. From now on, always select `gamepulse`. The operator policy in 5.3.2 allows only this workgroup.
{{% /notice %}}

7. You do not need to create the `athena-results/` folder: it appears in the bucket after the first query.

<!-- Screenshot to add: Athena > Workgroups > gamepulse (settings + data usage control) -->
