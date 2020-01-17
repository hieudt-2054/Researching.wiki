## Github Actions là gì
- Github action là 1 chức năng được Github công bố và giới thiệu vào năm 2018 tại hội nghị Universe, chức năng này giúp chúng ta đẩy mạnh quy trình phát triển phần mềm ngay trong repositories của mình ( Tương tự CI/CD , chỉ khác cái là khi ta dùng các service CI/CD khác thì mình sẽ phải ủy quyền cho App của bên họ vào repositories của mình ) .
- Ta có thể viết các tác vụ xung quanh liên quan tới quy trình phát triển phần mềm không chỉ có tích hợp CI/CD không thôi , ví dụ như việc review , assign hay set các label commit, hoặc làm bất kể 1 cái gì đó nếu có event xảy ra ( pull , push , issue , v...v các event xung quanh github khá là đa dạng có thể tham khảo thêm tại đây https://help.github.com/en/actions/automating-your-workflow-with-github-actions/events-that-trigger-workflows )

## Chi Phí
- Đối với các service CI/CD Bên ngoài thì thường là trong 1 khoảng thời gian nào đó mình sẽ được miễn phí khi build, đến giới hạn rồi thì sẽ phải bỏ tiền ra để nâng cấp dịch vụ
- Đối với github action
![](https://i.imgur.com/JsZJjL3.png)
## Thành phần của Action
- Để bắt đầu với github actions ta cần tạo 1 thư mục `.github/workflows` tất cả các file dạng `workflow.yml` sẽ được đặt trong này và được coi là 1 Action
- Workflows được chia thành các bậc (`Workflows` > `Jobs` > `Steps`)
- Tính tới thời điểm hiện tại Github action cũng ra mắt được hơn 1 năm , lượng người chia sẻ các action rất nhiều và đông đảo chúng ta tưởng tượng nó giống như NPM vậy.
- Và trong 1 workflow chúng ta có thể config cho nó build trên nhiều môi trường , hệ điều hành, phiên bản ngôn ngữ lập trình khác nhau. Ví dụ:

![image](https://user-images.githubusercontent.com/55786352/72490633-65826080-384a-11ea-9b4a-6dde8a395a6f.png)

## Quickstart trên repositories
- Ngoài cách tạo folder `.github/workflows` mình nói trên thì còn cách khác đó là ta lên thẳng github để khởi tạo action.
- Từ repository của mình ta chọn Actions
![image](https://user-images.githubusercontent.com/55786352/72489295-35d15980-3846-11ea-9a94-ea070c60ad01.png)
- Tại repository của mình đã có các workflow, nên khi vào mình sẽ thấy dashboard lịch sử các lần chạy workflow, trong trường hợp chúng ta khởi tạo hãy chọn `New workflow`

![image](https://user-images.githubusercontent.com/55786352/72489358-6913e880-3846-11ea-8696-d1e021590c15.png)
- Github sẽ suggest cho mình một số action ví dụ trong việc build hoặc test code hay thậm chí cả deploy

![image](https://user-images.githubusercontent.com/55786352/72489499-d32c8d80-3846-11ea-9b67-71bcfae0c38c.png)
- Ở đây mình sử dụng Laravel nên sẽ install Workflow của Laravel mà github đã suggest, chọn `Set up this workflow` và sau đó nó sẽ tạo ra cho chúng ta 1 commit ( đơn giản là nó tạo .github folder rồi workflow thôi ấy mà ) Nội dung file đó như sau 

![image](https://user-images.githubusercontent.com/55786352/72489765-b5135d00-3847-11ea-93e5-e33fb81acd7f.png)
- Như mình giới thiệu ở trên đây là 1 file workflow, nó có 1 jobs tên là `laravel-tests` , runs-on chính là cái môi trường để build các step dưới. Và cái sự kiện để kích hoat workflow này đấ là push , chúng ta có thể cấu hình nó theo branch , tags , hoặc branches-ignore , issue v...v tham khảo tại [Workflow Syntax](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/workflow-syntax-for-github-actions)
- Các steps bên trong workflow này có :
  * Uses ( Đây là khai báo 1 action được chia sẻ từ người dùng khác kiểu như là 1 package trên NPM ý :v )
  * name : Copy . env ( step này copy .env tương ứng với câu lệnh dòng `run` ở dưới )`
  * tương tự  Install Dependencies, Generate Key, Create Database các step rất quen thuốc đối với các bạn sử dụng Laravel Framework
- Tiếp theo là việc run workflow , như ở trên khi mình push code nó sẽ chạy workflow này bất kể branches nào, ta có thể quan sát việc nó run qua chức năng Action trên repostiroy
![image](https://user-images.githubusercontent.com/55786352/72490200-23a4ea80-3849-11ea-98bf-a6f2f99f3504.png)

- Cá nhân mình thấy tại màn hình logs này của Github Action thì rất là tiện và hay, nó cho ta xem theo thời gian thực và có các thanh cuộn khá hợp lý

![image](https://github.blog/wp-content/uploads/2019/08/streaming.gif)


## Cộng đồng
- Nói về cộng đồng thì github chắc hẳn là lớn rồi , vì thế khi làm việc với github action ta sẽ có 1 kho tài nguyên khổng lồ , giúp cho việc start action dễ dàng hơn bất cứ service CI/CD nào khác tham khảo các action được chia sẻ tại đây https://github.com/marketplace?type=actions

![image](https://user-images.githubusercontent.com/55786352/72490356-a29a2300-3849-11ea-9fb0-adc96512490f.png)

- Như mình có sử dụng 1 action giúp cho việc filter các commit trên github thuận tiện hơn đó là Labeler , nó cho phép gán label tự động khi có thay đổi từ 1 file nào đó, ví dụ trong commit của mình thay đổi file readme.md thì tự động nó sẽ gán label là `Document` (mình tự định nghĩa) Khá là hay ho :D
Link của action [https://github.com/actions/labeler](https://github.com/actions/labeler)
- Cấu trúc folder như sau

![image](https://user-images.githubusercontent.com/55786352/72490805-cc077e80-384a-11ea-9426-2920a2e72954.png)

- Nội dung workflow label.yml :+1: 

![image](https://user-images.githubusercontent.com/55786352/72490857-f2c5b500-384a-11ea-97f4-05d9f4b63077.png)

Vẫn là 1 jobs tên là label, chạy trên môi trường ubuntu, có 1 step được sử dụng tới packge action/labeler@v2 cùng với 1 cấu hình repo-token ( tại vì việc gán label sẽ do 1 app của github nên mình sẽ phải cấp token cho package này sử dụng cái app đó gán cho mình )
và workflow này nó sẽ được chạy khi phát sinh 1 `pull_request`

Và quan trọng nhất việc cấu hình các label mình để tại 1 file `labeler.yml` nội dung 

![image](https://user-images.githubusercontent.com/55786352/72491020-5f40b400-384b-11ea-9d31-c43b7a82b537.png)

Và đây là kết quả khi mình tạo pull request: 
![image](https://user-images.githubusercontent.com/55786352/72491094-94e59d00-384b-11ea-85ed-b3420203516b.png)

![image](https://user-images.githubusercontent.com/55786352/72491135-b6468900-384b-11ea-87d9-28a301a3a54d.png)

Nhìn xanh lè thế kia là biết pull hịn hò rồi =)) Merge thôi
Các tài liệu liên quan tới action có thể truy cập vào đây
https://help.github.com/en/actions/

## Đối với CD
- Đối với việc deploy ở đây mình sử dụng deployer, hiện tại trên github cũng có action này rồi đó là `musps/action-deployer-php` https://github.com/musps/action-deployer-php
- Đầu tiên ta tạo 1 file deploy.yml nội dung như sau
![image](https://user-images.githubusercontent.com/55786352/72600629-9ba50a80-3946-11ea-87a3-ccc87856bbd4.png)

- Workflow này sẽ được chạy khi có sự kiện push ở branch `develop` ta chú ý khi sử dụng action `musps/action-deployer-php` sẽ có 1 tham số `args` là câu lệnh để chạy deploy
- Tham số thứ là env `SSH_PRIVATE_KEY` ta sẽ nhét private vào phần secret của repository 

![image](https://user-images.githubusercontent.com/55786352/72601347-cb084700-3947-11ea-9af6-f5be067c2bce.png)

Và cuối cùng để cho github action chạy thôi :D 
![image](https://user-images.githubusercontent.com/55786352/72601425-f8ed8b80-3947-11ea-95ca-9eaff50f5df7.png)


