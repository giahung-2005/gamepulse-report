---
title: "Evaluation and future directions"
date: 2026-12-22
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Results

- A 1,000-game dataset was exported, catalogued in Glue and queried in Athena without any new server.
- The Admin Dashboard adds role-based control (Viewer, Operator, Admin) with server-side checks, an append-only audit log and a database user that can write only to schema `admin`.
- 25 integration tests pass locally, and read-only checks of the production endpoints agree with the design.

## Limitations

- The Athena data is a manual snapshot; it is not synchronised with RDS.
- One EC2 instance and a Single-AZ RDS database: no high availability.
- Production deployment still uses SSH.
- The Admin Dashboard has no multi-factor authentication or user-management screen; its lockout counter is in memory.
- Retries are processed only when the optional pipeline container runs; this was not verified end to end on production.
- The operator policy, the `gamepulse` workgroup and the budgets are proposals that still need to be created and tested.

## Future directions

1. Create the proposed operator policy, workgroup and budgets, then record the results in 5.3 to 5.5.
2. Schedule the snapshot export (for example with EventBridge) and keep only the latest copy, or partition by date.
3. Add multi-factor authentication and restrict `/admin/` by IP address.
4. Test a retry end to end on production with the pipeline container running.
5. Move production deployment from SSH to the OIDC and Systems Manager path that was already verified as a smoke test.
6. Convert the manual console steps into infrastructure as code.
