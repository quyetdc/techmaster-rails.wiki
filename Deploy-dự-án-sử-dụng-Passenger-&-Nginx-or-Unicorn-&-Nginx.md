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
rvmsudo passenger stop -p 80
```

Để xem log dự án, tại thư mục dự án:

```
tail -f -n 200 log/production.log
```

DONE.

Good luck!

==================




Some commands which I used to deployed to Digital Ocean new Ubuntu 14.04

```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

sudo apt-get install curl

\curl -sSL https://get.rvm.io | bash -s stable

source /usr/local/rvm/scripts/rvm

rvm requirements

rvm install 2.3

gem install bundler


# Install git and ssh key
apt-get install git

ssh-keygen -t rsa -b 4096 -C "quyetdc@digitalocean.com"

cat ~/.ssh/id_rsa.pub

git clone git@github.com:quyetdc/blabala...


# Install PG

apt-get install libpq-dev

apt-get install nodejs

touch /etc/apt/sources.list.d/pgdg.list
  # add this line
  deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main

wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc |   sudo apt-key add -

sudo apt-get update

apt-get install postgresql-9.4

rails db:create db:migrate RAILS_ENV=production

sudo -u postgres psql
  # update password for postgres user
  ALTER USER "user_name" WITH PASSWORD 'new_password';
```

# Working in LAN
see my gist

# Install Mysql
sudo apt-get install mysql-server mysql-client libmysqlclient-dev
gem install mysql2


# Install Passenger

We can comment passenger gem and use passenger standalone
```
https://www.phusionpassenger.com/library/install/nginx/install/oss/trusty/
```

```
# Install our PGP key and add HTTPS support for APT
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
sudo apt-get install -y apt-transport-https ca-certificates

# Add our APT repository
sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger trusty main > /etc/apt/sources.list.d/passenger.list'
sudo apt-get update

# Install Passenger + Nginx
sudo apt-get install -y nginx-extras passenger
```

# Configure nginx

```
nano /etc/nginx/nginx.conf
```
-> change name of user, decrease worker process, uncomment phusion passenger block

```
nano /etc/nginx/sites-enabled/default
```
Add this content

```
map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

server {
        listen 80; # this should be 80, always
        passenger_enabled on;
        # server_name www.foo.com;
        server_name 128.199.244.68 # this should be domain or adreess

        # Tells Nginx to serve static assets from this directory.
        root ~/cooking-oil/public;

        location / {
            # Tells Nginx to forward all requests for www.foo.com
            # to the Passenger Standalone instance listening on port 4000.
            proxy_pass http://127.0.0.1:8080; # this should be port of passenger

            # These are "magic" Nginx configuration options that
            # should be present in order to make the reverse proxying
            # work properly. Also contains some options that make WebSockets
            # work properly with Passenger Standalone. Please learn more at
            # http://nginx.org/en/docs/http/ngx_http_proxy_module.html
            proxy_http_version 1.1;
            proxy_set_header Host $http_host;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_buffering off;
        }
    }


```

# Start passenger

```
passenger start -d -e production -p 8080
```

# Add namecheap

# namecheap
* A record --- * ---- IP adress

# add domain on digital ocean for the droplet
 
  


```


=====

For Unicorn & Nginx

https://github.com/quyetdc/unicorn-nginx-sample

----

sudo kill $(cat /opt/nginx/logs/nginx.pid)
/opt/nginx/sbin/nginx

# Using Free SSL with LetsEncrypt
**require: Ứng dụng đã chạy thành công trên Nginx + Passenger ở cổng 80 (nginx-extra, k phải là dùng gem passenger).**

1. Get SSL cho domain.
* Clone the LetsEncrypt repo
`sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt`
* Generate a certificate
`cd /opt/letsencrypt`
`./letsencrypt-auto certonly -a webroot --webroot-path=<đường dẫn đến app/public> -d domain.của.bạn`
_Nó sẽ hỏi mấy cái về email, và yêu cầu đồng ý điều khoản,..._

2. Chỉnh sửa cấu hình nginx.

```
server {
        listen 443 ssl;
        listen [::]:443 ssl ipv6only=on;
        passenger_enabled on;

        server_name  domain.cua.ban;
        location / {
                 proxy_set_header X-Forwarded-Proto $scheme;
                 proxy_pass http://127.0.0.1:CONG_CHAY_RAILS_APP;
                 proxy_http_version 1.1;
                 proxy_set_header Upgrade $http_upgrade;
                 proxy_set_header Connection $connection_upgrade;
                 proxy_set_header Host $http_host;
                 proxy_buffering off;
        }
        ssl_certificate /etc/letsencrypt/live/domain.cua.ban/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/domain.cua.ban/privkey.pem;
    }
```

_Tiến hành reload config và chạy lại server_:
`sudo nginx -t && sudo nginx -s reload`
`sudo service nginx restart`
Vô https://domain.cua.ban thành công tức là đã được rùi. Tiếp theo ta cấu hình cho app chỉ chạy ở https:// thôi

Sửa file nginx/sites-enabled/default
`sudo vi /etc/nginx/sites-enabled/default`
Sửa đoạn config cho port 80 thành:

```
server {
        listen 80;
        listen [::]:80;

        server_name domain.cua.ban
        return 301 https://domain.cua.ban$request_uri;
}
```
`sudo nginx -t && sudo nginx -s reload`
3. Config rails app to only accept SSL:
`sudo vi duong_dan_den_app/config/environments/production.rb`
thêm dòng:
`config.force_ssl = true`

4. Restart passenger và nginx. Mọi thứ đã xong :D
5. Tự gia hạn SSl.
Với SSl này, sẽ tự hết hạn sau 3 tháng, vì vậy chúng ta nên renew 2 tháng 1 lần. rất may là có thể tạo job cho nó tự chạy :D
---to be continue--