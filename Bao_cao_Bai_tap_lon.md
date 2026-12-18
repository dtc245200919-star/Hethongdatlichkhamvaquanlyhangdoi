# BÁO CÁO BÀI TẬP LỚN

## Đề tài 09: Hệ thống đặt lịch khám và quản lý hàng đợi

## 1. Mô tả bài toán

Hệ thống cho phép bệnh nhân tra cứu bác sĩ, phòng khám, khung giờ còn trống, đặt lịch, hủy lịch và theo dõi hàng đợi. Queue Worker cấp số thứ tự bất đồng bộ. Notification Service phát sự kiện qua SignalR.

## 2. Kiến trúc

Sơ đồ kiến trúc chi tiết được lưu tại `docs/architecture.svg`.

- Patient Client gọi REST tới Appointment API.
- Appointment API đọc và ghi PostgreSQL, ghi bản tin transactional outbox.
- Outbox Dispatcher gửi sự kiện `appointment.requested` tới RabbitMQ.
- Queue Worker xử lý yêu cầu, dùng transaction và atomic upsert để cấp số.
- Worker ghi trạng thái lịch và bản tin `queue.changed` trong cùng transaction.
- Notification Service nhận sự kiện và phát tới nhóm bác sĩ qua SignalR.
- Console Client và Web App nhận cập nhật thời gian thực.

## 3. Thiết kế dữ liệu

Các thực thể chính:

- `Doctor`: thông tin bác sĩ, giờ làm việc, phòng khám và trạng thái phục vụ.
- `Room`: phòng khám, vị trí và trạng thái phục vụ.
- `Appointment`: bệnh nhân, bác sĩ, phòng khám, khung giờ, trạng thái và số thứ tự.
- `QueueCounter`: bộ đếm cuối cùng theo bác sĩ và ngày.
- `OutboxMessage`: bản tin cần phát bền vững.

## 4. Giao tiếp phân tán

- REST: tra cứu, đặt lịch, hủy lịch và cập nhật trạng thái.
- RabbitMQ: giao tiếp bất đồng bộ giữa API và Worker, Worker và Notification.
- SignalR: gửi `QueueChanged` tới client theo nhóm bác sĩ.
- Outbox Pattern: bảo đảm lịch hẹn và bản tin được lưu nhất quán.
- Retry Queue và Dead Letter Queue: phục hồi lỗi tạm thời và cô lập bản tin lỗi.
- Idempotent Consumer: bỏ qua bản tin trùng hoặc lịch không còn Pending.
- Correlation ID: `X-Correlation-ID` theo yêu cầu API và sự kiện RabbitMQ.

## 5. Cơ chế phục hồi

- API tự tạo schema và dữ liệu mẫu khi khởi động.
- Outbox dispatch tự thử lại nếu RabbitMQ không khả dụng.
- Worker và Notification Service tự kết nối lại broker.
- Publisher xác nhận bằng confirm mode.
- Hàng đợi durable và message persistent.
- Manual acknowledgement trong worker và notification consumer.

## 6. Trạng thái và phòng khám

Hệ thống hỗ trợ:

- `Available`, `Busy`, `OnBreak`, `Closed`.
- Cập nhật trạng thái bác sĩ qua `PATCH /doctors/{id}/service-status`.
- Cập nhật trạng thái phòng qua `PATCH /rooms/{id}/service-status`.
- Không nhận lịch mới khi bác sĩ hoặc phòng không ở trạng thái `Available`.

## 7. Kết quả triển khai

- Build solution thành công với 0 cảnh báo và 0 lỗi.
- 7 unit test cốt lõi đã vượt qua.
- Docker Compose cấu hình hợp lệ.
- Có Dockerfile riêng cho API, Worker và Notification.
- Có Web App và Console Client.

## 8. Hướng dẫn chạy

```powershell
Copy-Item .env.example .env
docker compose up --build
dotnet run --project src/ClinicQueue.Client
dotnet test tests/ClinicQueue.Tests/ClinicQueue.Tests.csproj
```

## 9. Đánh giá

Hệ thống đáp ứng luồng đặt lịch phân tán, cấp số bất đồng bộ, thông báo thời gian thực và phục hồi khi broker hoặc database tạm thời gián đoạn. Các phần mở rộng authentication/authorization và audit chuyên sâu có thể phát triển ở giai đoạn tiếp theo.

