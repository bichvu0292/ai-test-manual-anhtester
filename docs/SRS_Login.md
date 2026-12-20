# SRS – Module Login | CRM Anh Tester Demo

| Mục | Nội dung |
|---|---|
| Hệ thống | CRM - Anh Tester Demo (nền tảng Perfex CRM, phiên bản asset `v=3.4.2`) |
| Base URL | https://crm.anhtester.com |qwqwqwqwqwqw
| Module | Authentication – Login (Customer Portal & Admin/Staff) |
| Phiên bản tài liệu | 1.0 |
| Ngày lập | 2026-12-20 |
| Phương pháp | Khảo sát thực tế trên môi trường demo (HTML form, request/response, cookie, redirect) |
| Tài khoản khảo sát | Staff/Admin: `admin@example.com` / `123456` |

---

## 1. Giới thiệu

### 1.1 Mục đích
Tài liệu mô tả yêu cầu chức năng và phi chức năng của module **Login** trên hệ thống CRM Anh Tester Demo. Tài liệu dùng làm cơ sở để thiết kế test case, viết test script tự động và đối chiếu khi review.

### 1.2 Phạm vi
Hệ thống có **2 cổng đăng nhập độc lập**:

| Cổng | URL | Đối tượng | Ghi chú |
|---|---|---|---|
| **Customer Portal Login** | `/authentication/login` | Contact của khách hàng (Client) | URL do người dùng cung cấp |
| **Admin/Staff Login** | `/admin/authentication` | Nhân viên / Quản trị viên | Tài khoản `admin@example.com` thuộc cổng này |

> ⚠️ **Phát hiện quan trọng:** Đăng nhập `admin@example.com / 123456` tại `/authentication/login` (Customer Portal) **thất bại** với thông báo *"Invalid username or password"*. Tài khoản này chỉ đăng nhập thành công tại `/admin/authentication`. Hai cổng dùng hai tập tài khoản riêng (Staff khác Contact).

Ngoài phạm vi: đăng ký tài khoản, quy trình đặt lại mật khẩu sau khi gửi email, phân quyền sau khi đăng nhập.

### 1.3 Thuật ngữ

| Thuật ngữ | Giải thích |
|---|---|
| Staff | Người dùng nội bộ (admin, nhân viên) đăng nhập vào khu vực `/admin` |
| Contact / Client | Người dùng phía khách hàng, đăng nhập vào Customer Portal |
| CSRF token | Token chống giả mạo request, trường ẩn `csrf_token_name` |
| Remember me | Ghi nhớ đăng nhập qua cookie `autologin` |
| alert_float | Thông báo nổi (toast) của Perfex CRM |

---

## 2. Mô tả tổng quan

### 2.1 Tác nhân

| Tác nhân | Mô tả |
|---|---|
| Khách (chưa đăng nhập) | Truy cập trang login, đăng nhập, quên mật khẩu |
| Staff/Admin | Đăng nhập vào trang quản trị `/admin/` |
| Contact | Đăng nhập vào Customer Portal |

### 2.2 Luồng tổng quát
```
[Người dùng] → Mở trang Login → Nhập Email + Password (+ Remember me)
   → Nhấn "Login"
       ├─ Lỗi validate      → Ở lại trang Login, hiển thị lỗi trường
       ├─ Sai thông tin     → Ở lại trang Login, hiển thị "Invalid email or password"
       └─ Hợp lệ            → Redirect tới Dashboard (/admin/ với Staff)
```

---

## 3. Yêu cầu chức năng – Admin/Staff Login (`/admin/authentication`)

### 3.1 Giao diện (UI)

