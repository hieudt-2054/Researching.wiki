### Giới thiệu
- Cuối tháng 11 năm 2019 vừa rồi, PHP cũng chính thức realease phiên bản 7.4 , mang lại 1 vài tính năng mới mẻ hơn,thời điểm hiện tại phiên bản ổn định của 7.4 là 7.4.2 cũng được realease mới đây ngày 21/01/2020.

### Array Spread Operator
- PHP đã hổ trợ [Argument Unpacking](https://wiki.php.net/rfc/argument_unpacking) (AKA spread operator) từ phiên bản PHP 5.6, và PHP đã thông qua RFC này để mang tính năng này áp dụng với mảng(array) ở phiên bản PHP 7.4 với 43/44 phiếu tán thành. Cả mảng và các object implement interface [Traversable](https://www.php.net/manual/en/class.traversable.php) có thể sử dụng được tính năng mới này.
- Cách sử dụng 
```php
$parts = ['apple', 'pear'];
$fruits = ['banana', 'orange', ...$parts, 'watermelon'];
var_dump($fruits)
```
- Nếu chúng ta chạy đoạn code này ở phiên bản 7.3 thì sẽ nhận được dòng lỗi sau 
![image](https://user-images.githubusercontent.com/55786352/74316299-e2521d00-4dab-11ea-95d2-972056298bed.png)
- Thay vào đó ở phiên bản 7.4 sẽ trả về kết quả là 1 mảng
![image](https://user-images.githubusercontent.com/55786352/74316433-1a596000-4dac-11ea-9be3-62171ccf9b42.png)
- Có thể sử dụng nhiều lần Spread Operator trong cùng một array, không giống như argument unpacking, toán tử ... có thể sử dụng ở bất cứ vị trí nào trong array, có thể thêm các phần tử bình thường vào trước và sau Spread Operator trong array.
- Một số ví dụ về cách sử dụng
```php
$arr1 = [1, 2, 3];
$arr2 = [...$arr1]; //[1, 2, 3]
$arr3 = [0, ...$arr1]; //[0, 1, 2, 3]
$arr4 = array(...$arr1, ...$arr2, 111); //[1, 2, 3, 1, 2, 3, 111]
$arr5 = [...$arr1, ...$arr1]; //[1, 2, 3, 1, 2, 3]
 
function getArr() {
  return ['a', 'b'];
}

$arr6 = [...getArr(), 'c']; //['a', 'b', 'c']
 
$arr7 = [...new ArrayIterator(['a', 'b', 'c'])]; //['a', 'b', 'c']
 
function arrGen() {
	for($i = 11; $i < 15; $i++) {
		yield $i;
	}
}

$arr8 = [...arrGen()]; //[11, 12, 13, 14]
```
- **LƯU Ý** là array spread operator không áp dụng đối với các phần tử String key
- Và Spread Operator cũng không sử dụng được trong trường hợp ta dùng array tham chiếu
```php
$arr1 = [1,2,3];
$arr2 = [4, ...&$arr1];
var_dump($arr2);
```

### Arrow Functions 2.0 (Short Closures)
- Trong PHP, các [Anonymous Functions](https://www.php.net/manual/en/functions.anonymous.php) được coi là khá dài dòng và khó thực hiện và duy trì. 1 Vài dev PHP đã đề xuất giới thiệu cú pháp ngắn hơn và rõ ràng hơn của Arrow functions ( giống như Javascript ), cho phép chúng ta dọn sạch được code trông ngắn gọn hơn rất nhiều
- Xét qua ví dụ sau

```php
function cube($n){
	return ($n * $n * $n);
}
$a = [1, 2, 3, 4, 5];
$b = array_map('cube', $a);
print_r($b);
```
- Sau khi sử dụng Arrow Functions
```php
$a = [1, 2, 3, 4, 5];
$b = array_map(fn($n) => $n * $n * $n, $a);
print_r($b);
```

- Các closures có thể kế thừa được các biến nhờ sử dụng từ khóa `use` ví dụ
```php
$factor = 10;
$calc = function($num) use($factor){
	return $num * $factor;
};
```
- Nhưng với PHP 7.4 đã bỏ qua điều này vì nó đã ngầm định hiểu được các giá trị phạm vi global và được ngắn gọn thành
```php
$factor = 10;
$calc = fn($num) => $num * $factor;
```

### Null Coalescing Assignment Operator
- Toán tử  coalesce (??) được thêm vào từ PHP 7, nó giúp chúng ta trả về giá trị của toán hạng thứ nhất nếu nó tồn tại và không NULL , nếu không nó sẽ trả về toán hạng thứ 2 ví dụ
```php
$username = $_GET['user'] ?? 'defaultName';
```
- Tuy nhiên sẽ ra sao nếu chúng ta gặp một dòng code dài như này
```php
$this->request->data['comments']['user_id'] = $this->request->data['comments']['user_id'] ?? 'value';
```
- Về lâu dài đoạn code trên có thể khó maintaince nên ở PHP 7.4 đã rút ngắn lại như sau
```php
$this->request->data['comments']['user_id'] ??= 'value';
```

### Typed Properties 2.0
- Ở phiên bản PHP 7.4, chúng ta cũng có thể type-hinted các properties của Class, giúp PHP chặt chẽ hơn
```php
class Example
{
    // Toàn bộ các kiểu đều được hỗ trợ, ngoại trừ "void" và"callable"
    public int $scalarType;
    protected ClassName $classType;
    private ?ClassName $nullableClassType;
    
    // Kiểu cũng hợp lệ trên các thuộc tính tĩnh
    public static iterable $staticProp;
    
    // Kiểu cũng có thể được sử dụng với ký hiệu/từ khóa "var"
    var bool $flag;
    
    // Typed properties có thể có các giá trị mặc định
    public string $str = "foo";
    public ?string $nullableStr = null;
    
    // Kiểu áp dụng cho tất cả các thuộc tính trong một lần khai báo
    public float $x, $y;
    
    // tương đương với:
    public float $x;
    public float $y;
}
```
- RFC Cũng giải thích tại sao `void` với `callable` không được hỗ trợ
  - The void type is not supported, because it is not useful and has unclear semantics.
  - The callable type is not supported, because its behavior is context dependent.
- Vì vậy chúng ta có thể sử dụng các loại `bool`, `int`, `float`, `string`, `array`, `object`, `iterable`, `self`, `parent`, và các class hoặc interface và [nullable types (?type)](https://kinsta.com/blog/php-7-1-0/#nullable-types)

### PreLoading
- Đây là một bổ sung tuyệt vời cho PHP bởi vì nó sẽ mang lại hiệu suất đáng kể.
- Đây là quá trình tải các thư viện và framework vào [OPCache](https://www.php.net/manual/en/book.opcache.php) khi khởi tạo modules ( Đọc thêm về [Vòng đời PHP](http://www.phpinternalsbook.com/php7/extensions_design/php_lifecycle.html) )
![image](https://user-images.githubusercontent.com/55786352/74319908-4bd52a00-4db2-11ea-87c7-7cfc6d6ccc36.png)
- Chúng ta có thể xem cấu hình này ở `php.ini` > `opcache.preload` . Lệnh này chỉ định 1 tập lệnh PHP sẽ được biên dịch và thực thi khi khởi động máy chủ
- Tuy nhiên việc này có một nhược điểm đó là nó sẽ được lưu vào opcache mãi mãi , khi có sự thay đổi các tệp nguồn chúng ta cần khởi động lại máy chủ.

### Deprecate left-associative ternary operator

```php
// cách viết này sẽ không được khuyến khích sử dụng nữa và sẽ báo lỗi ở PHP 8
1 ? 2 : 3 ? 4 : 5;   

// thế này thì OK
(1 ? 2 : 3) ? 4 : 5;
```
