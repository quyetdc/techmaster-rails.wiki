Rails 5 đang ở giai đoạn beta, những notes trong bài viết này có thể sẽ không đúng hoàn toàn khi Rails 5 chính thức release!

Rails 5 cung cấp 1 số chức năng mới, đáng kể nhất gồm Action Cable (cho phép lập trình socket, sử dụng public - subscribe pattern) và Rails API (Lightweight Rails app dùng cho API, nhẹ và chuẩn API support).

Rails 5 sử dụng Ruby >= 2.2, trong bài này mình sử dụng ruby 2.3.0 


- Config gem file để khi install gem mới không install document của nó

```
sudo gedit ~/.gemrc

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
# GEmfile

ruby '2.3.0'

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

-----------------


- but with the addition of Action Cable and the
inclusion of Rails API, it brings it right up to date with modern web development
practices

- Action Cable is an especially exciting addition to the Rails toolbox and the
elegance and simplicity with which you can add real-time features to your site should not
be understated

- In rb 2.2 and above, symbols are now garbage
collected, resulting in improvements in memory management and lower memory usage. 
(https://engineering.heroku.com/blogs/2015-02-
04-incremental-gc/)

- ~/.gemrc

install: --no-rdoc --no-ri
update:  --no-rdoc --no-ri


- rvm install 2.3.0

- rvm use ruby-2.3.0@rails5.0 --create

- rvm gemset list

- rvm gemset use rails5.0 --default

- gem 'rails', github: 'rails/rails', branch: '5-0-stable'

- bundle install

- rails rails:update ( take care what need to be replaced )

-  bin/update 

Ensures that the bundler gem is installed
• Runs bundle install
• Performs any database migrations with db:migrate
• Clears your application’s log files and tmp directory
• Restarts your application 

-  Public File Server ( in environments/*.rb )
  
config.serve_static_files = true
 becomes
config.public_file_server.enabled = true 

- Render from Anywhere 

ApplicationController.render template: 'orders/index.html.erb' 

- [attribute]_previously_changed? and [attribute]_previous_change

For example:
> user.name = "Alan"
=> "Alan"
> user.save
=> true
> user.name_previously_changed?
=> true
> user.name_previous_change
=> [nil, "Alan"] 

-  Deliver Later Queue Name

The Active Job queue used to be set to mailers . It is now configurable simply by setting
the following config attribute:

config.action_mailer.deliver_later_queue_name = "email_queue" 

-  Remove deliver and deliver! Methods

The deliver and deliver! methods have been removed as of Rails 5. They were
deprecated in Rails 4.2, so you should already have switched to using the deliver_later
and deliver_now replacements, but it’s worth checking to ensure that the old methods
aren’t still in your application. 

- ApplicationJob Base Class
 In previous versions of Rails, each background job generated simply inherited from
ActiveJob::Base . Until you generated a job class, the app/jobs directory didn’t exist.
 In Rails 5, all generated applications include an app/jobs directory that contains
an application_job.rb file. All newly generated job classes inherit from this
ApplicationJob class.
 This follows the same conventions as controllers and mailers using an Application*
class as the base class. It allows you to set up application-wide settings and methods.
 If you are upgrading from a previous version of Rails, you should change your jobs to
this style.

  +   Job Priorities: Active Job allows you to place jobs on different queues, which in turn can have different
priority levels. F

- Active Record

+ In Rails 5, you can directly use the or query using the following syntax:
User.where(name: 'Mary').or(User.where('height > ?', 179)) 

+ MySQL JSON Data Type:  this support for a native JSON data type is now extended to MySQL. 


class CreateUsers < ActiveRecord::Migration
 def change
 	create_table :user do |t|
		 t.json :settings
	 end
 end
end 

user.settings = { colours: ["red", "green"], alerts: true }

user.settings["colurs"] = ["red", "green]
user.settings["alerts] = true 

User.where('JSON_EXTRACT(users.settings, "$.alerts") = true') 

+  has_secure_token

A small but very useful addition to Rails 5 is has_secure_token . Used in a way similar to
the ActiveRecord::Base#has_secure_password method, it specifies that an attribute of
your model should be used to store a unique 24-character alphanumeric token. 


+  Enum Prefix and Suffix Definitions 

+  Left outer join

A query previously written as
	User.joins("LEFT OUTER JOIN orders ON orders.user_id = users.id")
can now be written much more succinctly as this:
	User.left_outer_joins(:orders) 


+ Validation Error Details
 Rails 5 introduces a new option for returning the details of validation failures . 

class User < ActiveRecord::Base
 validates :email, presence: true, length: { in: 5..255 }
end

An object with an invalid email attribute would return the following error details:

> user.valid?
false
> user.errors.details
{:email=>[{:error=>:blank}, {:error=>:too_short, :count=>5}]} 

-> This response is perfect for use in an API

+ Support Bidirectional Destroys 

class Entry < ActiveRecord::Base
 has_one :position, dependent: :destroy
end

class Position < ActiveRecord::Base
 belongs_to :entry, dependent: :destroy
end




******* Rails API 

- In order to make API application development simpler, Rails 5 has merged the Rails
API project into Rails. 

```
 rails new TodoApi --api 
```



