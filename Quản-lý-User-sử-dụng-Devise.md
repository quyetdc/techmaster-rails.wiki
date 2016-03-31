####1. [Devise](https://github.com/plataformatec/devise)
Giải pháp toàn diện cho việc quản lý User, từ registration, tới authentication ...

Để cài đặt devise

```
# Gemfile
gem 'devise' 
```

Config devise
```
rails generate devise:install
```
Gắn kết devise với model / hoặc tạo model user mới

```
rails generate devise User
```

####2. User bình thường

####3. User từ các ứng dụng khác

####4. Phân quyền cho user

####5. Kết nối với client thông qua API

1. [Facebook](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview#user-content-facebook-example)

Devise kết nối tới API của bên thứ 3 thông qua module ```omniauthable```. Vì thế, chúng ta cần phải thêm ```ominiauthable``` cho devise

```
# app/models/user.rb
class User < ActiveRecord::Base
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable, 
         :omniauthable, :omniauth_providers => [:facebook]
end

```

và add thêm gems

```
# Gemfile
gem 'devise'
gem 'omniauth'
gem 'omniauth-facebook'
```

Add ``` provider ``` và ``` uid ``` (id của User trên facebook) cho User
```
rails g migration AddOmniauthToUsers provider:string uid:string
```

Add Facebook developer account keys cho ứng dụng hiện tại

```
# config/devise.rb
# ...
config.omniauth :facebook, "your_facebook_app_id", "your_facebook_app_secret"
```

Kết nối button ```sign_in``` với Facebook omniauth

```
# app/views/shared/_header.html.erb
# ...
      <ul class="nav navbar-nav navbar-right">
        <li>
          <%= link_to "Sign in with Facebook", user_omniauth_authorize_path(:facebook) %>
        </li>
      </ul>
# ...
```

Khi user request kết nối tới Facebook thông qua link ở trên, sau khi check ```app_id``` và ```secret_key``` của bạn, họ sẽ được quay trở lại hàm ```callback``` của ứng dụng. Để tạo hàm callback, chúng ta cần thay đổi ```config/routes.rb``` và nói cho Devise biết

```
devise_for :users, :controllers => { :omniauth_callbacks => "users/omniauth_callbacks" }
```

Như vậy, chúng ta đã nói cho Devise biết rằng chúng ta sẽ tạo controller riêng cho callback 

```
# app/controllers/users//omniauth_callbacks_controller.rb

class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
  def facebook
    # You need to implement the method below in your model (e.g. app/models/user.rb)
    @user = User.from_omniauth(request.env["omniauth.auth"])

    # Returns true if the record is persisted, 
    # i.e. it’s not a new record and it was not destroyed, otherwise returns false.
    if @user.persisted?
      sign_in_and_redirect @user#, :event => :authentication #this will throw if @user is not activated
    else
      session["devise.facebook_data"] = request.env["omniauth.auth"]
      redirect_to root_path
    end
  end

  def failure
    redirect_to root_path
  end
end
```

```
# app/models/user.rb
class User < ActiveRecord::Base
  # ...
  def self.from_omniauth(auth)
    where(provider: auth.provider, uid: auth.uid).first_or_create do |user|
      user.email = auth.info.email
      user.password = Devise.friendly_token[0,20]
      # user.name = auth.info.name   # assuming the user model has a name
      # user.avatar = auth.info.image # assuming the user model has an image
    end
  end
end
```

**Logout**

```
<%= link_to "Sign Out", destroy_user_session_path, method: :delete, data: { no_turbolink: true } %>
```
