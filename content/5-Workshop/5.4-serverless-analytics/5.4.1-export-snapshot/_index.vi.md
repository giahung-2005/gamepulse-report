---
title : "Export snapshot lên S3"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.4.1. </b> "
---

RDS là private nên việc export chạy **trên EC2**. Bạn vào EC2 bằng Session Manager và dùng user database **chỉ đọc**.

##### Mở session trên EC2

1. Mở **Systems Manager** console, chọn **Session Manager**, rồi **Start session**.
2. Chọn EC2 của GamePulse và chọn **Start session**.

Nếu instance không hiện trong danh sách, kiểm tra role của nó có `AmazonSSMManagedInstanceCore` (xem 5.3.1).

##### Export 15 cột của `marts.game_summary` ra CSV

3. Nhập mật khẩu chỉ đọc mà không để lại trong lịch sử shell:

```bash
read -rs -p "analytics_ro password: " PGPASSWORD; export PGPASSWORD
```

4. Export CSV:

```bash
psql "host=<rds-endpoint> dbname=gamepulse user=analytics_ro sslmode=require" -c "\copy (
  SELECT game_id, steam_appid, name, release_date, is_free, tracking_group,
         currency, current_price, regular_price, discount_pct, historical_low,
         current_players, avg_players_7d, review_positive_ratio, data_as_of
  FROM marts.game_summary ORDER BY game_id
) TO '/tmp/game_summary.csv' WITH (FORMAT csv, HEADER true)"
unset PGPASSWORD
```

{{% notice note %}}
Danh sách cột ở trên là ví dụ cho 15 cột có trong `marts.game_summary`. Định nghĩa bảng ở 5.4.2 **phải liệt kê đúng các cột đó theo đúng thứ tự** với header CSV của bạn. Nếu bạn export cột khác, hãy sửa cả hai nơi.
{{% /notice %}}

5. Kiểm tra file: phải có header cộng 1.000 dòng.

```bash
wc -l /tmp/game_summary.csv
ls -l /tmp/game_summary.csv
head -c 300 /tmp/game_summary.csv
```

Kết quả mong đợi: `1001` dòng. Lần chạy đã kiểm chứng tạo ra file 98.582 byte.

##### Upload bằng instance role

6. Upload vào prefix snapshot. Không cấu hình access key: CLI dùng instance role.

```bash
aws s3 cp /tmp/game_summary.csv \
  s3://gamepulse-data-prod/raw/athena/game_summary/game_summary.csv \
  --region ap-southeast-2
aws s3 ls s3://gamepulse-data-prod/raw/athena/game_summary/ --region ap-southeast-2
rm /tmp/game_summary.csv
```

7. Xác nhận danh sách có `game_summary.csv` với kích thước như mong đợi, rồi kết thúc session.

{{% notice info %}}
Chỉ giữ **duy nhất file CSV** trong `raw/athena/game_summary/`. Athena đọc mọi file trong prefix đó, nên một file thừa (bản sao cũ, README) sẽ thêm dòng hoặc làm hỏng việc phân tích.
{{% /notice %}}

<!-- Cần thêm ảnh chụp: terminal Session Manager hiển thị kết quả wc -l và aws s3 ls -->
