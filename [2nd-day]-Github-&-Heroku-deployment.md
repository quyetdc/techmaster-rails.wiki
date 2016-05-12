Chào các bạn, trong bài này chúng ta sẽ học về Github, tạo một static Rails app đơn giản và cách thức để deploy dự án Rails lên Heroku

## A. Github

#### 1. Github basic

Là công cụ quản lý:

→ Source code

→ Version code

→ Lịch sử của dự án thông qua các commits

→ Cho phép nhiều người có thể cùng làm trên một dự án từ nhiều địa điểm khác nhau

#### 2. Các bạn đăng kí tài khoản Github ( Nếu chưa có )

#### 3. Cài đặt Github trên máy ( Ubuntu hoặc C9.io )

```
sudo apt-get install git
```

Setup git account
```
git config --global user.name "Billy Everyteen"
git config --global user.email "your_email@gmail.com"
```

Generate SSH key
```
https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/
```

Get SSH key

```
cat ~/.ssh/id_rsa.pub
```

Copy ssh key và gán vào github

```
https://github.com/settings/keys
```

#### 4. Workflow cơ bản

```
                           pull updates ( 1 )
                     <------------------------------
Local repository     ------------------------------>   Remote repository
 (2) code & code           (3) commit code and push

```

_**Notes**_  Chúng ta có thể làm việc trên nhiều ```branch``` khác nhau, chứ không cùng một branch như trên hình vẽ trên.

#### 5. Một số lệnh cơ bản

```
#1 Khởi tạo git
git init


#2 Kiểm tra sự thay đổi trong source code: thêm mới, update, xóa ...
git status

#3 Add files để commit

# 3.1 Add từng file riêng rẽ
git add file_name

# 3.2 Add tất cả các files ( không khuyến khích, hoặc bạn nên đọc xem git status có file nào thừa không )
git add . 

#4 Tạo commit và thêm message
git commit -m 'your message for the commit'

#5 Lịch sử các commits của dự án ( log )
git log

#6 Gán địa chỉ remote repository ( trên github, heroku, bitbucket, gitlab ... )
git remote add remote_name remote_address
#ex:
git remote add origin github.com/username/project.git

#7 Update code từ remote
git pull origin master

#8 Push code lên remote repository sau khi commit
git push origin master
```

## B. Heroku

1. Register Heroku account
```
http://signup.heroku.com/devcenter
```

2. Cài đặt Heroku toolbelt
```
http://toolbelt.heroku.com
```

3. Add ssh key lên Heroku

4. Change Gemfile

```
- remove sqlite3
- Add gem 'pg' & gem 'rails_12factor' vào group production
```

5. Commit your code using git ( nếu bạn chưa commit )

6. Link local repository tới Heroku repository theo hướng dẫn của Heroku

7. Push code của bạn lên Heroku

```
- git push heroku master
- heroku run rake db:migrate
- heroku restart
- heroku open
```

Optional - Để tương tác với dự án trên heroku
```
- heroku run rails console ( để chạy Rails console trên Heroku )
- heroku restart 
- heroku logs -t -n 200 ( các tham số là optional, để view logs của app trên heroku)
```

**_Note_** Nếu heroku bị lỗi assets images, bạn có thể sẽ cần sửa file config cho mỗi trường production

```
# config/environments/production.rb
config.assets.compile = true
```

Nếu vẫn chưa được, bạn hãy chạy lệnh assets production, add everything, và push lại lên Heroku

```
rake assets:precompile RAILS_ENV=production
```
