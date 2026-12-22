---
title : "Phân tích SQL serverless"
date : 2026-12-22
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

Mục tiêu: truy vấn dữ liệu game bằng SQL **mà không** phải chạy thêm database server, Glue ETL job hay crawler.

```text
RDS PostgreSQL (marts.game_summary)
   │  psql \copy, user chỉ đọc, từ EC2 qua Session Manager
   ▼
S3  s3://gamepulse-data-prod/raw/athena/game_summary/game_summary.csv
   │  định nghĩa bảng (database + external table)
   ▼
AWS Glue Data Catalog  gamepulse_analytics.game_summary
   │  metadata + vị trí S3
   ▼
Amazon Athena (workgroup gamepulse)  ──►  s3://gamepulse-data-prod/athena-results/
```

| Bước | Điều xảy ra |
|---|---|
| Export | 15 cột của `marts.game_summary` (1.000 game) được ghi ra CSV |
| Upload | Instance role của EC2 upload CSV vào prefix `raw/athena/game_summary/` |
| Catalog | DDL của Athena tạo database Glue và một external table trỏ vào prefix đó |
| Query | Athena quét CSV và ghi kết quả vào `athena-results/` |

{{% notice warning %}}
Đây là **snapshot thủ công, một lần**. Chạy lại bước export (5.4.1) khi cần dữ liệu mới hơn. Không có gì tự động đồng bộ.
{{% /notice %}}

#### Nội dung

1. [Export snapshot lên S3](5.4.1-export-snapshot/)
2. [Tạo database và bảng Glue](5.4.2-glue-catalog/)
3. [Tạo workgroup Athena](5.4.3-athena-workgroup/)
4. [Chạy và kiểm chứng truy vấn](5.4.4-run-queries/)
