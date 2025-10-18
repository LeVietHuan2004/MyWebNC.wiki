# 🧩 User story 5: Route

## 🔹 Route là gì?
**Route** (định tuyến) là bảng hướng dẫn: mỗi **(URL + HTTP METHOD)** sẽ được chuyển tới đúng nơi xử lý.  
Bạn có thể hình dung nó giống quầy lễ tân trong một tòa nhà – nhận yêu cầu và chỉ bạn tới đúng phòng (controller).  
👉 Nói ngắn gọn: **(URL + METHOD) → (Controller / Closure)**

Ví dụ đơn giản:
`php`
`Route::get('/hello', function () {`
   ` return 'Xin chào';`
`});`

## Các điểm chính

### 1.HTTP method:

get → lấy dữ liệu
post → gửi form / tạo
put / patch → cập nhật
delete → xóa

### 2.Tham số động:
`Route::get('/user/{id}', function ($id) {`
    `return "User ID: $id";`
`});`
###3.Named route:

`Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');`

## Code minh họa:

`use Illuminate\Support\Facades\Route;`
`use App\Http\Controllers\UserController;`
`use App\Http\Controllers\AdminController;`

`// Route cơ bản`
`Route::get('/', function () {`
    `return view('welcome');`
`});`

`// Route có tham số`
`Route::get('/user/{name}', function ($name) {`
    `return "Xin chào, $name!";`
`});`

`// Route gọi Controller`
`Route::get('/users', [UserController::class, 'index'])->name('users.index');`

`// Route nhóm cho admin`
`Route::prefix('admin')->middleware('auth')->group(function () {`
    `Route::get('/dashboard', [AdminController::class, 'dashboard'])->name('admin.dashboard');`
`});`
## Demo
<img width="1165" height="522" alt="image" src="https://github.com/user-attachments/assets/91dc70eb-1874-4ef3-9524-71afeb8c6a0d" />


# User story 6: Controller
## Controller là gì?
Controller là người điều phối: nhận request (từ route), gọi Model / Service để xử lý nghiệp vụ, sau đó trả về phản hồi (View / JSON / redirect). Mục tiêu: giữ route gọn, gom logic theo chủ đề và tạo điểm mở rộng sạch sẽ.

Ví dụ:
```class ProductController extends Controller {
    public function index() 
{ return view('products.index'); 
}
    public function show($id) { return Product::findOrFail($id); }
}
```
Khai báo route:
```Route::get('/products', [ProductController::class,'index']);
Route::get('/products/{id}', [ProductController::class,'show']);
```
## Các điểm chính
1. Gom nhóm logic theo resource (UserController, TourController...).
2. Route chỉ điều hướng – không viết query/HTML tại route.
3. Dependency Injection: Laravel tự cung cấp Request, service custom vào tham số hàm.
4. Middleware cấp controller: đặt trong __construct() để áp dụng chung.
5. Giữ mỗi action làm một việc rõ ràng (dễ test / đọc).

## Demo
<img width="1032" height="484" alt="image" src="https://github.com/user-attachments/assets/eeba1904-7bca-49a4-82dd-be8c536a309d" />


# User story 7: View
## View là gì?
View là tầng trình bày: nhận dữ liệu đã chuẩn hóa từ controller rồi tạo HTML cho trình duyệt. View không nên tự truy vấn DB hay chứa nghiệp vụ phức tạp – điều đó giúp thay đổi giao diện mà không ảnh hưởng logic.

Ví dụ :
```<!-- resources/views/products/index.blade.php -->
<h1>Danh sách sản phẩm</h1>
<ul>
    @foreach($products as $p)
        <li>{{ $p->name }} - {{ number_format($p->price) }} VND</li>
    @endforeach
</ul>
```
Controller cung cấp dữ liệu:
```public function index() {
    $products = Product::all();
    return view('products.index', compact('products'));
}
```
### Các điểm chính:
1. Layout tái sử dụng: @extends() + @section().
2. Escape mặc định: {{ }} an toàn XSS; {!! !!} chỉ khi tin tưởng nguồn.
3. Tái sử dụng: @include, components cho các khối lặp.
4. Phân trang: {{ $list->links() }} tạo sẵn HTML.
5. Giảm logic: Chuẩn bị dữ liệu đầy đủ ở controller (ví dụ format số, gắn cờ trạng thái).

## Demo
<img width="1352" height="699" alt="image" src="https://github.com/user-attachments/assets/344469e2-8c0b-46a0-aae0-028180029df7" />








