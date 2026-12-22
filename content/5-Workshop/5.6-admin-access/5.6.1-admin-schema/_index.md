---
title : "Apply the Admin Database Schema"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.6.1. </b> "
---

The migration `infra/db/06_admin.sql` creates the schema `admin`, the role `admin_svc` and the permissions. It only **adds** objects: it does not change existing schemas, tables or data, and it is safe to run more than once.

Prerequisite: the earlier scripts (`01` to `05`) were applied, so the schemas `core`, `marts`, `ops` and the role `pipeline` exist.

1. Start a Session Manager session on the EC2 instance (as in 5.4.1) and go to the repository folder.
2. Run the migration with the database **owner** account (the RDS master user). Enter its password when asked:

```bash
psql "host=<rds-endpoint> dbname=gamepulse user=<master-user> sslmode=require" \
  -v ON_ERROR_STOP=1 -f infra/db/06_admin.sql
```

3. The migration creates `admin_svc` with a **local-only default password**. Change it immediately. Inside `psql`, `\password` hides what you type:

```bash
psql "host=<rds-endpoint> dbname=gamepulse user=<master-user> sslmode=require"
```

```sql
\password admin_svc
\q
```

4. Put the new password in `.env.prod` (permissions `600`, never committed):

```text
DATABASE_URL_ADMIN=postgres://admin_svc:<new-password>@<rds-endpoint>:5432/gamepulse?sslmode=require
```

5. Restart only the admin container:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d admin
docker compose -f docker-compose.prod.yml --env-file .env.prod ps admin
```

The service should become `healthy`.

##### What the migration grants

| Object | `admin_svc` | `pipeline` |
|---|---|---|
| `core`, `marts`, `ops` | read only | (unchanged) |
| `admin.user_account` | read | – |
| `admin.session` | read, insert, delete | – |
| `admin.tracked_game` | read, insert, update | read |
| `admin.retry_request` | read, insert | read, update status columns only |
| `admin.audit_log` | read, insert (no update or delete) | – |

{{% notice info %}}
If the migration stops with *must be member of role "pipeline"*, the master user cannot set default privileges for that role. Run `GRANT pipeline TO <master-user>;` as the master user, then run the migration again.
{{% /notice %}}
