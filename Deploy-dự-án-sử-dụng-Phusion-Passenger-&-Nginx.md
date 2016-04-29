Mặc dù WEBrick có thể làm việc tốt trong môi trường development, nhưng chung ta sẽ không sử dụng ở môi trường Production. Thay vào đó, chúng ta muốn sử dụng một web server khác dễ dàng scale hơn và sẵn sàng cho production. Có nhiều lựa chọn, là Unicorn, Puma, Passenger. Nhưng trong bài viết này, mình sẽ sử dụng Passenger

_**Note:**_ Mặc định bạn đã cài Ruby & Rails bằng RVM, nếu chưa, hãy xem lại bài hướng dẫn cài đặt Ruby on Rails của mình

Hoặc

```
# Cài đặt Ruby sử dụng rvm
sudo apt-get update

curl -L get.rvm.io | bash -s stable

# Sau khi install xong, load rvm
source ~/.rvm/scripts/rvm

# Check rvm requirements và thực hiện theo những gì họ yêu cầu
rvm requirements

# ví dụ
rvmsudo /usr/bin/apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion

# install ruby
rvm install 2.2.3

# install ruby gem
rvm rubygems current

# Install rails
gem install rails
```

Sau đó,

* Cài đặt Gem Passenger

```
gem passenger
```

Và chạy bundle

``` 
bundle install
```

* Cài đặt nginx và làm theo hướng dẫn khi cài đặt

```
rvmsudo passenger-install-nginx-module
```

* Connect Nginx & Rails Project
```
# config nginx file system
sudo nano /opt/nginx/conf/nginx.conf

# add đoạn code dưới vào nginx.conf
server { 
listen 80; 
server_name server_name_cua_ban; 
passenger_enabled on; 
root dia_chi_app_cua_ban/public; 
}

```

Chúng ta có thể thay server_name => localhost và dùng lệnh ```pwd``` để lấy địa chỉ của dự án, và thay vào ``` root dia_chi_app_cua_ban/public; ```

* Start nginx
```
sudo service nginx start 

```

Bây giờ bạn có thể khởi động dự án như bình thường với lệnh

```
rvmsudo passenger start
```

Nhưng đó sẽ là môi trường delopment, cổng 3000

Để khởi động ở môi trường production, đầu tiên các bạn cần:

config secret keys cho môi trường production

```
# chạy lệnh

rake secret

# và copy mã secret key đó vào /config/secrets.yml
# ví dụ

production:
  secret_key_base: 62f036792a19650e08dd8ffb09b903779f033d447176dc243d7b3a20f08644dc74226c210d5e7fa2708e11637e910cf63dbce40e3d7c9efcacd9efc2fbd53534

```

compile ``` assets ``` cho dự án của production

```
rake assets:precompile RAILS_ENV=production
```

migrate DB của dự án môi trường production

```
rake db:migrate RAILS_ENV=production
```

Sau đó, các bạn dùng lệnh

```
rvmsudo passenger start -p80 -d -e production
```

Các bạn có thể view dự án tại: ```http://0.0.0.0/```

Để stop dự án, các bạn dùng lệnh

```
rvmsudo passenger stop
```

Để xem log dự án, tại thư mục dự án:

```
tail -f -n 200 log/production.log
```

DONE.

Good luck!