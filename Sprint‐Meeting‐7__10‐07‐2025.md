# User Story 14: Phát triển Resful API trong laravel
## 1. Miêu tả ( What is this ? )
_RESTful API (Representational State Transfer API)_ là một kiến trúc phần mềm dùng để thiết kế các dịch vụ web cho phép các ứng dụng giao tiếp với nhau thông qua giao thức HTTP.

Hiểu đơn giản:

> RESTful API là cầu nối giúp frontend (ứng dụng client) và backend (máy chủ Laravel) trao đổi dữ liệu qua các điểm cuối (endpoint) dưới dạng JSON.

Laravel hỗ trợ mạnh mẽ cho việc xây dựng RESTful API nhờ vào các công cụ và thành phần sẵn có:

| **Thành phần** | **Mô tả** |
|----------------|-----------|
| **Route (api.php)** | Định nghĩa các endpoint cho API (ví dụ: `/api/users`, `/api/products`). |
| **Controller (API Controller)** | Xử lý logic nghiệp vụ cho từng endpoint, thường kế thừa `App\Http\Controllers\Controller`. |
| **Model & Eloquent ORM** | Làm việc với cơ sở dữ liệu dễ dàng và trực quan. |
| **Request & Response** | Laravel cung cấp `Request` để nhận dữ liệu và `Response` để trả về kết quả dưới dạng JSON. |
| **Resource & Resource Collection** | Dùng để **định dạng dữ liệu trả về**, đảm bảo thống nhất cấu trúc API. |
| **Middleware** | Dùng để **bảo mật** (ví dụ: `auth:sanctum`), kiểm tra quyền truy cập, logging,… |

2. Code
`Get` API để hiển thị một tour cụ thể theo ID
```public function show(int $id)
    {
        $tour = $this->service->findDetailed($id);
        abort_if(!$tour, 404);
        return response()->json($tour);
    }
```
`Post `API để login
```public function login(Request $request)
    {
        $data = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        // Sử dụng service 
        $result = AdminValidationService::validateAdminCredentials($data['email'], $data['password']);

        if (!$result['valid']) {
            return back()->withErrors(['email' => $result['message']])->onlyInput('email');
        }

        // Tất cả điều kiện OK - cho phép login
        Auth::guard('admin')->login($result['user'], $request->boolean('remember'));
        $request->session()->regenerate();

        return redirect()->intended(route('admin.dashboard'));
    }
```
---
# User Story 15: API controller
## 1. Mô tả
API Controllers trong WebBilliardStore xử lý requests từ API endpoints, sử dụng Service để tách logic, trả về JSON responses.

##Code
### Routes/Api
```
use App\Http\Controllers\Api\ApiProductController;
Route::apiResource('products', ApiProductController::class);
```
### Controllers/ApiProductController
```<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use App\Models\Product;


class ApiProductController extends Controller
{
    /**
     * Hiển thị danh sách sản phẩm
     */
    public function index()
    {
        $products = Product::all();

        return response()->json([
            'status' => true,
            'data' => $products
        ]);
    }

    /**
     * Thêm sản phẩm mới
     */
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'price' => 'required|numeric',
            'is_active' => 'boolean',
            'image' => 'nullable|string',
        ]);

        $product = Product::create($validated);

        return response()->json([
            'status' => true,
            'message' => 'Thêm sản phẩm thành công!',
            'data' => $product
        ], 201);
    }

    /**
     * Hiển thị chi tiết sản phẩm
     */
    public function show(string $id)
    {
        $product = Product::find($id);

        if (!$product) {
            return response()->json([
                'status' => false,
                'message' => 'Không tìm thấy sản phẩm!'
            ], 404);
        }

        return response()->json([
            'status' => true,
            'data' => $product
        ]);
    }

    /**
     * Cập nhật sản phẩm
     */
    public function update(Request $request, string $id)
    {
        $product = Product::find($id);

        if (!$product) {
            return response()->json([
                'status' => false,
                'message' => 'Sản phẩm không tồn tại!'
            ], 404);
        }

        $validated = $request->validate([
            'name' => 'sometimes|required|string|max:255',
            'price' => 'sometimes|required|numeric',
            'is_active' => 'boolean',
            'image' => 'nullable|string',
        ]);

        $product->update($validated);

        return response()->json([
            'status' => true,
            'message' => 'Cập nhật sản phẩm thành công!',
            'data' => $product
        ]);
    }

    /**
     * Xóa sản phẩm
     */
    public function destroy(string $id)
    {
        $product = Product::find($id);

        if (!$product) {
            return response()->json([
                'status' => false,
                'message' => 'Sản phẩm không tồn tại!'
            ], 404);
        }

        $product->delete();

        return response()->json([
            'status' => true,
            'message' => 'Xoá sản phẩm thành công!'
        ]);
    }
}
```




