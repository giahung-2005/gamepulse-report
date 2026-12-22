---
title : "Rà soát role của EC2"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.3.1. </b> "
---

Instance đã có một role (instance profile) cho phép AWS CLI trên server upload lên S3 mà không cần access key. Ở đây ta chỉ rà soát. Ta **không** thêm quyền Athena hay Glue vào role này: ứng dụng và job export không bao giờ chạy truy vấn.

1. Trong thanh tìm kiếm, gõ **IAM** và mở IAM console.
2. Chọn **Roles** và mở role gắn với EC2 của GamePulse.
   - Cách tìm tên role: EC2 console, chọn instance, tab **Security**, mục **IAM Role**.
3. Trong **Permissions**, xác nhận có hai loại policy:
   - `AmazonSSMManagedInstanceCore` (AWS managed). Policy này cho phép dùng Session Manager và Run Command.
   - Một policy S3 (customer-managed hoặc inline) khớp với policy bên dưới.

Policy S3 trong repository (`infra/aws/iam-ec2-s3-policy.json`), đã điền tên bucket:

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

4. Kiểm tra đường dẫn snapshot `raw/athena/game_summary/` đã được cover: nó nằm dưới `raw/*` nên không cần sửa policy.
5. Kiểm tra **Trust relationships**: principal được tin cậy duy nhất phải là `ec2.amazonaws.com`.

{{% notice info %}}
Role này đọc và ghi được object nhưng không xoá được (`s3:DeleteObject` không được cấp). Một lệnh sai hoặc độc hại trên server không thể xoá sạch bucket.
{{% /notice %}}

<!-- Cần thêm ảnh chụp: IAM role > tab Permissions hiển thị hai policy -->
