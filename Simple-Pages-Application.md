Đây sẽ là ứng dụng rất đơn giản, chỉ sử dụng Controller và một vài page views

* Khởi tạo dự án

```
rails new sample_pages
```

* Tạo Controller bằng lệnh generate controllers

```
rails generate controller pages home about contact
```

=> Lệnh trên sẽ tạo ra 3 actions tương ứng là home, about, và contact trong ``` app/controllers/pages_controller.b ``` cùng với nó là 3 file views trong thư mục ``` app/views/pages ```

* [Download](https://github.com/quyetdc/techmaster-rails/blob/master/sample_projects/simple_pages/PurpleProfessional.zip) hoặc tại [đây](http://www.2createawebsite.com/templates2/PurpleProfessional.zip) và giải nén simple HTML  home page

* Copy nội dung của trang html vào page ``` app/views/pages/home.html.erb ``` và xóa đi phần ``` <head> ``` do chúng ta đã có file ``` application.html.erb ``` làm việc đó

* Copy file css vào thư mục ``` app/assets/stylesheets ````

* Copy file js vào thư mục ``` app/assets/javascript ````

* Copy file images vào thư mục ``` app/assets/images ```

* Sửa file ``` .css ``` thành ``` .scss ```

* Thay ```background-image: url``` trong file ```.scss``` thành ``` background-image: image-url() ```

* Thay đổi thẻ ``` <img> ``` trong file ```.html.erb``` thành ``` <%= image_tag 'some-image' %> ``` để có thể lấy ảnh từ folder images

* Khởi động server

``` 
rails server
```

* Truy cập tại: ``` localhost: 3000 ```

* Up lên Heroku và tạo thêm những trang khác