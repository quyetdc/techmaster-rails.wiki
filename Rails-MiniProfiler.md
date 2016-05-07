Một ngày sản phẩm Ruby on Rails của các bạn bắt đầu chậm hơn khi số lượng user, và tổng dữ liệu tăng lên. Bạn sẽ muốn cải thiện nó, và thật may mắn chúng ta có một công cụ thật hữu ích để làm điều đó, đó là gem ```rack-mini-profiler```

* Do đó, việc đầu tiên, và rất đơn giản, là chúng ta thêm thư viện đó vô dự án

```
# Gemfile 
gem 'rack-mini-profiler
```

* Sau khi khởi tạo dự án mới:

```
rails new profiler-example
```

* Chúng ta sẽ cần 2 model đơn giản, là ```Project``` và ```Task```

``` 
rails generate scaffold Project name:string

rails generate scaffold Task name:string project:references
```

* Update DB

```
rake db:migrate
```

* Gán quan hệ cho project và task

```
# project.rb
has_many :tasks

# task.rb

belongs_to :project
```

* Create a sample seed db file

```
# db/seeds.rb
p1 = Project.create(name: 'Profiling App')
p1.tasks.create(name: 'Initialize Application')
p1.tasks.create(name: 'Add rack mini profiler gem')
p1.tasks.create(name: 'Update page project index to see total tasks')
p1.tasks.create(name: 'View profiler results')
p1.tasks.create(name: 'Optimize')

p1 = Project.create(name: 'Mini Chat App')
p1.tasks.create(name: 'Initialize Application')
p1.tasks.create(name: 'Add faye-rails gem')
p1.tasks.create(name: 'Configure Faye server')
p1.tasks.create(name: 'Create Publisher')
p1.tasks.create(name: 'Create Subscriber')
p1.tasks.create(name: 'Create User interface')
```

* Và chạy lệnh migration

```
rake db:migrate
```

* Update project index view so we can view all projects with total tasks

```
<div class="projects">
  <p id="notice"><%= notice %></p>

  <h1>Listing Projects</h1>

  <hr>

  <% @projects.each do |project| %>
      <p>
        <strong>Name:</strong> <%= project.name %>
      </p>
      <p>
        Total tasks: <strong><%= project.tasks.length %></strong>
      </p>
  <% end %>
</div>

# project.scss
.projects {
    width: 80%;
    margin-left: 10%;
    margin-top: 80px;
  }

```

* Visit page ``` /projects ```

Chúng ta sẽ thấy miniprofiler thông báo cho chúng ta số lượng query mà chúng ta đang thực hiện. Đó là ```N+1``` queries. Mỗi project chúng ta lại query để lấy ra total task của project đó, và có thể là cả task information, nếu spec bài toán yêu cầu.

* Optimize Code

Chúng ta sẽ sử dụng một câu lệnh ```join``` query để cải thiện performance và số lượng query. Trong ví dụ này, vì số lượng data còn ít, sự thay đổi là chưa nhiều, nhưng nếu số lượng data nhiều hơn thế, thì việc optimize code dựa trên phân tích của ```mini-profiler``` là cần thiết

_Note:_
* includes vs joins
```
http://tomdallimore.com/blog/includes-vs-joins-in-rails-when-and-where/
```

* N+1 queries detection
```
https://github.com/flyerhzm/bullet

# development.rb

config.after_initialize do
  Bullet.enable = true
  Bullet.alert = true
  Bullet.bullet_logger = true
  Bullet.console = true
#  Bullet.growl = true
  Bullet.rails_logger = true
  Bullet.add_footer = true
end
```
```
# projects_controller

def index
    @projects = Project.order(:created_at)
                       .select('projects.*, count(tasks.id) as tasks_count')
                       .joins('left outer join tasks on project_id = projects.id')
                       .group('projects.id')
end

# views/projects/index.html.erb
Total tasks: <strong><%= project.tasks_count %></strong>

```

Như vậy, tổng số query sẽ chỉ còn lại 1 query, và ```project.tasks_count``` sẽ không cần thiết phải query thêm lần nữa vào dữ liệu.

Chú  ý là chúng ta sử dụng ```.joins``` với lệnh ``` left outer join ```, chứ không sử dụng ```joins(:tasks)``` vì câu lệnh này sẽ thực hiện ```inner joins```, và sẽ không lấy được các project mà không có task

Good luck!