## 10. Xác thực và phân quyền

- Bổ sung cơ chế xác thực cho người dùng, bác sĩ và nhân viên quản lý bằng JWT hoặc tích hợp OIDC/Identity Provider.
- Chia quyền theo vai trò như `Patient`, `Staff` và `Admin`.
- Bệnh nhân chỉ được đặt lịch, tra cứu hoặc hủy các lịch của chính mình.
- Bác sĩ chỉ xem và cập nhật hàng đợi trong phạm vi được phân công.
- Nhân viên quản lý được phép cấu hình phòng khám và trạng thái phục vụ.
- API, SignalR Hub và các thao tác quản trị phải kiểm tra quyền ở cấp endpoint; hành động không được cấp quyền phải trả lỗi `401 Unauthorized` hoặc `403 Forbidden`.
- Token nên có thời hạn ngắn, xác minh issuer/audience và được truyền qua HTTPS trong môi trường triển khai.

## 11. Audit và truy vết hoạt động

- Ghi audit khi tạo, hủy hoặc thay đổi lịch khám, thay đổi trạng thái bác sĩ/phòng và đăng nhập/thay đổi quyền.
- Mỗi bản ghi audit gồm thời gian, định danh người thực hiện, vai trò, hành động, đối tượng, kết quả, địa chỉ IP và Correlation ID.
- Luồng xử lý nên ghi thêm trace hoặc log theo cùng Correlation ID để truy vết yêu cầu từ REST API qua RabbitMQ và Queue Worker.
- Lưu audit riêng khỏi dữ liệu nghiệp vụ hoặc đưa vào chuỗi append-only; hạn chế chỉnh sửa và thiết lập quy tắc lưu trữ theo yêu cầu của bệnh viện.
- Hạn chế dữ liệu nhạy cảm trong log; mã hóa, phân quyền truy cập và định kỳ kiểm tra nhật ký để hỗ trợ điều tra sự cố.

## 12. Yêu cầu mở rộng

Phân hệ có thể được nâng cấp theo các yêu cầu vận hành sau:

- **Retry và dead-letter queue:** thử xử lý lại bản tin không thành công bằng retry queue có TTL, giới hạn số lần thử và chuyển bản tin quá số lần thử vào dead-letter queue để kiểm tra hoặc xử lý thủ công.
- **Idempotent consumer:** xác định bản tin trùng bằng `AppointmentId` hoặc `MessageId`; chỉ xử lý lịch ở trạng thái `Pending`, đồng thời bỏ qua sự kiện cũ hoặc đã xử lý để tránh cấp trùng số thứ tự.
- **Correlation ID:** nhận `X-Correlation-ID` từ API, sinh ID mới khi thiếu, trả ID trong HTTP response và truyền ID xuyên REST API, outbox, RabbitMQ, Queue Worker và Notification Service.
- **Health check:** cung cấp endpoint `/health` cho API và Notification Service; Docker Compose có health check cho PostgreSQL, RabbitMQ, API và Notification Service để điều phối khởi động và phát hiện dịch vụ không sẵn sàng.
- **Structured logging:** cấu hình JSON console logging, ghi các thông tin có cấu trúc như Correlation ID, Appointment ID, Doctor ID, Queue Number, Event Type, Delivery Tag và kết quả xử lý.
- **Authentication và authorization:** bổ sung xác thực JWT/OIDC, phân vai trò `Patient`, `Staff`, `Admin`, kiểm tra quyền tại REST API và SignalR Hub; bảo vệ endpoint quản trị và giới hạn truy cập dữ liệu theo danh tính.
- **Thêm service hoặc tăng subscriber:** cho phép chạy nhiều instance Notification Service hoặc Queue Worker. RabbitMQ phân phối bản tin giữa các consumer trong cùng queue; để fan-out cho nhiều Notification Service độc lập, khai báo queue riêng và bind cùng routing key `queue.changed`.
- **Scale và phục hồi:** cấu hình replica qua Docker Compose/Kubernetes, kiểm tra health/liveness/readiness, dùng broker và database bền vững, ưu tiên nhiều consumer ngang hàng và giữ nguyên cơ chế outbox, manual acknowledgement và publisher confirm.
