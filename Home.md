# Welcome to the Rails on Techmaster wiki!

### Description

This project is Techmaster collection of resources. It is a wiki for my working process, my students and any one who can find it helpful

### Installation
The **bookstore** project use 
* Rails 4.x
* Ruby >= 2.2.3
* Mysql
* Elastic Search (You need to install this on your local machine, or your production environment)
* Sendgrid for sending email (You need to set your sendgrid account in ```config/settings.yml```)
* Rails admin as back end management tool
and many more ...

### How to contribute
* Clone source code
```
git clone git@github.com:quyetdc/techmaster-rails.git
```

* Tạo branch mới trên local (nếu chưa có, hoặc check out sang bracnh đó, nếu đã có)

example:

```
git checkout -b long_develop

# or

git checkout long_develop
```

* Pull code từ master về trước khi code

``` 
git pull origin master
```

* Commit changes sau khi code

```
git add file_name1.rb file_name2.html.erb 

git commit -m 'function A'
```

* Push code len branch develop

```
git  push origin long_develop
```

* Lên trang github.com và tạo pull request, mình sẽ review và merge code if okay, nếu chưa được sẽ có comments yêu cầu update
