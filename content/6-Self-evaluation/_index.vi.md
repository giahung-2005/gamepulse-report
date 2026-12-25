---
title: "Tự đánh giá"
date: 2026-12-22
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong kỳ thực tập từ 10/10 đến 30/12/2026, tôi tham gia chương trình First Cloud AI Journey và làm dự án GamePulse, một nền tảng dữ liệu về thị trường game PC. Phần của tôi là Admin Dashboard, phân tích serverless, phân quyền và kiểm soát chi phí. Trang này nhìn lại những việc đã làm, những điều học được và những điểm còn cần cải thiện.

Tôi tự đánh giá theo ba mức: Tốt, Khá và Trung bình. Minh chứng lấy từ phần việc trong báo cáo này.

| STT | Tiêu chí | Mức | Minh chứng |
| --- | --- | --- | --- |
| 1 | Kiến thức và kỹ năng chuyên môn | Khá | Xây dựng Admin Dashboard: cơ sở dữ liệu, API và giao diện Vue |
| 2 | Khả năng học hỏi | Tốt | Học Glue và Athena rồi chạy truy vấn trên dữ liệu dự án |
| 3 | Tính chủ động | Khá | Phần lớn việc xây dựng dồn vào hai tuần cuối |
| 4 | Tinh thần trách nhiệm | Tốt | Viết 25 integration test và kiểm tra chỉ đọc trên production |
| 5 | Kỷ luật | Khá | Làm theo kế hoạch nhưng phân bổ công việc chưa đều |
| 6 | Giao tiếp | Khá | Viết workshop và blog để giải thích phần việc của mình |
| 7 | Làm việc nhóm | Khá | Nhận phần việc riêng và làm trên hệ thống chung |
| 8 | Giải quyết vấn đề | Khá | Giới hạn quyền database của dịch vụ admin để lỗi code không sửa được dữ liệu game |
| 9 | Đóng góp cho dự án | Tốt | Admin Dashboard, phân tích serverless, tài liệu phân quyền và chi phí |
| 10 | Đánh giá chung | Khá | Hoàn thành các phần chính; một số bước AWS còn ở mức đề xuất |

## Tôi đã làm gì

- **Admin Dashboard:** tôi thiết kế và xây dựng trang quản trị có đăng nhập riêng, audit log và ba vai trò. Viewer chỉ được xem, Operator làm các tác vụ hằng ngày, Admin có quyền quản lý. Phần này gồm schema cơ sở dữ liệu, API, công cụ dòng lệnh quản lý tài khoản và giao diện Vue.
- **Phân tích serverless:** tôi xuất snapshot 1.000 game ra CSV, đưa lên Amazon S3, khai báo trong Glue Data Catalog và truy vấn bằng Athena, không cần tạo thêm máy chủ cơ sở dữ liệu.
- **Tài liệu:** tôi viết workshop về phân quyền IAM, phân tích dữ liệu, AWS Budgets và dọn dẹp tài nguyên, cùng ba bài blog về các vấn đề đã làm.

## Tôi đã học được gì

**Về phân quyền.** Mỗi người dùng và dịch vụ chỉ nên có đúng quyền cần thiết. Dịch vụ admin có database user riêng, chỉ ghi được vào một schema, nên lỗi trong code cũng không sửa được dữ liệu game. Tôi cũng hiểu rằng ẩn nút trên trình duyệt chưa phải là bảo mật, server phải kiểm tra vai trò.

**Về phân tích dữ liệu.** Athena truy vấn được trực tiếp tệp trên S3, phù hợp với tập dữ liệu nhỏ. Tôi phải bỏ qua dòng tiêu đề và chuyển cột dạng chữ sang số ngay trong truy vấn. Chi phí phụ thuộc vào lượng dữ liệu được quét, nên kích thước tệp và cách truy vấn đều quan trọng.

**Về cách làm việc.** Báo cáo cần tách rõ điều đã kiểm chứng và điều mới chỉ là đề xuất. Ghi "chưa làm" vẫn tốt hơn để người đọc hiểu nhầm là hệ thống đang chạy.

## Điểm mạnh

- Tôi kiểm tra lại trước khi coi là xong, ví dụ bằng integration test và kiểm tra chỉ đọc trên production.
- Tôi ghi rõ giới hạn của phần mình làm để người khác biết có thể dựa vào đâu.

## Cần cải thiện

- **Quản lý thời gian:** nên bắt đầu lập trình sớm hơn, không dồn phần lớn vào hai tuần cuối.
- **Làm việc nhóm:** nên chia sẻ tiến độ thường xuyên hơn và xin góp ý ngay trong lúc làm.
- **Thực hành:** cần tự chạy các bước trên AWS console của workshop và ghi lại kết quả.
- **Kiểm thử và bảo mật:** luồng retry chưa được kiểm thử đầu cuối trên production, đăng nhập admin chưa có xác thực đa yếu tố.

## Bước tiếp theo

Thời gian tới, tôi muốn tạo Athena workgroup và các budget đang ở mức đề xuất, thêm xác thực đa yếu tố cho đăng nhập admin và tiếp tục học IAM cùng các dịch vụ dữ liệu của AWS.
