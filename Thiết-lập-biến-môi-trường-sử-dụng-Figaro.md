Có những giá trị settings mà chúng ta muốn hide không hiển thị trong source code mà thiết lập ở biến môi trường. Khi đó chúng ta sẽ sử dụng ``` gem 'figaro' ```. Đó là cách đơn giản mà hiệu quả nhất.

Sau khi add gem [figaro](https://github.com/laserlemon/figaro), chúng ta chạy lệnh

```
bundle exec figaro install
```

Câu lệnh sẽ tạo ra file ``` config/application.yml ``` và đồng thời add file này vào file ```.gitignore ``` để không commit file này lên remote source.

Chúng ta sẽ thêm các cặp ``` biến - giá trị``` như các cặp ``` key: value ``` vào file ``` config/application.yml ``` và gọi giá trị của biến đó qua syntax ``` ENV["your_key"] ```

ví dụ

```
# settings/application.yml
omniauth_facebook_app_id: ****
omniauth_facebook_app_secret: ****

# config/initializers/devise.rb
Devise.setup do |config|
  # ...
  config.omniauth :facebook, ENV["omniauth_facebook_app_id"], ENV["omniauth_facebook_app_secret"]
end
```

_Chú ý:_ là figaro chỉ support 1 level của key-value, nested keys - value trong trong các file yml khác sẽ chưa sử dụng được (April, 2016)

**Thiết lập biến môi trường trên Heroku**

```
figaro heroku:set -e production

# or for more information, you can use
figaro heroku:set
```