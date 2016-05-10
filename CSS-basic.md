#### CSS Introduction

* CSS 'make up' trang web
* Cú pháp cơ bản:

```
selector { property: value; }
```

_note_: 
 * Các cặp property-value ngăn cách nhau bởi dấu ;
 * Comment: /* */

* Add CSS
 * Inline css
 ```
 <p style="color:red">Red font!</p>
 ```

 * CSS inside HTML file
 ```
 <style> 
   p { color: purple; }
 </style>
 ```

 * External CSS (recommend)
 ```
 * Tạo file css, ví dụ: style.css
 * Liên kết file css trong file html

 <link type="text/css" rel="stylesheet" href="style.css"/>
 ```

####  Basic Selectors

Có 3 kiểu selectors chính

* Type selector: là các tag html. Ví dụ: ```div```, ``` p ```, ``` h2 ```, ``` span ````

* Class Selector: là các class. Ví dụ: ``` .headlines ```, ``` .summary ```, ``` .sidebar ```

* ID selector: là các id. Ví dụ: ``` #container ```, ``` #sidebar ```

#### Các thuộc tính cơ bản:

```
p {
  font-family: Arial;
  color: blue;
  font-size: 14px;
}

img.thumbnail {
  height: 50px;
  width: 50px;
}

#main-title {
  font-size: 2em;
  color: #000000;
}
```

* pixel & em: 
 * A pixel is a dot on the screen -> vì thế sẽ áp dụng giống nhau vs mọi screen
 * em: là kích thước default của thiết bị

* ``` font-family: Arial, Tahoma, sans-serif; ``` kiểu chữ, có thể gán nhiều kiểu chữ cách nhau bởi dấu phẩy. Tùy vào hệ thống có sẵn kiểu chữ nào, webrowser sẽ sử dụng kiểu chữ đó, từ trái qua phải.

* ``` background-color ```
* ``` border: 1px solid #333333 ``` Thuộc tính đường viền
* ``` text-align: center ``` Căn giữa chữ

....

#### Một số kiểu selector kết hợp

```
#sidebar p {
  font-size: 30px;
}
# => <div id='sidebar'><p> example </p></div>
# dấu cách: => quan hệ bao hàm, có thể set thuộc tính css cho nhiều tầng quan hệ

```

```
h2.headline {
  font-size: 1.5 em;
}
# => <h2 class='headline'>example</h2>
```

#### Pseudo-class Selectors

Loại selector này cho phép truy cập những phần tử không phải là thành phần trên trang html

Ví du: link đã được click hay chưa

syntax

```
selector:pseudo-class_selector { property:value; }
```

Ví dụ

``` a:link ``` Link user chưa click

``` a:visited ``` visited link

``` a:hover ``` Thuộc tính khi rê chuột lên link

```
p:first-child { color: red }

p:nth-child(2) {
  color: #cdcdcd
}
```

#### Box model

![](https://github.com/quyetdc/techmaster-rails/blob/master/images/box_model.png)

#### Position

* ``` position: static ```  ( default ) 

* ``` position: absolute ``` position element với element cha gần nhất có position khác _static_

* ``` position: relative ``` position relative với vị trí của nó, tức là có thể add các thuộc tính như ``` left: 20px; top: 100px ```. Điều này khác với ``` position: static ```

* ``` position: fixed ``` Position element với window, không thay đổi kể cả khi scroll window

#### Float

```
float: left;
```

```
float: right;
```

=> Xếp các element cạnh nhau tới khi 'hết chỗ'

#### Display

* ``` block ``` 
 * Hiển thị element : block
 * Không cho phép các phần tử khác nằm bên cạnh nó
 * Độ dài của phần tử là 100% màn hình / parent element

* ``` inline-block ```
 * Hiển thị element : block
 * Cho phép các phần tử khác nằm bên cạnh nó

* ``` inline ```
 * Hiển thị element ngay bên cạnh các element khác nếu được
 * Độ rộng vừa đủ cho element


