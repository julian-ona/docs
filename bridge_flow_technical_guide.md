# Hướng dẫn Kỹ thuật: Luồng Bridge (Authentication cho Local App)

Tài liệu này hướng dẫn cách tích hợp ứng dụng local (Desktop/Web/Mobile khác) với **Oten Endpoint** thông qua luồng Bridge để thực hiện xác thực bảo mật dựa trên thiết bị (Device-bound Authentication).

## 1. Tổng quan (Overview)

Luồng Bridge cho phép một ứng dụng bên thứ ba (Client App) yêu cầu **Oten Endpoint** xác thực danh tính người dùng bằng cách ký một thử thách (challenge) bằng khóa phần cứng/phần mềm đã được đăng ký và phê duyệt trên thiết bị.

---

## 2. Đặc tả Deep Link (Deep Link Specification)

Client App kích hoạt luồng Bridge bằng cách mở Deep Link theo định dạng sau:

`com.oten.endpoint://auth?challenge={challenge}&state={state}&redirect_uri={redirect_uri}`

### Các tham số:
- **`challenge`** (Bắt buộc): Chuỗi ngẫu nhiên do Server của Client App tạo ra (thường bắt đầu bằng `CHALLENGE-`).
- **`state`** (Tùy chọn): Chuỗi trạng thái để Client App đối chiếu sau khi quay lại.
- **`redirect_uri`** (Bắt buộc): URI mà Oten Endpoint sẽ quay lại sau khi hoàn tất xác thực (ví dụ: `myapp://callback` hoặc `https://myapp.com/auth`).

---

## 3. Quy trình Xác thực (Authentication Process)

### Bước 1: Xử lý tại Oten Endpoint App (Flutter)
- Khi nhận được Deep Link, App sẽ hiển thị màn hình **Yêu cầu Xác thực (Auth Request)**.
- Người dùng nhấn "Approve" để xác nhận.
- App sử dụng `HardwareKeyService` để ký vào `challenge` bằng khóa riêng gắn với thiết bị (Secure Enclave/Keystore hoặc Soft Key).

### Bước 2: Xác minh tại Oten Endpoint Server (Go)
- Sau khi ký, App gửi chữ ký và `challenge` lên Endpoint: `POST /api/v1/device/attestation/submit`.
- Server kiểm tra:
    1. Trạng thái thiết bị (phải là `Approved`).
    2. Chữ ký dựa trên Khóa Công khai (Public Key) đã lưu khi Enrollment.
    3. Tính hợp lệ của ID người dùng (User ID).
- Nếu hợp lệ, Server trả về một mã **`attestation_id`** duy nhất.

---

## 4. Cơ chế Callback & Kết quả

Sau khi xác thực thành công tại Server, Oten Endpoint App sẽ thực hiện redirect người dùng quay lại Client App thông qua `redirect_uri` kèm theo các tham số:

`{redirect_uri}?status=OK&attestation_id={attestation_id}&state={state}`

- **`status`**: `OK` nếu thành công, `ERROR` nếu thất bại.
- **`attestation_id`**: Mã định danh bằng bằng chứng xác thực để Client App gửi lên Server của mình kiểm chứng lại với Oten Endpoint Server.
- **`state`**: Giá trị nguyên thủy được gửi từ ban đầu.

---

## 5. Ví dụ Tích hợp (Integration Example)

### Gọi Oten Endpoint (Pseudo-code)
```javascript
const challenge = "CHALLENGE-" + generateRandomString();
const state = "UID-12345";
const redirectUri = "my-local-app://auth/callback";

const bridgeUrl = `com.oten.endpoint://auth?challenge=${challenge}&state=${state}&redirect_uri=${encodeURIComponent(redirectUri)}`;

// Mở trình duyệt hoặc Deeplink
window.location.href = bridgeUrl;
```

---

## 6. Bảo mật & Lưu ý (Security & Notes)

- **Device-bound**: Chữ ký chỉ có thể được tạo ra trên thiết bị đã được phê duyệt. Việc đánh cắp `challenge` hay `state` không có ý nghĩa nếu không có khóa riêng trong phần cứng thiết bị.
- **Attestation Flow**: Client App nên gửi `attestation_id` về Server của mình để gọi API của Oten Endpoint kiểm tra tính xác thực cuối cùng trước khi cấp quyền truy cập.
- **Support**: Liên hệ đội DevOps nếu cần cấp quyền truy cập API Key cho Server của Client App.
