# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Vũ Lê Đức · `2A202603683` |
| Cloud và cách triển khai | AWS · CLI (CloudFormation + AWS CLI) |
| Tên lab và Region | `day16-2a202603683` · `us-east-1` |
| Release, provider và model | `v1` · `openai` · `gpt-4o-mini` |
| Image digest | `sha256:ae4256e7825d72587b4a03644519cf2a8dfec1bc5afd2fd3e5a508fe0ced5580` |

## Deploy và kiểm chứng API

Kết quả triển khai (`./aws/lab.sh deploy v1`) và kiểm tra endpoint (`./aws/lab.sh endpoint`):

```text
Successfully created/updated stack - day16-2a202603683
Deployed v1 (sha256:ae4256e7825d72587b4a03644519cf2a8dfec1bc5afd2fd3e5a508fe0ced5580). Run aws/lab.sh endpoint to get the task URL.
http://3.93.80.107:8080
```

Kết quả kiểm chứng API (`./aws/lab.sh verify`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4o-mini", "provider": "openai", "request_id": "fdeac7ee434647238bca41e5aa46c039", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud bao gồm các bước sau:\n\n1. **AWS**: \n   - Sử dụng ECR để lưu trữ hình ảnh (image).\n   - ECS để lên lịch dịch vụ.\n   - Fargate cung cấp tài nguyên tính toán.\n   - CloudWatch nhận và ghi lại nhật ký.\n\n2. **Bảo mật**: \n   - Cung cấp thông tin xác thực khi container khởi động.\n   - Giữ giá trị của chúng ra khỏi hình ảnh và nhật ký ứng dụng."}
```

## Đối chiếu log

Dòng log từ CloudWatch Logs (`/ecs/day16-2a202603683` qua `./aws/lab.sh logs`) khớp `request_id`:

```text
2026-11-30T10:00:33.282000+00:00 ecs/chatbot/1d357098a9164d70bb02cba2b0660de4 INFO:     agent_ready version=v1 provider=openai model=gpt-4o-mini
2026-11-30T10:05:12.078000+00:00 ecs/chatbot/1d357098a9164d70bb02cba2b0660de4 INFO:     chat_ok request_id=fdeac7ee434647238bca41e5aa46c039 version=v1 latency_ms=6636 tool_calls=4
```

- **`request_id`:** `fdeac7ee434647238bca41e5aa46c039` (khớp hoàn toàn với kết quả `DAY16_SMOKE`)
- **`release` (`version`):** `v1`
- **`tool_calls`:** `4` (`latency_ms=6636`)

## Danh tính, đường request và secret

- **Danh tính triển khai (Deploy identity):** IAM User cá nhân `day16-vuleduc-2a202603683` (`arn:aws:iam::<AWS_ACCOUNT_ID>:user/day16-vuleduc-2a202603683`, gắn quyền quản trị trong tài khoản AWS cá nhân), được dùng từ terminal máy cá nhân để tạo secret trên AWS Secrets Manager, triển khai CloudFormation stack, đăng nhập/push Docker image lên ECR, kiểm tra trạng thái ECS/ENI và đọc CloudWatch Logs.
- **Danh tính runtime (Runtime identity):** IAM Role `TaskExecutionRole` do CloudFormation tạo riêng cho `ecs-tasks.amazonaws.com` với quyền tối thiểu: chỉ kéo image từ ECR repository của stack (`ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`), ghi log vào log group `/ecs/day16-2a202603683` (`logs:CreateLogStream`, `logs:PutLogEvents`), và đọc đúng ARN của secret (`secretsmanager:GetSecretValue`). Container không gắn *ECS Task Role* vì ứng dụng Python lúc chạy không gọi AWS API nào mà chỉ gọi HTTPS ra OpenAI API.
- **Đường đi của request (Request path):** Máy học viên (IPv4 `/32` trong `STUDENT_CIDR`) gửi HTTP request tới địa chỉ Public IPv4 cổng `8080` trên ENI của Fargate task (`http://3.93.80.107:8080`) → đi qua `InternetGateway` và `PublicRouteTable` của VPC (`10.16.0.0/16`, hai public subnet trên 2 Availability Zone) → qua `ChatbotSecurityGroup` (inbound chỉ cho phép TCP `8080` từ đúng `StudentCidr` `/32`; outbound chỉ mở TCP `443` `0.0.0.0/0` để kéo image, gửi log và gọi API OpenAI) → vào tiến trình Uvicorn/FastAPI lắng nghe cổng `8080` trong container (`/healthz`, `/version`, `/chat`).
- **Cách runtime nhận key (Secret injection):** Key LLM từ `.env` được học viên lưu lên AWS Secrets Manager (`day16/day16-2a202603683/llm-api-key/openai`) bằng `./aws/lab.sh create-secret`. Khi khởi động Fargate task, ECS sử dụng `TaskExecutionRole` đọc secret từ ARN trong mục `Secrets` (`Name: LLM_API_KEY, ValueFrom: !Ref KeyArn`) của Task Definition và inject vào biến môi trường `LLM_API_KEY` của container lúc start. Nhờ đó, key không bao giờ bị đóng gói vào Docker image, mã nguồn hay xuất hiện trên CloudWatch Logs.

## Dọn tài nguyên

- **Tên lab:** `day16-2a202603683` (Region `us-east-1`)
- **Lệnh thu hồi hạ tầng:** `./aws/lab.sh destroy`

```text
cleanup_ok lab=day16-2a202603683
```

- **Lệnh xóa secret tự tạo trên AWS Secrets Manager:** `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"`

```json
{
    "ARN": "arn:aws:secretsmanager:us-east-1:<AWS_ACCOUNT_ID>:secret:day16/day16-2a202603683/llm-api-key/openai-1osUnz",
    "Name": "day16/day16-2a202603683/llm-api-key/openai",
    "DeletionDate": "2026-12-30T17:39:43.663000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

- Ở lần chạy deploy đầu tiên, IAM user mới tạo chưa gắn policy nên gặp lỗi `AccessDenied` tại `cloudformation:DescribeStacks`; đã khắc phục bằng cách gắn policy cho IAM user và tạo secret qua `./aws/lab.sh create-secret` trước khi deploy.
- Đã thử phát hành thêm bản `v2` (`./aws/lab.sh deploy v2`) và ghi nhận container mới khởi động thành công trên CloudWatch Logs (`2026-11-30T10:12:29.957000+00:00 ecs/chatbot/24d955a228d942fd86953c5dac389557 INFO: agent_ready version=v2 provider=openai model=gpt-4o-mini`) trước khi thu hồi toàn bộ tài nguyên.
