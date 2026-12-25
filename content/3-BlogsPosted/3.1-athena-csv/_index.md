---
title: "Querying a CSV file with Athena"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

GamePulse keeps its data in a private PostgreSQL database. I wanted to run SQL analysis without adding load to it or creating another server.

## The idea

Export a snapshot of `marts.game_summary` (1,000 games) to CSV, put it in S3, describe it in the Glue Data Catalog and query it with Athena. The file is 98,582 bytes. No crawler and no ETL job are needed: one `CREATE EXTERNAL TABLE` statement is enough.

## Two details that matter

- **Skip the header.** Without `skip.header.line.count`, the header line is counted as a game.
- **Text columns.** OpenCSVSerde reads every column as text, so numbers are converted in the query with `TRY_CAST`. A bad value becomes `NULL` and the query still runs.

## The limit

This is a manual snapshot. The numbers are correct for the moment of export, not for now. The steps are in [Workshop 5.4](../../5-workshop/5.4-serverless-analytics/).
