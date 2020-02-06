## Nginx Optimize
- Cấu hình lượng truy cập tối đa trong nginx qua file `/etc/nginx/nginx.conf`
theo công thức <br/>
`max_clients = worker_processes * worker_connections` <br/>
với `worker_processes` nên là số lượng core cpu trong server, mặc định khi cài nginx `worker_processes` là 1 

- Check số lượng core cpu 
```sh
cat /proc/cpuinfo |grep processor  
```
- Nên ẩn thông tin phiên bản của server khi server response ( Việc che dấu phiên bản phía backend sẽ giúp tăng tính bảo mật hơn ) 
```sh
# /etc/nginx/nginx.conf
  server_tokens off;
```
![image](https://user-images.githubusercontent.com/55786352/73901143-7b70c780-48c4-11ea-8d4b-6fca3b7b37f6.png)

Sau khi tắt

![image](https://user-images.githubusercontent.com/55786352/73901275-dc989b00-48c4-11ea-9376-81416df6f8f0.png)

- Tắt bớt một số logs không cần thiết ( VD như hình ảnh , js , css ) 
```sh
#  File config web app
location ~* .(jpg|jpeg|gif|png|css|js|ico|xml)$ {  
   access_log    off;  
   log_not_found   off;  
   expires      360d;  
 }
```

