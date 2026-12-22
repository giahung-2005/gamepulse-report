---
title : "Dọn dẹp tài nguyên"
date : 2026-12-22
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

{{% notice warning %}}
Chỉ dọn dẹp sau khi buổi demo kết thúc và đã được chấp thuận. Hãy giữ lại các bản backup database và bằng chứng cần cho báo cáo trước. **Không xoá bucket `gamepulse-data-prod` hay các tài nguyên EC2 và RDS ở đây**: ứng dụng đang chạy và dữ liệu của nó phụ thuộc vào chúng.
{{% /notice %}}

##### Athena và Glue

1. Mở Athena console, chọn workgroup `gamepulse` và chạy:

```sql
DROP TABLE IF EXISTS gamepulse_analytics.game_summary;
DROP DATABASE IF EXISTS gamepulse_analytics;
```

   Lệnh này chỉ xoá metadata trong catalog; file CSV vẫn còn trong S3.
2. Trong **Workgroups**, chọn `gamepulse`, chọn **Delete** và xác nhận. Đánh dấu tuỳ chọn xoá saved queries nếu bạn muốn xoá cả chúng.

##### Đối tượng S3

3. Mở S3 console, bucket `gamepulse-data-prod`.
4. Xoá thư mục `athena-results/` (kết quả truy vấn).
5. Xoá thư mục `raw/athena/` (snapshot CSV). Giữ nguyên mọi prefix khác.

##### AWS Budgets

6. Trong **Billing and Cost Management, Budgets**, chọn `gamepulse-analytics`, chọn **Delete** và xác nhận.
7. Giữ `gamepulse-monthly` trong khi nền tảng còn chạy. Chỉ xoá khi tháo dỡ cuối cùng.

##### IAM

8. Trong **IAM, User groups**, gỡ các user khỏi `gamepulse-analytics-operators`, rồi xoá group.
9. Trong **IAM, Policies**, xoá `GamePulseAnalyticsOperator` (gỡ nó ra trước nếu được yêu cầu).
10. Giữ lại instance role của EC2: ứng dụng vẫn cần nó cho S3.

##### Tài khoản Admin Dashboard

11. Vô hiệu hoá các tài khoản không còn cần (lệnh ở 5.6.2): `disable-user <username>`. Tài khoản được vô hiệu hoá chứ không xoá, để nhật ký kiểm toán vẫn có ý nghĩa.

##### Tháo dỡ cuối cùng (khi kết thúc dự án)

Chỉ gỡ EC2 và EBS, RDS, đối tượng S3, metadata catalog, tài nguyên giám sát và budget hàng tháng không còn dùng **sau khi** đã lưu các bản backup database và bằng chứng dự án cần thiết, và cả nhóm đã đồng ý.
