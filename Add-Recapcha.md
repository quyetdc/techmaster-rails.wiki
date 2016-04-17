## Add Capcha

* Install the ReChaptcha gem

```
gem “recaptcha”, require: “recaptcha/rails”
```

* Create [api recaptchar google](www.google.com/recaptcha/admin#list)

* Add public_key,private_key. 

```
# config/initializers/recaptcha.rb
Recaptcha.configure do |config|
  config.public_key  = '6Lc6BAAAAAAAAChqRbQZcn_yyyyyyyyyyyyyyyyy'
  config.private_key = '6Lc6BAAAAAAAAKN3DRm6VA_xxxxxxxxxxxxxxxxx'
end

```

* Add ```<%= recaptcha_tags %>``` to your view.

* Customize create function in RegistrationsController

```
class RegistrationsController < Devise::RegistrationsController
 def create
   if method_to_check_captcha
     super
   else
     build_resource
     clean_up_passwords(resource)
     flash[:error] = "There was an error with the captcha code below. Please re-enter the code and click submit."
     render_with_scope :new
   end
 end
end
```

* Update Routes for customized Devise Controller
```
devise_for :users, controllers: { registrations: “registrations” }
```