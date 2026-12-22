---
title : "Kiểm soát chi phí (AWS Budgets)"
date : 2026-12-22
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

GamePulse được dự kiến tốn khoảng **48,09 USD mỗi tháng** trước khi thêm Athena và Glue Data Catalog. Đây là ước tính khi lập kế hoạch, không phải hoá đơn. AWS Budgets theo dõi chi tiêu thực tế và gửi email cho bạn **trước khi** hết tháng.

| Budget | Phạm vi | Số tiền | Cảnh báo |
|---|---|---|---|
| `gamepulse-monthly` | Toàn tài khoản | 50 USD | 50% thực tế, 80% thực tế, 100% dự báo |
| `gamepulse-analytics` | Chỉ Athena và Glue | 5 USD | 80% thực tế, 100% thực tế |

Budgets chỉ **thông báo**, không dừng tài nguyên. Hành động khi có cảnh báo (ví dụ tắt workload không dùng) vẫn là quyết định thủ công.

#### Nội dung

1. [Tạo budget chi phí hàng tháng](5.5.1-monthly-budget/)
2. [Tạo budget cho analytics](5.5.2-analytics-budget/)
