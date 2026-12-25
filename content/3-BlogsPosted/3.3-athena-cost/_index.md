---
title: "Keeping Athena costs under control"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Athena has no server to switch off. You pay for the data each query scans, with a 10 MB minimum per query.

## What that means here

The dataset is about 96 KiB, so one query is cheap. The risk is a loop that sends many queries, or a table that later points to a much larger folder.

## The guard I propose

- An Athena workgroup with a 100 MB per-query scan limit.
- A small AWS Budget for Athena and Glue only, separate from the monthly account budget.

A budget only sends alerts; it does not stop anything. **These two settings are proposals and have not been created yet.** The steps are in [Workshop 5.5](../../5-workshop/5.5-budgets/).
