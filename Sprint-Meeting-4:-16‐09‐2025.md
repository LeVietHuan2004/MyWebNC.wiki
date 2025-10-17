# User Story 8: Database Model
## Database Model là gì?

Database Model (Mô hình cơ sở dữ liệu) là nơi định nghĩa cấu trúc dữ liệu — mỗi model tương ứng với một bảng (table) trong database.
Laravel giúp thao tác dễ dàng với database thông qua Eloquent ORM (Object Relational Mapping).

👉 Nói ngắn gọn:

> Mỗi model = 1 bảng = 1 "class" đại diện cho dữ liệu trong hệ thống.

## Cấu trúc cơ bản của Model
```<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use HasFactory;

    // Tên bảng trong database (nếu khác với tên mặc định)
    protected $table = 'products';

    // Các cột có thể ghi dữ liệu (mass assignment)
    protected $fillable = [
        'name',
        'description',
        'price',
        'image',
        'category_id',
        'publisher_id',
    ];

    // Thiết lập quan hệ
    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function publisher()
    {
        return $this->belongsTo(Publisher::class);
    }
}
```
## Các quan hệ thường gặp trong Model

* hasOne | Một - Một | Một user có một profile
* hasMany | Một - Nhiều | Một category có nhiều products
* belongsTo | Thuộc về | Mỗi product thuộc về một category
* belongsToMany | Nhiều - Nhiều | Một product có nhiều tags

## Category Model
```<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    use HasFactory;

    protected $fillable = ['name'];

    public function products()
    {
        return $this->hasMany(Product::class);
    }
}
```
## Publisher Model

```<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Publisher extends Model
{
    use HasFactory;

    protected $fillable = ['name'];

    public function products()
    {
        return $this->hasMany(Product::class);
    }
}
```
## Tóm tắt mối quan hệ
Category (1) ────< (n) Product (n) >──── (1) Publisher
Nghĩa là:
* Mỗi Category có nhiều Product
* Mỗi Publisher có nhiều Product
* Mỗi Product thuộc về một Category và một Publisher
---
# User Story 9: Migration
## Migration là gì?
* Trong Laravel Framework, Migration là một cơ chế cho phép định nghĩa, quản lý và thay đổi cấu trúc cơ sở dữ liệu (Database Schema) bằng mã nguồn PHP thay vì phải viết các câu lệnh SQL thủ công.
* Migration thường được ví như “Version Control cho cơ sở dữ liệu” (giống như Git đối với source code), giúp lập trình viên theo dõi, quản lý, và chia sẻ các thay đổi trong cơ sở dữ liệu một cách dễ dàng, đồng bộ và an toàn.

## Lệnh Migration thường dùng:
* `php artisan make:migration create_users_table` → tạo file migration mới.
* `php artisan migrate` → chạy tất cả các migration chưa thực hiện.
* `php artisan migrate:rollback` → quay lại migration gần nhất.
* `php artisan migrate:fresh` → xóa toàn bộ DB và migrate lại từ đầu.
* `php artisan migrate:status` → xem trạng thái các migration.

## Code
```return new class extends Migration {
    public function up(): void
    {
        Schema::create('Users', function (Blueprint $table) {
            $table->increments('userID');
            $table->string('userName', 50)->unique();
            $table->string('password', 100);
            $table->string('email', 100)->unique();
            $table->string('phoneNumber', 30)->nullable();
            $table->string('address', 255)->nullable();
            $table->enum('gender', ['Male', 'Female', 'Other'])->nullable();
            $table->enum('role', ['admin', 'staff', 'customer'])->default('customer');
            $table->enum('status', ['Active', 'Inactive'])->default('Active');
            $table->rememberToken();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('Users');
    }
};
```
---
# User Story 10: Eloquent ORM
## Eloquent ORM là gì?
Eloquent ORM là hệ thống Object Relational Mapping (ORM) tích hợp trong Laravel, cung cấp một lớp Active Record để làm việc với cơ sở dữ liệu.
Mỗi model Eloquent đại diện cho một bảng trong cơ sở dữ liệu, còn mỗi instance (đối tượng) của model tương ứng với một dòng (record) trong bảng.
Nhờ Eloquent, lập trình viên có thể:
* Truy vấn dữ liệu (SELECT, INSERT, UPDATE, DELETE) thông qua cú pháp hướng đối tượng trong PHP.
* Quản lý và ánh xạ quan hệ giữa các bảng (one-to-one, one-to-many, many-to-many, …) dễ dàng.
* Tận dụng cú pháp expressive, fluent (mạch lạc, dễ đọc) thay vì phải viết SQL thủ công.
## Đặc điểm chính
Mapping bảng ↔ model: mỗi model ánh xạ tới một bảng.

1. Active Record pattern: mỗi đối tượng model tương ứng với một bản ghi.

2. Quan hệ rõ ràng: hỗ trợ hasOne, hasMany, belongsTo, belongsToMany.

3. Truy vấn mạch lạc: sử dụng các phương thức thay cho câu lệnh SQL.

4. Hỗ trợ Mutators & Accessors: xử lý dữ liệu trước khi lưu hoặc trả về.

5. Tích hợp với Migration, Seeder, Factory: dễ dàng xây dựng database hoàn chỉnh.
