---
title: "Nhật ký tuần 11"
date: 2026-12-25
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**19/12/2026 - 25/12/2026**

## Mục tiêu tuần

- Chạy phân tích serverless trên dữ liệu dự án
- Kiểm tra Admin Dashboard và viết báo cáo

## Công việc đã thực hiện

| Ngày | Công việc | Tài liệu / bằng chứng |
| --- | --- | --- |
| 21/12 | Xuất snapshot 1.000 game (98.582 byte) lên S3, tạo bảng Glue, chạy truy vấn top 10 người chơi và giảm giá trên Athena. | [Workshop 5.4](../../5-workshop/5.4-serverless-analytics/) |
| 22/12 | Kiểm tra chỉ đọc Admin API và giao diện trên production. | [Workshop 5.6.4](../../5-workshop/5.6-admin-access/5.6.4-verify-admin/) |
| 22/12 - 25/12 | Viết workshop, ba bài blog và website báo cáo bằng Hugo. | [Blogs](../../3-blogsposted/) |

## Kết quả

- Athena trả về kết quả từ snapshot 1.000 game.
- 25 integration test của phần admin chạy đạt trên máy cục bộ.
- IAM policy cho người phân tích, Athena workgroup và budget mới ở mức đề xuất, chưa tạo.
