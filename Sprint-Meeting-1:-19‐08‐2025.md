# User story 1: Module 1 - Giới thiệu PHP
## 1.1 Giới thiệu PHP
### PHP (Hypertext Preprocessor) là ngôn ngữ lập trình phía server (server‑side) phổ biến để phát triển ứng dụng web. Một số điểm chính:

Được thiết kế để nhúng vào HTML và xử lý request trên server.
Thường chạy trong ngăn xếp LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP).
Phiên bản hiện đại (PHP 7, PHP 8) có hiệu năng tốt, hỗ trợ kiểu tường minh, arrow functions, match expression...
Laravel là một framework PHP hiện đại dựa trên nhiều đặc tính của PHP và khuyến khích lập trình theo mô hình MVC.
## 1.2 Cú pháp PHP
### Thẻ mở / đóng
Dùng thẻ đầy đủ: <?php ... ?> (khuyến nghị).
Short echo: <?= $var ?> tương đương <?php echo $var ?> (an toàn, bật theo mặc định).
Tránh dùng <? ... ?> (short open tag) vì có thể bị tắt trong cấu hình.
### Biến và kiểu cơ bản
Biến bắt đầu bằng dấu $, phân biệt hoa thường: $name ≠ $Name.
Kiểu: int, float, string, bool, array, object, null, resource.
`<?php`
`$age = 25; // int`
`$name = "Huan"; // string`
`$isActive = true; // boolean`
`$items = ["duck", "chicken"]; // array`

`echo "Tên: $name, tuổi: $age"; // chuỗi nội suy`
`echo 'Tên: ' . $name . ', tuổi: ' . $age; // nối chuỗi với .`

`var_dump($items);`
`print_r($items);`

### Comment
`// comment 1 dòng`
/* comment nhiều dòng */`

### Heredoc & Nowdoc (dạng chuỗi nhiều dòng)
`$text = <<<EOT
Dòng 1
Dòng 2: $name
EOT;
$raw = <<<'EOT'
Dòng raw, biến không nội suy: $name
EOT;`
## 1.3 Hàm
### Định nghĩa hàm
`function sum(int $a, int $b = 0): int {
    return $a + $b;
}

echo sum(2, 3); // 5`



# User Story 2: Tạo Web sử dụng Laravel Framework
##2.1 Giới thiệu Laravel

Laravel là framework PHP mã nguồn mở giúp lập trình viên phát triển web nhanh, rõ ràng, và bảo mật.
Nó tuân theo mô hình MVC (Model - View - Controller), giúp tách biệt các phần:

Model: xử lý dữ liệu và tương tác cơ sở dữ liệu.

View: hiển thị giao diện cho người dùng (sử dụng Blade template).

Controller: điều phối luồng xử lý giữa Model và View.

🔧 Ưu điểm của Laravel

Cú pháp sạch, dễ đọc.

Tích hợp sẵn Authentication, Validation, Mail, Queue, Eloquent ORM, Migration, Routing, API Resource, v.v.

Hỗ trợ tốt RESTful API.

Có hệ sinh thái phong phú: Laravel Breeze, Sanctum, Jetstream, Livewire, Filament, Nova, ...

##2.2 Tạo project Laravel mới
⚙️ Cài đặt Composer

Trước hết cần Composer, trình quản lý package cho PHP:
`👉 https://getcomposer.org/`

Kiểm tra sau khi cài:

`composer -v`

🚀 Tạo project mới
composer create-project --prefer-dist laravel/laravel bookManagement
Sau khi cài xong:
`cd bookManagement`
`php artisan serve`

Truy cập trình duyệt:
`➡️ http://127.0.0.1:8000/`

Nếu hiện logo Laravel → project đã chạy thành công ✅




