---
title: "Một user database chỉ ghi được vào một schema"
date: 2026-12-25
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Admin Dashboard phải hiển thị dữ liệu của cả hệ thống, đồng thời phải lưu: phiên đăng nhập, danh sách game theo dõi, yêu cầu retry và nhật ký kiểm toán.

## Tách quyền đọc và ghi

Tôi cho service một user database riêng là `admin_svc`. Nó đọc được `core`, `marts`, `ops` và chỉ ghi được vào schema `admin`. Trong schema đó, nhật ký kiểm toán chỉ cho thêm và đọc, không cho sửa hay xoá.

## Vì sao cần

Kiểm tra vai trò trong ứng dụng là cần thiết, nhưng code có thể có lỗi. Nhờ quyền ở database, một lỗi trong service vẫn không sửa được dữ liệu game và không xoá được lịch sử kiểm toán. Integration test kiểm tra điều này bằng cách kết nối với `admin_svc` trên PostgreSQL trong bộ nhớ.

Chi tiết: [Workshop 5.6](../../5-workshop/5.6-admin-access/).
