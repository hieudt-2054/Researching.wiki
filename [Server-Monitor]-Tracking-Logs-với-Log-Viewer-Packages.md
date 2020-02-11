### Giới thiệu
Như ở bài https://github.com/hieudt-2054/Researching/wiki/%5BServer-Monitor%5D-Tracking-exception-laravel-v%E1%BB%9Bi-Sentry
Mình có giới thiệu về công cụ Sentry không thể phủ nhận các tính năng mà Sentry đem lại, tuy nhiên dù gì cũng là 1 services bên ngoài không tránh khỏi việc phải "bỏ tiền" ra, với việc xây dựng hệ thống monitor cho dự án chúng ta luôn có nhiều lựa chọn.
Trong lần research này mình sẽ giới thiệu tới 1 Package cài thẳng và quản lý trong source đó là Log-Viewer áp dụng cho Laravel Framework

![image](https://user-images.githubusercontent.com/55786352/74222881-02b8a380-4ce8-11ea-9f26-c0874398ba6e.png)

### Chức năng
- Log-Viewer mang lại các chức năng xét trên khía cạnh việc checklog thì mình thấy khá là ok 
  - Support Laravel 5 & 6
  - Giao diện check logs thân thiện
  - Đa ngôn ngữ
  - Hỗ trợ cấu trúc logs dạng cây
 
![image](https://user-images.githubusercontent.com/55786352/74224025-8bd0da00-4cea-11ea-9d4c-a669fc036676.png)

![image](https://user-images.githubusercontent.com/55786352/74224041-97bc9c00-4cea-11ea-9810-679b9b6b8143.png)

### Cài đặt
- Log-Viewer chỉ support LOG_CHANNEL là daily thay vì là stack như default khi cài đặt Laravel nên đầu tiên chúng ta cần sửa trong `.env` , `LOG_CHANNEL` từ `stack` thành `daily`
- Cài đặt theo phiên bản ứng với dưới hình sau đây theo lệnh
```sh
composer require arcanedev/log-viewer:~4.6.0
```

![image](https://user-images.githubusercontent.com/55786352/74224246-10bbf380-4ceb-11ea-9991-e935af24e5f7.png)

- Add thêm provider vào `config/app.php` ( đối với Laravel < 5.5 ) 
```sh
'providers' => [
    ...
    Arcanedev\LogViewer\LogViewerServiceProvider::class,
],
```
- Publish các file cấu hình và lang của package
```sh
php artisan log-viewer:publish
```

- Trường hợp chỉ muốn publish một lang hoặc vài lang nhất định
```sh
php artisan log-viewer:publish --tag=lang
```
![image](https://user-images.githubusercontent.com/55786352/74224520-9770d080-4ceb-11ea-86d4-99585ac8d17d.png)

- Thực hiện chạy check requirement xem đã success hết chưa 
```sh
php artisan log-viewer:check
```

- Cuối cùng ta có thể truy cập `http://{domain|host}/log-viewer`

![image](https://user-images.githubusercontent.com/55786352/74224609-c4bd7e80-4ceb-11ea-96a5-818b4b0d191c.png)

- Chúng ta có thể xem logs giữa các môi trường khác nhau rồi các kiểu type log khác nhau, package này thật là hữu dụng khi chúng ta sử dụng Event làm 1 Logs Layer để tracking hệ thống