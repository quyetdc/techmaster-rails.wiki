## README

### Part 1: Working with Carrierwave on Localhost
* initialize project
 ```
 rails new upload_image
 ```

 * Add gem bootstrap

 ```
 gem "twitter-bootstrap-rails"
 ```

* Generate resouces

```
rails g image file:string name:string gallery:references
rails g scaffold image file:string name:string gallery:references
```

* Run migrations

```
rake db:migrate
```

* Install Bootstrap gem

```
rails generate bootstrap:install static

rails g bootstrap:layout application

rails g bootstrap:themed galleries

rails g bootstrap:themed images

```

* Add gem carrierwave
```
gem 'carrierwave'
```

* Create uploader
```
rails generate uploader File
```

* Add Carrierwave ORM

```
# config/environment.rb
require 'carrierwave/orm/activerecord'

```

* Adding version

We need to install minimagick first

```
gem "mini_magick"
```

```
class MyUploader < CarrierWave::Uploader::Base
  include CarrierWave::MiniMagick

  process resize_to_fit: [800, 800]

  version :thumb do
    process resize_to_fill: [200,200]
  end

end
```

* Mount uploader to model attribute

```
class Image < ActiveRecord::Base
  mount_uploader :file, FileUploader
end
```

* Testing in Console

```
u = User.new
u.avatar = params[:file] # Assign a file like this, or

# like this
File.open('somewhere') do |f|
  u.avatar = f
end

u.save!
u.avatar.url # => '/url/to/file.png'
u.avatar_identifier # => 'file.png'

# or
Image.create(file: File.open('path/to/images/camera-bg.jpg'), name: 'Test Image')

```

* Working with view

```
<%= form_for @user, html: { multipart: true } do |f| %>
  <p>
    <label>My Avatar</label>
    <%= image_tag(@user.avatar_url) if @user.avatar? %>
    <%= f.file_field :avatar %>
    <%= f.text_field :remote_avatar_url %>
  </p>

  <p>
    <label>
      <%= f.check_box :remove_avatar %>
      Remove avatar
    </label>
  </p>
<% end %>
```

### Part 2: Upload image to cloud using Cloudinary

