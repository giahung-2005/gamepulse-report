---
title: "Đánh giá và hướng phát triển"
date: 2026-12-22
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Kết quả

- Bộ dữ liệu 1.000 game đã được export, đưa vào catalog Glue và truy vấn bằng Athena mà không cần thêm server nào.
- Admin Dashboard bổ sung kiểm soát theo vai trò (Viewer, Operator, Admin) với kiểm tra ở server, nhật ký kiểm toán chỉ thêm và user database chỉ ghi được vào schema `admin`.
- 25 integration test đạt ở local, và các kiểm tra chỉ đọc trên endpoint production khớp với thiết kế.

## Hạn chế

- Dữ liệu Athena là snapshot thủ công; không đồng bộ với RDS.
- Một EC2 và một RDS Single-AZ: không có high availability.
- Deploy production vẫn dùng SSH.
- Admin Dashboard chưa có xác thực đa yếu tố hay màn hình quản lý user; bộ đếm khoá tài khoản nằm trong bộ nhớ.
- Retry chỉ được xử lý khi container pipeline tuỳ chọn chạy; chưa kiểm chứng đầu cuối trên production.
- Policy cho người vận hành, workgroup `gamepulse` và các budget là đề xuất, còn cần được tạo và kiểm thử.

## Hướng phát triển

1. Tạo policy, workgroup và budget đã đề xuất, rồi ghi kết quả vào 5.3 đến 5.5.
2. Lập lịch export snapshot (ví dụ bằng EventBridge) và chỉ giữ bản mới nhất, hoặc phân vùng theo ngày.
3. Thêm xác thực đa yếu tố và giới hạn `/admin/` theo địa chỉ IP.
4. Thử retry đầu cuối trên production khi container pipeline đang chạy.
5. Chuyển deploy production từ SSH sang đường OIDC và Systems Manager đã được kiểm chứng ở dạng smoke test.
6. Chuyển các bước thủ công trên console thành infrastructure as code.
