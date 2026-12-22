---
title: "Đề xuất dự án"
date: 2026-12-22
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# GamePulse - Nền tảng phân tích dữ liệu game

## 1. Đặt vấn đề

Thông tin game PC bị phân tán giữa các cửa hàng và nhà cung cấp dữ liệu bên ngoài. Người chơi phải truy cập nhiều website để so sánh giá, mức giảm giá, số người chơi và đánh giá. Dữ liệu lịch sử cũng khó được tổng hợp thành một góc nhìn phân tích nhất quán.

GamePulse giải quyết vấn đề này bằng cách tích hợp metadata game và các chỉ số thị trường vào một ứng dụng web thống nhất, đồng thời cung cấp khả năng phân tích SQL serverless riêng trên AWS, cùng một bảng điều khiển quản trị có phân quyền theo vai trò.

## 2. Giải pháp đề xuất

GamePulse là nền tảng web dạng container, triển khai tại AWS Asia Pacific (Sydney), `ap-southeast-2`.

- **Frontend:** Vue 3, TypeScript, Vite và ECharts; các giao diện khám phá, chi tiết, so sánh và phân tích game.
- **Backend:** các API Catalog, Analytics và Admin viết bằng TypeScript/Express, mỗi API dùng thông tin đăng nhập database riêng.
- **Xử lý dữ liệu:** thu thập bằng Python và biến đổi bằng dbt, với các schema PostgreSQL raw, staging, core và marts. Thu thập là workload tuỳ chọn, không phải dịch vụ production chạy liên tục.
- **Hosting:** Amazon EC2 với Docker Compose và Caddy, dùng Amazon RDS PostgreSQL riêng tư.
- **Phân phối:** GitHub Actions build container image, đẩy lên GHCR và deploy lên EC2 qua SSH.
- **Analytics serverless:** Amazon Athena truy vấn bản snapshot CSV xuất từ PostgreSQL và lưu trên Amazon S3, dùng metadata của AWS Glue Data Catalog.
- **Quản trị:** Admin Dashboard (`/admin/`) có đăng nhập riêng, ba vai trò và nhật ký kiểm toán.
- **Theo dõi chi phí:** AWS Budgets nằm trong danh sách dịch vụ đã triển khai. Các ngưỡng budget cụ thể và giới hạn dữ liệu quét mỗi truy vấn Athena ở Mục 6 là **đề xuất**, chưa triển khai.

Website production: https://pjgamepulse.duckdns.org

Mã nguồn: https://github.com/KayMeo/Project-GamePulse

## 3. Luồng hoạt động đầu cuối

### 3.1 Thu thập và chuẩn bị dữ liệu

Dự án hỗ trợ thu thập thông tin game từ Steam, IsThereAnyDeal, IGDB và SteamSpy. Các thành phần thu thập bằng Python và biến đổi bằng dbt chuẩn bị các tập dữ liệu chuẩn hoá và phục vụ phân tích. Database production chứa bộ dữ liệu đã khôi phục gồm 1.000 game. Container thu thập là tuỳ chọn; dự án không khẳng định việc thu thập liên tục từ mọi nhà cung cấp.

### 3.2 Luồng xử lý request của ứng dụng

1. DuckDNS phân giải tên miền của ứng dụng về địa chỉ public của EC2.
2. Người dùng truy cập Caddy qua HTTPS thông qua Internet Gateway của VPC. Request HTTP được chuyển hướng sang HTTPS.
3. Caddy phục vụ frontend và admin UI, và chuyển các request API (`/api/admin/*` tới Admin API) vào các container nội bộ.
4. Các backend service truy cập RDS PostgreSQL qua TCP cổng 5432. RDS không truy cập được từ internet.
5. Ứng dụng trả về thông tin khám phá game, so sánh, giá, số người chơi và dữ liệu phân tích.

### 3.3 CI/CD và vận hành

1. Một workflow GitHub Actions chạy thủ công thực hiện kiểm tra dự án và build năm container image: gateway, catalog, analytics, admin và pipeline.
2. Các image được đẩy lên GHCR.
3. Job deploy kết nối tới EC2 bằng SSH, cập nhật repository, kéo image và khởi động Docker Compose.
4. Systems Manager cung cấp quản trị từ xa. Một smoke test GitHub OIDC/STS/SSM riêng đã được kiểm chứng; deploy production vẫn dùng SSH.
5. CloudWatch alarm, thông báo SNS và AWS Budgets hỗ trợ giám sát vận hành và chi phí.

