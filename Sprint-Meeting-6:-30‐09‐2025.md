# User Story 13: Kết nối Aiven 

## Kết nối Aiven (Database đám mây)
Dự án sử dụng Aiven làm dịch vụ database đám mây cho MySQL, thay vì database local. Aiven cung cấp database managed, scalable, bảo mật cao và dễ dàng tích hợp với Laravel.
### Tại sao dùng Aiven?
* Managed Service: Không cần quản lý server database, Aiven tự động backup, scale và bảo mật.
* Scalability: Dễ dàng nâng cấp plan khi ứng dụng phát triển.
* Security: Hỗ trợ SSL, encryption, và tuân thủ GDPR.
* Integration: Tích hợp dễ dàng với Laravel qua PDO.
### Quy trình kết nối chi tiết: 
**1. Tạo instance MySQL trên Aiven:**
  * Đăng nhập Aiven console (https://console.aiven.io/).
  * Chọn "Create a new service" > MySQL.
  * Chọn plan (ví dụ: Startup-4 cho development, Business-4 cho production).
  * Chọn region gần nhất (ví dụ: eu-west-1 cho Europe).
  * Đặt tên service (ví dụ: web-booking-travel-db).
  * Click "Create service". Aiven sẽ provision trong vài phút.

**2.Lấy thông tin kết nối:**
* Sau khi tạo, vào tab "Overview" của service.
* Sao chép thông tin:
  * Host: Ví dụ web-booking-travel-db-1234.aivencloud.com
  * Port: 3306 (mặc định)
  * Username: Ví dụ avnadmin
  * Password: Sao chép từ "Service password" (hoặc tạo mới).
  * Database name: Ví dụ defaultdb hoặc custom.
**3.Cập nhật file .env:**
  * Trong dự án, tạo hoặc chỉnh sửa .env (cho local) hoặc .env.production (cho Railway).
  * Thêm cấu hình:
```DB_CONNECTION=mysql
 DB_HOST=huan-db-huanlee2004-c71e.b.aivencloud.com
 DB_PORT=11101
 DB_DATABASE=defaultdb
 DB_USERNAME=avnadmin
 DB_PASSWORD=AVNS_1CDTjjkEffhSmXSaIwr
 DB_URI=mysql://avnadmin:AVNS_1CDTjjkEffhSmXSaIwr@huan-db-huanlee2004-c71e.b.aivencloud.com:11101/defaultdb?ssl-mode=REQUIRED
 DB_SSLMODE=REQUIRED
```
