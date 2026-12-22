---
title: "Workshop"
date: 2026-12-22
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Workshop này mở rộng nền tảng **GamePulse** đã triển khai với phân quyền, analytics serverless và kiểm soát chi phí trên AWS, đồng thời tài liệu hoá bảng điều khiển quản trị của ứng dụng. Nội dung dùng:

- **AWS IAM** để tách quyền của EC2 (chỉ upload) và của những người chạy analytics.
- **Amazon S3** để lưu snapshot CSV đã export và kết quả truy vấn Athena.
- **AWS Glue Data Catalog** và **Amazon Athena** để truy vấn snapshot bằng SQL, không cần database server, crawler hay ETL job.
- **AWS Budgets** để cảnh báo trước khi chi phí, kể cả Athena và Glue, tăng ngoài dự kiến.
- **GamePulse Admin Dashboard** với ba vai trò, nhật ký kiểm toán và user database riêng bị giới hạn quyền.

![Kiến trúc GamePulse](/images/5-Workshop/5.1-Workshop-overview/architecture.webp)

## Phần nào đã kiểm chứng, phần nào là đề xuất

| Phần | Trạng thái |
|---|---|
| Snapshot S3, bảng Glue, truy vấn Athena (21/12/2026) | Đã kiểm chứng, dùng workgroup `primary` |
| Admin API và UI, kiểm tra chỉ đọc trên production (22/12/2026) | Đã kiểm chứng |
| 25 integration test của admin | Đạt ở local |
| Policy cho người vận hành analytics, workgroup `gamepulse`, hai budget | **Đề xuất**, chưa tạo |
| Retry đầu cuối trên production | Chưa kiểm chứng |

Các bước trên AWS console ở mục 5.3 đến 5.5 được viết từ bằng chứng dự án và tài liệu AWS; chúng không được thực thi khi viết.

## Các mục

1. [Giới thiệu](5.1-workshop-overview/)
2. [Điều kiện tiên quyết](5.2-prerequisites/)
3. [Phân quyền AWS (IAM)](5.3-iam-permissions/)
4. [Phân tích SQL serverless](5.4-serverless-analytics/)
5. [Kiểm soát chi phí (AWS Budgets)](5.5-budgets/)
6. [Admin Dashboard và phân quyền](5.6-admin-access/)
7. [Dọn dẹp tài nguyên](5.7-cleanup/)
8. [Đánh giá và hướng phát triển](5.8-evaluation/)
