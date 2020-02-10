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

- Cuối cùng là tạo file cấu hình `config/sentry.php` với command
```sh
php artisan vendor:publish --provider="Sentry\Laravel\ServiceProvider"
```