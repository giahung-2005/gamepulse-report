---
title : "Create the First Admin Account"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.6.2. </b> "
---

There is **no default account**. The first Admin is created with a command that runs inside the `admin` container. The service user `admin_svc` is deliberately not allowed to create users, so the command needs the database **owner** connection, supplied only for that one command.

1. In a Session Manager session on EC2, go to the repository folder.
2. Read the owner connection string without saving it in the shell history, and export it for this shell only:

```bash
read -rs -p "Owner database URL: " DATABASE_URL_ADMIN_OWNER; echo
export DATABASE_URL_ADMIN_OWNER
```

   The value has the form `postgres://<master-user>:<password>@<rds-endpoint>:5432/gamepulse?sslmode=require`.

3. Run the command. `-e DATABASE_URL_ADMIN_OWNER` passes the variable from your shell to the container without writing the value in the command line:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod exec -it \
  -e DATABASE_URL_ADMIN_OWNER admin \
  node services/admin/dist/cli.js create-user <username> admin
```

4. Type a password when prompted (at least 12 characters, hidden while typing). Expected output: `Saved user <username> (admin).`
5. Remove the variable:

```bash
unset DATABASE_URL_ADMIN_OWNER
```

##### Other account commands

Use the same command with another role or action:

| Goal | Command (after `node services/admin/dist/cli.js`) |
|---|---|
| Create an Operator | `create-user <username> operator` |
| Create a Viewer | `create-user <username> viewer` |
| Reset a password or change a role | `create-user <username> <role>` again (old sessions are signed out) |
| Disable an account | `disable-user <username>` (also ends its sessions) |
| Copy games from `core.dim_game` into the tracked list | `import-tracked` |

{{% notice warning %}}
Create one named account per person. Do not share the Admin login, and disable accounts when people leave the team. Do not paste the owner URL or any password into chat, tickets or screenshots.
{{% /notice %}}

{{% notice note %}}
Run this on the real server once and record the result: the command itself is covered by tests against a temporary database, but the `docker compose exec` step depends on your production image and `.env.prod`.
{{% /notice %}}
