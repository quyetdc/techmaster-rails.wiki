
Currently, the project uses two type of ajax calling, that is ``` remote form ``` and ``` normal ajax call ```

1.  **Remote form**

You can read more about it via [this url](http://edgeguides.rubyonrails.org/working_with_javascript_in_rails.html#built-in-helpers)

Basically, in the project, I have a ``` form_tag "#", remote: true ```, a ``` hidden_field ``` insides it, and a button on which when we click, we will submit the form. For example

```
<%= form_tag(books_like_path, remote: true) do %>
    <%= hidden_field_tag :book_id, book.id %>
    <a book-id="<%= book.id %>"
       class="book-like-btn">
    </a>
<% end %>
```

and a javascript file to bind action click on the button

```
$(document).on('click', '.btn-book-like', function () {
    $(this).parent().submit();
    $(this).toggleClass('active');
});
```

Another one thing to remember is we will need to add a ``` .js.erb ``` file in the corresponding views folder, which match the action. When we submit the form, it will call this file. For example, we can ``` toggle ``` class of the button if success

```
# app/views/books/like.js.erb
$('a[book-id="<%= "#{@book.id}" %>"]').toggleClass('like-btn-active');
```

2.  **Ajax call**

_Return JSON in controller:_
Normally, I often use ajax call with datatype is json to our server. In order to create JSON response to a request, we can specify using ```respond_to``` like below

```
    respond_to do |format|
      format.js
      format.html
      format.json { render json: { status: :ok } }
    end
```
_Call controller action using ajax:_
Now, we are able to create an ajax call to our server using ajax. We can place it in our separate js file so we don't need to confuse in the view file

```
# Coffee script
ready = ->
  if $("#book-show-add-to-wishlist").length > 0
    $("#book-show-add-to-wishlist").click( ->
      $.ajax({
        url: "//" + location.host + "/books/like"
        method: "POST",
        data: {
          book_id : $(this).attr('book-id')
        },
        dataType: "json",
        success: (data) ->
          console.log('success');
          $("#book-show-add-to-wishlist").toggleClass('like-btn-active');
        ,
        error: (jqXHR, textStatus) ->
          alert( "Request failed: " + textStatus )
      })
    )

$(document).ready(ready)
$(document).on('page:load', ready)
```

```
# Javascript
$("#js-btn-add-to-wishlist").click(function(){
      $.ajax({
          url: "//" + location.host + "/collections",
          method: "POST",
          data: {
              book_id: $(this).attr('book-id')
          },
          dataType: "json",
          success: function(data) {
              console.log('success');
              return $("#js-btn-add-to-wishlist").toggleClass('like-btn-active');
          },
          error: function(jqXHR, textStatus) {
              return alert("Request failed: " + textStatus);
          }
      });
  })
```

#### Another way of adding Ajax: Add Comment using Ajax

```
https://github.com/quyetdc/techmaster-rails/commit/44459d8cc491b23548235a0ce427563c7dbb2757

```

* Generate comment resource

* Add association: ``` 1 - n ``` for comment, restaurant, ``` 1 - n ``` for user

* List comment in restaurant view

```
# restaurant controller
def show
  # ... 
  @comments = @restaurant.comments 
end
```

```
# views/restaurants/show

<%= render :partial => 'comments/comment', :collection => @comments, :as => :comment %>
```

```
# views/comments/_comment

  <div class="item">
    <div class="row">
      <div class="col-md-2">
        <div class="col-md-10 col-md-offset-1">
          <%= image_tag 'sample-restaurant-img.jpg', class: "img img-responsive img-rounded" %>
        </div>
      </div>

      <div class="col-md-10">
        <%= comment.content %>
      </div>
    </div>
  </div>

```

* Create comment

```
# controllers/comments

#...
  def create
    @comment = Comment.new(comment_params)

    if @comment.save
      render partial: 'comments/comment', locals: { comment: @comment }, layout: false, status: :created
    else
      render :js => "alert('error saving comment');"
    end
  end

  private

  def comment_params
    params.require(:comment).permit(:content, :restaurant_id)
  end
```

```
# routes
resources :comments, :only => [:create, :destroy]
```

```
# views/comments/_form

<div class="comment-form">

    <%= form_for(comment, remote: true) do |f| %>
      <%= f.text_area :content, class: "form-control", rows: 5 %>
      <%= f.hidden_field :restaurant_id, value: restaurant.id %>
      <br>
      <%= f.submit 'Submit', class: "btn btn-success pull-right" %>
    <% end %>

</div>
```

```
# views/restaurants/show

<%= render :partial => 'comments/form', :locals => { :comment => @new_comment, restaurant: @restaurant } %>
```

```
# controllers/restaurants

def show
  # ...
  #  @new_comment = Comment.new
end
```

* Bắt sự kiện khi submit tạo comment thành công -> render ``` _comment ``` lên list comment
Có thể sử dụng ``` app/views/comment.js.erb ``` và truyền biến ``` @comment ``` vào đó, 
hoặc render view và bắt sự kiện để render view đó ( better ) như dưới đây

```
# app/assets/javascripts/comments.js
jQuery(function() {
    $(".comment-form")
        .on(
        "ajax:beforeSend", function (evt, xhr, settings) {
            return $(this).find('textarea').attr('disabled', 'disabled');
        }
    )
        .on(
        "ajax:success", function (evt, data, status, xhr) {
            $(this).find('textarea').removeAttr('disabled', 'disabled').val('');
            return $(".restaurant-comments-list").append(xhr.responseText);
        }
    );
});
```
