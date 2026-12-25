---
title: "A database user that can only write to one schema"
date: 2026-12-25
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

The Admin Dashboard has to show data from the whole system, and it also has to save things: sessions, the tracked games list, retry requests and an audit log.

## Splitting read and write

I gave the service its own database user, `admin_svc`. It can read `core`, `marts` and `ops`, and it can write only to the `admin` schema. Inside that schema, the audit log allows insert and read, but no update or delete.

## Why bother

Checking roles in the application is needed, but code can have bugs. With database permissions, a bug in the service still cannot change game data or erase the audit history. The integration tests check this by connecting as `admin_svc`, on an in-memory PostgreSQL.

Details: [Workshop 5.6](../../5-workshop/5.6-admin-access/).
