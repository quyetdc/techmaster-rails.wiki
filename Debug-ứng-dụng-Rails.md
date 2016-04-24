Để có thể debug ứng dụng Rails, chúng ta sẽ sử dụng Gem [pry-byebug](https://github.com/deivid-rodriguez/pry-byebug)

####1. Cài đặt

```
# Gemfile
gem 'pry-byebug'
```

####2. Đặt debug

Các bạn có thể đặt

1. Ruby part ( controller actions, methods in models )

```
binding.pry
```

Vào controller actions, nơi các bạn muốn debug, nhưng các bạn cần biết là luồng chạy ứng dụng có chạy tới chỗ đặt debug.

Tại điểm debug, các bạn có thể truy xuất các biến tại actions đó, hoặc các helpers của Rails / Ruby, hay truy vấn như trong console bình thường

2.Views 

```
<% binding.pry %>
```

####3. Các lệnh thường dùng

* **step:** Thực thi vào dòng tiếp theo của method

* **next:** Đi tới dòng tiếp theo của method

* **finish:** Thực thi tới khi kết thúc debug

* **continue:** Tiếp tục chương trình tới khi kết thúc phiên Pry đang chạy
