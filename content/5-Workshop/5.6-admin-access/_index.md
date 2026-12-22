---
title : "Admin Dashboard and Access Control"
date : 2026-12-22
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

The Admin Dashboard (`/admin/`) lets operators watch and manage GamePulse without database access:

- Status of the Catalog API, Analytics API and database.
- Last data update, number of games and snapshots, and missing data.
- Pipeline run history (success and failure) and retry requests for failed runs.
- The list of tracked games.
- An audit log of every sensitive action.

It is made of an Express API (`services/admin`, port 3003, container `admin`) and a Vue 3 single-page app served by Caddy at `/admin/`. Caddy routes `/api/admin/*` to the API.

#### Security design

| Concern | How it is handled |
|---|---|
| Authentication | Username and password. Passwords are hashed with scrypt. |
| Session | Random token in an `HttpOnly`, `SameSite=Strict`, `Secure` cookie. Only the SHA-256 of the token is stored in the database. Expires after 8 hours. |
| Brute force | 5 wrong passwords within 15 minutes locks that IP and username pair (HTTP 429). |
| Authorization | Three roles, checked **on the server** for every request. The UI only hides buttons. |
| CSRF | Every `POST` and `PATCH` must carry the header `x-gamepulse-admin: 1`. |
| Database | The service uses its own user `admin_svc`. It can read `core`, `marts`, `ops` but **write only to schema `admin`**. |
| Audit | Logins, failed logins, retries and tracked-game changes are recorded in an append-only table. |

{{% notice warning %}}
Known limits, to be reviewed by the security owner: no multi-factor authentication, no user-management screen (accounts are created with a command), the lockout counter is kept in memory (it resets when the container restarts), and `/admin/` is reachable from the internet. Consider restricting it by IP address.
{{% /notice %}}

#### Content

1. [Apply the admin database schema](5.6.1-admin-schema/)
2. [Create the first Admin account](5.6.2-first-admin/)
3. [Roles and permissions](5.6.3-roles-permissions/)
4. [Verify the Admin Dashboard](5.6.4-verify-admin/)
