#### Stack

##### Khái niệm

Stack ( Ngăn xếp ) là kiểu cấu trúc dữ liệu được sử dụng trong hầu hết các ngôn ngữ. Sở dĩ chúng ta gọi là Stack ví nó giống như một ngăn xếp trong cuộc sống.

Ví dụ

Chúng ta có một cái ngăn, và chúng ta sẽ để các quyển sách vào cái ngăn đó, lần lượt chúng ta xếp vào trong, rồi xếp quyền sách khác phía ngoài .... Hay như chồng sách, xếp quyển nọ đặt lên quyển kia. Nhưng khi lấy ra, chúng ta lại lấy từ trên xuống dưới, từ ngoài vào trong .

Như vậy, dù xếp vào hay lấy ra, chúng ta chỉ có thể thao tác với một đầu của stack.


Hãy hình dung, và bạn sẽ hiểu tại sao Stack lại là kiểu cấu trúc ``` LIFO ```, có nghĩa là ``` Last-in-first-out ```

Trong thuật ngữ STACK, phép xếp quyển sách vào ngăn ( insertion ) sẽ là ``` PUSH ``` và việc lấy quyển sách trên cùng ra sẽ là ``` POP ```

![](https://github.com/quyetdc/techmaster-rails/blob/master/images/Lectures/stack%26queue/stack_representation.jpg)

Stack có thể implement bằng cách sử dụng Array, Structure, Pointer hoặc Linked-List. Nhưng trong ví dụ này chúng ta sẽ sử dụng Array.

##### Một số methods cơ bản

``` initialize() ```

``` push(element) ```  push phần tử vào đầu Stack ( prepend vào array )

``` pop() ``` Remove và return phần tử đầu tiên của Stack

``` peek() ``` Lấy giá trị phần tử đầu tiên, nhưng KHÔNG remove nó

``` isEmpty() ``` Check xem Stack Empty hay không, khi gọi hàm ``` pop ``` và ``` peek ``` sẽ cần sử dụng hang này để check trạng thái Stack

#### Queue

##### Khái niệm

Queue ( hàng đợi ) là cấu trúc dữ liệu trái ngược với stack, Queue có thể thao tác ở cả hai đầu. Một đầu luôn là đầu insert dữ liệu ( enqueue ), và đầu khác để remove data ( dequeue ). Queue tuân theo nguyên tắc FIFO ( First In First Out ), data item được cho vào trước sẽ được truy xuất trước.

Bạn có thể hình dung Queue như hình vẽ dưới

![](https://github.com/quyetdc/techmaster-rails/blob/master/images/Lectures/stack%26queue/queue_example.jpg)

##### Queue Operations

``` initialize() ```

``` enqueue() ``` Add 1 item vào queue ( append )

``` dequeue() ``` remove and return an item from the queue ( remove first element from array )

``` peek() ``` Lấy phần từ đầu tiên của queue ( array ) nhưng không remove

``` isempty() ``` checks if queue is empty.