---
title : "Giới thiệu"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

Workshop này mở rộng nền tảng **GamePulse** đã triển khai (https://pjgamepulse.duckdns.org) với khả năng phân tích SQL serverless, kiểm soát chi phí và mô hình phân quyền. GamePulse đang chạy trên một EC2 (Docker Compose + Caddy) cùng cơ sở dữ liệu RDS PostgreSQL riêng tư tại region Sydney (`ap-southeast-2`). Các phần VPC, EC2, RDS và CI/CD **không** được lặp lại ở đây.

![Kiến trúc GamePulse](/images/5-Workshop/5.1-Workshop-overview/architecture.webp)

Nội dung sẽ xây dựng:

- **“AWS IAM”** cấp cho mỗi đối tượng đúng quyền tối thiểu: role của EC2 (chỉ upload snapshot CSV) và một policy riêng cho người vận hành (chạy truy vấn Athena, quản lý bảng Glue).
- **“Amazon S3”** lưu snapshot CSV đã export và kết quả truy vấn Athena ở hai prefix tách biệt.
- **“AWS Glue Data Catalog”** chứa database `gamepulse_analytics` và bảng ngoài `game_summary`. Không dùng Glue crawler hay ETL job.
- **“Amazon Athena”** chạy SQL serverless trực tiếp trên file CSV trong S3, trong một workgroup riêng có giới hạn dữ liệu quét mỗi truy vấn.
- **“AWS Budgets”** gửi cảnh báo trước khi chi phí hàng tháng (và chi phí Athena/Glue) vượt kiểm soát.
- **“GamePulse Admin Dashboard”** là bảng điều khiển ở tầng ứng dụng, có đăng nhập riêng, ba vai trò (Viewer, Operator, Admin) và nhật ký kiểm toán.

| Phần | Mục |
|---|---|
| Phân quyền AWS | 5.3 |
| Phân tích SQL serverless (Glue + Athena) | 5.4 |
| Kiểm soát chi phí (Budgets) | 5.5 |
| Admin Dashboard và phân quyền theo vai trò | 5.6 |
| Dọn dẹp tài nguyên | 5.7 |

{{% notice warning %}}
Dữ liệu Athena là **snapshot export thủ công** từ `marts.game_summary`, không phải bản sao trực tiếp hay theo lịch của RDS. Các giá trị trong Athena là giá trị tại thời điểm snapshot, không phải số liệu thị trường theo thời gian thực.
{{% /notice %}}

{{% notice note %}}
Không nằm trong workshop này: Glue crawler hoặc ETL job, export theo lịch (EventBridge), AWS Lake Formation và cấu hình high availability. Nền tảng chạy trên một EC2 và một RDS Single-AZ.
{{% /notice %}}
