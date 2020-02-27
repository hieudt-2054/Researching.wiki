## About
Trong này mình sẽ note lại những điều đáng nói về Docker , cũng như cách nó hoạt động và triển khai ra sao.
Trước hết bài này mình không đi sâu vào khái niệm Docker là gì, images, container là gì vì những thứ đó trên mạng đã có quá nhiều khái niệm. 

## Keep Running Containers
- Lúc mình bắt đầu với docker, có nhiều hướng dẫn trên mạng , bắt đầu với các bước chạy thử các tài nguyên như `ubuntu` , `nginx`, `php`, `mysql` trên môi trường docker hay có các command hướng dẫn như 

- Tải image nginx trên docker hub về
```sh
docker pull nginx
```
- Hoặc các images khác như ubuntu , php và đều có hướng dẫn chạy kiểu kiểu như sau
```sh
docker run -p 80:80 nginx
```
- 1 Dòng lệnh quá dễ hiểu đúng không, đó là chạy image nginx thành container và có port 80 được bind từ port 80 ở container ra local, sau đó ta có thể truy cập ngay `localhost` 

![image](https://user-images.githubusercontent.com/55786352/75422365-faf73100-596e-11ea-8f9c-e8ab75937f8e.png)

- Tuy nhiên đây là Image từ remote, và mình đã thử build 1 image ở dưới local nôm là nó sẽ cần dùng tới image ubuntu và mình thử build nginx trong cái image đó xem thế nào, file Dockerfile của mình như sau 
```sh
FROM ubuntu:16.04

MAINTAINER HieuDT<duong.trung.hieu@sun-asterisk.com>

RUN apt-get update
RUN apt-get install -y nginx
WORKDIR /src
COPY start.sh ./
RUN chmod a+x ./*
CMD ./start.sh
EXPOSE 80
```
```sh
# entrypoint start.sh
service nginx start
```
- Không hề có gì khó hiểu đúng không, tiến hành build 
```sh
docker build -t ubuntu-nginx .
```
- Ok xong chuẩn bị image rồi giờ ta chạy thử image này thành container xem có gì khác không nhé, chạy các lệnh lần lượt theo thứ tự sau

```sh
docker run -p 80:80 ubuntu-nginx
```
```sh
docker ps
```
```sh
Mở trình duyệt truy cập : localhost
```
- Các bạn có thấy giống mình không, mình thắc mắc ở đây là kiểu tại sao không có container nào được RUNNING,tại sao nó chạy hết các script ở Dockerfile rồi entrypoint nó lại trả về exit , bởi mình nghĩ Docker có run , start , stop container thì khi mình chạy 1 cái lệnh run container ở trên nó phải keep lại container của mình giống như là ví dụ nginx trước chứ nhỉ , mình đã thử options `-d` là chạy background nhưng cũng không ăn thua nốt. Ở trên mạng mình thấy các hướng dân chạy như sau
```sh
docker run -p 80:80 ubuntu-nginx -it /bin/bash
```
- Lệnh trên nôm na kiểu chúng ta sẽ bật bash ở trên container và access thẳng vào container đó luôn, và dường như có thể bash shell này đã keep được cái container đó, tuy nhiên giờ chả hặn mình `Ctrl+C` exit ra một cái là container đứt luôn , khá là khó chịu. Với options `-d` thì nó có vấn đề sau
```sh
However, there is a problem with -d option. Your container immediately stops unless the commands are not running on foreground.
```
- Mình mới bắt đầu thử tìm kiếm với cụm từ `HOW TO KEEP DOCKER CONTAINERS RUNNING` , và mình nhận được câu trả lời đó là sử dụng 
```sh
# Add cmd on dockerfile or entrypoint file
CMD tail -f /dev/null
and run cmd
docker run -p 80:80 ubuntu-nginx
```
- Ok, một solution không cần tới `-it /bin/bash` để keep, nhưng thực ra nó cũng chả khác gì nhau cả , vì vốn dĩ tail -f cũng là 1 cái lệnh dạng check file realtime, nó cũng keep mình lại và khiến cho container không exit.
Lúc này mình mới thử chạy docker ps để xem thằng image nginx nó làm thế nào
```sh
docker ps
```
![image](https://user-images.githubusercontent.com/55786352/75423094-9c32b700-5970-11ea-9906-707b80fd8ec5.png)

- Các bạn để ý ở phần COMMAND không, đó chính là cái lệnh cuối mà mình sẽ sử dụng để keep service nào đó trong container nào đó, điều đó khiến cho khi chúng ta run container đó lên nó không bị exit :) 

## Cache Layer
- Chúng ta được biết là từ 1 Dockerfile sẽ gói lại thành 1 image và từ 1 image đó khi running thành instance thì instance đó sẽ được coi là Container, vậy ví dụ mình chỉnh sửa file Dockerfile nhiều lần, có nghĩa là mình sẽ phải build lại image nhiều lần và mỗi lần build lại mất kha khá thời gian phết nhỉ, tuy nhiên chúng ta nắm được nguyên tắc đó là ` Mỗi một lệnh trong Dockerfile nó đều commit thành 1 image, sau đó image đó sẽ là base image cho các lệnh tiếp theo`
- Điều đó có nghĩa là Khi ta build image lần đầu với 3 lệnh a b c , thì nó thực thi lệnh a b c,  khi ta thêm 1 lệnh d vào và ta build a b c d thì nó sẽ chạy image của a b c và thực thi lệnh d thôi, dễ hiểu phải không ta có thể coi nó là 1 Cache Layer, và các bạn lưu ý nhé là nó sẽ snapshot cái thứ tự các câu lệnh dockerfile để nó commit.
- Như ở ví dụ a b c d trên ý, cái image nó commit trước đó là a b c , ta chỉ được thêm d vào cuối tức là a b c thứ tự giữ nguyên, nếu ta thêm d vào giữa làm cho a b c không đúng thứ tự nữa thì nó sẽ coi đó là 1 dãy câu lệnh mới và thực thi lại từ đầu.
- Tôi có ví dụ minh họa sau

![image](https://user-images.githubusercontent.com/55786352/75424595-8e326580-5973-11ea-8088-a2048760cb32.png)

- Ở trên tôi có các step 1,2,3,4 đã được build từ trước, tôi thêm một step 5 vào lúc build các bạn có thể thấy nó đã cache lại các step trước, Khi tôi thêm step 5 vào giữa 3 vs 4 thì lại có kết quả như này 
![image](https://user-images.githubusercontent.com/55786352/75427098-76111500-5978-11ea-8cb8-d3438f6c4dd3.png)
- Step 3 và các step 1 2 nó phát hiện không có sự thay đổi nên vẫn dùng cache bình thường, còn với step 4 (cũ) thì step trước đó đã không còn là step 3 nữa mà là step 5, chính vì thế tôi chỉ thêm 1 step 5 vào giữa thôi thì vô tình nó đã phải chạy lại step 4 (cũ)

## Different ENTRYPOINT CMD and RUN
- Đầu tiên nhé mình mô tả sơ qua đây đều là câu lệnh thực hiện command nào đó , đối với những người mới tiếp xúc docker chưa hiểu rõ kiến trúc của nó thì rất bị nhầm lẫn, kiểu như tại sao tôi lại phải chạy command kia bằng cú pháp CMD sao không chạy bằng RUN
- Ok mình nói ngắn gọn sơ qua : 
 - Đầu tiên là RUN : Như  chúng ta được biết các câu lệnh trong Dockerfile đều sẽ để build ra 1 IMAGE, còn IMAGE khác Container thì IMAGE nó chỉ là 1 cái kho lưu trữ chứ nó chưa chạy, còn khi ta chạy 1 Image thì lúc đó nó gọi là Container, giống như CLASS và OBJECT. OBJECT (Container ) là 1 instance của CLASS ( Image ), Thì cái RUN nó sẽ chạy command trong lúc build Image, thường RUN sẽ được cài đặt khi mình cài các thư viện cơ sở của hệ thống.
- Còn CMD là sẽ chạy khi mà chúng ta run cái image đó, có nghĩa là khi image được running thành container thì nó sẽ chạy CMD. Giống như kiểu ta cài Nginx , mỗi một lần sử dụng thì ta chỉ cần `service nginx start` để bật service lên thôi đúng không, điều đó có nghĩa nginx là 1 service cơ sở, nó sẽ cần được cài đặt trong lúc build Image, và mỗi lần chúng ta run image thì chúng ta không cần cài lại nữa, chỉ cần start service nginx thôi
- Tiếp theo là sự khác biệt về CMD và ENTRYPOINT nhé cả 2 cũng đều thực hiện các command đúng không, như bình thường chúng ta chỉ sử dụng nó để chạy 1 LOẠT CÁC COMMAND ở trong 1 file .sh chả hạn, nhưng liệu đã bao giờ chúng ta tự hỏi chúng khác nhau như thế nào chưa ?
- Tôi có 1 file Dockerfile như sau 
```sh
FROM ubuntu:16.04

MAINTAINER HieuDT<duong.trung.hieu@sun-asterisk.com>

RUN apt-get update
RUN echo "HelloWolrd"
RUN apt-get install -y nginx


WORKDIR /src

COPY start.sh ./

RUN chmod a+x ./*

CMD echo "Hello world"

EXPOSE 80
```
- Và khi tôi chạy image với dockerfile trên với lệnh 
```sh
docker run -it ubuntu-nginx:3
#Kết quả là màn hình hiện ra : 
Hello world
```
- Còn khi tôi chạy image với lệnh
```sh
docker run -it ubuntu-nginx:3 bash
# kết quả là màn hình hiện ra : 
root@6b168013e114:/src# 
```
- Nà ní ?? Điều đó có nghĩa là các params trên dòng lệnh đã ghi đè lên các params của CMD và lệnh `echo` đã bị bỏ qua. Và chúng ta thử ví dụ trên với ENTRYPOINT nhé, ta sẽ có kết quả là ngay cả khi có params trên dòng lệnh, ENTRYPOINT vẫn luôn chạy đúng params của nó mà ta đã cài đặt 