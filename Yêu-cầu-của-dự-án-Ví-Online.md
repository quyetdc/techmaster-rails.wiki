
**Bài toán**

Bạn đang đi xây dựng một ứng dụng để có thể quản lý, theo dõi được các khoản _thu - chi_ của cá nhân. Bạn muốn biết bạn hàng tuần, hàng tháng, hay hàng quý bạn sử dụng tiền vào những mục đích gì, và bạn kiếm được tiền từ những nguồn nào. Từ đó cải thiện tình hình kinh tế của bản thân. Không chỉ có vậy, dự án có đồ thị thể hiện trực quan tình hình kinh tế của bạn.

Ứng dụng của bạn nên cho phép nhiều người cùng sử dụng thay vì chỉ dành riêng cho bạn

**Data Model**

Bạn có thể xây dựng những models như sau:

* Categories: name:string

* User: name:string, email:string, password:string

* Income: amount:integer

* Cost: amount:integer


**Quan hệ**

Income - Category: n-n 

Cost - Category: n-n 

Category - User: 1-n 

Income - user: 1-n

Cost - user: 1-n

**Luồng xử lý**

* User đăng kí / đăng nhập bằng email hoặc tài khoản Facebook
* Nếu User đăng kí bằng email sẽ có email hướng dẫn confirm
* Mọi hoạt động đều yêu cầu đăng nhập
* User có thể xem danh sách các nguồn thu của cá nhân
* User có thể xem danh sách các nguồn chi của cá nhân
* User có thể tạo mới / sửa / xóa Mục cho các  hoạt động của mình.
* Nếu User xóa một mục, các nguồn thu - chi KO bị xóa theo
* User có thể xem / tạo mới / sửa / xóa từng nguồn thu của cá nhân
* User có thể xem / tạo mới / sửa / xóa từng nguồn chi của cá nhân
* Nếu User tạo mới một nguồn chi mà tổng nguồn chi lớn hơn nguồn thu -> alert user nhưng vẫn cho tạo
* Khi User tạo mới / sửa nguồn thu/chi của cá nhân, User có thể thêm / xóa Mục cho nó
* User có dashboard để theo dõi tình trạng tài chính. 
* Tại Dashboard User có thể chọn tháng / năm để xem lại tình trạng của tháng / năm đó thông qua các biểu đồ
* Ứng dụng được đưa lên Heroku