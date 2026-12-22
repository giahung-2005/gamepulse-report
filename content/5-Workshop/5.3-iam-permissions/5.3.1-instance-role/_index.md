---
title : "Review the EC2 Instance Role"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.3.1. </b> "
---

The instance already has a role (instance profile) that lets the AWS CLI on the server upload to S3 without access keys. Here we review it. We do **not** add Athena or Glue permissions to it: the app and the export job never run queries.

1. In the search bar, search for **IAM** and open the IAM console.
2. Choose **Roles** and open the role attached to the GamePulse EC2 instance.
   - To find the name: EC2 console, select the instance, **Security** tab, **IAM Role**.
3. In **Permissions**, confirm two kinds of policies:
   - `AmazonSSMManagedInstanceCore` (AWS managed). This is what lets you use Session Manager and Run Command.
   - A customer-managed or inline policy for S3, matching the policy below.

The S3 policy in the repository (`infra/aws/iam-ec2-s3-policy.json`), with the bucket filled in:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucketPrefixes",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::gamepulse-data-prod",
      "Condition": {
        "StringLike": { "s3:prefix": ["raw/*", "dumps/*"] }
      }
    },
    {
      "Sid": "ReadWriteRawAndDumps",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": [
        "arn:aws:s3:::gamepulse-data-prod/raw/*",
        "arn:aws:s3:::gamepulse-data-prod/dumps/*"
      ]
    }
  ]
}
```

4. Check that the snapshot path `raw/athena/game_summary/` is covered: it sits under `raw/*`, so no policy change is needed.
5. Check **Trust relationships**: the only trusted principal must be `ec2.amazonaws.com`.

{{% notice info %}}
The role can read and write objects but cannot delete them (`s3:DeleteObject` is not granted). A mistaken or malicious command on the server cannot wipe the bucket.
{{% /notice %}}

<!-- Screenshot to add: IAM role > Permissions tab showing the two policies -->
