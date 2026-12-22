---
title: "Proposal"
date: 2026-12-22
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# GamePulse - Game Data Intelligence & Analytics Platform


## 1. Problem Statement

PC game information is fragmented across storefronts and external data providers. Players must visit multiple websites to compare prices, discounts, player activity and reviews. Historical data is also difficult to consolidate into a consistent analytical view.

GamePulse addresses this problem by integrating game metadata and market indicators into a unified web application and providing a separate serverless SQL analytics capability on AWS, together with an administration console with role-based access control.

## 2. Proposed Solution

GamePulse is a containerized web platform deployed in AWS Asia Pacific (Sydney), `ap-southeast-2`.

- **Frontend:** Vue 3, TypeScript, Vite and ECharts; game discovery, detail, comparison and analytics interfaces.
- **Backend:** TypeScript/Express Catalog, Analytics and Admin APIs, with separate database credentials.
- **Data processing:** Python collection and dbt transformations, with PostgreSQL raw, staging, core and marts schemas. Collection is an optional workload rather than a continuously running production service.
- **Hosting:** Amazon EC2 with Docker Compose and Caddy, backed by a private Amazon RDS PostgreSQL instance.
- **Delivery:** GitHub Actions builds container images, publishes them to GHCR, and deploys to EC2 using SSH.
- **Serverless analytics:** Amazon Athena queries a CSV snapshot exported from PostgreSQL and stored in Amazon S3, using AWS Glue Data Catalog metadata.
- **Administration:** an Admin Dashboard (`/admin/`) with its own login, three roles and an audit log.
- **Cost monitoring:** AWS Budgets is part of the deployed inventory. The specific budget thresholds and the Athena per-query scan limit described in Section 6 are **proposed**, not deployed.

Production website: https://pjgamepulse.duckdns.org

Source repository: https://github.com/KayMeo/Project-GamePulse

## 3. End-to-End Workflow

### 3.1 Data collection and preparation

The project supports collection of game information from Steam, IsThereAnyDeal, IGDB and SteamSpy. Python collection and dbt transformation components prepare normalized and analytical datasets. The production database contains a restored dataset of 1,000 games. The collection container is optional; continuous ingestion from every provider is not claimed.

### 3.2 Application request flow

1. DuckDNS resolves the application hostname to the EC2 public address.
2. Users access Caddy over HTTPS through the VPC Internet Gateway. HTTP requests are redirected to HTTPS.
3. Caddy serves the frontend and admin UI and routes API requests (`/api/admin/*` to the Admin API) to internal containers.
4. Backend services access RDS PostgreSQL over TCP port 5432. RDS is not publicly accessible.
5. The application returns game discovery, comparison, price, player activity and analytical information.

### 3.3 CI/CD and operations

1. A manually triggered GitHub Actions workflow runs project checks and builds five container images: gateway, catalog, analytics, admin and pipeline.
2. Images are published to GHCR.
3. The deployment job connects to EC2 using SSH, updates the repository, pulls images and starts Docker Compose.
4. Systems Manager provides remote administration. A separate GitHub OIDC/STS/SSM smoke test was verified; production deployment remains SSH-based.
5. CloudWatch alarms, SNS notifications and AWS Budgets support operational and cost monitoring.

### 3.4 Serverless analytical workflow — verified December 21, 2026

1. An operator connects to EC2 using Session Manager.
2. A read-only PostgreSQL connection exports 15 selected columns from `marts.game_summary` using `psql` and CSV format.
3. The 1,000-game snapshot (98,582 bytes) is uploaded with the EC2 AWS CLI and instance role to `s3://gamepulse-data-prod/raw/athena/game_summary/game_summary.csv`.
4. Athena DDL creates the Glue database `gamepulse_analytics` and external table `game_summary` using OpenCSVSerde and skipping the header. Columns are strings, converted with `TRY_CAST` in queries.
5. Athena reads the dataset via Glue metadata and writes outputs to `s3://gamepulse-data-prod/athena-results/`. The verified run used the default `primary` workgroup.
6. Validation confirms the 1,000-game dataset and successful top-10 player activity and discount queries.

```sql
SELECT name, TRY_CAST(current_players AS BIGINT) AS players
FROM gamepulse_analytics.game_summary
WHERE TRY_CAST(current_players AS BIGINT) > 0
ORDER BY players DESC
LIMIT 10;
```

Observed results include Counter-Strike 2 (700,975 players) and Dota 2 (465,781 players). The discount query returned titles with discounts of up to 95%. These are snapshot values, not live market measurements.

### 3.5 Admin Dashboard and access control

