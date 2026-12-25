---
title: "Giữ chi phí Athena trong tầm kiểm soát"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Athena không có server để tắt. Bạn trả tiền theo dữ liệu mỗi truy vấn quét, tối thiểu 10 MB mỗi truy vấn.

## Điều đó nghĩa là gì ở đây

Bộ dữ liệu khoảng 96 KiB nên một truy vấn rất rẻ. Rủi ro là một vòng lặp gửi nhiều truy vấn, hoặc sau này bảng trỏ vào thư mục lớn hơn nhiều.

## Cách bảo vệ tôi đề xuất

- Một Athena workgroup giới hạn 100 MB dữ liệu quét mỗi truy vấn.
- Một AWS Budget nhỏ chỉ cho Athena và Glue, tách khỏi budget hàng tháng của tài khoản.

Budget chỉ gửi cảnh báo, không dừng gì cả. **Hai cấu hình này là đề xuất, chưa được tạo.** Các bước nằm ở [Workshop 5.5](../../5-workshop/5.5-budgets/).
