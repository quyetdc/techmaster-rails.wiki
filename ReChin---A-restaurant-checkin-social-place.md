Ứng dụng sẽ thực hiện một số chức năng đơn giản, lấy spec và cảm hứng từ trang lozi.vn

#### Chức năng

- Có hệ thống User, gồm các permission: admin, restaurant manager, normal user
 * Admin có quyền tạo restaurant manager, quản lý user ( optional ) và quyền approve restaurant
 * Restaurant manager có quyền tạo / update restaurant của mình
 * Normal User: Có quyền comment, like restaurant, check in ( up ảnh selfie với restaurant đó lên trang của restaurant )
 * Mọi user này đều đăng nhập bằng email, chỉ khác nhau permission

- Có hệ thống Restaurant
 * belongs restaurant manager, quan hệ 1 - n. Tức là 1 restaurant manager có quyền tạo và quản lý nhiều restaurant, trong khi 1 restaurant chỉ thuộc sở hữu của 1 manager

 * Có Images liên quan tới restaurant
 * Có Address + location -> show bản đồ

- Có hệ thống Images của Restaurant, quan hệ với restaurant là 1-n. Image có thể do manager up lên,  hoặc do User selfie khi check in tại đó

- Cho phép User comment nếu user đã check in tại 1 restaurant

- Cho phép User like restaurant nếu user đã check in

- Khi view 1 restaurant, User có thể xem các ảnh của nhà hàng up lên, tách biệt với các ảnh selfie của các user khác, biết được số lượng like, và biết được số lượng comments, Có thể view các comments nếu muốn

- Khi view 1 restaurant, User có thể check in, sau khi check in, User có thể comment hoặc like nhà hàng.

- Chức năng suggest user 'Ăn gì' dựa trên location và sở thích của user

...


