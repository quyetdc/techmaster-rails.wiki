Để có thể bắt đầu học Rails, các bạn cần có kiến thức cơ bản về Ruby và HTML & CSS

Trong khóa học chúng ta sẽ thực hành Rails trên hệ điều hành Ubuntu ( hoặc các hệ điều hành nhân Linux khác )

###1. Cài đặt Rails trên môi trường local

* [Cài đặt Ruby] (user-content-1-cài-đặt-ruby)
* Cài đặt Rails
```
gem install rails
```

###2. Tạo dự án Rails đầu tiên

* Tạo thư mục chứa các projects rails
```
mkdir rails
cd rails
```

* Khởi tạo dự án
``` 
rails new sample_app
```

Câu lệnh sẽ tự động tạo ra các thư mục / files cần thiết cho 1 dự án Rails như 
```
app/
 app/models
 app/controllers
 app/views
 app/assets

config/
db/
test/
lib/

Gemfile
```

Lúc cuối khi khởi tạo dự án rails, các bạn sẽ thấy Rails chạy lệnh 
```
bundle install
```

đây là lệnh để cài đặt các ``` gem ``` của dự án, trong file ``` Gemfile ```

* Chạy dự án

```
rails server
```

và truy cập vào địa chỉ
``` 
localhost:3000 
```

### 3. Tạo resources

 * Rails cung cấp khá nhiều commands tiện ích cho việc generate như ```scaffold, migration, controller, model...```
 * Để tạo resources, trong bài này chúng ta sẽ dùng lệnh ``` rails generate scaffold ```

 ```
 rails generate scaffold User name:string age:integer
 ```

 * Các bạn sẽ thấy app có nhiều sự thêm mới, thay đổi trong thư mục ``` app ``` và ```db``` và ``` config ```

 * Tiếp theo, chạy lệnh ```rake db:create db:migrate ``` để tạo database và table ```users``` cho dự án. Câu lệnh này sẽ đọc nội dung từ folder ```db/migrate```

 * Nếu bạn đang chạy server, ``` CTRL + C ``` để tắt server và khởi động lại ``` rails s ```

 * Truy cập và sử dụng page ``` localhost:3000/users ```

### 4. ``` Make up ``` dự án với bootstrap

Trong khuôn khổ của lesson này, chúng ta sẽ chỉ làm quen, giới thiệu twitter bootstrap và add vào dự án Rails. Chúng ta sẽ học nhiều hơn về bootstrap vào các buổi sau

* Các bạn add [Gem twitter bootstrap]()

```
gem "twitter-bootstrap-rails"
```

* Generate Bootstrap for the application
```
rails generate bootstrap:install static
```

* Tạo 'áo mới' cho layout

```
rails g bootstrap:layout application
```

Câu lệnh trên sẽ thay thê file ```app/views/application.html.erb``` bằng một file khác có bootstrap template

* Vẽ 'giao diện' mới users

```
rails g bootstrap:themed users
```

Câu lệnh trên sẽ update các files trong folder ``` app/views/users ```

* Restart lại server.

Goodluck!