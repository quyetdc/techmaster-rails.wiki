# Welcome to the bookstore-2016 wiki!

* [Description](#user-content-description)
* [Installation](#user-content-installation)
* [Auto complete search](#user-content-auto-complete-search)
* [Send mail using Sendgrid](#user-content-sending-email-using-sendgrid)
* [Using Ajax](#user-content-using-ajax)
* [Custom Validation](#user-content-validation)

### Description

This project is a basic bookstore with a template added in it. It is opensource project, a note-wiki for my working process, my students and any one who can find it helpful

### Installation
This project use 
* Rails 4.x
* Ruby 2.x
* Mysql
* Elastic Search
* Sendgrid for sending email
* Rails admin as back end management tool
and many more ...

### Auto Complete Search

- Install Elastichsearch by downloading zip file, unzip, cd to elasticsearch directory and run ```bin/elasticsearch -d```

- Add gem searchkick, which is used to powerful searching in Rails

- Add routes for ```books#search``` and ```books#autocomplete```

- Add ``` searchkick autocomplete: ['name'] ``` to ``` Book ```  model

- You should reindex your search model in Elasticsearch by this command

```
 rake searchkick:reindex CLASS=Book
```

- For search and autocomplete function

```
  # Search - using searchkick, a gem based on elasticsearch
  # http://blog.ragnarson.com/2013/10/10/adding-search-and-autocomplete-to-a-rails-app-with-elasticsearch.html
  def search
    @books = Book.search(params[:query])
    respond_to do |format|
      format.html { render :index }
    end
  end

  def autocomplete
    render json: Book.search(params[:query], autocomplete: true, limit: 10).map(&:name)
  end
```

- Add typehead js, a library from Twitter for browser side. Remember to add it to ```application.js``` file

- Create form for search function

```
<%= form_tag books_search_path do %>
    <div class="col-md-8">
      <input type="text" placeholder="Enter Your Title" name="query" id="book_search">
    </div>

    <div class="col-md-2">
      <button type="submit">Search</button>
    </div>
<% end %>
```

- Add js code for search text field for autocomplete search

```
  $('#book_search').typeahead
    name: "book",
    hint: null,
    highlight: null,
    remote: "/books/autocomplete?query=%QUERY"
```

### Sending Email Using Sendgrid

- In order to send emails using sendgrid, first  you will need a sendgrid account which is actived. You can use Heroku sendgrid account

- You need to add ``` gem 'sendgrid' ``` to your Gemfile

- You will need to configure your mailer setting to use sendgrid to send email as default
```
    config.action_mailer.raise_delivery_errors = true
    config.action_mailer.perform_deliveries = true
    config.action_mailer.delivery_method = :smtp

    config.action_mailer.smtp_settings = {
        :address        => 'smtp.sendgrid.net',
        :port           =>  587,
        :domain         => Settings.domain,
        :authentication =>  :plain,
        :user_name      =>  Settings.mailer.user_name,
        :password       =>  Settings.mailer.password,
        :enable_starttls_auto => true
    }
```

- You might want to add a mailer class to use
```
class Notifier < ActionMailer::Base

  include SendGrid

  sendgrid_category :use_subject_lines
  sendgrid_enable   :ganalytics, :opentrack

  default from: Settings.mailer.from_default

  def subscribe(subscriber)
    sendgrid_category "Welcome"
    mail to: subscriber.email, subject: "Welcome our books online store"
  end

end
```

### Using Ajax

Currently, the project uses two type of ajax calling, that is ``` remote form ``` and ``` normal ajax call ```

* **Remote form**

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

* **Ajax call**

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

### Validations
* Uniqueness with scope
For example, I have two models, that is book and collection. I create a ```n-n``` association between them. But I wanna validate that we can add a book to a collection only one time. We can use uniqueness validation with scope
Like this
```
  validates :book_id, uniqueness: {
                        scope: :collection_id,
                        message: 'We should not add a book to a collection two times'
                      }
```
