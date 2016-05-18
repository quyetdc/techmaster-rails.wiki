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