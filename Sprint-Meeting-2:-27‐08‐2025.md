# 🧩 User Story 3: Giới thiệu Laravel

## 🧠 Tổng quan
**Laravel** là một framework PHP hiện đại, mã nguồn mở, được thiết kế để giúp lập trình viên phát triển ứng dụng web **nhanh chóng**, **an toàn**, và **dễ bảo trì**.  
Framework này tuân thủ mô hình **MVC (Model - View - Controller)**, giúp tổ chức mã nguồn rõ ràng và tách biệt giữa phần giao diện, xử lý logic và dữ liệu.

---

## 🌟 Đặc điểm nổi bật của Laravel
- ✅ **Cú pháp rõ ràng, dễ đọc**, thân thiện với lập trình viên mới.  
- ✅ Tích hợp sẵn các thành phần như **Routing**, **Middleware**, **Session**, **Cache**, giúp xử lý request hiệu quả.  
- ✅ **Eloquent ORM** mạnh mẽ, cho phép thao tác cơ sở dữ liệu thông qua các model thay vì câu lệnh SQL.  
- ✅ **Blade Template Engine** giúp tách biệt phần giao diện (HTML) với phần logic xử lý.  
- ✅ Hỗ trợ sẵn các tính năng như **Queue**, **Event**, **Notification**, **Authentication**, giúp xây dựng ứng dụng quy mô lớn dễ dàng hơn.  

---

## ⚙️ Cài đặt môi trường phát triển Laravel

### 🧩 Yêu cầu hệ thống
Để chạy được Laravel, cần đảm bảo máy có cài đặt:
- **PHP** `>= 8.1`  
- **Composer** – trình quản lý gói PHP  
- **Cơ sở dữ liệu:** MySQL, PostgreSQL hoặc SQLite  
- **Node.js + npm** (nếu cần build frontend bằng Vite)  

---

### 🚀 Các bước cài đặt Laravel

**Bước 1: Cài Composer**  
Tải và cài đặt tại: [https://getcomposer.org/](https://getcomposer.org/)

**Bước 2: Tạo project Laravel mới**  
```bash
composer create-project laravel/laravel example-app
```
Bước 3: Chạy server phát triển

bash
Copy code
`cd example-app`
`php artisan serve`
Sau khi chạy, truy cập đường dẫn:
👉` http://127.0.0.1:8000`

🧾 Cấu hình file .env
Sau khi cài đặt, mở file .env để thiết lập môi trường:

env
Copy code
``APP_NAME="MyApp"``
``APP_ENV=local``
``APP_KEY=base64:...``
``APP_URL=http://localhost``

``DB_CONNECTION=mysql``
``DB_HOST=127.0.0.1``
``DB_PORT=3306``
``DB_DATABASE=myapp``
``DB_USERNAME=root``
``DB_PASSWORD=``
Tại đây bạn có thể chỉnh các thông tin như tên ứng dụng, kết nối cơ sở dữ liệu, URL, v.v.

🛠️ Các công cụ hỗ trợ Laravel
Laravel Sail: Môi trường phát triển dựa trên Docker, chạy được trên mọi hệ điều hành.

Valet (Mac) hoặc Laragon (Windows): Cung cấp môi trường dev nhẹ, khởi chạy nhanh.

Tinker: Công cụ CLI tương tác, cho phép chạy lệnh và kiểm thử nhanh trong ứng dụng Laravel.

📂 Cấu trúc thư mục trong Laravel
Sau khi cài đặt thành công, thư mục Laravel có cấu trúc như sau:

csharp
Copy code
example-app/
├── app/               # Code chính của ứng dụng (Models, Controllers, Policies...)

├── bootstrap/         # File bootstrap khởi tạo ứng dụng

├── config/            # File cấu hình hệ thống

├── database/          # Migrations, Seeders, Factories

├── public/            # Public assets (CSS, JS, hình ảnh) và index.php

├── resources/         # Blade views, file ngôn ngữ, và frontend assets

├── routes/            # Định nghĩa route (web.php, api.php, console.php)

├── storage/           # Cache, logs, file upload tạm

├── tests/             # Chứa các bài test (Unit/Feature)

└── vendor/            # Thư viện cài qua Composer

---
# User story 4:
## 1.Tạo project Laravel mới:
Dùng câu lệnh:
`composer create-project laravel/laravel huanrose`

