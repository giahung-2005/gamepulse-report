---
title : "Tạo database và bảng Glue"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.4.2. </b> "
---

AWS Glue Data Catalog chỉ lưu *metadata*: database, bảng, các cột và vị trí S3. Ta tạo bằng DDL của Athena, nên **không cần Glue crawler hay Glue job** (và cũng không bị tính phí chúng).

Mọi cột đều khai báo kiểu `string`. Serde CSV (OpenCSVSerde) đọc tất cả dưới dạng văn bản, và truy vấn đổi kiểu bằng `TRY_CAST`. Giá trị không đổi được sẽ thành `NULL` thay vì làm cả truy vấn thất bại.

1. Trong thanh tìm kiếm, gõ **Athena** và mở Athena console (region **Sydney**).
2. Chọn **Query editor**. Ở ô **Workgroup** phía trên bên phải, chọn `gamepulse` (tạo ở 5.4.3). Nếu chưa tạo, hãy làm 5.4.3 trước.
3. Tạo database:

```sql
CREATE DATABASE IF NOT EXISTS gamepulse_analytics;
```

4. Tạo external table. Giữ các cột theo đúng thứ tự header CSV:

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS gamepulse_analytics.game_summary (
  game_id               string,
  steam_appid           string,
  name                  string,
  release_date          string,
  is_free               string,
  tracking_group        string,
  currency              string,
  current_price         string,
  regular_price         string,
  discount_pct          string,
  historical_low        string,
  current_players       string,
  avg_players_7d        string,
  review_positive_ratio string,
  data_as_of            string
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES ('separatorChar' = ',', 'quoteChar' = '"')
STORED AS TEXTFILE
LOCATION 's3://gamepulse-data-prod/raw/athena/game_summary/'
TBLPROPERTIES ('skip.header.line.count' = '1');
```

Các điểm cần kiểm tra:

- `LOCATION` là **thư mục** (prefix, kết thúc bằng `/`), không phải file.
- `skip.header.line.count` = `1` bỏ dòng header của CSV. Nếu thiếu, header trở thành một dòng dữ liệu và `COUNT(*)` trả về 1001.

5. Kiểm tra trong Glue console: tìm **AWS Glue**, chọn **Databases**, mở `gamepulse_analytics`, rồi **Tables in gamepulse_analytics**. Bạn sẽ thấy `game_summary` với vị trí S3 ở trên và 15 cột.

{{% notice info %}}
Athena hiển thị database và bảng từ Glue Data Catalog. Khi xoá bảng sau này, chỉ metadata bị xoá. File CSV vẫn nằm trong S3 cho đến khi bạn xoá (xem 5.7).
{{% /notice %}}

<!-- Cần thêm ảnh chụp: Glue console > Tables > game_summary (schema + location) -->
