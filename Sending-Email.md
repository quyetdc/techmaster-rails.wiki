Bài viết sẽ hướng dẫn add Devise mailer vào dự án Wallet App

#### 1. Add Custom Devise views cho phép users sign in / sign up bình thường

```
# app/views/users/sessions/new
<div class="row">
  <div class="col-md-offset-2 col-md-8">
    <div class="devise-session-form">

      <div class="row">
        <div class="col-md-8" style="padding-right: 10%; border-right: 1px solid #c8c8c8">
          <h2>Log in</h2>

          <%= form_for(resource, as: resource_name, url: session_path(resource_name)) do |f| %>
              <div class="field">
                <%= f.label :email %><br />
                <%= f.email_field :email, autofocus: true, class: 'form-control' %>
              </div>
              <br>
              <div class="field">
                <%= f.label :password %><br />
                <%= f.password_field :password, autocomplete: "off", class: 'form-control' %>
              </div>


              <br>

              <% if devise_mapping.rememberable? -%>
                  <div>
                    <%= f.check_box :remember_me, class: 'col-md-1', style: 'width: 14px; height: 14px;' %>
                    <%= f.label :remember_me, class: 'col-md-10', style: 'bottom: 2px;' %>
                  </div>
              <% end -%>

              <br>
              <br>

              <div class="actions">
                <%= f.submit "Log in", class: 'btn btn-success col-md-12' %>
              </div>

              <br>
              <br>
              <br>
              <%= render "users/shared/links" %>

        <% end %>
        </div>

        <div class="col-md-3 col-offset-1" style="margin-left: 50px;">
          <h2>
            Or
          </h2>

          <br>
          <br>
          <%= link_to "Sign in with Facebook", omniauth_authorize_path(resource_name, :facebook), class: 'btn btn-primary' %>
        </div>
      </div>
      <br>

    </div>

  </div>
</div>

# app/assets/stylesheets/users.scss
.devise-session-form {
  min-height: 400px;
  margin: 50px auto;
  position: relative;
  background-color: rgba(245,245,245, 0.25);
  border: 1px solid rgba(245,245,245, 0.5);
  padding: 50px;
}
```

#### 1. Thêm Sendgrid add on lên Heroku

```
heroku addons:create sendgrid:starter

# Get heroku sendgrid credentials

heroku config:get SENDGRID_USERNAME

heroku config:get SENDGRID_PASSWORD

```

#### 2. Sử dụng Sendgrid

- Cài đặt gem ``` gem 'sendgrid' ``` 

- You will need to configure your mailer setting to use sendgrid to send email as default
```
# config/environments/development.rb
    config.action_mailer.raise_delivery_errors = true
    config.action_mailer.perform_deliveries = true
    config.action_mailer.delivery_method = :smtp
    config.action_mailer.default_url_options = {:host => "localhost:3000"}

    config.action_mailer.smtp_settings = {
        :address        => 'smtp.sendgrid.net',
        :port           =>  587,
        :domain         => 'localhost:3000',
        :authentication =>  :plain,
        :user_name      =>  your_sengrid_user_name,
        :password       =>  your_sengrid_user_password,
        :enable_starttls_auto => true
    }
```

- Enable error notices if sending email fail

```
# config/environments/development.rb
config.action_mailer.raise_delivery_errors = true
```

- Disable / comment recomfirmable

```
#config/initializers/devise.rb
# config.reconfirmable = true
```

- Enable devise confirmable for user model

```
# app/models/user.rb
class User < ActiveRecord::Base
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable,
         :omniauthable, :confirmable, :omniauth_providers => [:facebook]

  # ...
end
```

- Add confirmable data for users table

```
## db/migrate/..._add_confirmable_to_devise.rb
class AddConfirmableToDevise < ActiveRecord::Migration
  def up
    add_column :users, :confirmation_token, :string
    add_column :users, :confirmed_at, :datetime
    add_column :users, :confirmation_sent_at, :datetime
    add_index :users, :confirmation_token, unique: true
  end

  def down
    remove_columns :users, :confirmation_token, :confirmed_at, :confirmation_sent_at
  end
end

```

- You might want to add a mailer class to use
```
# app/mailers/notifier.rb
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

# create mailers views
# app/views/notifier/subscribe.html.erb
Welcome to subscribe to our page!


# And then call it in controller action
# app/controllers/subscribes_controller.rb
def subscribe
  Notifier.subscribe(subscriber).deliver_now
end


```