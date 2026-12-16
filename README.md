# Laptopshop — Website Bán Laptop (Đồ án IT3180)

Ứng dụng web thương mại điện tử bán laptop được xây dựng bằng **Java Spring Boot MVC**, **JSP/JSTL** và **MySQL**, gồm hai phân hệ tách biệt cho **Khách hàng (Client)** và **Quản trị viên (Admin)** với cơ chế xác thực và phân quyền bằng **Spring Security**.

---

## Tính năng chính

### Phía Khách hàng (Client)
- **Trang chủ & Sản phẩm:** Xem danh sách sản phẩm nổi bật tại trang chủ (`/`), xem chi tiết sản phẩm (`/product/{id}`).
- **Lọc, sắp xếp & phân trang:** Trang danh sách sản phẩm (`/products`) hỗ trợ phân trang, lọc theo hãng sản xuất (`factory`), nhu cầu sử dụng (`target`), khoảng giá (`price`) và sắp xếp (`sort`).
- **Tài khoản & Bảo mật:**
  - Đăng ký (`/register`), đăng nhập (`/login`), đăng xuất (`/logout`).
  - Kiểm tra dữ liệu đầu vào (email hợp lệ, mật khẩu mạnh) và mã hóa mật khẩu bằng **BCrypt**.
  - Tự động điều hướng sau đăng nhập theo quyền (`ROLE_USER` -> `/`, `ROLE_ADMIN` -> `/admin`).
  - Lưu trữ phiên đăng nhập (Session) trong cơ sở dữ liệu qua **Spring Session JDBC** (thời hạn 30 phút, giới hạn 1 phiên hoạt động/tài khoản, hỗ trợ Remember Me).
- **Giỏ hàng & Đặt hàng:**
  - Thêm sản phẩm vào giỏ hàng từ trang chủ hoặc trang chi tiết sản phẩm.
  - Xem giỏ hàng (`/cart`), cập nhật số lượng, xóa sản phẩm khỏi giỏ.
  - Nhập thông tin người nhận, xác nhận đặt hàng (`/checkout`, `/place-order`) và xem trang cảm ơn (`/thanks`).
- **Lịch sử mua hàng:** Xem danh sách các đơn hàng đã đặt (`/order-history`).

### Phía Quản trị viên (Admin — yêu cầu quyền `ADMIN`)
- **Dashboard (`/admin`):** Thống kê tổng số người dùng, sản phẩm và đơn hàng.
- **Quản lý người dùng (`/admin/user`):** Xem danh sách có phân trang, xem chi tiết, thêm mới (kèm upload ảnh đại diện), chỉnh sửa thông tin/vai trò và xóa người dùng.
- **Quản lý sản phẩm (`/admin/product`):** Xem danh sách có phân trang, xem chi tiết, thêm mới (kèm upload ảnh sản phẩm), cập nhật và xóa sản phẩm.
- **Quản lý đơn hàng (`/admin/order`):** Xem danh sách có phân trang, xem chi tiết từng đơn hàng, cập nhật trạng thái đơn hàng và xóa đơn hàng.

---

## Công nghệ sử dụng

| Thành phần | Công nghệ |
| :--- | :--- |
| **Ngôn ngữ & Framework** | Java 17, Spring Boot 3.2.2, Spring Web (MVC) |
| **Truy cập dữ liệu** | Spring Data JPA (Hibernate), MySQL (`mysql-connector-j`) |
| **Bảo mật & Phiên** | Spring Security, Spring Session JDBC, Spring Validation |
| **Giao diện (View)** | JSP, JSTL (`tomcat-embed-jasper`), HTML/CSS/JS |
| **Giám sát & Công cụ** | Spring Boot Actuator, Spring Boot DevTools, Maven Wrapper |

---

## Cấu trúc thư mục

```text
IT3180_LaptopShop/
├── pom.xml                                # Cấu hình Maven & dependencies
├── mvnw / mvnw.cmd                        # Maven Wrapper
└── src/main/
    ├── java/laptopshop/
    │   ├── LaptopshopApplication.java     # Điểm khởi chạy ứng dụng
    │   ├── config/                        # Cấu hình Spring Security, MVC, SuccessHandler
    │   ├── controller/
    │   │   ├── admin/                     # Dashboard, User, Product, Order controllers
    │   │   └── client/                    # HomePage, Item (product, cart, checkout) controllers
    │   ├── domain/                        # Các Entity (User, Role, Product, Cart, Order...) & DTO
    │   ├── repository/                    # Spring Data JPA Repositories
    │   └── service/                       # Xử lý nghiệp vụ, upload file & custom validators
    ├── resources/
    │   └── application.properties         # Cấu hình DB, JPA, Multipart, Spring Session
    └── webapp/
        ├── resources/                     # Tài nguyên tĩnh (CSS, JS, ảnh avatar & product)
        └── WEB-INF/view/                  # Các trang JSP cho admin & client
```

