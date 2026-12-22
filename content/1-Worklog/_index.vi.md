---
title: "Nhật ký công việc"
date: 2026-12-22
weight: 1
chapter: false
pre: " <b> 1. </b> "
---


{{% notice warning %}}
Nhật ký từng tuần là ghi chép cá nhân nên không thể viết từ file dự án. Hãy thêm mỗi tuần một trang tại đây (sao chép bố cục của bất kỳ trang tuần nào trong template FCAJ). Bảng dưới chỉ liệt kê các mốc mà bằng chứng của dự án chứng minh được.
{{% /notice %}}

## Các mốc dự án có bằng chứng

| Ngày | Mốc | Bằng chứng |
|---|---|---|
| 18/12/2026 | Bản build Admin UI có mặt trên server production | Header `Last-Modified` của `/admin/` |
| 21/12/2026 | Kiểm chứng analytics serverless: CSV 1.000 dòng (98.582 byte) trên S3, bảng Glue, hai truy vấn Athena | Bảng kiểm chứng, mục 7 của [Proposal](../2-proposal/) |
| 22/12/2026 | Kiểm tra chỉ đọc Admin API và UI trên production; viết các trang workshop | [Workshop 5.6.4](../5-workshop/5.6-admin-access/5.6.4-verify-admin/) |
