---
title : "Roles and Permissions"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.6.3. </b> "
---

Each role includes everything the role below it can do: Viewer, then Operator, then Admin.

| Capability | Viewer | Operator | Admin |
|---|:---:|:---:|:---:|
| See service status, data counts, missing data, sources | ✔ | ✔ | ✔ |
| See pipeline run history and recent retry requests | ✔ | ✔ | ✔ |
| See the tracked games list | ✔ | ✔ | ✔ |
| **Request a retry** of a failed pipeline run | – | ✔ | ✔ |
| **Add** a tracked game, change its name or group, **stop or resume** tracking | – | – | ✔ |
| See the **audit log** | – | – | ✔ |

##### Who should get which role

| Role | Typical person | Example |
|---|---|---|
| Viewer | Team members, mentors, reviewers | Checks that the data is fresh |
| Operator | Person who runs the platform | Requests a retry after a failed run |
| Admin | One or two owners | Manages the tracked game list and reviews the audit log |

##### Where permissions are enforced

1. **Server (authoritative):** each protected route checks the role. A Viewer who calls the retry API directly gets `403 FORBIDDEN`. Calling any route without a session gives `401 UNAUTHENTICATED`.
2. **Browser (convenience):** the UI hides buttons the user cannot use and sends non-Admins away from `/admin/audit`.
3. **Database:** even a bug in the service cannot damage the application data, because `admin_svc` cannot write outside schema `admin` (5.6.1).

##### What “Retry” and “Tracked games” actually do

{{% notice warning %}}
Both features **record the intent in the database**. The pipeline repository includes a retry worker (`retry_worker.py`, polled every 30 seconds by the scheduler) that claims pending requests, and the pipeline reads the tracked list (contract in `services/admin/DB_CONTRACT.md`). The pipeline container is an optional profile (`collection`): if it is not running, a retry stays `pending`. Test a retry end to end on the server before relying on it; this was not verified on production.
{{% /notice %}}

##### What the audit log records

| Action | Recorded when |
|---|---|
| `login` / `login failed` | A user signs in, or enters a wrong password (with the IP address) |
| `pipeline retry` | An Operator or Admin requests a retry (run ID and flow name) |
| `tracked game add` / `tracked game update` | An Admin adds or changes a game (app ID and the new values) |

The log is append-only: the service can insert rows but cannot update or delete them. Passwords and session tokens are never written to it.