### 3.4 Luồng phân tích serverless - đã kiểm chứng ngày 21/12/2026

1. Người vận hành kết nối EC2 bằng Session Manager.
2. Một kết nối PostgreSQL chỉ đọc xuất 15 cột được chọn từ `marts.game_summary` bằng `psql` ở định dạng CSV.
3. Bản snapshot 1.000 game (98.582 byte) được upload bằng AWS CLI trên EC2 với instance role lên `s3://gamepulse-data-prod/raw/athena/game_summary/game_summary.csv`.
4. DDL của Athena tạo database Glue `gamepulse_analytics` và bảng ngoài `game_summary` dùng OpenCSVSerde, bỏ qua dòng header. Các cột có kiểu chuỗi, được đổi kiểu bằng `TRY_CAST` trong truy vấn.
5. Athena đọc dữ liệu qua metadata của Glue và ghi kết quả vào `s3://gamepulse-data-prod/athena-results/`. Lần chạy đã kiểm chứng dùng workgroup `primary` mặc định.
6. Việc kiểm chứng xác nhận bộ dữ liệu 1.000 game và các truy vấn top 10 người chơi và giảm giá chạy thành công.

```sql
SELECT name, TRY_CAST(current_players AS BIGINT) AS players
FROM gamepulse_analytics.game_summary
WHERE TRY_CAST(current_players AS BIGINT) > 0
ORDER BY players DESC
LIMIT 10;
```

Kết quả quan sát được gồm Counter-Strike 2 (700.975 người chơi) và Dota 2 (465.781 người chơi). Truy vấn giảm giá trả về các tựa game giảm tới 95%. Đây là giá trị snapshot, không phải số đo thị trường theo thời gian thực.

### 3.5 Admin Dashboard và kiểm soát truy cập

Admin Dashboard hiển thị trạng thái Catalog/Analytics/database, lần cập nhật dữ liệu gần nhất, số game và snapshot, dữ liệu thiếu, lịch sử chạy pipeline, yêu cầu retry, tracked games và nhật ký kiểm toán.

| Khả năng | Viewer | Operator | Admin |
|---|:---:|:---:|:---:|
| Xem trạng thái, số liệu dữ liệu, lịch sử pipeline, tracked games | ✔ | ✔ | ✔ |
| Yêu cầu retry một lần chạy pipeline bị lỗi | – | ✔ | ✔ |
| Thêm / sửa / dừng tracked games | – | – | ✔ |
| Xem nhật ký kiểm toán | – | – | ✔ |

Thiết kế bảo mật: mật khẩu băm bằng scrypt; session token ngẫu nhiên trong cookie `HttpOnly`, `SameSite=Strict`, `Secure` (database chỉ lưu SHA-256, hết hạn sau 8 giờ); khoá tài khoản sau 5 lần đăng nhập sai trong 15 phút; vai trò được thực thi ở server; header CSRF cho `POST`/`PATCH`; nhật ký kiểm toán chỉ thêm. Service dùng user database riêng `admin_svc`, đọc được `core`, `marts` và `ops` nhưng chỉ ghi vào schema `admin`. Admin đầu tiên được tạo bằng lệnh chạy trong container (`create-user <username> admin`); không có tài khoản mặc định. Các thay đổi retry và tracked game được ghi vào database. Repository pipeline có một retry worker (`retry_worker.py`, scheduler gọi mỗi 30 giây theo README của pipeline) nhận các dòng `admin.retry_request`, và pipeline đọc `admin.tracked_game`. Container pipeline là profile tuỳ chọn (`collection`), nên trên production một retry chỉ được xử lý khi container đó chạy. Việc retry từ đầu đến cuối trên production **chưa** được kiểm chứng.

Kiểm tra production ngày 22/12/2026: HTTP chuyển sang HTTPS (308); `/api/admin/health` trả 200; `/admin/` trả 200; các route admin được bảo vệ trả 401 khi không có session.

