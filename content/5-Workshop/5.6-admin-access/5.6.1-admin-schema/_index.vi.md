---
title : "Áp dụng schema admin cho database"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.6.1. </b> "
---

Migration `infra/db/06_admin.sql` tạo schema `admin`, role `admin_svc` và các quyền. Nó chỉ **thêm** đối tượng: không thay đổi schema, bảng hay dữ liệu hiện có, và chạy lại nhiều lần vẫn an toàn.

Điều kiện: các script trước (`01` đến `05`) đã được áp dụng, tức là các schema `core`, `marts`, `ops` và role `pipeline` đã tồn tại.

1. Mở một session Session Manager trên EC2 (như 5.4.1) và đi tới thư mục repository.
2. Chạy migration bằng tài khoản **owner** của database (master user của RDS). Nhập mật khẩu khi được hỏi:

```bash
psql "host=<rds-endpoint> dbname=gamepulse user=<master-user> sslmode=require" \
  -v ON_ERROR_STOP=1 -f infra/db/06_admin.sql
```

3. Migration tạo `admin_svc` với **mật khẩu mặc định chỉ dùng cho local**. Hãy đổi ngay. Trong `psql`, `\password` ẩn những gì bạn gõ:

```bash
psql "host=<rds-endpoint> dbname=gamepulse user=<master-user> sslmode=require"
```

```sql
\password admin_svc
\q
```

4. Đặt mật khẩu mới vào `.env.prod` (quyền `600`, không bao giờ commit):

```text
DATABASE_URL_ADMIN=postgres://admin_svc:<new-password>@<rds-endpoint>:5432/gamepulse?sslmode=require
```

5. Khởi động lại riêng container admin:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d admin
docker compose -f docker-compose.prod.yml --env-file .env.prod ps admin
```

Service phải chuyển sang trạng thái `healthy`.

##### Migration cấp những quyền gì

| Đối tượng | `admin_svc` | `pipeline` |
|---|---|---|
| `core`, `marts`, `ops` | chỉ đọc | (không đổi) |
| `admin.user_account` | đọc | – |
| `admin.session` | đọc, thêm, xoá | – |
| `admin.tracked_game` | đọc, thêm, sửa | đọc |
| `admin.retry_request` | đọc, thêm | đọc, chỉ sửa các cột trạng thái |
| `admin.audit_log` | đọc, thêm (không sửa hoặc xoá) | – |

{{% notice info %}}
Nếu migration dừng với lỗi *must be member of role "pipeline"*, nghĩa là master user không đặt được default privileges cho role đó. Chạy `GRANT pipeline TO <master-user>;` bằng master user, rồi chạy lại migration.
{{% /notice %}}
