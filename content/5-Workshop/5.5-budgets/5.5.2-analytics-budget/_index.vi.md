---
title : "Tạo budget cho analytics"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.5.2. </b> "
---

Budget toàn tài khoản có thể che mất một lỗ rò nhỏ: Athena tính tiền theo dữ liệu quét, nên một vòng lặp truy vấn chạy mất kiểm soát sẽ hầu như không làm budget 50 USD nhúc nhích. Một budget riêng, nhỏ cho Athena và Glue sẽ cho thấy điều đó nhanh chóng.

1. Trong **Budgets**, chọn **Create budget**, rồi **Customize (advanced)**, **Cost budget**, **Next**.
2. **Details**
   - **Budget name:** `gamepulse-analytics`
   - **Period:** Monthly, **Recurring budget**, **Fixed**
   - **Budgeted amount:** `5` (USD)
3. Ở **Budget scope**, chọn **Filter specific AWS cost dimensions**, rồi **Add filter**:
   - **Dimension:** Service
   - **Values:** `Amazon Athena` và `AWS Glue` (phí Glue Data Catalog nằm dưới AWS Glue)
   - Áp dụng filter, rồi chọn **Next**.
4. **Configure alerts**: thêm hai cảnh báo, **80%** (Actual) và **100%** (Actual), cùng gửi tới hộp thư chung của nhóm.
5. Kiểm tra lại và chọn **Create budget**.

{{% notice note %}}
Dữ liệu chi phí có thể mất tới khoảng 24 giờ mới xuất hiện, nên budget mới tạo ban đầu hiện 0 USD. Budgets được kiểm tra vài lần mỗi ngày, không theo thời gian thực. Giới hạn dữ liệu mỗi truy vấn của workgroup (5.4.3) là lớp bảo vệ thời gian thực; budget là lưới an toàn hàng tháng.
{{% /notice %}}

##### Những gì không được bao phủ

- Chi phí lưu trữ S3 cho snapshot và kết quả truy vấn nhỏ nhưng không nằm trong filter này (S3 dùng chung với dữ liệu của ứng dụng, nên lọc theo dịch vụ sẽ lẫn cả hai).
- Budget không dừng bất cứ thứ gì. Nếu có cảnh báo, hãy xem **Cost Explorer** nhóm theo service, rồi danh sách **Recent queries** của Athena.

##### Rà soát

| Budget | Kiểm tra |
|---|---|
| `gamepulse-monthly` | Trạng thái *OK*, 3 ngưỡng cảnh báo |
| `gamepulse-analytics` | Filter hiển thị Athena và Glue, 2 ngưỡng cảnh báo |

<!-- Cần thêm ảnh chụp: chi tiết budget gamepulse-analytics với filter Service -->
