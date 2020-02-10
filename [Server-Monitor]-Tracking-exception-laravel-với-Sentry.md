### Giới thiệu
- Sentry là 1 công cụ ghi lại các exceptions và cho phép chúng ta theo dõi và phân tích trước khi các exception đó đến tay người dùng. 
### Cài đặt
- Chúng ta chỉ cần lên trang https://sentry.io/ đăng ký tài khoản , tạo organization, sentry hỗ trợ ta quickstart rất nhiều ngôn ngữ 

![image](https://user-images.githubusercontent.com/55786352/74132329-eb5eb500-4c18-11ea-8924-3615444d5b5d.png)

### Cài đặt với Laravel

- Chạy composer
```sh
composer require sentry/sentry-laravel
```
- Đối với Laravel 5.5 trở lên thì sẽ bỏ qua bước này đó là add service va facade vào `config/app.php`
```sh
'providers' => array(
    Sentry\Laravel\ServiceProvider::class,
)

'aliases' => array(
    'Sentry' => Sentry\Laravel\Facade::class,
)
```

- Tiếp theo là add function sau vào `App/Exceptions/Handler.php` để khi xảy ra exception sẽ bắn về Sentry
```sh
public function report(Exception $exception)
{
    if (app()->bound('sentry') && $this->shouldReport($exception)) {
        app('sentry')->captureException($exception);
    }

    parent::report($exception);
}
```

- Cuối cùng là tạo file cấu hình `config/sentry.php` với command và add key vào .env
```sh
php artisan vendor:publish --provider="Sentry\Laravel\ServiceProvider"

## .env
SENTRY_LARAVEL_DSN={KEY}
```

### Một vài ví dụ về Sentry Output
- Khi xảy ra exceptions theo cấu hình mặc định sentry sẽ gửi về mail cho account mình đã đăng ký các thông tin cơ bản như Thông tin exceptions, thông tin request, thông tin các tags ( browser, environment , OS v...v)

![image](https://user-images.githubusercontent.com/55786352/74133237-c10df700-4c1a-11ea-8895-068d1ab15279.png)

- Và khi truy cập lên dashboard của sentry chúng ta sẽ có cái nhìn chi tiết về exceptions đó ( tên ngoại lệ, xảy ra ở transaction nào, OS nào gây ra ngoại lệ đó, đường dẫn 

![image](https://user-images.githubusercontent.com/55786352/74133275-d420c700-4c1a-11ea-9e86-c20e7741c60d.png)

- Có 1 cái khá là hay đó là BREADCRUMBS trong sentry nó cho chúng ta biết trước khi xảy ra lỗi Client đã thao tác những gì liên quan tới hệ thống

![image](https://user-images.githubusercontent.com/55786352/74133549-632ddf00-4c1b-11ea-9bc4-b31ff8ca4879.png)

![image](https://user-images.githubusercontent.com/55786352/74133578-717bfb00-4c1b-11ea-9354-ea579764cb90.png)

- Chúng ta có thể sẽ sử dụng Sentry không chỉ từ việc tracking logs mà đôi khi chúng ta còn quản lý nữa, sentry support cho nhiều chức năng liên quan tới việc quản lý như tạo issue, resolve, ignore exceptions, và có tích hợp với nhiều bên thứ 3 nữa như github , gitlab, slack

![image](https://user-images.githubusercontent.com/55786352/74133628-91abba00-4c1b-11ea-8cc6-dbdd50157933.png)

![image](https://user-images.githubusercontent.com/55786352/74133740-d20b3800-4c1b-11ea-9719-d79c4695b6fe.png)

- Khi xảy ra exceptions trên hệ thống, Sentry cũng có 1 chức năng cho phép tạo ra 1 form mong muốn người dùng report cái lỗi đó chi tiết hơn
 lên hệ thống sentry

![image](https://user-images.githubusercontent.com/55786352/74134339-f3b8ef00-4c1c-11ea-984e-2be6364ebed7.png)

### Chi phí
- Với những tính năng mà Sentry mang lại thì đây là một hệ thống trả phí, tuy nhiên vẫn có các plan free đủ để chúng ta học tập và mày mò