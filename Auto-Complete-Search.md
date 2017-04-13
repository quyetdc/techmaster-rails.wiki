
#### 1. Autocomplete search using ``` searchkick ``` and ``` typeahead js ```

- Install Elastichsearch by downloading zip file, unzip, cd to elasticsearch directory and run ``` bin/elasticsearch -d ```

- Add gem searchkick, which is used to powerful searching in Rails

- Add routes for ```books#search``` and ```books#autocomplete```

- Add ``` searchkick autocomplete: ['name'] ``` to ``` Book ```  model

- You should reindex your search model in Elasticsearch by this command


```
class Book < ActiveRecord::Base
    searchkick match: :word_start, searchable: [:name]
end
```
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

Sample html file

```
<%= javascript_include_tag "//cdnjs.cloudflare.com/ajax/libs/typeahead.js/0.9.3/typeahead.min.js" %>

<!--BANNER START-->
<div class="kode-inner-banner">
  <div class="banner-overlay"></div>
  <div class="kode-page-heading">
    <h2>Books Listing</h2>
    <ol class="breadcrumb">
      <li><a href="#">Home</a></li>
      <li><a href="#">Books Guide</a></li>
      <li class="active">Books Listing</li>
    </ol>
  </div>
  <div class="container">
    <div class="banner-search">
      <div class="row">
        <div class="col-md-2">
          <h2>Search<br> Your Books</h2>
        </div>

        <%= form_tag search_book_path do %>
            <div class="col-md-8">

              <%= text_field_tag :query, params[:query], class: "form-control", id: "book_search", autocomplete: "off", placeholder: 'Enter Your Book Title' %>

              <!--<input type="text" placeholder="Enter Your Title" name="query" id="book_search">-->
            </div>

            <div class="col-md-2">
              <button type="submit">Search</button>
            </div>
        <% end %>

      </div>
    </div>
  </div>
</div>
<!--BANNER END-->


<script>
    $('#book_search').typeahead({
        name: "book",
        hint: null,
        highlight: null,
        limit: 10,
        remote: "/books/auto_complete?query=%QUERY"
    });
</script>

<style>
    .tt-hint {
        display: none;
    }

    .twitter-typeahead {
        width: 100%;
    }

    #book_search {
        background-color: #fff !important;
        width: 100%;
        color: #2b2b2b;
        border-radius: 0px;
    }

    .tt-dropdown-menu {
        background-color: #ffffff;
        padding: 15px;
        border-bottom: 0 none;
        box-shadow: 0 1px 5px rgba(0, 0, 0, 0.46);
        width: 100%;
    }

    .tt-suggestion p {
        padding: 8px 0px;
        margin-bottom: 2px;
        /*border-bottom: 1px solid #333333;*/
    }
</style>

```

### 2. Sử dụng elasticsearch và searchkick trên Heroku 

Chọn 1 trong các add-on: ``` SearchBox ```, ``` Bonsai ```, hoặc ``` Elastic Cloud ```.

**Be careful, you might be charged**

```
# SearchBox
heroku addons:create searchbox:starter
heroku config:set ELASTICSEARCH_URL=`heroku config:get SEARCHBOX_URL`

# Bonsai
heroku addons:create bonsai
heroku config:set ELASTICSEARCH_URL=`heroku config:get BONSAI_URL`

# Found
heroku addons:create foundelasticsearch
heroku config:set ELASTICSEARCH_URL=`heroku config:get FOUNDELASTICSEARCH_URL`

```

Sau đó chạy lệnh: 

``` heroku run rake searchkick:reindex CLASS=Product ```