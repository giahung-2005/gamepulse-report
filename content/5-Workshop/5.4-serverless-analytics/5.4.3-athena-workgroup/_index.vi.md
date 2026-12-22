---
title : "Tạo workgroup Athena"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.4.3. </b> "
---

{{% notice note %}}
**Bước đề xuất.** Lần chạy đã kiểm chứng ngày 21/12/2026 dùng workgroup mặc định `primary`. Workgroup riêng `gamepulse` và giới hạn 100 MB là khuyến nghị, chưa được tạo.
{{% /notice %}}

Workgroup gom kết quả truy vấn về một chỗ, áp cùng cấu hình cho mọi người dùng và có thể **giới hạn lượng dữ liệu một truy vấn được quét**. Đây là lớp bảo vệ chi phí cho Athena, vốn tính tiền theo dữ liệu quét (tối thiểu 10 MB mỗi truy vấn).

1. Mở Athena console và chọn **Workgroups** ở menu trái, rồi **Create workgroup**.
2. **Name:** `gamepulse`. **Description:** `GamePulse analytics (snapshot of marts.game_summary)`.
3. Ở **Query result configuration**:
   - **Location of query result:** `s3://gamepulse-data-prod/athena-results/`
   - Bật **Override client-side settings** để mọi người dùng đều ghi kết quả vào vị trí này.
4. Ở **Data usage controls**, bật **Per-query data usage control** và đặt **Maximum data scanned per query** là `100` MB. Snapshot chỉ khoảng 96 KiB nên một truy vấn bình thường chỉ quét một phần rất nhỏ giới hạn này. Một sai sót (ví dụ trỏ bảng vào prefix rất lớn) sẽ bị chặn thay vì bị tính tiền.
5. Bật **Publish query metrics to CloudWatch** (tuỳ chọn; giúp xem số truy vấn và dữ liệu quét theo thời gian).
6. Chọn **Create workgroup**.

{{% notice note %}}
Nếu bạn đã chạy truy vấn ở workgroup `primary`, không mất gì: bảng Glue được dùng chung. Từ giờ hãy luôn chọn `gamepulse`. Policy ở 5.3.2 chỉ cho phép workgroup này.
{{% /notice %}}

7. Bạn không cần tạo thư mục `athena-results/`: nó xuất hiện trong bucket sau truy vấn đầu tiên.

<!-- Cần thêm ảnh chụp: Athena > Workgroups > gamepulse (cấu hình + data usage control) -->
