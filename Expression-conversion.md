Trong bài Stack và Queue, mình đã giới thiệu tới các bạn thế nào là Stack, và Queue cũng như một số operations cơ bản để thao tác trên Stack và Queue.

Trong bài này chúng ta sẽ tìm hiểu về cách chuyển đổi biểu thức Trung Tố  ( infix ) sang biểu thức Hậu Tố (postfix), và khái niệm biểu thức Tiền Tố (prefix)

#### Infix

Biểu thức trung tố là biểu thức mà ở đó, mỗi toán tử nằm giữa 2 toán hạng 

Ví dụ:

```
A + B * (C - D)
```

Cách viết này rất quen thuộc và dễ đọc

#### Postfix

Ở cách viết hậu tố này, các toán tử sẽ viết ngay sau các toán hạng. Chúng ta sẽ chuyển biểu thức trung tố sang hậu tố bằng cách với mỗi phép tính có độ ưu tiên từ cao xuống thấp, chúng ta chuyên toán từ về sau các toán hạng tương ứng.

Ví dụ

```
 A + B => AB+ 
 
 (A + B) * C => A B + C *

 (A + B) * (C + D) => A B + C D + *
``` 

#### Prefix

Đối với cách viết tiền tố, các toán tử sẽ viết ngay trước các toán hạng tương ứng theo độ ưu tiên của toán tử cao hơn.


```
 A + B => + A B
 
 (A + B) * C => * + A B C

 (A + B) * (C + D) => * + A B + C D
``` 

#### Infix to Postfix Algorithm

##### Thuật toán

Để có thể chuyển đổi biểu thức infix sang postfix

Arithmetic precedence is in increasing order: '+', '-', '*', '/';

* Step 1 − Khởi tạo 
  * hash khai báo độ ưu tiên cho các toán tử
  * op_stack: Stack chứa các toán tử
  * postfix_exp: String post fix của expression

* Step 2 - Lặp expression đầu vào theo chiều từ trái qua phải
* Step 3 - Nếu gặp toán hạng thì insert / append vào postfix expression
* Step 4 - Nếu gặp toán tử
  * Nếu op-stack là empty -> insert vào op_stack
  * Nếu op_stack không là empty -> pop các toán tử trong op_stack có độ ưu tiên lớn hơn hoặc bằng toán tử đang xét và gán vào postfix_exp, sau đó push toán tử đang xét vào op_stack
* Step 5 - Nếu gặp '(', push vào op_stack
* Step 6 - Nếu gặp ')', pop các toán tử trong op_stack cho tới khi gặp '('
* Step 7 - Sau khi quét xong string expression đầu vào, nếu op_stack còn toán tử ( không empty ) thì pop lần lượt và append vào postfix_exp.

##### Ví dụ


``` 2 + ( 4 + 3 * 2 + 1 ) / 3 ```

```
'2' -> postfix_exp = '2'

'+' -> op_stack = ['+']

'(' -> op_stack = ['+', '(']

'4' -> postfix_exp = '2 4'

'+' -> op_stack = [ '+', '(', +' ]

'3' -> postfix_exp = '2 4 3'

'*' -> op_stack = [ '+', '(', '+', '*' ]

'2' -> postfix_exp = '2 4 3 2'

'+' -> postfix_exp = '2 4 3 2 * +'
       op_stack = [ '+', '(', '+' ],
 
')' -> postfix_exp = '2 4 3 2 * + +'
       op_stack = [ '+' ], 

'/' -> op_stack = [ '+', '/' ], 

'3' -> postfix_exp = '2 4 3 2 * + + 3'

=====> op_stack = [ ], 
       postfix_exp = '2 4 3 2 * + + 3 / + '

```