* Đăng kí tài khoản [Cloudinary](https://cloudinary.com/users/register/free)

* Download ```cloudinary.yml``` và save vào thư mục ``` config ```

* Add gem 'cloudinary'

```
gem 'carrierwave'
gem "mini_magick"
gem 'cloudinary'
```

* Update Uploader

```
class FileUploader < CarrierWave::Uploader::Base

  # Include RMagick or MiniMagick support:
  # include CarrierWave::RMagick
  include CarrierWave::MiniMagick
  include Cloudinary::CarrierWave

  # ...
  #  Remove   storage :file
  # Vì mình sẽ lưu trên cloudinary, không phải lưu tại local directory nữa
end
```

### Part 3: Crop Image và lưu trữ version

* Project sẽ sử dụng [JCROP](http://deepliquid.com/content/Jcrop.html)

* Cài đặt thông qua ```gem carrierwave-crop```

```
# Gemfile

gem 'carrierwave-crop'
```

* Add thư viện cho assets của dự án

```
# application.css
*= require_tree .
*= require jquery.jcrop
*= require_self

# application.js
//= require jquery
//= require jquery_ujs
//= require jquery.jcrop
```

* Vì khi crop ảnh, như trong [demo](http://deepliquid.com/projects/Jcrop/demos.php), chúng ta cần nắm được thông số tọa độ x, y, chiều rộng (width) và chiều cao (height) của phần ảnh được crop, vì thế, chúng ta sẽ tạo thêm một số fields khác cho model Image (giả sử model Image có file:string gán với FileUploader)

```
rails g migration add_coordinates_to_images file_crop_x:integer file_crop_y:integer file_crop_w:integer file_crop_h:integer
```
note: Tên của các trường tọa độ không quan trọng, nên đặt dựa theo tên của Uploader

* Update Controller

```

# images_controller.rb

class ImagesController < ApplicationController
  def create
    @image = Image.new(image_params)

    respond_to do |format|
      if @image.save
        format.html {
          # Nếu có truyền file lên, chúng ta sẽ tiến hành crop file
          if params[:image][:file].present?
            render :crop  ## Render the view for cropping
          else
            redirect_to @image, notice: 'Image was successfully created.'
          end
        }

        format.json { render :show, status: :created, location: @image }
      else
        format.html { render :new }
        format.json { render json: @image.errors, status: :unprocessable_entity }
      end
    end
  end

  private
  def image_params
     params.require(:image).permit(:file, :name, :gallery_id, :file_crop_x, :file_crop_y, :file_crop_w,  :file_crop_h)
  end
end
```

* Tạo file crop view

```
# app/views/images/crop.html.erb
<%= form_for @image do |f| %>
    <%= f.cropbox :file %>
    <%= f.previewbox :file %>
    <%= f.submit 'Crop' %>
<% end %>


<script type="text/javascript" charset="utf-8">
    var CarrierWaveCropper;
    var __bind = function(fn, me){ return function(){ return fn.apply(me, arguments); }; };
    jQuery(function() {
        return new CarrierWaveCropper();
    });
    CarrierWaveCropper = (function() {
        function CarrierWaveCropper() {
            this.updatePreview = __bind(this.updatePreview, this);
            this.update = __bind(this.update, this);    $('#image_file_cropbox').Jcrop({
                aspectRatio: 1,
                setSelect: [0, 0, 200, 200],
                onSelect: this.update,
                onChange: this.update
            });
        }
        CarrierWaveCropper.prototype.update = function(coords) {
            $('#image_file_crop_x').val(coords.x);
            $('#image_file_crop_y').val(coords.y);
            $('#image_file_crop_w').val(coords.w);
            $('#image_file_crop_h').val(coords.h);
            return this.updatePreview(coords);
        };
        CarrierWaveCropper.prototype.updatePreview = function(coords) {
            return $('#image_file_previewbox').css({
                width: Math.round(100 / coords.w * $('#image_file_cropbox').width()) + 'px',
                height: Math.round(100 / coords.h * $('#image_file_cropbox').height()) + 'px',
                marginLeft: '-' + Math.round(100 / coords.w * coords.x) + 'px',
                marginTop: '-' + Math.round(100 / coords.h * coords.y) + 'px'
            });
        };
        return CarrierWaveCropper;
    })();
</script>

```

Trong đoạn code của file ```crop.html.erb``` có form để crop image, khi form này submit sẽ gọi tới hàm update của controller ( vì @image đã tồn tại nên Rails View Helper sẽ tự động gọi tới hàm update ). Đoạn code JS để có thể crop image dựa trên JS library ```Jcrop ```

* Update file uploader

```
class FileUploader < CarrierWave::Uploader::Base

  include CarrierWave::MiniMagick
  include Cloudinary::CarrierWave

  version :cropped do
    process :custom_crop
  end

  version :thumb do
    process resize_to_fill: [200,200]
  end

  def custom_crop
    return :x => model.file_crop_x, :y => model.file_crop_y,
        :width => model.file_crop_w, :height => model.file_crop_h, :crop => :crop
  end
end

```

* Chúng ta có thể gọi các versions image theo syntax:

```
  <%= image_tag @image.file.url %>
  <hr>
  <%= image_tag @image.file.cropped.url %>
  <hr>
  <%= image_tag @image.file.thumb.url %>
```

**NOTE** 
* Vì trong dự án dùng gem cloudinary, sau khi check thì mình thấy cloudinary chỉ lưu một ảnh gốc trên server, và các helper sẽ tạo ra ảnh với các version tương ứng. Mình chưa check gem để kiểm tra xem có thể lưu được nhiều ảnh tưởng ứng với các versions thông qua ```gem cloudinary``` hay không. Nhưng mình thấy performance của gem này khi transform các images là khá tốt.

* Nếu các bạn lưu ở local, hoặc sử dụng S3 hay một cloud khác mà không có helper như cloudinary, có thể ảnh của các bạn sẽ được lưu theo versions, và bạn cần tham khảo gem [carrierwave-drop](https://github.com/kirtithorat/carrierwave-crop) và một bài rails cast tại [đây](http://railscasts.com/episodes/182-cropping-images-revised)

