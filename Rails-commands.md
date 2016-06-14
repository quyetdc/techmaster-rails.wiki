**1. Rails generate**

Câu lệnh ```rails generate``` sẽ giúp các bạn tạo ra mọi thứ cần thiết, liên quan tới câu lệnh mà bạn sử dụng. Bạn có thể gõ ``` rails g ``` để xem những câu lệnh có thể sử dụng, được support bởi Rails

* **scaffold**

Đây là câu lệnh đầy ``` ma thuật ``` trong Rails. Nó sẽ sinh ra tất cả những gì cần thiết cho resources mà bạn sẽ sử dụng trong project của mình, bao gồm ``` MVC ```, các ``` helpers ```,  ``` test ```, ``` assets ```

ví dụ:

``` rails generate scaffold Category name:string ```


**2. Undoing things**
`$ rails generate model/controller/scaffold/... SamplePage home help`

`# undo:`

`$ rails destroy model/controller/scaffold/... SamplePage`

`$ rake db:migrate`

`# undo:`

`$ rake db:rollback`

`# undo all to beginning`

`$ bundle exec rake db:migrate VERSION=0`