### 3.6 Phân quyền AWS (IAM)

Instance role đã tồn tại và được triển khai. Policy và group cho người vận hành analytics bên dưới là **đề xuất**, chưa được tạo trong tài khoản.

| Đối tượng | Danh tính | Được làm | Không được làm |
|---|---|---|---|
| Job export của EC2 | Instance role | Đọc/ghi `raw/*` và `dumps/*` trong S3 | Athena, Glue, xoá object |
| Người vận hành analytics (**đề xuất**) | IAM group với policy `GamePulseAnalyticsOperator` | Truy vấn trong workgroup `gamepulse`, đọc bảng Glue, đọc `raw/athena/*`, ghi `athena-results/*` | Workgroup khác, prefix khác, xoá object |
| GitHub Actions | OIDC role (smoke test hiện có) | Lấy credential tạm thời cho smoke test SSM | Deploy production (vẫn dùng SSH) |

## 4. Tính năng bổ sung và kiến trúc

- HTTPS qua chứng chỉ tự động của Caddy, chuyển hướng HTTP và HSTS.
- Subnet public cho ứng dụng và subnet private cho database, với security group riêng.
- Các cổng API nội bộ không mở trực tiếp ra internet.
- Xác thực admin, phân quyền theo vai trò và kiểm toán được triển khai trong ứng dụng.
- IAM instance role cho truy cập S3 giới hạn; credential tạm thời và một smoke test OIDC riêng.
- SQL serverless không cần thêm database server, Glue ETL job hay crawler.

### Tóm tắt kiến trúc

![GamePulse architecture](/images/5-Workshop/5.1-Workshop-overview/architecture.webp)

*Kiến trúc GamePulse trên AWS (Sydney, ap-southeast-2).*

### Hạn chế hiện tại

Bộ dữ liệu Athena là snapshot xuất thủ công, không phải đồng bộ trực tiếp từ RDS. Ứng dụng chạy trên một EC2 và một RDS Single-AZ; không phải kiến trúc high availability. CI/CD production vẫn dùng SSH. Admin Dashboard chưa có xác thực đa yếu tố và chưa có màn hình quản lý user, bộ đếm khoá tài khoản nằm trong bộ nhớ, và các yêu cầu retry chỉ được xử lý khi container pipeline tuỳ chọn chạy (chưa kiểm chứng đầu cuối trên production). Log container tập trung, lập lịch EventBridge, chuyển sang Parameter Store và các S3 lifecycle policy mới không thuộc giải pháp đã triển khai.

## 5. Trách nhiệm của các dịch vụ AWS

| STT | Dịch vụ AWS | Trách nhiệm |
|---|---|---|
| 1 | Amazon EC2 | Docker Compose, Caddy, các API, pipeline tuỳ chọn; t3.small, 30 GiB EBS. |
| 2 | Amazon RDS | PostgreSQL riêng tư, db.t4g.micro, Single-AZ. |
| 3 | Amazon S3 | Dữ liệu, snapshot CSV cho phân tích và kết quả truy vấn Athena. |
| 4 | Amazon VPC | Cách ly mạng, subnet, route table, Internet Gateway, security group. |
| 5 | AWS IAM | Instance role và quyền giới hạn. Một policy riêng cho người vận hành analytics được đề xuất, chưa tạo. |
| 6 | AWS STS | Credential tạm thời, gồm smoke test GitHub OIDC. |
| 7 | AWS Systems Manager | Quản trị bằng Session Manager và smoke test Run Command. |
| 8 | Amazon CloudWatch | Giám sát hạ tầng và cảnh báo. |
| 9 | Amazon SNS | Gửi thông báo cảnh báo. |
| 10 | AWS Budgets | Ngưỡng ngân sách và cảnh báo chi phí. |
| 11 | AWS Glue Data Catalog | Database, schema bảng ngoài và vị trí S3. |
| 12 | Amazon Athena | SQL serverless trên bộ dữ liệu đã xuất. Lần chạy đã kiểm chứng dùng workgroup `primary`; workgroup riêng `gamepulse` là đề xuất. |

## 6. Chi phí

Ước tính ban đầu khoảng **48,09 USD mỗi tháng**, trước khi thêm Athena và Glue Data Catalog. Đây là ước tính khi lập kế hoạch, không phải hoá đơn hay báo giá được tính lại.

