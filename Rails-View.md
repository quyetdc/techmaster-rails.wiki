**V** trong ```MVC```

Với mỗi HTTP ``` GET ``` request lên server, Rails controller action sẽ require một file views tương ứng, tuân theo chuẩn CoC của Rails.

#### ```ERB``` template

* Rails default sẽ dử dụng file view với extension là ```.html.erb```
* Chúng ta có thể add code Ruby vào file view.

```
<% Ruby Code %>

hoặc

<%= Ruby Code %>
# Nếu sử dụng syntax này, kết quả của đoạn code sẽ được hiển thị lên views
```

Ví dụ

```
<h1>Names of all the people</h1>
<% People.all.each do |person| %>
Name: <%= person.name %><br>
<% end %>

```

#### Partial

* Mục đích: Chia file view thành nhiều file components, để có thể dễ dàng sử dụng / tái sử dụng và quản lý

Ví dụ: form, footer, header ...

```
<%= render "menu" %>

# -> render file _menu.html.erb
```

#### Parse variables

* Để có thể truyền được biến từ controller -> views chúng ta sử dụng ``` @ ```

* Để truyền biến từ views này qua views (partial) khác:

```
<%= render partial: 'article', locals: {article: @article} %>
```

#### Some Common helpers

```
<%= stylesheet_link_tag 'application' %>
## <link href="/assets/stylesheets/application.css" media="screen" rel="stylesheet" />

<%= javascript_include_tag 'application' %>
## <script src="/assets/javascripts/application.js"></script>

<%= image_tag("icon.png", size: "16x10", alt: "Edit Entry", class: 'menu_icon') %>

<%= link_to(body, url_options = {}, html_options = {}) %>

Example:
<%= link_to "View Articles", { controller: "articles", action: "show", id: @article.id }, { id: "news", class: "article" } %>
```

#### Rails Forms ( will be learned after controller )

* Form helper 

```
<%= form_tag("/search", method: "get") do %>
  <%= label_tag(:q, "Search for:") %>
  <%= text_field_tag(:q) %>
  <%= submit_tag("Search") %>
<% end %>

<!-- Compile into normal HTML -->
<form accept-charset="UTF-8" action="/search" method="get">
  <input name="utf8" type="hidden" value="&#x2713;" />
  <label for="q">Search for:</label>
  <input id="q" name="q" type="text" />
  <input name="commit" type="submit" value="Search" />
</form>
```

Example of customized form tag

```
<%= form_tag( {controller: "people", action: "search"}, method: "get", class: "nifty_form") %>
## →
<form accept-charset="UTF-8" action="/people/search" method="get" class="nifty_form">
```

* Other form field helpers

```
<%= label_tag(:pet_dog, "I own a dog") %>
<%= check_box_tag(:pet_cat) %>
<%= label_tag(:age_child, "I am younger than 21") %>
<%= radio_button_tag(:age, "adult") %>
<%= text_area_tag(:message, "Hi, nice site", size: "24x6") %>
<%= password_field_tag(:password) %>
<%= hidden_field_tag(:parent_id, "5") %>
<%= search_field(:user, :name) %>
<%= telephone_field(:user, :phone) %>
<%= date_field(:user, :born_on) %>
<%= datetime_field(:user, :meeting_time) %>
<%= datetime_local_field(:user, :graduation_day) %>
<%= month_field(:user, :birthday_month) %>
<%= week_field(:user, :birthday_week) %>
<%= url_field(:user, :homepage) %>
<%= email_field(:user, :address) %>
<%= color_field(:user, :favorite_color) %>
<%= time_field(:task, :started_at) %>
<%= number_field(:product, :price, in: 1.0..20.0, step: 0.5) %>
<%= range_field(:product, :discount, in: 1..100) %>
```

#### Bind ``` form_for ``` to an object

```
# app/controllers/articles_controller.rb
def new
  @article = Article.new
end

# app/views/articles/new.html.erb
<%= form_for @article, url: {action: "create"}, html: {class: "nifty_form"} do |f| %>
  <%= f.text_field :title %>
  <%= f.text_area :body, size: "60x12" %>
  <%= f.submit "Create" %>
<% end %>

# form with namespace
<%= form_for [:admin, @banner] do |f| %>
    <%= f.label :name %>
    <%= f.text_field :name %>
    <br>
    <%= f.label :image %>
    <%= f.text_field :image %>
    <br>
    <%= f.label :description %>
    <%= f.text_area :description %>
    <br>
    <%= f.submit %>
<% end %>
```