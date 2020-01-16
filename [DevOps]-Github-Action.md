## Github Actions là gì
- Github action là 1 chức năng được Github công bố và giới thiệu vào năm 2018 tại hội nghị Universe, chức năng này giúp chúng ta đẩy mạnh quy trình phát triển phần mềm ngay trong repositories của mình ( Tương tự CI/CD , chỉ khác cái là khi ta dùng các service CI/CD khác thì mình sẽ phải ủy quyền cho App của bên họ vào repositories của mình ) .
- Ta có thể viết các tác vụ xung quanh liên quan tới quy trình phát triển phần mềm không chỉ có tích hợp CI/CD không thôi , ví dụ như việc review , assign hay set các label commit, hoặc làm bất kể 1 cái gì đó nếu có event xảy ra ( pull , push , issue , v...v các event xung quanh github khá là đa dạng có thể tham khảo thêm tại đây https://help.github.com/en/actions/automating-your-workflow-with-github-actions/events-that-trigger-workflows )

## Chi Phí
- Đối với các service CI/CD Bên ngoài thì thường là trong 1 khoảng thời gian nào đó mình sẽ được miễn phí khi build, đến giới hạn rồi thì sẽ phải bỏ tiền ra để nâng cấp dịch vụ
- Đối với github action

## Thành phần của Action
- Để bắt đầu với github actions ta cần tạo 1 thư mục `.github/workflows` tất cả các file dạng `workflow.yml` sẽ được đặt trong này và được coi là 1 Action
- Workflows được chia thành các bậc (`Workflows` > `Jobs` > `Steps`)