| ID | Thành phần | Loại | Thuộc tính quan sát được | Bắt buộc |
|---|---|---|---|---|
| UI-A01 | Logo công ty | Image | Ảnh logo CRM Anh Tester | – |
| UI-A02 | Tiêu đề | Text (H1) | "Login" | – |
| UI-A03 | Mô tả | Text | "Welcome, please sign in to your dashboard" | – |
| UI-A04 | Email Address | Input | `type="email"`, `id/name="email"`, **autofocus** khi mở trang | Có |
| UI-A05 | Password | Input | `type="password"` (ẩn ký tự), `id/name="password"` | Có |
| UI-A06 | Forgot Password? | Link | Nằm cùng hàng label Password, tới `/admin/authentication/forgot_password` | – |
| UI-A07 | Remember me | Checkbox | `id/name="remember"`, mặc định **không chọn** | Không |
| UI-A08 | Login | Button | `type="submit"`, full width (btn-block), màu primary | – |
| UI-A09 | Tiêu đề tab trình duyệt | Title | "CRM - Anh Tester Demo - Login" | – |
| UI-A10 | CSRF token | Hidden input | `name="csrf_token_name"`, sinh mới mỗi lần tải trang | Có (hệ thống) |

### 3.2 Yêu cầu chức năng chi tiết

| ID | Yêu cầu | Kết quả mong đợi (đã xác minh) |
|---|---|---|
| FR-A01 | Đăng nhập thành công với Email + Password hợp lệ | Redirect tới `https://crm.anhtester.com/admin/` (Dashboard). Hiển thị tên người dùng "Admin Example" |
| FR-A02 | Bỏ trống cả Email và Password | Ở lại trang login, hiển thị 2 lỗi: "The Password field is required." và "The Email Address field is required." |
| FR-A03 | Bỏ trống Password | Hiển thị "The Password field is required." |
| FR-A04 | Bỏ trống Email | Hiển thị "The Email Address field is required." |
| FR-A05 | Email sai định dạng (vd `abc`) | Phía trình duyệt: input `type="email"` chặn submit (HTML5 validation). Phía server: "The Email Address field must contain a valid email address." |
| FR-A06 | Email đúng, Password sai | Ở lại trang login, hiển thị "Invalid email or password" |
| FR-A07 | Email không tồn tại | Hiển thị "Invalid email or password" (cùng thông báo với FR-A06, không tiết lộ email có tồn tại hay không) |
| FR-A08 | Email viết hoa (`ADMIN@EXAMPLE.COM`) | Đăng nhập thành công. Email **không phân biệt hoa thường** |
| FR-A09 | Email có khoảng trắng đầu/cuối | Đăng nhập thành công. Hệ thống **tự trim** email |
| FR-A10 | Đăng nhập có chọn "Remember me" | Tạo cookie `autologin`, hiệu lực khoảng **2 tháng** (~62 ngày) |
| FR-A11 | Đăng nhập không chọn "Remember me" | Không tạo cookie `autologin`, chỉ dùng session (`sp_session`, Max-Age 8 giờ) |
| FR-A12 | Đã đăng nhập mà truy cập lại `/admin/authentication` | Redirect (307) về `/admin/` |
| FR-A13 | Chưa đăng nhập mà truy cập trang cần quyền (vd `/admin/clients`) | Redirect (307) về `/admin/authentication` |
| FR-A14 | Logout (`/admin/authentication/logout`) | Hủy phiên, redirect về trang login. Truy cập `/admin/` sau đó bị chuyển về login |
| FR-A15 | Click "Forgot Password?" | Mở trang Forgot Password gồm trường Email Address (`type="email"`) và nút Submit |
| FR-A16 | Thông báo lỗi validate | Hiển thị dạng khung `alert alert-danger`, căn giữa, phía trên form |
| FR-A17 | Giữ lại dữ liệu khi lỗi | *Cần xác nhận trên UI:* Email có được giữ lại sau khi submit lỗi hay không |

---

## 4. Yêu cầu chức năng – Customer Portal Login (`/authentication/login`)

### 4.1 Giao diện (UI)

