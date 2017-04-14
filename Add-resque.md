
### Resque

Resque (phát âm là "rescue") là một thư viện dựa trên Redis, với mục đích tạo ra các background jobs ( công việc xử lý ngầm), xếp vào hàng (queue) và xử lý sau đó ( First in first out - FIFO )

Resque jobs là những Ruby class, có ``` @queue ``` và ``` perform ``` method:

```
class Archive
  @queue = :file_serve

  def self.perform(repo_id, branch = 'master')
    repo = Repository.find(repo_id)
    repo.create_archive(branch)
  end
end
```

Để sử dụng queue

```
class Repository
  # branch là parameter sẽ truyền vô, sử dụng trong hàm perform phía trên
  def async_create_archive(branch)
    Resque.enqueue(Archive, self.id, branch)
  end
end

# call example

repo = Repository.first
repo.async_create_archive('masterbrew')
```

### Áp dụng

Bài viết này sẽ add resque vào dự án Wallet App

####. Cài đặt Redis

```
$ wget http://download.redis.io/redis-stable.tar.gz
$ tar xvzf redis-stable.tar.gz
$ cd redis-stable
$ make
$ make install
```

##### Khởi động redis

```
$ redis-server
```

##### Cài ``` gem 'resque' ``` và ``` bundle install ```

##### Tạo jobs

Tạo thư mục ``` jobs ``` trong thư mục ``` appp ```, và tạo file ``` mailer.rb ```

```
# app/jobs/mailer.rb

class Mailer
  @queue = :mailer

  def self.perform(recipient, type = :registration)
  end
end

```

##### Gọi Queue

Trong ví dụ này, chúng ta sẽ gửi email cho user đăng nhập mới bằng tài khoản Facebook. Chúng ta sẽ gọi queue trong hàm ``` from_omniauth ``` trong ```User``` model

```
# app/models/user.rb
def self.from_omniauth(auth)
    cur_user = User.where(email: auth.info.email).first
    if cur_user
      cur_user.update(provider: auth.provider, uid: auth.uid)
      cur_user
    else
      where(provider: auth.provider, uid: auth.uid).first_or_create do |user|
        user.email = auth.info.email
        user.password = Devise.friendly_token[0,20]

        Resque.enqueue(Mailer, auth.info.email)

        # user.name = auth.info.name   # assuming the user model has a name
        # user.avatar = auth.info.image # assuming the user model has an image
      end
    end
end
```

##### Run resque

* Add ``` require 'resque/tasks' ``` vào ``` Rakefile ```
* Run

```
QUEUE=* rake environment resque:work
```

##### Quản lý Queues và các workers

* Edit file routes

```
require 'resque/server'

MyApp::Application.routes.draw do
  # ....
  mount Resque::Server.new, at: "/resque"
end
```

* View ``` /resque ```