| Hạng mục chi phí | Yếu tố tạo chi phí |
|---|---|
| EC2 và EBS | Số giờ chạy và dung lượng đã cấp. |
| RDS | Giờ chạy instance, dung lượng và backup. |
| VPC/kết nối public | IPv4 public và truyền dữ liệu. |
| S3 | Đối tượng lưu trữ, request và truyền dữ liệu. |
| CloudWatch và SNS | Mức dùng alarm, giám sát và thông báo. |
| IAM, STS và Systems Manager | Mức dùng tính năng; không có compute riêng. |
| AWS Budgets | Mức dùng tính năng budget. |
| Glue Data Catalog | Lưu metadata và request; một database và một bảng. |
| Athena | Dữ liệu quét mỗi truy vấn, tối thiểu 10 MB. |

Bộ dữ liệu khoảng 96,3 KiB. Athena tính tối thiểu cho mỗi truy vấn nên không nên tính chi phí chỉ theo kích thước file. Không cần thêm EC2, Glue crawler hay Glue ETL job.

### Kiểm soát chi phí và dọn dẹp

- Budget **đề xuất**: `gamepulse-monthly` 50 USD (cảnh báo 50% và 80% thực tế, 100% dự báo) và `gamepulse-analytics` 5 USD cho Athena và Glue (80% và 100% thực tế). Budgets chỉ thông báo, không dừng tài nguyên.
- Workgroup Athena **đề xuất** `gamepulse` với giới hạn 100 MB dữ liệu quét mỗi truy vấn và vị trí kết quả cố định.
- Chỉ giữ các snapshot S3 và kết quả truy vấn cần thiết.
- Trước khi tháo dỡ cuối cùng, lưu backup database và bằng chứng dự án; chỉ gỡ EC2/EBS, RDS, đối tượng S3, metadata catalog và tài nguyên giám sát không dùng sau khi được chấp thuận.

## 7. Tóm tắt kiểm chứng

| Kiểm tra | Kết quả |
|---|---|
| Endpoint HTTPS production | Đã kiểm chứng trước đó: HTTP 200, HTTP chuyển sang HTTPS. |
| Health endpoint của Catalog và Analytics | Đã kiểm chứng trước đó: kết nối database. |
| Smoke test GitHub OIDC và SSM | Đã kiểm chứng trước đó, tách biệt với deploy SSH. |
| Export PostgreSQL | Xuất thành công 1.000 dòng. |
| Upload snapshot lên S3 | Đã xác nhận đối tượng 98.582 byte. |
| Glue catalog | Đã xác nhận `gamepulse_analytics.game_summary` và vị trí S3. |
| Truy vấn người chơi của Athena | Thành công, 10 kết quả. |
| Truy vấn giảm giá của Athena | Thành công, 10 kết quả. |
| Admin API và UI trên production (22/12/2026) | Health 200, UI 200, route được bảo vệ trả 401. |
| Test tự động của Admin service | 25/25 đạt (database tạm trong bộ nhớ). |

Chưa kiểm chứng trên production: policy cho người vận hành analytics, workgroup `gamepulse` và giới hạn quét, hai budget, và việc tạo Admin đầu tiên qua `docker compose exec`.

## 8. Admin Service - Chi tiết kỹ thuật

### 8.1 RBAC và thực thi ở phía server

Các vai trò xếp theo thứ tự Viewer < Operator < Admin. Mọi route được bảo vệ đều kiểm tra vai trò ở server (middleware `authenticate`, rồi `requireRole`); trình duyệt chỉ ẩn các điều khiển. Thiếu hoặc hết hạn session trả `401 UNAUTHENTICATED`; không đủ vai trò trả `403 FORBIDDEN`.

| Endpoint | Viewer | Operator | Admin |
|---|:---:|:---:|:---:|
| `GET /status/services`, `/status/data`, `/pipeline/runs`, `/pipeline/retries`, `/tracked-games`, `/auth/me` | ✔ | ✔ | ✔ |
| `POST /pipeline/runs/:runId/retry` | 403 | ✔ | ✔ |
| `POST /tracked-games`, `PATCH /tracked-games/:id` | 403 | 403 | ✔ |
| `GET /audit` | 403 | 403 | ✔ |

