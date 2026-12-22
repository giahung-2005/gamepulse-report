---
title : "Kiểm chứng Admin Dashboard"
date : 2026-12-22
weight : 4
chapter : false
pre : " <b> 5.6.4. </b> "
---

##### 1. Kiểm tra mạng và HTTPS

Chạy các lệnh này từ máy bất kỳ. Chúng đã được chạy với https://pjgamepulse.duckdns.org vào ngày 22/12/2026.

```bash
curl -i http://pjgamepulse.duckdns.org/
curl -i https://pjgamepulse.duckdns.org/api/admin/health
curl -i https://pjgamepulse.duckdns.org/admin/
curl -i -X POST -H "x-gamepulse-admin: 1" -H "content-type: application/json" \
  -d "{}" https://pjgamepulse.duckdns.org/api/admin/status/data
```

| Kiểm tra | Kết quả quan sát được |
|---|---|
| HTTP sang HTTPS | `308 Permanent Redirect` tới `https://pjgamepulse.duckdns.org/` |
| Health của Admin API | `200`, body `{"status":"ok"}` |
| Admin UI | `200`, trang HTML |
| Security headers | Có `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy` |
| Route được bảo vệ khi không có session | `401` với `"code":"UNAUTHENTICATED"` |

##### 2. Kiểm tra đăng nhập và vai trò

Tạo một tài khoản cho mỗi vai trò (5.6.2), rồi đăng nhập tại `https://pjgamepulse.duckdns.org/admin/` bằng từng tài khoản:

| Tài khoản | Bạn sẽ thấy |
|---|---|
| Viewer | Overview, Pipeline, Tracked games. Không có nút **Retry**, không có form **Add game**, không có liên kết **Audit log**. |
| Operator | Như trên, cộng thêm nút **Retry** trên một lần chạy *failed* |
| Admin | Tất cả, gồm **Add game**, **Stop** / **Resume** và **Audit log** |

3. Với Viewer, mở `https://pjgamepulse.duckdns.org/admin/audit`. Bạn phải bị chuyển về Overview.
4. Kiểm tra đăng xuất và hết hạn: chọn **Sign out**, bấm nút back của trình duyệt và xác nhận bạn quay về trang đăng nhập. Session cũng tự kết thúc sau 8 giờ.
5. Kiểm tra khoá tài khoản: nhập sai mật khẩu 5 lần cho cùng một username, rồi lần thứ 6. Lần thứ 6 phải báo *Too many failed attempts*.

##### 3. Kiểm tra dấu vết kiểm toán

6. Đăng nhập bằng Admin và mở **Audit log**. Bạn sẽ thấy các lần đăng nhập và các lần thất bại ở bước 5, mới nhất ở trên, kèm tên người dùng và thời gian (UTC).

##### 4. Kiểm tra các trang của dashboard

| Trang | Đang tải | Dữ liệu | Rỗng | Lỗi |
|---|---|---|---|---|
| Overview | “Loading…” | Thẻ service, số liệu, dữ liệu thiếu, nguồn | “No games have been loaded yet.” / “No source status yet.” | Thông báo kèm **Try again** |
| Pipeline | “Loading…” | Bảng run, bộ lọc nằm trong URL, danh sách retry | “No pipeline runs match.” | Thông báo kèm **Try again** |
| Tracked games | “Loading…” | Bảng, tìm kiếm và bộ lọc nằm trong URL | “No tracked games match.” | Thông báo kèm **Try again** |
| Audit log | “Loading…” | Bảng | “No data yet.” | Thông báo kèm **Try again** |

{{% notice note %}}
Ở trang Overview, **Catalog API** và **Analytics API** hiện *Up* khi endpoint `/health` của chúng phản hồi. Nếu một cái hiện *Down*, hãy kiểm tra container đó bằng `docker compose ps` trước.
{{% /notice %}}

<!-- Cần thêm ảnh chụp: trang đăng nhập, Overview, Pipeline (operator có Retry), Tracked games (admin), Audit log -->