The Admin Dashboard shows Catalog/Analytics/database status, last data update, game and snapshot counts, missing data, pipeline run history, retry requests, tracked games and an audit log.

| Capability | Viewer | Operator | Admin |
|---|:---:|:---:|:---:|
| View status, data counts, pipeline history, tracked games | ✔ | ✔ | ✔ |
| Request retry of a failed pipeline run | – | ✔ | ✔ |
| Add / edit / stop tracked games | – | – | ✔ |
| View audit log | – | – | ✔ |

Security design: scrypt password hashes; opaque session token in an `HttpOnly`, `SameSite=Strict`, `Secure` cookie (only its SHA-256 stored, 8-hour expiry); lockout after 5 failed attempts in 15 minutes; roles enforced on the server; CSRF header on `POST`/`PATCH`; append-only audit log. The service uses its own database user `admin_svc`, which reads `core`, `marts` and `ops` but writes only to schema `admin`. The first Admin is created with a command run in the container (`create-user <username> admin`); there is no default account. Retry and tracked-game changes are recorded in the database. The pipeline repository contains a retry worker (`retry_worker.py`, polled every 30 seconds by the scheduler, according to the pipeline README) that claims `admin.retry_request` rows, and the pipeline reads `admin.tracked_game`. The pipeline container is an optional profile (`collection`), so on production a retry is processed only while that container runs. An end-to-end retry on production has **not** been verified.

Production checks on December 22, 2026: HTTP redirects to HTTPS (308); `/api/admin/health` returns 200; `/admin/` returns 200; protected admin routes return 401 without a session.

### 3.6 AWS permissions (IAM)

The instance role exists and is deployed. The analytics operator policy and group below are **proposed** and have not been created in the account.

| Actor | Identity | Allowed | Not allowed |
|---|---|---|---|
| EC2 export job | Instance role | Read/write `raw/*` and `dumps/*` in S3 | Athena, Glue, delete objects |
| Analytics operator (**proposed**) | IAM group with policy `GamePulseAnalyticsOperator` | Queries in workgroup `gamepulse`, read Glue table, read `raw/athena/*`, write `athena-results/*` | Other workgroups, other prefixes, deleting objects |
| GitHub Actions | OIDC role (existing smoke test) | Obtain temporary credentials for the SSM smoke test | Production deployment (still done over SSH) |

## 4. Additional Features and Architecture

- HTTPS via Caddy automatic certificates, redirect and HSTS.
- Public application subnet and private database subnet, with separate security groups.
- Internal API ports are not directly exposed to the internet.
- Admin authentication, role-based authorization and audit implemented in the application.
- IAM instance role for scoped S3 access; temporary credentials and a separate OIDC smoke test.
- Serverless SQL analytics with no additional database server, Glue ETL job or crawler.

### Architecture summary

![GamePulse architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.webp)

*Architecture of GamePulse on AWS (Sydney, ap-southeast-2).*

### Current limitations

The Athena dataset is a manually exported snapshot, not a live synchronization from RDS. The application runs on one EC2 instance and a Single-AZ RDS database; it is not high availability. Production CI/CD still uses SSH. The Admin Dashboard has no multi-factor authentication or user-management screen, its lockout counter is in memory, and retry requests are processed only when the optional pipeline container runs (not verified end to end on production). Centralized container logging, EventBridge scheduling, Parameter Store migration and new S3 lifecycle policies are not part of the deployed solution.

## 5. AWS Service Responsibilities

| No. | AWS service | Responsibility |
|---|---|---|
| 1 | Amazon EC2 | Docker Compose, Caddy, APIs, optional pipeline; t3.small, 30 GiB EBS. |
| 2 | Amazon RDS | Private PostgreSQL, db.t4g.micro, Single-AZ. |
| 3 | Amazon S3 | Data, analytical CSV snapshot and Athena query output. |
| 4 | Amazon VPC | Network isolation, subnets, route tables, Internet Gateway, security groups. |
| 5 | AWS IAM | Instance role and scoped permissions. A separate analytics operator policy is proposed, not yet created. |
| 6 | AWS STS | Temporary credentials, including GitHub OIDC smoke test. |
| 7 | AWS Systems Manager | Session Manager administration and Run Command smoke test. |
| 8 | Amazon CloudWatch | Infrastructure monitoring and alarms. |
| 9 | Amazon SNS | Alarm notification delivery. |
| 10 | AWS Budgets | Budget thresholds and cost alerts. |
| 11 | AWS Glue Data Catalog | Database, external table schema and S3 location. |
| 12 | Amazon Athena | Serverless SQL over the exported dataset. The verified run used workgroup `primary`; a dedicated workgroup `gamepulse` is proposed. |

## 6. Cost