Kiểm soát session và request: mật khẩu băm scrypt; token ngẫu nhiên không có ý nghĩa trong cookie `HttpOnly`, `SameSite=Strict` (`Secure` ở production), chỉ lưu SHA-256 của nó; header CSRF `x-gamepulse-admin: 1` bắt buộc với request không phải GET; khoá tài khoản sau 5 lần sai trong 15 phút theo IP và username (trong bộ nhớ); dữ liệu đầu vào được kiểm tra bằng zod.

### 8.2 Bảo mật database

- Một user database riêng `admin_svc`, tách biệt với thông tin đăng nhập của Catalog, Analytics và pipeline.
- Cô lập schema: `admin_svc` chỉ có `SELECT` trên `core`, `marts` và `ops`, và chỉ ghi được vào schema `admin`.
- Đặc quyền tối thiểu trong `admin`: `session` (đọc, thêm, xoá); `tracked_game` (đọc, thêm, sửa); `retry_request` (đọc, thêm); `audit_log` (đọc, chỉ thêm); `user_account` (chỉ đọc). Việc tạo user cần kết nối owner, chỉ cung cấp cho lệnh tạo tài khoản.
- Role pipeline đọc được `tracked_game` và `retry_request` và chỉ cập nhật các cột `status`, `started_at`, `finished_at`, `new_run_id`, `message`.
- Một unique index một phần cho phép tối đa một retry đang chờ hoặc đang chạy cho mỗi run.
- Migration `infra/db/06_admin.sql` chỉ thêm đối tượng, idempotent, và đã được kiểm thử trên database đã có các script 01-05.
- Các role trên là thiết kế dự kiến. Kết nối `admin_svc` với RDS production và đổi mật khẩu mặc định của nó là một bước triển khai, được mô tả trong [workshop 5.6.1](../5-workshop/5.6-admin-access/5.6.1-admin-schema/).

### 8.3 Tính năng quản trị

- **Overview:** trạng thái Catalog API, Analytics API và database; lần cập nhật dữ liệu gần nhất; số game và snapshot; dữ liệu thiếu; trạng thái nguồn.
- **Pipeline:** lịch sử chạy có bộ lọc, thành công/thất bại, và thao tác Retry cho các lần chạy lỗi (Operator và Admin); các yêu cầu retry gần đây kèm trạng thái.
- **Tracked games:** tìm kiếm và lọc; Admin thêm game, sửa, dừng hoặc tiếp tục tracking. Một retry hoặc thay đổi tracked game là một yêu cầu được ghi vào database để pipeline xử lý (hợp đồng ở `services/admin/DB_CONTRACT.md`).
- Mỗi trang đều có trạng thái đang tải, rỗng và lỗi, kèm thao tác **Try again**.

### 8.4 Nhật ký kiểm toán

Đăng nhập, đăng nhập thất bại (kèm địa chỉ IP), yêu cầu retry pipeline và việc thêm hoặc đổi tracked game được ghi vào `admin.audit_log` ngay trong cùng request. Với service, bảng này chỉ thêm (chỉ đọc và thêm, không sửa hay xoá). Mật khẩu và session token không bao giờ được lưu vào đó. Chỉ Admin đọc được, mới nhất trước.

### 8.5 Kiểm thử - 25 integration test

Các test chạy trên PostgreSQL trong bộ nhớ (PGlite) thực thi các script SQL thật trong `infra/db/`, với service kết nối bằng role `admin_svc`. Kết quả: 25/25 đạt. Typecheck và production build của service và UI cũng đạt.

