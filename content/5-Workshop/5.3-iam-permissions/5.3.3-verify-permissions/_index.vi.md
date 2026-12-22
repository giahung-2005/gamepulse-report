---
title : "Kiểm chứng quyền"
date : 2026-12-22
weight : 3
chapter : false
pre : " <b> 5.3.3. </b> "
---

Hãy kiểm tra cả việc được phép và việc phải bị từ chối. Chạy các lệnh dưới đây trên máy đã cấu hình AWS CLI với user có quyền gọi `iam:SimulatePrincipalPolicy` (ví dụ user admin của bạn). Không lệnh nào làm thay đổi tài nguyên.

1. Lấy ARN của một user vận hành, ví dụ `arn:aws:iam::<ACCOUNT_ID>:user/<operator-name>`.
2. Kiểm tra hành động **phải được phép** (ghi kết quả truy vấn):

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::<ACCOUNT_ID>:user/<operator-name> \
  --action-names s3:PutObject \
  --resource-arns arn:aws:s3:::gamepulse-data-prod/athena-results/test.csv \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output text
```

Kết quả mong đợi: `s3:PutObject   allowed`

3. Kiểm tra các hành động **phải bị từ chối**:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::<ACCOUNT_ID>:user/<operator-name> \
  --action-names s3:DeleteObject s3:PutObject \
  --resource-arns arn:aws:s3:::gamepulse-data-prod/raw/athena/game_summary/game_summary.csv \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output text
```

Kết quả mong đợi: cả hai là `implicitDeny`.

4. Kiểm tra instance role theo cách tương tự, dùng ARN của role:
   - `s3:PutObject` trên `raw/athena/game_summary/game_summary.csv` là `allowed`.
   - `athena:StartQueryExecution` là `implicitDeny`.
   - `s3:DeleteObject` trên bất kỳ object nào là `implicitDeny`.

5. Cuối cùng, đăng nhập console bằng tài khoản vận hành và mở Athena. Danh sách **Workgroup** phải cho chọn `gamepulse` (tạo ở 5.4.3). Workgroup `primary` phải từ chối chạy truy vấn.

{{% notice note %}}
Policy simulator chỉ là dự đoán dựa trên policy. Bằng chứng thật nằm ở 5.4: truy vấn phải chạy được trong workgroup `gamepulse` và thất bại ở workgroup khác.
{{% /notice %}}
