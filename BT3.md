# Class `User`

| Thành phần         | Modifier       | Giải thích                                                                 |
|---------------------|----------------|----------------------------------------------------------------------------|
| `username`         | `private`      | Chỉ được truy cập trong nội bộ class để bảo vệ thông tin người dùng.       |
| `password`         | `private`      | Bảo mật thông tin mật khẩu, chỉ được truy cập trong nội bộ class.          |
| `login()`          | `public`       | Phương thức công khai để người dùng có thể đăng nhập.                      |
| `resetPassword()`  | `public`       | Phương thức công khai để người dùng có thể đặt lại mật khẩu.               |
| `lastLoginTime`    | `protected`    | Chỉ được truy cập trong class và các lớp kế thừa để quản lý thời gian đăng nhập. |
