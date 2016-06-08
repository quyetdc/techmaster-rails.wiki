####1. [Devise](https://github.com/plataformatec/devise)
Giải pháp toàn diện cho việc quản lý User, từ registration, tới authentication ...

* References
 * https://github.com/plataformatec/devise
 - https://github.com/plataformatec/devise/wiki
 - https://github.com/plataformatec/devise#getting-started

* Cài đặt devise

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

#### 2 Các module

- Database Authenticatable: encrypts and stores a password in the database to validate the
authenticity of a user while signing in.

- Omniauthable: adds OmniAuth (https://github.com/intridea/omniauth) support. --> MultiProvider
Authentication

- Confirmable: sends emails with confirmation instructions and verifies whether an account is
already confirmed during sign in.

- Recoverable: resets the user password and sends reset instructions.

- Registerable: handles signing up users through a registration process, also allowing them to
edit and destroy their account.

- Rememberable: manages generating and clearing a token for remembering the user from a
saved cookie.

- Trackable: tracks sign in count, timestamps and IP address.

- Timeoutable: expires sessions that have not been active in a specified period of time.

- Validatable: provides validations of email and password. It's optional and can be customized,
so you're able to define your own validations.

- Lockable: locks an account after a specified number of failed sign-in attempts. Can unlock via
email or after a specified time period.

#### 3. Một số helpers thường sử dụng

+ To set up a controller with user authentication
```
before_action :authenticate_user!
```
Câu lệnh trên được sử dụng để yêu cầu user đăng nhập / xác thực trước khi thực hiện các action khác

+ Kiểm tra xem user sign in hay chưa

```
user_signed_in?
```

+ Gọi user đang sign in
```
current_user
```

####4. Custom controllers & views

+ Create your custom controllers:
```
rails generate devise:controllers [scope]

Ex: rails generate devise:controllers users
```

+ Tell the router to use this controller:
```
devise_for :users, controllers: { sessions: "users/sessions" }
```

+ Create custom views
```
rails generate devise:views users
```

+ Copy the views from devise/sessions to users/sessions. Since the controller was
changed, it won't use the default views located in devise/sessions. (có thể cần - hoặc không)

+ You can reference this resources
https://github.com/plataformatec/devise/tree/master/app/controllers/devise

+ Rspec Controller
https://colindao.wordpress.com/2014/11/13/rspec-custom-devise-json-requests/

####5. Kết nối với Ứng dụng khác

**A. [Facebook](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview#user-content-facebook-example)**

* Tạo Facebook App
  * Đăng kí tài khoản [facebook developer](https://developers.facebook.com), sau đó đăng kí một ứng dụng [web](https://developers.facebook.com/quickstarts/?platform=web)
  * Đăng kí site URL là http://localhost:3000
  * Sau đó skip tutorial to view your app, lấy ```APP_ID``` và ```APP_SECRET``` ở dashboard của app facebook
  * Vào ```Settings```, đăng kí app domain (ví dụ: ```localhost```), nhập email liên hệ, và site url (ví dụ: ```http://localhost:3000```)
  * Chọn ``` App Reviews ```, sau đó ``` Make App Public ``` để app bạn có thể cho phép mọi người login

* Code Rails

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
# config/initializers/devise.rb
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

**Note**

Khi bạn redirect từ Facebook về app, url của bạn sẽ có một số kí tự thừa ```#_=_```

Để loại bỏ những kí tự này, bạn có thể thêm đoạn script dưới đây vào trang view của mình

```
# app/views/pages/welcome.hmtl.erb

<script>
    $(document).ready(function(){
        (function() {
            "use strict";
            if (window.location && window.location.hash) {
                if (window.location.hash === '#_=_') {
                    window.location.hash = '';
                    history.pushState('', document.title, window.location.pathname); // nice and clean
                }
            }
        }());
    });
</script>
```

####6. Phân quyền cho user

6.1 Add Gems

```
gem 'cancancan'
gem 'rolify'
```

6.2 Create the Ability class từ thư viện CanCanCan
```
# rails generate cancan:ability
```

6.3 Create the Role class from rolify

```
rails generate rolify Role User
```

6.4 ``` rails db:migrate ```

6.5 Edit the Ability model class:

```
if user.has_role? :admin
  can :manage, :all
else
  can :read, :all
end
```

Chúng ta có một số method để sử dụng:

```
user = User.first
user.add_role :admin
user.has_role? :admin

user.can? :manage, :all
```

6.6 Validates admin

```
# class AdminController

  before_filter :authenticate_admin!

  private

  def authenticate_admin!
    return redirect_to new_user_session_path unless current_user
    sign_out(current_user) && (redirect_to new_user_session_path) unless current_user.has_role? :admin
  end
```

6.7 Redirect admin user tới trang admin sau khi sign in

```
# class ApplicationController

  def after_sign_in_path_for(resource)
    if resource.has_role? :admin
      admin_root_path
    else
      super
    end
  end
```
