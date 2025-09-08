## 1. Giới thiệu Laravel
### Laravel là gì?

Laravel là một PHP Framework phổ biến, được thiết kế để phát triển các ứng dụng web theo mô hình MVC (Model-View-Controller). Nó giúp đơn giản hóa các tác vụ phát triển phức tạp như định tuyến (routing), xác thực người dùng (authentication), quản lý phiên (session), và kết nối cơ sở dữ liệu.

Tại sao nên dùng Laravel?

Cú pháp biểu cảm, dễ đọc: Giúp code sạch sẽ, dễ bảo trì.

Tích hợp sẵn các tính năng: Laravel cung cấp nhiều tính năng "ra khỏi hộp" (out-of-the-box) như Artisan CLI (công cụ dòng lệnh), Eloquent ORM (để tương tác với cơ sở dữ liệu), và Blade template engine.

Cộng đồng lớn và tài liệu phong phú: Dễ dàng tìm kiếm sự hỗ trợ và học hỏi.

### 2. Cài đặt môi trường phát triển Laravel
Yêu cầu:

PHP: Phiên bản 8.2 trở lên.

Composer: Trình quản lý gói cho PHP. Bạn có thể tải Composer từ trang web chính thức của nó.

Web server: Apache hoặc Nginx.

Cơ sở dữ liệu: MySQL, PostgreSQL, SQLite, v.v.

Môi trường: XAMPP, Laragon hoặc Docker để cài đặt nhanh các yêu cầu trên.

Các bước cài đặt:

Cài đặt Composer nếu chưa có.

Sử dụng Composer để tạo dự án Laravel mới:
```
composer create-project laravel/laravel ten-du-an

```
Di chuyển vào thư mục dự án:
```
cd ten-du-an

```
Khởi động server phát triển tích hợp của Laravel:
```
php artisan serve
```
Bây giờ, bạn có thể truy cập ứng dụng tại http://127.0.0.1:8000.

### 3. Cấu trúc code Laravel
Thư mục chính:

app/: Chứa code logic của ứng dụng như Controllers, Models, Providers.

bootstrap/: Chứa các file khởi động framework.

config/: Chứa các file cấu hình cho ứng dụng.

database/: Chứa các migrations, seeders và factories.

public/: Thư mục gốc có thể truy cập công khai. Chứa file index.php (điểm truy cập duy nhất) và các tài sản (assets) như CSS, JavaScript.

resources/: Chứa các file view (.blade.php), ngôn ngữ (lang) và tài nguyên chưa được biên dịch (js, sass).

routes/: Chứa các file định nghĩa route.

storage/: Chứa các file được tạo bởi framework như logs, session files.

tests/: Chứa các bài kiểm tra tự động.

vendor/: Chứa các thư viện và dependencies của Composer.

Cấu trúc file route:

routes/web.php: Dùng để định nghĩa các route cho giao diện web.

PHP
```
<?php
use Illuminate\Support\Facades\Route;

// Route cơ bản
Route::get('/', function () {
    return view('welcome');
});

// Route có tham số
Route::get('/user/{id}', function ($id) {
    return 'User ID: ' . $id;
});

// Route trỏ đến Controller
Route::get('/profile', [ProfileController::class, 'index']);
?>
```
```
routes/api.php: Dùng để định nghĩa các route cho API.

PHP

<?php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

// Route cơ bản cho API
Route::middleware('auth:sanctum')->get('/user', function (Request $request) {
    return $request->user();
});
?>
```