| Nhóm | Số test | Nội dung kiểm tra |
|---|:---:|---|
| Xác thực | 5 | Mọi route dữ liệu đều cần session; cờ của cookie; thao tác ghi bị từ chối nếu thiếu header CSRF; khoá sau 5 lần sai mật khẩu; đăng xuất làm vô hiệu session |
| Hết hạn session | 1 | Session hết hạn bị từ chối và được dọn ở lần đăng nhập kế tiếp |
| Ma trận vai trò | 6 | Viewer, Operator và Admin đọc được các trang chung; với mỗi vai trò, mã trạng thái của các lời gọi retry, add, edit và audit |
| Trạng thái | 2 | Service nào đang chạy; số game, snapshot và dữ liệu thiếu |
| Pipeline | 2 | Bộ lọc lịch sử chạy; Operator và Admin retry được, Viewer không (403); chỉ run đã lỗi (409 nếu không); mỗi run chỉ một retry đang mở (409); run không tồn tại (404) |
| Tracked games | 4 | Chỉ Admin đổi được danh sách; thêm, từ chối trùng, vô hiệu hoá và có kiểm toán; `%` trong ô tìm kiếm được hiểu đúng nghĩa đen; kiểm tra đầu vào và game không tồn tại |
| Tạo tài khoản (CLI) | 1 | Tạo và vô hiệu hoá user; nhập tracked games từ `core` |
| Quyền database | 2 | `admin_svc` không sửa được dữ liệu core, user hay lịch sử kiểm toán, và `analytics_ro` không đọc được session; pipeline nhận được retry bằng SQL đã ghi trong hợp đồng |
| Migration | 2 | Chạy `06_admin.sql` hai lần trên database đã có dữ liệu giữ nguyên schema, quyền và dữ liệu cũ; `admin_svc` đọc được các bảng tạo sau |

Ngoài ra đã kiểm tra thủ công trên bản demo local với dữ liệu giả: đăng nhập và đăng xuất, ba vai trò trên trình duyệt, các trạng thái rỗng, lỗi và đang tải, và CLI đã build. **Kiểm thử local và smoke check production:** 25 test và các kiểm tra thủ công chỉ chạy local. Chúng không phủ RDS PostgreSQL thật, cấu hình Caddy hay máy EC2. Riêng ngày 22/12/2026, tôi chạy các smoke check HTTP chỉ đọc trên production (xem 8.6). Chúng xác nhận Caddy chuyển đúng tới container admin và request chưa xác thực bị từ chối, nhưng không có đăng nhập, kiểm tra vai trò hay retry nào được chạy trên production.

### 8.6 Triển khai

- Service `admin` được định nghĩa trong `docker-compose.prod.yml` từ image `gamepulse-admin` trên GHCR (build cùng bốn image còn lại). Nó lắng nghe ở cổng nội bộ 3003 và không mở ra internet.
- Gia cố: filesystem `read_only`, `cap_drop: ALL`, `no-new-privileges`, user không phải root, và health check tại `/health`.
- Cấu hình lấy từ `.env.prod` (`DATABASE_URL_ADMIN`, `SESSION_TTL_HOURS`, các URL health); bí mật không được commit.
- Caddy chuyển `/api/admin/*` tới `admin:3003` và phục vụ admin UI tại `/admin/`.
- Các bước: áp dụng `06_admin.sql`, đặt mật khẩu `admin_svc`, khởi động lại container `admin`, rồi tạo Admin đầu tiên bằng CLI ([workshop 5.6.1](../5-workshop/5.6-admin-access/5.6.1-admin-schema/) và [5.6.2](../5-workshop/5.6-admin-access/5.6.2-first-admin/)).
- Smoke check production (HTTP chỉ đọc, 22/12/2026): health 200, UI 200, route được bảo vệ 401, HTTP chuyển sang HTTPS. Đây không phải integration test.

### 8.7 Đóng góp cá nhân

- Tôi đã thiết kế schema database admin và migration, mô hình vai trò và quyền, và hợp đồng với pipeline (`DB_CONTRACT.md`, `API.md`).
- Tôi đã triển khai Admin API (route, controller, service, repository), CLI tạo tài khoản và admin UI Vue với các màn hình theo vai trò.
- Tôi đã viết 25 integration test, chạy typecheck và production build. Tôi đã kiểm tra UI thủ công trên bản demo local với dữ liệu giả.
- Tôi đã ghi lại ngoại lệ đã được chấp thuận cho quy tắc "chỉ pipeline được ghi" (admin service chỉ được ghi vào schema `admin`) trong các tài liệu dự án.
- Tôi đã viết tài liệu này và các trang workshop về Glue, Athena, Budgets và IAM. Tôi không tự chạy các bước trên AWS console đó.
