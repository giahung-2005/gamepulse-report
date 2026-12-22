---
title : "Tạo budget chi phí hàng tháng"
date : 2026-12-22
weight : 1
chapter : false
pre : " <b> 5.5.1. </b> "
---

1. Trong thanh tìm kiếm, gõ **Billing and Cost Management** và mở nó. Ở menu trái, chọn **Budgets**.
2. Chọn **Create budget**.
3. Chọn **Customize (advanced)** và **Cost budget**, rồi chọn **Next**.
4. **Details**
   - **Budget name:** `gamepulse-monthly`
   - **Period:** Monthly
   - **Budget renewal type:** Recurring budget
   - **Start month:** tháng hiện tại
   - **Budgeting method:** Fixed
   - **Enter your budgeted amount:** `50` (USD). Đây là ước tính 48,09 USD làm tròn lên; hãy điều chỉnh theo tài khoản của bạn.
5. Giữ **Budget scope** là *All AWS services*, rồi chọn **Next**.
6. **Configure alerts.** Thêm ba cảnh báo:

| Cảnh báo | Ngưỡng | Dựa trên |
|---|---|---|
| 1 | 50% số tiền ngân sách | Actual |
| 2 | 80% số tiền ngân sách | Actual |
| 3 | 100% số tiền ngân sách | Forecasted |

   Với mỗi cảnh báo, đặt **Notification preferences** là **Email recipients** và nhập hộp thư chung của nhóm (không dùng địa chỉ cá nhân có thể không ai theo dõi).
7. Chọn **Next**, bỏ qua **Attach actions** (không dùng), kiểm tra lại, rồi chọn **Create budget**.

{{% notice info %}}
Cảnh báo 3 là *forecasted*: nó báo khi AWS dự đoán bạn sẽ vượt ngân sách vào cuối tháng, sớm hơn việc chờ tiền thực sự bị tiêu.
{{% /notice %}}

##### Tuỳ chọn: gửi cảnh báo tới SNS topic hiện có

Nếu muốn cảnh báo vào cùng SNS topic đang dùng cho CloudWatch alarm, chọn **Amazon SNS Alert** và nhập ARN của topic. Topic cần một statement cho phép Budgets publish:

```json
{
  "Sid": "AllowBudgetsToPublish",
  "Effect": "Allow",
  "Principal": { "Service": "budgets.amazonaws.com" },
  "Action": "SNS:Publish",
  "Resource": "arn:aws:sns:<region>:<ACCOUNT_ID>:<topic-name>",
  "Condition": { "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" } }
}
```

Thêm vào **SNS console, Topics, topic của bạn, Edit, Access policy**. Dùng region của chính topic trong ARN.

<!-- Cần thêm ảnh chụp: danh sách Budgets hiển thị gamepulse-monthly và các ngưỡng -->
