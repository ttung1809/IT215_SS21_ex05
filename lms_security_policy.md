# THIẾT KẾ CHÍNH SÁCH BẢO MẬT CHO HỆ THỐNG LMS

## 1. Mục tiêu

Hệ thống LMS gồm 4 nhóm tài khoản:
- Student
- Teacher
- Training Manager
- Admin

Mục tiêu:
- Bảo vệ tài khoản người dùng.
- Không lưu mật khẩu plaintext.
- Xác thực bằng JWT.
- Hạn chế đánh cắp/giả mạo token.
- Phân quyền theo role.
- Chống brute-force và phát hiện đăng nhập bất thường.

## 2.1. Chính sách mật khẩu

| Chính sách | Quy định |
|---|---|
| Độ dài | Tối thiểu 8 ký tự, khuyến nghị 12+ |
| Chữ hoa | Ít nhất 1 |
| Chữ thường | Ít nhất 1 |
| Chữ số | Ít nhất 1 |
| Ký tự đặc biệt | Ít nhất 1 |
| Mật khẩu phổ biến | Không cho phép |
| Lưu mật khẩu | Hash bằng Bcrypt |
| Sử dụng lại | Không dùng lại 5 mật khẩu gần nhất |
| Sai nhiều lần | 5 lần sai -> khóa 15 phút |

Ví dụ hợp lệ:
- Rikkei@2026
- Student@123
- LMS@Secure2026

## 2.2. Chính sách Access Token

- JWT sử dụng HS256.
- Access Token sống 30 phút.
- Payload chỉ chứa thông tin cần thiết.

Payload đề xuất:

```json
{
  "sub": "student01@gmail.com",
  "user_id": 1,
  "role": "student",
  "exp": 1780000000
}
```

Không được lưu:
- password
- password_hash
- OTP
- SECRET_KEY
- thông tin thẻ ngân hàng
- dữ liệu nhạy cảm

Khi token hết hạn:
- Trả 401 Unauthorized.
- Nếu có Refresh Token thì cấp Access Token mới.
- Nếu chưa triển khai Refresh Token thì yêu cầu đăng nhập lại.

Nếu tài khoản bị khóa nhưng JWT vẫn còn hạn:
- Decode JWT.
- Lấy user_id.
- Query database.
- Kiểm tra is_active.
- Nếu tài khoản bị khóa -> 401 Unauthorized.

## 2.3. Chính sách đăng nhập

- Cho phép tối đa 5 lần đăng nhập sai liên tiếp.
- Sai lần thứ 5 -> khóa 15 phút.
- Có thể tăng thời gian khóa nếu tiếp tục vi phạm.
- Không trả lỗi riêng biệt "email không tồn tại" và "mật khẩu sai".
- Thông báo chung: "Email hoặc mật khẩu không chính xác".

Nên lưu lịch sử:
- user_id
- login_time
- IP
- device/browser
- login_status
- failure_reason

Có thể cảnh báo khi phát hiện thiết bị/vị trí đăng nhập mới.

## 3. Chính sách phân quyền

| Chức năng | Student | Teacher | Training Manager | Admin |
|---|:---:|:---:|:---:|:---:|
| Xem thông tin cá nhân | Có | Có | Có | Có |
| Chỉnh sửa thông tin cá nhân | Có | Có | Có | Có |
| Xem điểm cá nhân | Có | Không | Có | Có |
| Nhập điểm | Không | Có | Có | Có |
| Chỉnh sửa điểm | Không | Có | Có | Có |
| Quản lý khóa học | Không | Có | Có | Có |
| Quản lý tài khoản | Không | Không | Hạn chế | Có |
| Khóa tài khoản | Không | Không | Hạn chế | Có |
| Phân quyền Admin | Không | Không | Không | Có |

Hệ thống sử dụng RBAC (Role-Based Access Control).

## 4. Sơ đồ luồng xác thực

```text
Người dùng nhập email + password
              |
              v
        Kiểm tra email
              |
              v
   Kiểm tra password bằng Bcrypt
              |
              v
   Kiểm tra trạng thái tài khoản
              |
              v
       Sinh Access Token
              |
              v
      Client lưu Access Token
              |
              v
    Client gửi Bearer Token
              |
              v
        Server kiểm tra JWT
              |
        +-----+-----+
        |           |
      Hợp lệ      Không hợp lệ
        |           |
        v           v
   Kiểm tra role    401
        |
    +---+---+
    |       |
 Có quyền  Không quyền
    |       |
    v       v
 Cho phép   403
```

## 5. Authentication và Authorization

### Authentication

Xác định người dùng là ai:

```text
Email + Password
      ↓
Bcrypt
      ↓
JWT
```

### Authorization

Xác định người dùng được làm gì:

```text
Student
  GET /scores/me       -> Có
  POST /scores         -> Không

Teacher
  POST /scores         -> Có
```

## 6. Chính sách tổng thể

```text
LMS SECURITY
├── Password Security
│   ├── Bcrypt
│   ├── Password mạnh
│   └── Chống brute-force
│
├── Authentication
│   ├── JWT
│   ├── HS256
│   ├── Access Token 30 phút
│   └── exp
│
├── Authorization
│   └── RBAC
│       ├── Student
│       ├── Teacher
│       ├── Training Manager
│       └── Admin
│
└── Account Security
    ├── Khóa tài khoản
    ├── Login history
    └── Cảnh báo đăng nhập bất thường
```

## Kết luận

Chính sách bảo mật LMS gồm 4 lớp:
1. Password Security.
2. Authentication bằng JWT.
3. Authorization bằng RBAC.
4. Account Security.

JWT hợp lệ không có nghĩa người dùng luôn được phép truy cập. Server vẫn phải kiểm tra trạng thái tài khoản và quyền từ dữ liệu hiện tại trong database.
