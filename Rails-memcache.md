Trong bài viết này chúng ta sẽ làm quen với Cache trong Rails.

Có 1 số loại cache

* Page Caching: Cho phép bạn cache toàn bộ nội dung của trang web. Việc này sẽ giúp cho ứng dụng của bạn chạy siêu nhanh. Tuy nhiên, nó có 1 nhược điểm rất lớn là việc ``` expire ``` cached page. Vì thế Page caching đã được remove trong Rails 4. Và bài viết này cũng sẽ không đề cập tới Page Caching

* Action Caching: Có cơ chế hoạt động giống với Page Caching, chỉ khác điểm các action trong ```before_filter``` vẫn được thực hiện trong khi caching. Action caching cũng đã được remove khỏi Rails 4, vì vậy, bài viết này cũng sẽ không đề cập tới Action Caching

* Fragment Caching:
Cho phép Rails cache các phần của trang web độc lập, riêng rẽ nhau, để có những cơ chế  thay đổi cache khách nhau. Khi Rails request view lần đầu tiên, phần view được set cache của trang web được thực thi bình thường, sau đó, ở lần request thứ 2, phần fragment đó sẽ được lấy từ cache

* Objects / SQL Caching 

#### 1. Khởi tạo dự án

```
rails new cache_example
```

``` 
$: rails g scaffold task name:string is_completed:boolean

# db/migration/*.rb
class CreateTasks < ActiveRecord::Migration
  def change
    create_table :tasks do |t|
      t.string :name
      t.boolean :is_completed, default: false

      t.timestamps null: false
    end
  end
end


$: rake db:migrate
```

#### 2. Set Cache

* Việc đầu tiên là enable cache trong ``` config/environments/*.rb ``` vì mặc định thì việc perform cache với môi trường development sẽ là false

```
config.action_controller.perform_caching = true
```

* Cache Fragment

```
# app/views/tasks/index.html.erb

<% cache('all_uncompleted_tasks', skip_digest: true) do %>
  All uncompleted tasks:
  <% @uncompleted_tasks.each do |task| %>
    <%= task.name %>
  <% end %>
<% end %>

<% cache('all_completed_tasks', skip_digest: true) do %>
    All completed tasks:
    <% @completed_tasks.each do |task| %>
        <%= task.name %>
    <% end %>
<% end %>

# app/controllers/tasks_controller.rb

def index
    @completed_tasks = Task.where(is_completed: true).all
    @uncompleted_tasks = Task.where(is_completed: false).all
end
```

* Tạo sample database

* Chúng ta sẽ sử dụng thêm ```gem 'rack-mini-profiler'``` trong bài ```profiling app``` để có thể so sánh sự khác biệt trước và sau khi thêm cache

Ở lần đầu tiên, chúng ta mất ```2867ms```, bao gồm thời gian render views ( chủ yếu ) và thời gian thực hiện 2 lệnh queries. Ở lần thứ hai, khi chúng ta đã có cache, chúng ta mất ```41.5 ms```, bao gồm thời gian query views và không thực hiện lệnh query nào vào database.

#### 3. Expire Cache

Vậy chuyện gì xảy ra nếu chúng ta tạo mới / update / xóa một task? Trang index tasks sẽ không còn đúng. Lúc này, chúng ta cần update cache

```
# app/models/task.rb
class Task < ActiveRecord::Base
  after_save :expire_fragment_cache
  before_destroy :expire_fragment_cache

  def expire_fragment_cache
    action_controller_obj = ActionController::Base.new
    action_controller_obj.expire_fragment('all_uncompleted_tasks')
    action_controller_obj.expire_fragment('all_completed_tasks')
  end
end
```





