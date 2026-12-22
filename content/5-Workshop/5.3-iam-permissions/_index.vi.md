---
title : "Phân quyền AWS (IAM)"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

GamePulse tách biệt **ai upload dữ liệu** với **ai truy vấn dữ liệu**. Không ai có nhiều quyền hơn công việc cần, và không lưu access key dài hạn trên server.

| Đối tượng | Danh tính | Được làm | Không được làm |
|---|---|---|---|
| EC2 instance (job export) | Instance role | Ghi snapshot CSV vào `raw/*`, ghi bản dump vào `dumps/*` | Chạy Athena, sửa Glue, đụng vào `athena-results/` |
| Người vận hành analytics | IAM group `gamepulse-analytics-operators` | Chạy truy vấn trong workgroup `gamepulse`, đọc bảng Glue, đọc snapshot, ghi kết quả truy vấn | Xoá object, truy cập prefix S3 khác, dùng workgroup khác |
| GitHub Actions | OIDC role (đã có, smoke test riêng) | Lấy credential tạm thời cho smoke test SSM | Deploy production (vẫn dùng SSH) |

Instance role đã tồn tại. Group và policy cho người vận hành analytics là **đề xuất**, chưa được tạo.

GamePulse có hai tầng phân quyền. Mục này nói về **tầng AWS** (IAM). **Tầng ứng dụng** (Viewer, Operator, Admin trong dashboard) nằm ở mục 5.6.

#### Nội dung

1. [Rà soát role của EC2](5.3.1-instance-role/)
2. [Tạo policy cho người vận hành analytics](5.3.2-operator-policy/)
3. [Kiểm chứng quyền](5.3.3-verify-permissions/)
