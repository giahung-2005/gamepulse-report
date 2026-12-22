---
title : "Chạy và kiểm chứng truy vấn"
date : 2026-12-22
weight : 4
chapter : false
pre : " <b> 5.4.4. </b> "
---

Trong **Query editor** của Athena, chọn workgroup `gamepulse`, data source `AwsDataCatalog`, database `gamepulse_analytics`.

##### 1. Đếm số dòng

```sql
SELECT COUNT(*) AS games FROM gamepulse_analytics.game_summary;
```

Kết quả mong đợi: `1000`. Nếu ra `1001` nghĩa là dòng header đang bị đọc như dữ liệu: kiểm tra `skip.header.line.count` ở 5.4.2.

##### 2. Top 10 game theo số người chơi hiện tại

```sql
SELECT name, TRY_CAST(current_players AS BIGINT) AS players
FROM gamepulse_analytics.game_summary
WHERE TRY_CAST(current_players AS BIGINT) > 0
ORDER BY players DESC
LIMIT 10;
```

Ở lần chạy đã kiểm chứng (21/12/2026), các dòng đầu là Counter-Strike 2 (700.975 người chơi) và Dota 2 (465.781 người chơi). Đây là **giá trị snapshot**, không phải số đo thị trường theo thời gian thực.

##### 3. Top 10 mức giảm giá

```sql
SELECT name,
       TRY_CAST(discount_pct AS INTEGER)       AS discount,
       TRY_CAST(current_price AS DECIMAL(10,2)) AS price
FROM gamepulse_analytics.game_summary
WHERE TRY_CAST(discount_pct AS INTEGER) > 0
ORDER BY discount DESC, name
LIMIT 10;
```

Lần chạy đã kiểm chứng trả về 10 dòng với mức giảm tối đa 95%.

##### Đọc chi phí của một truy vấn

4. Sau khi truy vấn xong, mở tab **Query stats** (hoặc danh sách **Recent queries**) và ghi lại **Data scanned**. Với tập dữ liệu này con số dưới 1 MB, nhưng Athena tính tối thiểu 10 MB mỗi truy vấn, nên nhiều truy vấn nhỏ vẫn cộng dồn. Nên viết ít truy vấn nhưng chuẩn.
5. Chỉ chọn những cột cần dùng; với CSV, Athena vẫn đọc toàn bộ file, nhưng thói quen này quan trọng khi dữ liệu lớn lên.

##### Kiểm tra file kết quả

6. Trong S3, mở `athena-results/`. Mỗi truy vấn để lại một file `.csv` và một file `.csv.metadata`. Đây là kết quả đầu ra chứ không phải dữ liệu nguồn, và có thể xoá khi không cần nữa (lifecycle rule hoặc dọn thủ công, xem 5.7).

| Kiểm tra | Mong đợi |
|---|---|
| Số dòng | 1.000 |
| Truy vấn người chơi | 10 dòng |
| Truy vấn giảm giá | 10 dòng |
| File kết quả | Được ghi dưới `athena-results/` |

<!-- Cần thêm ảnh chụp: Athena query editor hiển thị kết quả top 10 người chơi -->
