## Khái niệm
EAV (Entity - Attribute - Value) là một mô hình dữ liệu, làm việc với các thực thể (Entity) có số lượng thuộc tính (Attribute) có thể mở rộng. Trong toán học, mô hình này gọi là Ma trận thưa thớt (sparse Matrix)

## Các vấn đề 
Khi chúng ta xây dựng các ứng dụng thương mại điện tử  đặc biệt là các ứng dụng kích cỡ tầm trung và lớn thì khâu thiết kế dữ liệu vô cùng quan trọng, tại sao mình lại nói nó quan trọng là bởi vì thiết kế dữ liệu hệ thống nó là xương sống xuyên suốt quãng đường phát triển sản phẩm, hãy để ý mà xem nếu ta thiết kế dữ liệu hệ thống không được tốt thì chúng ta sẽ bị dư thừa những dòng code, những logic xử lý loằng ngoằng phức tạp ảnh hưởng cực kỳ lớn tới performance của dự án. Bản thân tôi khi trải qua 1 vài dự án tôi rút ra kinh nghiệm rằng, code đẹp chuẩn logic mượt mà 1 phần rất lớn dựa vào cái database của hệ thống đó.
Quay trở lại một chút về các ứng dụng thương mại điện tử, theo tôi phần quản lý danh mục sản phẩm là một trong các thành phần quan trọng nhất sau đó là quản lý đơn hàng và quản lý giao vận

Đến đây chúng ta suy nghĩ một chút nhé, việc quản lý Model Sản phẩm trong hệ thống, thì lúc thiết kế dữ liệu ta chỉ cần 1 thực thể Product và trong đó chứa các thuộc tính về product là xong đơn giản nhỉ ?
Tuy nhiên chúng ta cần lưu ý các vấn đề sau :
- Product model trường hợp có nhiều loại sản phẩm khác nhau
- Các loại sản phẩm không đồng nhất về attribute
- Mỗi attribute đều có sự khác nhau về tính chất dữ liệu ( độ dài , kiểu ký tự, các yêu cầu nghiệp vụ ) 

Từ đó có thể thấy product model là một model không có cấu trúc cố định (Schemaless structure)
Tới đây có thể một số bạn còn hoang mang về vấn đề trên, chúng ta đi vào ví dụ cụ thể nhé

### Thiết kế hệ thống lưu trữ sản phẩm Level 1
Ta có bài toán thiết kế ra database của sản phẩm và danh mục, thông thường cách thiết kế đơn giản nhất sẽ như sau

![image](https://user-images.githubusercontent.com/55786352/73638550-3585ea80-469d-11ea-82d6-f7603741c4cf.png)

- Catalog: danh mục sản phẩm, một danh mục chứa nhiều sản phẩm
- Product: sản phẩm, chứa toàn bộ các thuộc tính sản phẩm

Ok theo dõi đoạn chat vui sau giữa dev với khách hàng nhé
- KH : Bên phía chúng tôi muốn nhập màu sắc, kích cỡ vào sản phẩm thì phải làm sao 
- Dev: Thì cứ nhập hết vào phần "Content" , sản phẩm có gì đặc trưng cứ cho hết vào đấy
- KH : OK, nhưng phải có khung tìm kiếm, filter theo màu sắc, kích thước đấy nhé
- Dev: Thôi xong, vậy mọi người đợi em 3 ngày để phát triển thêm chức nang nhé

Về cơ bản giải quyết vấn đề này chúng ta chỉ cần thêm 2 field `color` và `size` vào là được
Và áp dụng với truy vấn `SELECT * from product where color="red" and size="S"`
Vấn đề tưởng chừng như đã xong tuy nhiên trong tương lai ta có thể bắt gặp tiếp với trường hợp sau đây
- KH : Chúng tôi muốn thêm vài thuộc tính khác như hãng thời trang, chất liệu, tại sao hệ thống của tôi không tự add được nhỉ mỗi lần như này lại phải nhờ hỗ trợ hoài mệt quá 
- Dev : ...
- KH : Mà công ty chúng tôi năm nay bán thêm sản phẩm các loại bánh , anh bỏ dùm mấy thuộc tính như kích thước với màu sắc giúp chúng tôi

Chúng ta thấy đó, với cách thiết kế này, không thể nào thiết kế được một hệ thống quản lý sản phẩm bán hàng linh động, không thể nào tái sử dụng cho nhiều dự án khác nhau


## Giải pháp với EAV
Khi áp dụng EAV model giải quyết vấn đề trên cơ bản ngoài thực thể product ra chúng ta sẽ có 3 tables sau trong CSDL
- attribute : Chứa tên của thuộc tính , ví dụ : size, color...
- attribute_value : Chứa giá trị của tất cả thuộc tính , mối quan hệ giữa bảng attribute và attribute_value là 1-n
- product_attribute: chứa mối quan hệ giữa product và attribute_value n-n

3 Bảng trên đều giúp quản trị viên thêm sửa xóa thuộc tính và gán vào những product tương ứng mà không cần sửa lại cấu trúc database
Ví dụ muốn thêm thuộc tính "Chất liệu"

1. Thêm 1 dòng vào bảng attribute
`INSERT INTO attribute (attribute_id, name) VALUES (3, 'Chất Liệu')`
2. Thêm các giá trị của "Chất liệu" vào bảng attribute_value
`INSERT INTO attribute_value (attribute_value_id, attribute_id, value) VALUES (6,3, 'Cotton') , (7,3, 'Thun'), (8,3, 'Lụa')`
3. Gán sản phẩm vào giá trị thuộc tính chất liệu
`INSERT INTO product_attribute (product_id, attribute_value_id ) VALUES (100,6) , (100,7) , (101,8)`

- product id 100 có chất liệu là Cotton và Thun
- product id 101 có chất liệu là Cotton và Lụa.
Đây là mô hình sau khi thiết kế 

![image](https://user-images.githubusercontent.com/55786352/73641147-25243e80-46a2-11ea-8331-d6c2de2389bf.png)
