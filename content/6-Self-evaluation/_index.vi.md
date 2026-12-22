---
title: "Tự đánh giá"
date: 2026-12-22
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

{{% notice warning %}}
Bản nháp chỉ dựa trên những gì bằng chứng dự án cho thấy. Hãy đọc lại, bổ sung nhận xét của bạn về thái độ và làm việc nhóm, và xoá những điều không đúng với trải nghiệm của bạn.
{{% /notice %}}

## Tôi đã làm gì

- Thiết kế và triển khai GamePulse Admin Dashboard: schema database và migration, API, công cụ dòng lệnh tạo tài khoản và giao diện Vue, với các vai trò Viewer, Operator và Admin.
- Viết 25 integration test và kiểm tra giao diện thủ công với dữ liệu demo.
- Viết tài liệu workshop AWS về phân quyền IAM, analytics với Glue và Athena, AWS Budgets và dọn dẹp.

## Tôi đã học được gì

- Đặc quyền tối thiểu trong thực tế: user database chỉ ghi được vào một schema, và policy S3 giới hạn theo các prefix có tên.
- Kiểm tra quyền ở server, không chỉ ẩn nút trên trình duyệt.
- SQL serverless trên file CSV với Glue Data Catalog và Athena, và vì sao chi phí Athena phụ thuộc vào dữ liệu quét và có mức tối thiểu cho mỗi truy vấn.
- Tách bạch điều đã kiểm chứng (test local, kiểm tra chỉ đọc trên production) với điều mới chỉ là đề xuất.

## Cần cải thiện

- Tôi chưa tự chạy các bước trên AWS console của workshop; cần thực hiện và ghi lại kết quả.
- Luồng retry chưa được kiểm thử đầu cuối trên production.
- Bảo mật admin vẫn thiếu xác thực đa yếu tố.
