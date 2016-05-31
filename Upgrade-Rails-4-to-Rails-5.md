Rails 5 đang ở giai đoạn beta, những notes trong bài viết này có thể sẽ không đúng hoàn toàn khi Rails 5 chính thức release!

Rails 5 cung cấp 1 số chức năng mới, đáng kể nhất gồm Action Cable (cho phép lập trình socket, sử dụng public - subscribe pattern) và Rails API (Lightweight Rails app dùng cho API, nhẹ và chuẩn API support).

Rails 5 sử dụng Ruby >= 2.2, trong bài này mình sử dụng ruby 2.3.0 


- Config gem file để khi install gem mới không install document của nó

```

#~/.gemrc

install: --no-rdoc --no-ri
update:  --no-rdoc --no-ri
```

- Cài đặt Ruby 2.3.0

```
$ rvm install 2.3.0
```

- Tạo gemset riêng cho rails 5.0 và ruby 2.3.0

```
rvm use ruby-2.3.0@rails5.0 --create

rvm gemset list

rvm gemset use rails5.0 --default
```

- Update Gem Rails từ github 

```
gem 'rails', github: 'rails/rails', branch: '5-0-stable'
```

- Install gem bundler

```
gem install bundler
```

- ```bundle install```

- Update rails 4 -> 5

```
rails rails:update ( take care what need to be replaced )
```

- Trong Rails 5, các câu lệnh ``` rake ``` sẽ được thay bằng ``` rails ```

Và nhiều thứ khác nữa ...