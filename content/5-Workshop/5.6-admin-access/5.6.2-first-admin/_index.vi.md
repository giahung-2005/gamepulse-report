---
title : "Tạo tài khoản Admin đầu tiên"
date : 2026-12-22
weight : 2
chapter : false
pre : " <b> 5.6.2. </b> "
---

**Không có tài khoản mặc định.** Admin đầu tiên được tạo bằng một lệnh chạy bên trong container `admin`. User dịch vụ `admin_svc` cố ý không được phép tạo user, nên lệnh cần kết nối **owner** của database, chỉ cung cấp cho đúng lệnh đó.

1. Trong session Session Manager trên EC2, đi tới thư mục repository.
2. Đọc chuỗi kết nối owner mà không lưu vào lịch sử shell, và export chỉ cho shell này:

```bash
read -rs -p "Owner database URL: " DATABASE_URL_ADMIN_OWNER; echo
export DATABASE_URL_ADMIN_OWNER
```

   Giá trị có dạng `postgres://<master-user>:<password>@<rds-endpoint>:5432/gamepulse?sslmode=require`.

3. Chạy lệnh. `-e DATABASE_URL_ADMIN_OWNER` truyền biến từ shell vào container mà không ghi giá trị trong dòng lệnh:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod exec -it \
  -e DATABASE_URL_ADMIN_OWNER admin \
  node services/admin/dist/cli.js create-user <username> admin
```

4. Nhập mật khẩu khi được hỏi (ít nhất 12 ký tự, bị ẩn khi gõ). Kết quả mong đợi: `Saved user <username> (admin).`
5. Xoá biến:

```bash
unset DATABASE_URL_ADMIN_OWNER
```

##### Các lệnh tài khoản khác

Dùng cùng lệnh với vai trò hoặc hành động khác:

| Mục tiêu | Lệnh (sau `node services/admin/dist/cli.js`) |
|---|---|
| Tạo Operator | `create-user <username> operator` |
| Tạo Viewer | `create-user <username> viewer` |
| Đặt lại mật khẩu hoặc đổi vai trò | chạy lại `create-user <username> <role>` (các session cũ bị đăng xuất) |
| Vô hiệu hoá tài khoản | `disable-user <username>` (đồng thời kết thúc các session của nó) |
| Sao chép game từ `core.dim_game` vào danh sách tracked | `import-tracked` |

{{% notice warning %}}
Tạo một tài khoản có tên cho từng người. Không dùng chung đăng nhập Admin, và vô hiệu hoá tài khoản khi người đó rời nhóm. Không dán URL owner hay bất kỳ mật khẩu nào vào chat, ticket hoặc ảnh chụp màn hình.
{{% /notice %}}

{{% notice note %}}
Hãy chạy lệnh này trên server thật một lần và ghi lại kết quả: bản thân lệnh đã được kiểm thử trên database tạm, nhưng bước `docker compose exec` phụ thuộc vào image production và `.env.prod` của bạn.
{{% /notice %}}
