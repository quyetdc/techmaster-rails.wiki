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