The original estimate was approximately **USD 48.09 per month**, before Athena and Glue Data Catalog. This is a planning estimate, not an invoice or a recalculated quote.

| Cost component | Cost driver |
|---|---|
| EC2 and EBS | Running hours and provisioned storage. |
| RDS | Instance hours, storage and backups. |
| VPC/public connectivity | Public IPv4 and data transfer. |
| S3 | Stored objects, requests and transfer. |
| CloudWatch and SNS | Alarm, monitoring and notification usage. |
| IAM, STS and Systems Manager | Feature usage; no dedicated compute. |
| AWS Budgets | Budget feature usage. |
| Glue Data Catalog | Metadata storage and requests; one database and one table. |
| Athena | Data scanned per query, with a 10 MB minimum. |

The dataset is about 96.3 KiB. Athena bills a minimum per query, so cost should not be computed from file size alone. No additional EC2 instance, Glue crawler or Glue ETL job is required.

### Cost controls and cleanup

- **Proposed** budgets: `gamepulse-monthly` at USD 50 (alerts at 50% and 80% actual, 100% forecasted) and `gamepulse-analytics` at USD 5 for Athena and Glue (80% and 100% actual). Budgets notify only; they do not stop resources.
- **Proposed** Athena workgroup `gamepulse` with a 100 MB per-query data-scan limit and a fixed results location.
- Retain only required S3 snapshots and query outputs.
- Before final teardown, preserve database backups and project evidence; remove unused EC2/EBS, RDS, S3 objects, catalog metadata and monitoring resources only after approval.

## 7. Verification Summary

| Check | Result |
|---|---|
| Production HTTPS endpoint | Previously verified HTTP 200, HTTP redirects to HTTPS. |
| Catalog and Analytics health endpoints | Previously verified database connectivity. |
| GitHub OIDC and SSM smoke test | Previously verified separately from SSH deployment. |
| PostgreSQL export | 1,000 rows exported. |
| S3 snapshot upload | Verified object of 98,582 bytes. |
| Glue catalog | Verified `gamepulse_analytics.game_summary` and S3 location. |
| Athena player activity query | Successful, 10 results. |
| Athena discount query | Successful, 10 results. |
| Admin API and UI on production (Dec 22, 2026) | Health 200, UI 200, protected route 401. |
| Admin service automated tests | 25 of 25 passed (temporary in-memory database). |

Not yet verified on production: the analytics operator policy, the `gamepulse` workgroup and its scan limit, the two budgets, and creating the first Admin through `docker compose exec`.

## 8. Admin Service — Technical Details

### 8.1 RBAC and server-side enforcement

Roles are ordered Viewer < Operator < Admin. Every protected route checks the role on the server (middleware `authenticate`, then `requireRole`); the browser only hides controls. A missing or expired session returns `401 UNAUTHENTICATED`; an insufficient role returns `403 FORBIDDEN`.

| Endpoint | Viewer | Operator | Admin |
|---|:---:|:---:|:---:|
| `GET /status/services`, `/status/data`, `/pipeline/runs`, `/pipeline/retries`, `/tracked-games`, `/auth/me` | ✔ | ✔ | ✔ |
| `POST /pipeline/runs/:runId/retry` | 403 | ✔ | ✔ |
| `POST /tracked-games`, `PATCH /tracked-games/:id` | 403 | 403 | ✔ |
| `GET /audit` | 403 | 403 | ✔ |

Session and request controls: scrypt password hashes; opaque random token in an `HttpOnly`, `SameSite=Strict` cookie (`Secure` in production), with only its SHA-256 stored; CSRF header `x-gamepulse-admin: 1` required on non-GET requests; lockout after 5 failures in 15 minutes per IP and username (in memory); inputs validated with zod.

### 8.2 Database security

- A dedicated database user `admin_svc`, separate from the Catalog, Analytics and pipeline credentials.
- Schema isolation: `admin_svc` has `SELECT` only on `core`, `marts` and `ops`, and can write only to schema `admin`.
- Least privilege inside `admin`: `session` (read, insert, delete); `tracked_game` (read, insert, update); `retry_request` (read, insert); `audit_log` (read, insert only); `user_account` (read only). Creating users needs the owner connection, supplied only to the provisioning command.
- The pipeline role can read `tracked_game` and `retry_request` and update only the columns `status`, `started_at`, `finished_at`, `new_run_id`, `message`.
- A partial unique index allows at most one pending or running retry per run.
- The migration `infra/db/06_admin.sql` only adds objects, is idempotent, and was tested against a database that already had scripts 01–05.
- The roles above are the intended design. Connecting `admin_svc` to the production RDS and changing its default password is a deployment step documented in [workshop 5.6.1](../5-workshop/5.6-admin-access/5.6.1-admin-schema/).

