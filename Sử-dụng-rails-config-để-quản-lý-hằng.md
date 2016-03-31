Đôi khi, trong quá trình làm, các bạn có những thông tin không thể public, hay push lên remote repository, ví dụ như thông tin tài khoản email admin để gửi email, thông tin tài khoản paypal, thông tin các secret key của server, của facebook app ...

Để giải quyết được vấn đề này mình có đưa ra solution là sử dụng [gem 'config'](https://github.com/railsconfig/config)

Các bạn add thêm ``` gem 'config' ``` vào ``` Gemfile ``` và chạy ``` bundle install ```

Setup rails config gem

```
rails g config:install
```

Câu lệnh trên sẽ generate cho các bạn file config theo môi trường, file config chung, và file config dành riêng cho local của bạn.

Bạn có thể thêm các ```key:value``` vào file config local của mình

```
# config/settings.local.yml

omniauth:
  facebook:
    app_id: your_facebook_app_id
    app_secret: your_facebook_app_secret
```

Và sử dụng 

```
  # prj-vi-online/app/config/initializers/devise.rb
  config.omniauth :facebook, Settings.omniauth.facebook.app_id, Settings.omniauth.facebook.app_secret
```