| ID | Thành phần | Loại | Thuộc tính quan sát được | Bắt buộc |
|---|---|---|---|---|
| UI-C01 | Header/Navbar | Menu | Logo, menu "Knowledge Base", "Login" (active) | – |
| UI-C02 | Tiêu đề | H1 | "Please login" | – |
| UI-C03 | Language | Dropdown (selectpicker, có ô tìm kiếm) | 27 ngôn ngữ, mặc định **English**. Đổi giá trị thì gọi `change_contact_language()` để đổi ngôn ngữ giao diện | Không |
| UI-C04 | Email Address | Input | `type="text"` (**không** có HTML5 email validation), autofocus | Có |
| UI-C05 | Password | Input | `type="password"` | Có |
| UI-C06 | Remember me | Checkbox | Mặc định không chọn | Không |
| UI-C07 | Login | Button | Submit, full width | – |
| UI-C08 | Forgot Password? | Link | Dưới nút Login, tới `/authentication/forgot_password` | – |
| UI-C09 | Footer | Text | "2026 Copyright CRM - Anh Tester Demo" | – |

Danh sách ngôn ngữ: Vietnamese, English, Chinese, Indonesia, Bulgarian, Portuguese_br, Swedish, Dutch, Persian, Turkish, Catalan, Spanish, Portuguese, French, Czech, Japanese, Italian, Slovak, Russian, Francais_canada, Polish, Greek, Finnish, Norwegian, German, Ukrainian, Romanian.

### 4.2 Yêu cầu chức năng chi tiết

| ID | Yêu cầu | Kết quả mong đợi (đã xác minh) |
|---|---|---|
| FR-C01 | Bỏ trống Email và Password | Lỗi inline dưới từng trường (`text-danger`): "The Email Address field is required." / "The Password field is required." |
| FR-C02 | Email sai định dạng | Lỗi inline: "The Email Address field must contain a valid email address." (validate phía server, vì input là `type="text"`) |
| FR-C03 | Sai thông tin đăng nhập / email không tồn tại | Toast (alert_float, kiểu danger): "Invalid username or password" |
| FR-C04 | Dùng tài khoản Staff (`admin@example.com`) | **Thất bại**, toast "Invalid username or password" |
| FR-C05 | Contact hợp lệ đăng nhập | Vào Customer Portal. *Chưa xác minh vì chưa có tài khoản Contact* |
| FR-C06 | Đổi Language | Giao diện trang login chuyển sang ngôn ngữ đã chọn. *Cần xác nhận trên UI* |

---

## 5. Quy tắc nghiệp vụ (Business Rules)

| ID | Quy tắc |
|---|---|
| BR-01 | Email và Password là trường bắt buộc |
| BR-02 | Email phải đúng định dạng email |
| BR-03 | Email không phân biệt hoa thường và được trim khoảng trắng (đã xác minh ở cổng Admin) |
| BR-04 | Password phân biệt hoa thường *(cần xác nhận)* |
| BR-05 | Khi sai thông tin, thông báo lỗi dùng chung, không cho biết sai Email hay sai Password |
| BR-06 | Tài khoản Staff và tài khoản Contact tách biệt. Mỗi loại chỉ đăng nhập được ở cổng của mình |
| BR-07 | Mọi request POST login phải kèm CSRF token hợp lệ |
| BR-08 | Remember me giữ đăng nhập khoảng 2 tháng. Không chọn thì phiên kéo dài tối đa 8 giờ |

---

## 6. Yêu cầu phi chức năng

