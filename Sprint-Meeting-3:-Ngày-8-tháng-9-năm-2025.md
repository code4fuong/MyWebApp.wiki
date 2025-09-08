
# User Story 5

## 1. Route trong Laravel
Route là cách để Laravel xác định URL nào sẽ xử lý yêu cầu của người dùng. Khi người dùng truy cập một URL, Laravel sẽ tìm kiếm một route phù hợp để xử lý yêu cầu đó. Các file route chính nằm trong thư mục routes/.

routes/web.php: Dành cho các ứng dụng web thông thường.

routes/api.php: Dành cho API.

routes/console.php: Dành cho các lệnh Artisan.

Các loại route cơ bản:

Route cơ bản: Xác định một URL và một hàm xử lý (closure).
```
use Illuminate\Support\Facades\Route;

Route::get('/about', function () {
    return 'Đây là trang giới thiệu!';
});
```
* Route có tham số:

> Tham số bắt buộc:
```
Route::get('/posts/{id}', function ($id) {
    return 'Bài viết số: ' . $id;
});
```
> Tham số tùy chọn: Thêm dấu ? sau tên tham số.
```
Route::get('/users/{name?}', function ($name = 'Guest') {
    return 'Chào bạn, ' . $name;
});
```
Đặt tên cho Route: Giúp dễ dàng gọi route trong ứng dụng mà không cần phải nhớ URL.
```
Route::get('/contact', function () {
    return 'Trang liên hệ';
})->name('contact.us');
```
Để tạo link: route('contact.us')

Route trong ứng dụng web:
+ sẽ thiết lập đường dẫn để bộ điều khiển (Controller) lấy, hoặc xử lý hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)
+ sẽ thiết lập đường dẫn để thực hiển yêu cầu từ bộ hiển thị View (tưởng tác/ dữ liệu người dùng) để Controller nhận và gửi các dữ liệu hoặc thực hiện các logic của doanh nghiệp

### Code
```
Route::get('/posts', [PostController::class, 'index']);


// Kết nối Route với Controller: Trỏ route tới phương thức (method) của controller.


// routes/web.php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\PostController;

Route::get('/posts', [PostController::class, 'index']);
Route::get('/posts/{id}', [PostController::class, 'show']);

```
### Demo
![alt](https://github.com/code4fuong/MyWebApp/blob/main/demo.png)

# User Story 6

## 2. Controllers - What it is

Controllers là nơi [class] xử lý logic của các yêu cầu HTTP(s). 

## Code

Controllers thường được lưu trong thư mục app/Http/Controllers.

Các bước sử dụng Controller:
+ Tạo Controller: Sử dụng lệnh Artisan.
```
php artisan make:controller PostController
```
+ Controller là một Class.
+ Phương thức hoạt động trong Controller để miêu tả, xử lý các vận hành và logic đưa ra.
```
// app/Http/Controllers/PostController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class PostController extends Controller
{
    public function index()
    {
        return 'Danh sách các bài viết.';
    }

    public function show($id)
    {
        return 'Chi tiết bài viết số: ' . $id;
    }
}


### Demo
```
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\Request;

class PostController extends Controller
{
    public function index()
    {
        // Lấy tất cả các bài viết từ database thông qua Model
        $posts = Post::all();

        // Truyền dữ liệu sang View
        return view('posts.index', ['posts' => $posts]);
    }
}
```
## 3. View trong Laravel
View chứa mã HTML hiển thị giao diện người dùng. Laravel sử dụng Blade, một công cụ tạo template mạnh mẽ, giúp viết code HTML và PHP dễ dàng hơn. Các file view có đuôi .blade.php và được lưu trong thư mục resources/views.

Các bước sử dụng View:

Tạo file View:

Tạo file resources/views/greeting.blade.php.
```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Xin chào</title>
</head>
<body>
    <h1>Xin chào, {{ $name }}!</h1>
</body>
</html>
```
Truyền dữ liệu từ Controller sang View:

Sử dụng hàm view() để trả về một view và truyền dữ liệu thông qua mảng.
```
```
// app/Http/Controllers/GreetingController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class GreetingController extends Controller
{
    public function show()
    {
        $data = ['name' => 'Người dùng'];
        return view('greeting', $data);
        // Hoặc có thể viết ngắn gọn hơn: return view('greeting')->with('name', 'Người dùng');
    }
}
```
Kết nối Controller với View:
```
// routes/web.php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\GreetingController;

Route::get('/hello', [GreetingController::class, 'show']);
```
Khi truy cập /hello, trang web sẽ hiển thị "Xin chào, Người dùng!".