### Cài đặt

Thêm gem vào trong Gemfile

```
gem 'kaminari'
```

Chạy ``` bundle install```


### Sử dụng


## Thiết lập các giá trị chung

Bạn có thể thiết lập lại các giá trị mặc định bằng cách ghi đè sử dụng phương thức ``` Kaminari.configure```

``` 
default_per_page      # mặc định là 25
max_per_page          # mặc định là nil
max_pages             # mặc định là nil
window                # mặc định là 4
outer_window          # mặc định là 0
left                  # mặc định là 0
right                 # mặc định là 0
page_method_name      # mặc định là :page
param_name            # mặc định là :page
params_on_first_page  # mặc định là false
``` 

Có 1 cách tiện dụng để chỉnh sửa các giá trị mặc định trong thư mục config/initializers . Chạy câu lệnh khởi tạo dưới đây, sau đó sửa file khởi tạo

``` % rails g kaminari:config ```

## Thiết lập giá trị mặc định per_page cho mỗi model

Bạn có thể xác định giá trị mặc định ``` per_page ``` cho mỗi model sử dụng khai báo DSL dưới đây

```
class User < ActiveRecord::Base
  paginates_per 50
end
```

