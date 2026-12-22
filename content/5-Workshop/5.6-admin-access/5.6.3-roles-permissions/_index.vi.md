---
title : "Vai trò và quyền hạn"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.6.3. </b> "
---

Mỗi vai trò bao gồm mọi thứ vai trò bên dưới làm được: Viewer, rồi Operator, rồi Admin.

| Khả năng | Viewer | Operator | Admin |
|---|:---:|:---:|:---:|
| Xem trạng thái service, số liệu dữ liệu, dữ liệu thiếu, nguồn | ✔ | ✔ | ✔ |
| Xem lịch sử chạy pipeline và các yêu cầu retry gần đây | ✔ | ✔ | ✔ |
| Xem danh sách tracked games | ✔ | ✔ | ✔ |
| **Yêu cầu retry** một lần chạy pipeline bị lỗi | – | ✔ | ✔ |
| **Thêm** tracked game, đổi tên hoặc nhóm, **dừng hoặc tiếp tục** tracking | – | – | ✔ |
| Xem **nhật ký kiểm toán** | – | – | ✔ |

##### Ai nên có vai trò nào

| Vai trò | Người điển hình | Ví dụ |
|---|---|---|
| Viewer | Thành viên nhóm, mentor, người review | Kiểm tra dữ liệu còn mới |
| Operator | Người vận hành nền tảng | Yêu cầu retry sau một lần chạy lỗi |
| Admin | Một hoặc hai chủ sở hữu | Quản lý danh sách tracked game và xem nhật ký kiểm toán |

##### Quyền được thực thi ở đâu

1. **Server (có thẩm quyền):** mỗi route được bảo vệ đều kiểm tra vai trò. Viewer gọi trực tiếp API retry sẽ nhận `403 FORBIDDEN`. Gọi route bất kỳ mà không có session sẽ nhận `401 UNAUTHENTICATED`.
2. **Trình duyệt (tiện lợi):** UI ẩn những nút người dùng không dùng được và chuyển người không phải Admin khỏi `/admin/audit`.
3. **Database:** ngay cả khi service có lỗi, nó cũng không thể làm hỏng dữ liệu ứng dụng, vì `admin_svc` không ghi được ngoài schema `admin` (5.6.1).

##### “Retry” và “Tracked games” thực sự làm gì

{{% notice warning %}}
Cả hai tính năng đều **ghi ý định vào database**. Repository pipeline có retry worker (`retry_worker.py`, scheduler gọi mỗi 30 giây) nhận các yêu cầu đang chờ, và pipeline đọc danh sách tracked (hợp đồng ở `services/admin/DB_CONTRACT.md`). Container pipeline là profile tuỳ chọn (`collection`): nếu nó không chạy, retry sẽ nằm ở `pending`. Hãy thử retry từ đầu đến cuối trên server trước khi dựa vào nó; điều này chưa được kiểm chứng trên production.
{{% /notice %}}

##### Nhật ký kiểm toán ghi gì

| Hành động | Ghi khi |
|---|---|
| `login` / `login failed` | Người dùng đăng nhập, hoặc nhập sai mật khẩu (kèm địa chỉ IP) |
| `pipeline retry` | Operator hoặc Admin yêu cầu retry (run ID và tên flow) |
| `tracked game add` / `tracked game update` | Admin thêm hoặc sửa một game (app ID và giá trị mới) |

Nhật ký chỉ thêm: service chèn được dòng nhưng không sửa hay xoá được. Mật khẩu và session token không bao giờ được ghi vào đó.
