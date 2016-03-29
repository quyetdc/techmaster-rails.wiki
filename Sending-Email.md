#### 1. Using Sendgrid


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
