---
title : "Admin Dashboard và phân quyền"
date : 2026-12-22
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

Admin Dashboard (`/admin/`) cho phép người vận hành theo dõi và quản lý GamePulse mà không cần truy cập database:

- Trạng thái Catalog API, Analytics API và database.
- Lần cập nhật dữ liệu gần nhất, số game và snapshot, dữ liệu còn thiếu.
- Lịch sử chạy pipeline (thành công và thất bại) và yêu cầu retry cho các lần chạy lỗi.
- Danh sách game đang được tracking.
- Nhật ký kiểm toán cho mọi hành động nhạy cảm.

Hệ thống gồm một API Express (`services/admin`, cổng 3003, container `admin`) và một ứng dụng Vue 3 một trang do Caddy phục vụ tại `/admin/`. Caddy chuyển `/api/admin/*` tới API.

#### Thiết kế bảo mật

| Vấn đề | Cách xử lý |
|---|---|
| Xác thực | Tên đăng nhập và mật khẩu. Mật khẩu được băm bằng scrypt. |
| Session | Token ngẫu nhiên trong cookie `HttpOnly`, `SameSite=Strict`, `Secure`. Database chỉ lưu SHA-256 của token. Hết hạn sau 8 giờ. |
| Brute force | 5 lần sai mật khẩu trong 15 phút sẽ khoá cặp IP và username đó (HTTP 429). |
| Phân quyền | Ba vai trò, kiểm tra **ở server** cho mọi request. UI chỉ ẩn nút. |
| CSRF | Mọi `POST` và `PATCH` phải kèm header `x-gamepulse-admin: 1`. |
| Database | Service dùng user riêng `admin_svc`. Đọc được `core`, `marts`, `ops` nhưng **chỉ ghi vào schema `admin`**. |
| Kiểm toán | Đăng nhập, đăng nhập sai, retry và thay đổi tracked game được ghi vào bảng chỉ thêm (append-only). |

{{% notice warning %}}
Các giới hạn đã biết, cần người phụ trách bảo mật xem xét: chưa có xác thực đa yếu tố, chưa có màn hình quản lý user (tài khoản được tạo bằng lệnh), bộ đếm khoá tài khoản nằm trong bộ nhớ (reset khi container khởi động lại), và `/admin/` truy cập được từ internet. Hãy cân nhắc giới hạn theo địa chỉ IP.
{{% /notice %}}

#### Nội dung

1. [Áp dụng schema admin cho database](5.6.1-admin-schema/)
2. [Tạo tài khoản Admin đầu tiên](5.6.2-first-admin/)
3. [Vai trò và quyền hạn](5.6.3-roles-permissions/)
4. [Kiểm chứng Admin Dashboard](5.6.4-verify-admin/)