---

## Cơ sở dữ liệu

Ứng dụng sử dụng **MySQL** với `spring.jpa.hibernate.ddl-auto=update`, Hibernate sẽ tự động tạo và cập nhật các bảng nghiệp vụ khi khởi chạy:
- `roles` — Vai trò người dùng (`ADMIN`, `USER`)
- `users` — Thông tin tài khoản người dùng
- `products` — Thông tin laptop
- `carts`, `cart_detail` — Giỏ hàng và chi tiết giỏ hàng
- `orders`, `order_detail` — Đơn hàng và chi tiết đơn hàng
- `SPRING_SESSION`, `SPRING_SESSION_ATTRIBUTES` — Bảng lưu session do Spring Session JDBC tự động khởi tạo (`spring.session.jdbc.initialize-schema=always`)

---

## Hướng dẫn cài đặt và chạy dự án

### 1. Yêu cầu môi trường
- **JDK 17** trở lên
- **MySQL Server** (khuyến nghị bản 8.x)
- **Git** (nếu clone từ repository)

### 2. Clone mã nguồn
```bash
git clone https://github.com/nguyentuanbang06/IT3180_LaptopShop.git
cd IT3180_LaptopShop
```

### 3. Tạo cơ sở dữ liệu
Mở MySQL Workbench hoặc terminal MySQL và tạo database tên `laptopshop`:

```sql
CREATE DATABASE laptopshop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 4. Cấu hình kết nối
Kiểm tra và chỉnh sửa thông tin kết nối MySQL trong file `src/main/resources/application.properties` cho phù hợp với máy của bạn:

```properties
spring.datasource.url=jdbc:mysql://${MYSQL_HOST:localhost}:3306/laptopshop
spring.datasource.username=root
spring.datasource.password=123456
```

### 5. Chạy ứng dụng
Từ thư mục gốc của dự án, chạy bằng Maven Wrapper:

- **Windows (PowerShell / CMD):**
  ```powershell
  .\mvnw.cmd spring-boot:run
  ```
- **macOS / Linux:**
  ```bash
  ./mvnw spring-boot:run
  ```

### 6. Khởi tạo dữ liệu vai trò (lần chạy đầu tiên)
Sau khi ứng dụng khởi chạy lần đầu và tạo xong bảng `roles`, thêm hai vai trò cơ bản để chức năng đăng ký và phân quyền hoạt động bình thường:

```sql
INSERT INTO roles (name, description) VALUES
('ADMIN', 'Quản trị viên hệ thống'),
('USER', 'Người dùng thông thường');
```

> **Lưu ý:** Sau khi đăng ký một tài khoản mới qua `/register`, tài khoản mặc định có vai trò `USER`. Để cấp quyền quản trị, cập nhật `role_id` của tài khoản đó trong bảng `users` sang `id` của vai trò `ADMIN`.

### 7. Truy cập ứng dụng
- Trang khách hàng: `http://localhost:8080`
- Trang quản trị (cần đăng nhập tài khoản `ADMIN`): `http://localhost:8080/admin`

---

## Các đường dẫn chính

| Phân hệ | Đường dẫn | Mô tả |
| :--- | :--- | :--- |
| **Client** | `/` | Trang chủ |
| **Client** | `/products`, `/product/{id}` | Danh sách (lọc/phân trang) và chi tiết sản phẩm |
| **Client** | `/register`, `/login` | Đăng ký và đăng nhập |
| **Client** | `/cart`, `/checkout`, `/order-history` | Giỏ hàng, thanh toán và lịch sử mua hàng |
| **Admin** | `/admin` | Trang tổng quan (Dashboard) |
| **Admin** | `/admin/user` | Quản lý người dùng |
| **Admin** | `/admin/product` | Quản lý sản phẩm |
| **Admin** | `/admin/order` | Quản lý đơn hàng |

---

## Thông tin đồ án

- **Học phần:** IT3180 — Nhập môn Công nghệ Phần mềm
- **Giảng viên hướng dẫn:** Nguyễn Nhất Hải
- **Nhóm thực hiện:** Nhóm 7
- **Thành viên nhóm:**

| STT | Họ và tên | MSSV | Email |
| :---: | :--- | :---: | :--- |
| 1 | Bùi Hoàng Dương | 202416464 | `Duong.BH2416464@sis.hust.edu.vn` |
| 2 | Trần Việt Anh | 202416412 | `Anh.TV2416412@sis.hust.edu.vn` |
| 3 | Nguyễn Tuấn Bằng | 202416422 | `Bang.NT2416422@sis.hust.edu.vn` |
| 4 | Hoàng Nhân Phúc | 202416315 | `Phuc.HN2416315@sis.hust.edu.vn` |
| 5 | Lê Đức Huy | 202416516 | `Huy.LD2416516@sis.hust.edu.vn` |
