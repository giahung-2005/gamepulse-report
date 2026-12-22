---
title : "Verify Permissions"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.3.3. </b> "
---

Test both what is allowed and what must be refused. Run these from a machine where the AWS CLI is configured with a user that may call `iam:SimulatePrincipalPolicy` (for example your admin user). Nothing here changes any resource.

1. Get the ARN of an operator user, for example `arn:aws:iam::<ACCOUNT_ID>:user/<operator-name>`.
2. Check an action that **must be allowed** (writing a query result):

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::<ACCOUNT_ID>:user/<operator-name> \
  --action-names s3:PutObject \
  --resource-arns arn:aws:s3:::gamepulse-data-prod/athena-results/test.csv \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output text
```

Expected: `s3:PutObject   allowed`

3. Check actions that **must be refused**:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::<ACCOUNT_ID>:user/<operator-name> \
  --action-names s3:DeleteObject s3:PutObject \
  --resource-arns arn:aws:s3:::gamepulse-data-prod/raw/athena/game_summary/game_summary.csv \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output text
```

Expected: both `implicitDeny`.

4. Check the instance role the same way, using its role ARN:
   - `s3:PutObject` on `raw/athena/game_summary/game_summary.csv` is `allowed`.
   - `athena:StartQueryExecution` is `implicitDeny`.
   - `s3:DeleteObject` on any object is `implicitDeny`.

5. Finally, sign in as an operator in the console and open Athena. The **Workgroup** list should let you pick `gamepulse` (created in 5.4.3). The `primary` workgroup should refuse to run a query.

{{% notice note %}}
The policy simulator is a prediction from policies. The real proof is in 5.4: queries must succeed in workgroup `gamepulse` and fail elsewhere.
{{% /notice %}}
