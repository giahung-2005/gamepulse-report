---
title : "Verify the Admin Dashboard"
date : 2026-12-22
weight : 4
chapter : false
pre : " <b> 5.6.4. </b> "
---

##### 1. Network and HTTPS checks

Run these from any machine. They were run against https://pjgamepulse.duckdns.org on December 22, 2026.

```bash
curl -i http://pjgamepulse.duckdns.org/
curl -i https://pjgamepulse.duckdns.org/api/admin/health
curl -i https://pjgamepulse.duckdns.org/admin/
curl -i -X POST -H "x-gamepulse-admin: 1" -H "content-type: application/json" \
  -d "{}" https://pjgamepulse.duckdns.org/api/admin/status/data
```

| Check | Observed result |
|---|---|
| HTTP to HTTPS | `308 Permanent Redirect` to `https://pjgamepulse.duckdns.org/` |
| Admin API health | `200`, body `{"status":"ok"}` |
| Admin UI | `200`, HTML page |
| Security headers | `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy` present |
| Protected route without a session | `401` with `"code":"UNAUTHENTICATED"` |

##### 2. Login and role checks

Create one account per role (5.6.2), then sign in at `https://pjgamepulse.duckdns.org/admin/` with each one:

| Account | What you should see |
|---|---|
| Viewer | Overview, Pipeline, Tracked games. No **Retry** button, no **Add game** form, no **Audit log** link. |
| Operator | Same, plus a **Retry** button on a *failed* run |
| Admin | Everything, including **Add game**, **Stop** / **Resume**, and **Audit log** |

3. As the Viewer, open `https://pjgamepulse.duckdns.org/admin/audit`. You should be sent back to the Overview.
4. Check the sign-out and expiry behaviour: choose **Sign out**, press the browser's back button, and confirm you land on the login page. A session also ends automatically after 8 hours.
5. Check the lockout: enter a wrong password 5 times for the same username, then a 6th time. The 6th attempt should say *Too many failed attempts*.

##### 3. Check the audit trail

6. Sign in as Admin and open **Audit log**. You should see the sign-ins and the failed attempts from step 5, newest first, with the user name and time (UTC).

##### 4. Check the dashboard pages

| Page | Loading | Data | Empty | Error |
|---|---|---|---|---|
| Overview | “Loading…” | Service cards, counts, missing data, sources | “No games have been loaded yet.” / “No source status yet.” | Message with **Try again** |
| Pipeline | “Loading…” | Run table, filters in the URL, retry list | “No pipeline runs match.” | Message with **Try again** |
| Tracked games | “Loading…” | Table, search and filter in the URL | “No tracked games match.” | Message with **Try again** |
| Audit log | “Loading…” | Table | “No data yet.” | Message with **Try again** |

{{% notice note %}}
On the Overview page, **Catalog API** and **Analytics API** show *Up* when their `/health` endpoint answers. If one shows *Down*, check that container with `docker compose ps` first.
{{% /notice %}}

<!-- Screenshots to add: login page, Overview, Pipeline (operator with Retry), Tracked games (admin), Audit log -->