| ID | Loại | Yêu cầu / Quan sát |
|---|---|---|
| NFR-01 | Bảo mật | Toàn bộ trang chạy qua **HTTPS** |
| NFR-02 | Bảo mật | Cookie `sp_session`, `csrf_cookie_name`, `autologin` có cờ `HttpOnly`, `Secure`, `SameSite=Lax` |
| NFR-03 | Bảo mật | Có CSRF protection. Cookie CSRF hết hạn sau ~61 phút. AJAX lỗi 419 thì hiện "Page expired, refresh the page make an action." |
| NFR-04 | Bảo mật | Password được che (`type="password"`) |
| NFR-05 | Bảo mật | Chưa quan sát thấy CAPTCHA, khóa tài khoản sau nhiều lần sai, hay 2FA trên form. *Cần xác nhận cấu hình (không thử brute-force trên môi trường demo)* |
| NFR-06 | Khả dụng | Ô Email được autofocus khi tải trang. Có thể submit bằng phím Enter |
| NFR-07 | Responsive | Dùng Bootstrap grid (`col-md-4 col-sm-8`), hiển thị được trên mobile/tablet |
| NFR-08 | Đa ngôn ngữ | Customer Portal hỗ trợ 27 ngôn ngữ |
| NFR-09 | Hiệu năng | Trang login và phản hồi đăng nhập nên dưới 3 giây *(đề xuất)* |

---

## 7. Use Case chính – UC01: Staff đăng nhập

| Mục | Nội dung |
|---|---|
| Tác nhân | Staff/Admin |
| Tiền điều kiện | Có tài khoản Staff đang hoạt động, đang ở trạng thái chưa đăng nhập |
| Hậu điều kiện | Phiên đăng nhập được tạo, người dùng ở Dashboard `/admin/` |

**Luồng chính:**
1. Người dùng mở `https://crm.anhtester.com/admin/authentication`.
2. Hệ thống hiển thị form login, con trỏ ở ô Email.
3. Người dùng nhập Email `admin@example.com` và Password `123456`.
4. (Tùy chọn) Người dùng tick "Remember me".
5. Người dùng nhấn **Login**.
6. Hệ thống kiểm tra CSRF, validate dữ liệu và xác thực tài khoản.
7. Hệ thống tạo session (và cookie `autologin` nếu có tick Remember me), rồi chuyển tới `/admin/`.

**Luồng thay thế / ngoại lệ:**
- 6a. Bỏ trống trường hoặc sai định dạng: hiển thị lỗi validate (FR-A02 → FR-A05).
- 6b. Sai Email/Password: hiển thị "Invalid email or password" (FR-A06, FR-A07).
- 6c. CSRF token hết hạn: request bị từ chối. Người dùng cần tải lại trang.

---

## 8. Ma trận gợi ý test (Traceability)

| Yêu cầu | Gợi ý Test Case |
|---|---|
| FR-A01, FR-A08, FR-A09 | TC_LOGIN_001–003: Login thành công (email chuẩn, viết hoa, có khoảng trắng) |
| FR-A02–FR-A05 | TC_LOGIN_004–008: Validate trường bắt buộc và định dạng email |
| FR-A06, FR-A07 | TC_LOGIN_009–010: Sai password / email không tồn tại |
| FR-A10, FR-A11 | TC_LOGIN_011–012: Remember me (đóng/mở lại trình duyệt) |
| FR-A12–FR-A14 | TC_LOGIN_013–015: Điều hướng, phân quyền truy cập, logout |
| FR-A15 | TC_LOGIN_016: Link Forgot Password |
| FR-C01–FR-C06 | TC_CLOGIN_001–006: Customer Portal |
| NFR-01–NFR-05 | TC_SEC_001–005: HTTPS, cookie flags, CSRF, che mật khẩu, brute-force |

---

## 9. Vấn đề mở / Cần xác nhận

1. Hệ thống có khóa tài khoản hoặc hiện CAPTCHA sau N lần đăng nhập sai không?
2. Password có giới hạn độ dài tối thiểu/tối đa không?
3. Staff bị vô hiệu hóa (inactive) thì nhận thông báo gì?
4. Thông báo lỗi giữa 2 cổng không thống nhất ("Invalid email or password" ở Admin, "Invalid username or password" ở Customer). Nên chuẩn hóa không?
5. Email input của Customer Portal là `type="text"`, trong khi Admin là `type="email"`. Việc này có chủ đích không?
6. Cần một tài khoản Contact để xác minh FR-C05.
