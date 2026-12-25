---
title: "Truy vấn file CSV bằng Athena"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

GamePulse lưu dữ liệu trong PostgreSQL riêng tư. Tôi muốn phân tích bằng SQL mà không tăng tải cho database và không dựng thêm server.

## Ý tưởng

Xuất snapshot của `marts.game_summary` (1.000 game) ra CSV, đưa lên S3, mô tả nó trong Glue Data Catalog và truy vấn bằng Athena. File nặng 98.582 byte. Không cần crawler hay ETL job: một câu `CREATE EXTERNAL TABLE` là đủ.

## Hai chi tiết quan trọng

- **Bỏ dòng tiêu đề.** Nếu thiếu `skip.header.line.count`, dòng tiêu đề bị tính là một game.
- **Cột kiểu chữ.** OpenCSVSerde đọc mọi cột dưới dạng chữ, nên số được đổi kiểu trong truy vấn bằng `TRY_CAST`. Giá trị hỏng thành `NULL` và truy vấn vẫn chạy.

## Giới hạn

Đây là snapshot thủ công. Con số đúng tại thời điểm xuất, không phải hiện tại. Các bước nằm ở [Workshop 5.4](../../5-workshop/5.4-serverless-analytics/).
