## Export to CSV file

* config/application.rb
```
require 'csv'
```

* views/products/index.html.erb - _Tạo form export_
```
<div class="col-md-6">
    <h2>Export to file:</h2>
    <%= link_to "CSV", products_path(format: "csv") %>
</div>
```


* products_controller.rb
```
 def index
    @products = Product.all

    respond_to do |format|
      format.html
      format.csv { send_data @products.to_csv }
    end
  end
```

* models/product.rb
```
def self.to_csv(options = {})
  CSV.generate(options) do |csv|
    csv << column_names
    all.each do |product|
      csv << product.attributes.values_at(*column_names)
    end
  end
end
```

## Import from CSV file

* Gemfile
```
gem 'roo'
gem "iconv"
```
_Chạy bundle install sau khi thêm gem_

* products/index.html.erb - _Tạo form import_
```
<div class="col-md-6">
   <h2>Import from file</h2>
   <%= form_tag import_products_path, multipart: true do %>
      <%= file_field_tag :file %>
      <%= submit_tag "Import" %>
   <% end %>
</div>
```

* config/routes.rb
```
resources :products do
   collection { post :import }
end
```

* config/application.rb
```
require 'csv'
require 'iconv'
```

* products_controller.rb
```
  def import
    begin
      Product.import(params[:file])
      redirect_to root_url, notice: "Products imported."
    rescue
      redirect_to root_url, notice: "Invalid CSV file format."
    end
  end
```

* models/product.rb 
```
 def self.import(file)
    CSV.foreach(file.path, headers: true) do |row|

      product_hash = row.to_hash # exclude the price field
      product = Product.where(id: product_hash["id"])

      if product.count == 1
        product.first.update_attributes(product_hash)
      else
        Product.create!(product_hash)
      end # end if !product.nil?
    end # end CSV.foreach
 end # end self.import(file)
```
