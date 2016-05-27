#### Intro

Controller -> Tầng kết nối views và model, trả kết quả cho người dùng

#### CRUD

```
Operation         SQL             HTTP
--------------------------------------
Create            insert          POST
Read              select          GET
Update            update          PUT / PATCH
Delete            delete          DELETE

```

#### Routes

* ``` config/routes.rb ```

* ``` root_path ```

* ``` resources ````

* View all paths ``` rake routes ```

#### Call Action in Controller

Example

```
get 'books/:id' => 'books#show'
post 'books' => 'books#create'

# Ví dụ: GET localhost:3000/books/1
```

#### Get Database

```
get 'books/:id' => 'books#show'
##=> books_controller.rb
##=> def show
##      @book = Book.find_by(id: params[:id])
##      ....
##   end
```

#### Render Views

```
# config/routes.rb
get 'books/:id' => 'books#show'

##=> books_controller.rb
##=> def show
##     @book = Book.find_by(id: params[:id])
##     respond_to do |format|
##       format.html { render 'show' }
##     end
##   end

```

#### Customize ``` link_to ``` for other actions

```
<%= link_to "View Article",
            { controller: "articles", action: "show", id: @article.id },
            { id: "news", class: "article" } %>

<%= link_to "Delete Article",
            { controller: "articles", action: "destroy", id: @article.id },
            { id: "btn btn-danger", class: "article", action: 'delete' } %>


          <%= link_to admin_banner_path(banner),
                      method: :delete,
                      data: { confirm: 'Are you sure?' } do %>
            <button class="btn btn-danger">Destroy</button>
          <% end %>
```

#### Controller Action example

1. Routes **New**

* Chúng ta có thể khai báo routes tới action new qua ``` resources ``` hoặc thủ công

```
# config/routes.rb
resources :users
# or
get 'users/new' => "users#new"
```

2. Action **New**

```
# app/controllers/users_controller.rb

def new
  @user = User.new
end
```

3. **New** View

```

# app/views/users/new.html.erb

<%= form_for(@user) do |f| %>
  <!-- <div> Messages returned after create </div> -->
  <div class="field">
    <%= f.label :name %><br>
    <%= f.text_field :name %>
  </div>

  <div class="field">
    <%= f.label :email %><br>
    <%= f.text_field :email %>
  </div>

  <div class="field">
    <%= f.label :birthday %><br>
    <%= f.datetime_select :birthday %>
  </div>

  <div class="actions">
    <%= f.submit %>
  </div>
<% end %>

```

4. **Parameters**

* Truyền parameters

```
#1 parse in url

# routes.rb
get 'users/:id' => "users#show"

→ when request url: users/1
→ params[:id] = 1

#2 After submitting a form
Ex:  <%= form_for(@user) do |f| %>
       ...
       <%= f.submit %>
     <% end %>

→ params[:user] = { :name => 'Colin', :email => 'test@example.com'}

#3 Parse parameters in AJAX call
function(){
  var request = $http({
    method: "POST",
    headers: {'Content-Type': 'application/json'},
    url: "/users/sign_in.json",
    data: JSON.stringify({
      user: {
        email: 'test@example.com',
        password: 'password'
      }
    })
  });

  request.success(function(data, status) {
  });

  request.error(function(data, status) {
  });
}

```

* Sử dụng parameters trong controller

```
class UsersController < ApplicationController

  def create
    @user = User.new(user_params)
    respond_to do |format|
      if @user.save
        format.html { redirect_to @user, notice: 'User was successfully created.' }
        format.json { render :show, status: :created, location: @user }
      else
        format.html { render :new }
        format.json { render json: @user.errors, status: :unprocessable_entity }
      end
    end
  end

  private

  # Never trust parameters from the scary internet, only allow the white list through.
  def user_params
    params.require(:user).permit(:name, :email, :birthday)
  end
end

```

* Call back ``` before_filter ```

Được sử dụng trước khi gọi các action tương ứng được chỉ định.

```
before_filter :set_book, :except => [:index, :create]
before_filter :set_books, :only => :index

Example:

class BooksController < ApplicationController
  before_filter :set_book
  # def actions here
  private
  def set_book
    @book = Book.where(id: params[:id]).first
  end
end
```

