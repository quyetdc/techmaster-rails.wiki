## Cài đặt

Thêm gem vào trong Gemfile

```
gem 'kaminari'
```

Chạy ``` bundle install```


## Sử dụng


### Thiết lập các giá trị chung

Có 1 cách tiện dụng để chỉnh sửa các giá trị mặc định trong thư mục config/initializers . Chạy câu lệnh khởi tạo dưới đây, sau đó sửa file kaminari_config.rb

``` % rails g kaminari:config ```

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

### Thiết lập giá trị mặc định per_page cho mỗi model

Bạn có thể xác định giá trị mặc định ``` per_page ``` cho mỗi model sử dụng khai báo DSL dưới đây

```
class User < ActiveRecord::Base
  paginates_per 50
end
```

### Controllers 

Tham số trang ở trong ```params[:page]```

Thông thường, code controller của bạn sẽ như dưới đây

``` @users = User.order(:name).page params[:page] ```

### Views

```
<div class="container">
    <div class="users row">
        <%= paginate(@users) %>
        <% @users.each do |user| %>
        <div class="panel panel-default">
            <%= link_to user_path(user) do %>
            <div class="panel-body">
                <%= image_tag(user.avatar.url(:medium)) %>
                <p><%= user.full_name %></p>
            </div>
            <% end %>
        </div>
        <% end %>
        <%= paginate(@users) %>
    </div>
</div>
```

### Một số helpers

```paginate``` helper


### Tuỳ biến Pagination helper

Kaminari giới thiệu 1 cách tiện dụng để khởi tạo template

* Để sửa chữa các dấu trang của bạn

Đầu tiên khởi tạo : ```% rails g kaminari:views default```

sau đó sửa chữa các partials ở trong thư mục ứng dụng của bạn ```app/views/kaminari/```

* Cái đặt themes 

```% rails g kaminari:views THEME```