### 8.3 Administration features

- **Overview:** Catalog API, Analytics API and database status; last data update; counts of games and snapshots; missing data; source status.
- **Pipeline:** run history with filters, success/failure, and a Retry action for failed runs (Operator and Admin); recent retry requests with their status.
- **Tracked games:** search and filter; Admin can add a game, edit it, and stop or resume tracking. A retry or a tracked-game change is a request recorded in the database for the pipeline to act on (contract in `services/admin/DB_CONTRACT.md`).
- Every page has loading, empty and error states with a **Try again** action.

### 8.4 Audit logging

Logins, failed logins (with IP address), pipeline retry requests and tracked-game additions or changes are written to `admin.audit_log` in the same request. The table is append-only for the service (insert and read only, no update or delete). Passwords and session tokens are never stored in it. Only Admins can read it, newest first.

### 8.5 Testing — 25 integration tests

Tests run against an in-memory PostgreSQL (PGlite) that executes the real SQL scripts in `infra/db/`, with the service connected as role `admin_svc`. Result: 25 of 25 passed. Typecheck and production builds of the service and the UI also passed.

| Group | Tests | What is checked |
|---|:---:|---|
| Authentication | 5 | Session required on every data route; cookie flags; writes rejected without the CSRF header; lockout after 5 wrong passwords; logout invalidates the session |
| Session expiration | 1 | An expired session is rejected and cleaned up at the next login |
| Role matrix | 6 | Viewer, Operator and Admin can read the shared pages; for each role the status of retry, add, edit and audit calls |
| Status | 2 | Which services are up; counts of games, snapshots and missing data |
| Pipeline | 2 | Run history filters; Operators and Admins can retry, Viewers cannot (403); only failed runs (409 otherwise); only one open retry per run (409); unknown run (404) |
| Tracked games | 4 | Only Admins change the list; add, duplicate rejected, deactivate and audited; `%` in search treated literally; input validation and unknown games |
| Provisioning (CLI) | 1 | Create and disable users; import tracked games from `core` |
| Database grants | 2 | `admin_svc` cannot modify core data, users or audit history, and `analytics_ro` cannot read sessions; the pipeline can claim retries with the documented SQL |
| Migration | 2 | Running `06_admin.sql` twice on an existing database leaves old schemas, grants and data unchanged; `admin_svc` can read tables created later |

Also checked by hand on a local demo with fake data: login and logout, the three roles in the browser, empty, error and loading states, and the compiled CLI. **Local testing vs production smoke check:** the 25 tests and the manual checks are local only. They do not cover a real PostgreSQL/RDS, the Caddy configuration, or the EC2 host. Separately, on December 22, 2026 I ran read-only HTTP smoke checks against production (see 8.6). They confirm that Caddy routes to the admin container and that unauthenticated requests are refused, but no login, role check or retry was run on production.

### 8.6 Deployment

- The `admin` service is defined in `docker-compose.prod.yml` from the image `gamepulse-admin` on GHCR (built with the other four images). It listens on internal port 3003 and is not published to the internet.
- Hardening: `read_only` filesystem, `cap_drop: ALL`, `no-new-privileges`, non-root user, and a health check on `/health`.
- Configuration comes from `.env.prod` (`DATABASE_URL_ADMIN`, `SESSION_TTL_HOURS`, health URLs); secrets are not committed.
- Caddy routes `/api/admin/*` to `admin:3003` and serves the admin UI at `/admin/`.
- Steps: apply `06_admin.sql`, set the `admin_svc` password, restart the `admin` container, then create the first Admin with the CLI ([workshop 5.6.1](../5-workshop/5.6-admin-access/5.6.1-admin-schema/) and [5.6.2](../5-workshop/5.6-admin-access/5.6.2-first-admin/)).
- Production smoke check (read-only HTTP, December 22, 2026): health 200, UI 200, protected route 401, HTTP redirects to HTTPS. This is not an integration test.

### 8.7 Personal contribution

- I designed the admin database schema and migration, the role and permission model, and the contract with the pipeline (`DB_CONTRACT.md`, `API.md`).
- I implemented the Admin API (routes, controllers, services, repositories), the account CLI, and the Vue admin UI with its role-aware screens.
- I wrote the 25 integration tests and ran the typecheck and production builds. I checked the UI by hand on a local demo with fake data.
- I recorded the approved exception to the "only the pipeline writes" rule (the admin service may write only to schema `admin`) in the project documents.
- I wrote this document and the workshop pages for Glue, Athena, Budgets and IAM. I did not run those AWS console steps myself.
