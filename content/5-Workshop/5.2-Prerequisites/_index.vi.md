---
title : "Điều kiện tiên quyết"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

Workshop giả định GamePulse đã được triển khai:

| Hạng mục | Giá trị dùng trong workshop |
|---|---|
| Region | Asia Pacific (Sydney) `ap-southeast-2` |
| Website | https://pjgamepulse.duckdns.org |
| EC2 | Một instance `t3.small` chạy Docker Compose (Caddy, Catalog, Analytics, Admin) |
| Database | RDS PostgreSQL riêng tư, database `gamepulse`, schema `marts` đã có dữ liệu (1.000 game) |
| S3 bucket | `gamepulse-data-prod` |
| Truy cập EC2 | AWS Systems Manager Session Manager (không cần SSH trong workshop này) |

Hãy thay `<ACCOUNT_ID>`, `<rds-endpoint>` và các placeholder tương tự bằng giá trị của bạn. **Không bao giờ dán mật khẩu thật, access key hay chuỗi kết nối database đầy đủ vào ảnh chụp màn hình hoặc báo cáo.**

#### Quyền IAM cho người thực hiện workshop

Trong tài khoản lab, bạn có thể gắn managed policy `AdministratorAccess`. Hoặc gắn inline policy sau, chỉ bao gồm các dịch vụ dùng ở mục 5.3 đến 5.6:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GamePulseWorkshopPermissions",
      "Effect": "Allow",
      "Action": [
        "athena:*",
        "glue:*",
        "s3:*",
        "budgets:*",
        "sns:*",
        "iam:*",
        "ssm:StartSession",
        "ssm:TerminateSession"
      ],
      "Resource": "*"
    }
  ]
}
```

{{% notice warning %}}
`iam:*` và `s3:*` trên `*` chỉ chấp nhận được trong tài khoản lab. Trong production, hãy giới hạn theo các resource nêu ở mục 5.3.
{{% /notice %}}

IAM user của tài khoản cũ có thể cần chủ tài khoản bật **IAM user and role access to Billing information** (Account settings) trước khi mở được AWS Budgets.

#### Công cụ

- Trình duyệt đã đăng nhập AWS Management Console, region đặt là **Asia Pacific (Sydney)**. AWS Budgets và Billing là trang toàn cục nên region không ảnh hưởng.
- Trên EC2 (truy cập qua Session Manager): `psql` và AWS CLI. CLI dùng **instance role**; không cấu hình access key trên instance.
- Tài khoản database chỉ đọc để export: `analytics_ro` (chỉ đọc được `marts` và `ops`).
- Tuỳ chọn, để kiểm tra quyền từ máy của bạn: AWS CLI v2 đã cấu hình với IAM user của bạn.
