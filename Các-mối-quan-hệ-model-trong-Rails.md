Rails Models có một số mối quan hệ như: 
* ``` 1 - 1 ```, ví dụ như một user sẽ có 1 address, và 1 address record sẽ thuộc về và chỉ một user
* ``` 1 - n ```, ví dụ như một user sẽ có một hoặc nhiều order, nhưng 1 order sẽ thuộc về một và chỉ một user
* ``` n - n ```, ví dụ như một authors sẽ có một hoặc nhiều books, và 1 books có thể do một hoặc nhiều authors viết nên

**1. Quan hệ n-n**

Để thực hiện quan hệ n-n trong rails, chúng ta cần tạo ra một model trung gian. ví dụ: ```AuthorBook```

Khi đó, mỗi khi gán mối quan hệ giữa author và book, 1 record AuthorBook tương ứng sẽ được tạo.

Ví dụ:

Author A, Book B1, B2

Khi gán book 1 cho author A: ``` a.books << B1 ```

1 record AuthorBook sẽ được tạo, với book_id = B1.id và author_id = A.id

Rails sẽ dựa vào bảng AuthorBook và quan hệ thiết lập trong model, ví dụ: ``` has_many :books ``` để quản lý dữ liệu.

 * **Các bước thực hiện**

Tạo model quan hệ

(Giả sử các bạn đã có 2 model: Book và Author trước đó)

```
rails g model category_income category:references income:references
rake db:migrate
```

Khi đó các bạn sẽ có 1 file migration và 1 file model:

```
# app/modes/category_income.rb
class CategoryIncome < ActiveRecord::Base
  belongs_to :category
  belongs_to :income
end


# category_income migration
class CreateCategoryIncomes < ActiveRecord::Migration
  def change
    create_table :category_incomes do |t|
      t.references :category, index: true, foreign_key: true
      t.references :income, index: true, foreign_key: true

      t.timestamps null: false
    end
  end
end


```

Thêm quan hệ cho Categories và Incomes

```
# app/models/category.rb
class Category < ActiveRecord::Base
  has_many :category_incomes
  has_many :incomes, through: :category_incomes
end

# app/models/income.rb
class Income < ActiveRecord::Base
  has_many :category_incomes
  has_many :categories, through: :category_incomes
end

```

Bạn có thể kiểm tra mối quan hệ trong ``` rails console ```

```
c = Category.create(name: 'Salary')
i = Income.create(amount: '1000')
c.incomes << i
```

* **Gán quan hệ trong Views**

Để có thể gán các mối quan hệ trong ```views```, để khi bạn tạo mới, hoặc edit một record nào đó, ví dụ ``` Category ```, bạn có thể sử dụng [collection_check_boxes](http://apidock.com/rails/v4.0.2/ActionView/Helpers/FormOptionsHelper/collection_check_boxes)

```
<%= form_for @income, :html => { :class => "form-horizontal income" } do |f| %>
  #...

  <div class="form-group">
    <%= f.label :categories, :class => 'control-label col-lg-2' %>
    <div class="col-lg-10">
      <%= f.collection_check_boxes(:category_ids, Category.all, :id, :name) do |c| %>
        <%= c.label %>
        <span style="margin-left: 5px; position:relative;"> <%= c.check_box %> </span>
          <br>
      <% end %>
    </div>
  </div>
  
  # ...
<% end %>

```

When submitting the form, Rails view will parse a parameters that is ``` params[:income][:category_ids][]``` to rails controller. In order to allow this array type of parameters, we need to edit the ```permited income_params```, that is

```
 # app/controllers/income_controllers
 # ...
 def income_params
      params.require(:income).permit(:amount, category_ids: [])
 end
```

If you want to show it on index page:

```
# app/views/income/index.html.erb
# ...

<td><%= (income.categories.all.map {|t| t.name}).join(', ') %></td>

# ...
```