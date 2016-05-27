#### What is Model

**M** trong **M**VC

• Model là các Ruby class, là thể hiện của tables

• Tầng đảm nhiệm logic, cấu trúc dữ liệu của hệ thống

• Dựa trên Active Record (ORM Framework) → khởi tạo, thay đổi,
sử dụng dữ liệu nhưng vẫn đảm bảo tính thống nhất của csdl đối với các Relational database

• ORM (Object relation mapping) → kỹ thuật kết nối các objects
của ứng dụng tới các bảng trong hệ thống cơ sở dữ liệu quan hệ

_Notes:_
* relational database (structure database)
ex: MySql, PostgreSql, Sqlite3...
* non-relational database (non-structured database)
ex: MongoDB, Redis...

#### A model example

```
class Book < ActiveRecord::Base
  belongs_to :author
  belongs_to :category
  
  validates :name, presence: true, length: { minimum: 6, maximum: 100 }
  
  validates :price, allow_blank: true, numericality: true
end
```

#### Generation command

```
## generate model & migration
rails generate model Book name:string price:float year:integer

## generate migration
rails generate migration add_publisher_to_books publisher:string

## create DB
rake db:create

## create table, update table after generation
rake db:migrate
```

#### Model vs Migration

* Đều là Ruby class

* Model cái là tầng model, thể hiện của tables trong database, cho phép tương tác với cơ sở dữ liệu, cho phép định nghĩa các validations, business logic đối với tables. Trong khi Migration là các class định nghĩa các hành động sẽ thực hiện lên database như tạo mới, update, delete column ...

* Khi generate model sẽ tạo ra file model và file migration tương ứng

#### CoC trong active record

CoC là Convention over Configuration

Trong Rails, mọi thứ đều có qui tắc của nó. Việc theo đúng qui tắc trong Rails sẽ làm giảm tải các công việc về config hệ thống, vì Rails đã làm hết cho mình những công việc đó

Ví dụ:

Model             ->         Tables

Article           ->         articles

LineItem          ->         line_items

Mouse             ->         mice

Person            ->         people


#### Rails Console

- Giống như irb ( interactive Ruby ), nhưng có thể tương tác với DB của dự án thông qua model
- ``` rails console ``` hoặc ``` rails c ```
- Default: Môi trường development 
- Thêm tham số environment: ``` rails console -e production ```
- Sanbox mode ( không làm thay đổi cơ sở dữ liệu thật )

``` rails c --sandbox ```

#### Rails Validation

```
validates :name, presence: true
validates :size, inclusion: {in: %w(small medium large), message: "%{value} is not valid
validates :bio, length: { maximum: 500 }
validates :password, length: { in: 6..20 }
validates :legacy_code, :format => { :with => /\A[a-zA-Z]+\z/,
validates :message => "Only letters allowed" }
validates :games_played, :numericality => { :only_integer => true },
validates :name, :uniqueness => { :scope => :year,
validates :message => "should happen once per year" }
validates :age, :numericality => true, :on => :update
validates :surname, :presence => true, :if => "name.nil?"
## check in console
person.valid? # => false
person.errors
# => {:name => ["can't be blank", "is too short (minimum is 3 characters)"]}
```

#### Rspec Rails Model

Chúng ta sẽ dùng ``` gem 'rspec-rails' ``` để test Rails app

```
# spec/models/author_spec.rb

require 'rails_helper'
RSpec.describe Author, :type => :model do
  let(:author) {Author.new(name: 'colin')}
  it { expect(author).to be_valid }
  it 'name is nil' do
    author.name = ''
    expect(author).not_to be_valid
  end
end
```

#### Rails association

Có 3 mối quan hệ chính

``` 1 - 1 ``` , ``` 1 - n ``` và ``` n - n ```

Một số từ khóa sẽ sử dụng để thiết lập quan hệ trong model

```
belongs_to
has_one
has_many
has_many :through
has_one :through
has_and_belongs_to_many

```

#####. Quan hệ 1-1

* Ví dụ: model ``` User ``` và model ``` Address ```

Không tính tới việc nhiều người thuộc cùng 1 gia đình cùng sử dụng app thì

1 user -> có 1 address

1 address -> thuộc về 1 user

* Như vậy trong bảng ``` addresses ``` sẽ phải có thêm trường ``` user_id:id ``` để biết record đó thuộc về user nào.

* Chúng ta cần tạo thêm 1 file migration mới để tạo references cho address tới user ( hoặc trực tiếp gán user_id:integer cho addresses )

```
rails generate migration add_user_references_to_addresses user:references

rake db:migrate

```

* Sau đó, chúng ta cần khai báo quan hệ cho các model

```
# app/models/user.rb
class User
  #...
  has_one :address
end

# app/models/address.rb
class Address
  #...
  belongs_to :user
end
```

* Gán quan hệ trong console / controller

```
user = User.first

address = Address.create(house_number: 'A12', street: 'Duy Tan', district: 'Cau Giay', city: 'Ha Noi')

address.user = user

# hoặc
# address.update(user_id: user.id)

# hoặc
# address = Address.create(house_number: 'A12', street: 'Duy Tan', district: 'Cau Giay', city: 'Ha Noi', user_id: user.id)

```

* Gán quan hệ 1-1 trong view

```
collection_select(:post, :author_id, Author.find(:all),
                  :id, :name,
                 {:prompt => 'Please select the author of this post'})
```

#####. Quan hệ 1-n

 * Tạo quan hệ trong model

  ```
  ## 1 to N relationship example
  class Customer < ActiveRecord::Base
    has_many :orders, dependent: :destroy
  end
  
  class Order < ActiveRecord::Base
    belongs_to :customer
  end
  ```

 * Tạo trường ```author_id``` cho table ```books```

 ```
  ## in terminal, generate new migration file to add reference column
  rails g migration add_author_id_to_books author:references
 ```

 * Sử dụng trong ``` console ``` hoặc ```controllers```
 ```
 author = Author.first
 book = Book.first

 book.author = author
 author.books
 author.books << Book.last
 ```

#####. Quan hệ n-n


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