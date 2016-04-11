Dưới đây là một số rule khi lập trình Ruby các bạn nên tuân thủ, mình translate từ [nguồn](https://github.com/bbatsov/ruby-style-guide)

Dựa trên những style guidelines này, có một công cụ để check source code của bạn, [RuboCop](https://github.com/bbatsov/rubocop)

**Let's go!**

## Source Code Layout

* Encode các file của project bằng
``` UTF-8 ```

* Sử dụng 2 dấu cách (soft tabs) cho mỗi thụt đầu dòng thay vì dùng tab thông thường (hard tabs – 4 spaces)

```
# bad - four spaces
def some_method
    do_something
end
 
# good
def some_method
  do_something
end
```

* Sử dụng Unix-style
``` $ git config --global core.autocrlf true```

* Không sử dụng ; để phân cách các câu lệnh. Mỗi câu lệnh viết thành một dòng không có dấu ;
* Không viết các function một dòng
```
# bad
  def too_much; something; something_else; end
# good
  def some_method
    body
  end
```

* Có dấu cách trước va sau các phép toán, sau dấu , trước và sau { và truớc }. Ngoại trừ toán tử lũy thừa **
```
sum = 1 + 2
a, b = 1, 2
1 == 2 ? true : false; puts 'Hi'
[1, 2, 3].each { |e| puts e }
e = M * c**2
```

* Không có dấu cách sau ( và [ hay trước ] và )
```
some(arg).other
[1, 2, 3].size
```

* Không có dấu cách sau !
```
# good
!something
```

* Trong lệnh ```when ... case```, when cần được thụt dòng ngang với case. Có thể một số người không đồng tình với quan điểm này, nhưng đó cũng là style trong 2 cuốn sách ‘The Ruby Programming Language’ và ‘Programming Ruby’
```
  # bad
  case
    when song.name == 'Misty'
      puts 'Not again!'
    when song.duration == 120
      puts 'Too long!'
    when Time.now.hour == 21
      puts "It's too late"
    else
      song.play
  end
 
  # good
  case
  when song.name == 'Misty'
    puts 'Not again!'
  when song.duration == 120
    puts 'Too long!'
  when Time.now.hour == 21
    puts "It's too late"
  else
    song.play
  end
```

* Khi gán biến theo một câu lệnh ```if ... else ... end``` hay ```case ... when ... else ... end```, hãy chú ý để các nhánh được thẳng

```
# bad - pretty convoluted
kind = case year
when 1850..1889 then 'Blues'
when 1890..1909 then 'Ragtime'
when 1910..1929 then 'New Orleans Jazz'
when 1930..1939 then 'Swing'
when 1940..1950 then 'Bebop'
else 'Jazz'
end
 
result = if some_cond
  calc_something
else
  calc_something_else
end
 
# good - it's apparent what's going on
kind = case year
       when 1850..1889 then 'Blues'
       when 1890..1909 then 'Ragtime'
       when 1910..1929 then 'New Orleans Jazz'
       when 1930..1939 then 'Swing'
       when 1940..1950 then 'Bebop'
       else 'Jazz'
       end
 
result = if some_cond
           calc_something
         else
           calc_something_else
         end
```

* Tránh sử dụng kí tự xuống dòng trong Ruby \ nếu không cần thiết, ngoại trừ nối các string

* Khi các hàm được gọi nối tiếp, hãy đặt dấu . ở dòng thứ 2

```
one.two.three.
  four
 
# good - chúng ta thấy rõ ràng dòng thứ 2 được gọi từ dòng trên
one.two.three
  .four
```

* Đối với những hàm mà tham biến của nó quá nhiều, chúng ta nên xuống dòng từng tham biến theo một trong hai cách sau

```
 # good
  def send_mail(source)
    Mailer.deliver(to: 'bob@example.com',
                   from: 'us@example.com',
                   subject: 'Important message',
                   body: source.text)
  end
 
  # good (normal indent)
  def send_mail(source)
    Mailer.deliver(
      to: 'bob@example.com',
      from: 'us@example.com',
      subject: 'Important message',
      body: source.text
    )
  end
```

* Dóng thẳng các phần tử khi khai báo mảng nếu mảng quá nhiều. Ví dụ như sau:

```
# bad - single indent
menu_item = ["Spam", "Spam", "Spam", "Spam", "Spam", "Spam", "Spam", "Spam",
  "Baked beans", "Spam", "Spam", "Spam", "Spam", "Spam"]
 
# good
menu_item = [
  "Spam", "Spam", "Spam", "Spam", "Spam", "Spam", "Spam", "Spam",
  "Baked beans", "Spam", "Spam", "Spam", "Spam", "Spam"
]
```

* Thêm gạch dưới đối với những số lớn để dễ đọc
```
# bad - how many 0s are there?
num = 1000000
 
# good - much easier to parse for the human brain
num = 1_000_000
```

* Mỗi dòng chỉ nên tối đa 80 kí tự
* Không sử dụng dấu cách ở cuối dòng lệnh
* Không sử dụng kiểu comment cả một block. Kiểu comment này không đặt được dấu cách trước nó và khó nhận ra đó là những comment như bình thường

```
# bad
== begin
comment line
another comment line
== end

# good
# comment line
# another comment line
```

## Syntax

* Khi định nghĩa function, nếu có tham biến truyền, sử dụng các dấu (). Nếu không có tham biến, bạn không nên có nó
```
# bad
   def some_method()
     # body omitted
   end
 
   # good
   def some_method
     # body omitted
   end
 
   # bad
   def some_method_with_arguments arg1, arg2
     # body omitted
   end
 
   # good
   def some_method_with_arguments(arg1, arg2)
     # body omitted
   end

```

* Sử dụng ```? : ``` thay vì dùng ```if/then/else/end``` nếu điều kiện đơn giản. Nhưng nếu có 2 câu lệnh lồng nhau, thì nên đan xen 2 kiểu đó như ví dụ ở dưới

```
 # bad
  result = if some_condition then something else something_else end
 
  # good
  result = some_condition ? something : something_else
 
# bad
  some_condition ? (nested_condition ? nested_something : nested_something_else) : something_else
 
  # good
  if some_condition
    nested_condition ? nested_something : nested_something_else
  else
    something_else
  end
```

* Sử dụng ```!``` thay cho ```not```, ```&&``` thay cho ```and```, ```||``` thay cho ```or```

* Không nên sử dụng ```if/unless .. end```, ```while/until ... end``` nếu statement chỉ có một dòng. Ví dụ

```
 # bad
  if some_condition
    do_something
  end
 
  # good
  do_something if some_condition
# bad
  while some_condition
    do_something
  end
 
  # good
  do_something while some_condition
```

* Sử dụng ```unless``` thay cho ```if not```

* Không sử dụng ```unless ... else ... end```. Hãy viết lại thành câu lệnh ```if ... else ... end```
* Hạn chế sử dụng ```()``` trong câu lệnh ```if/unless/while/until```
```
 # bad
if (x >= 10)
  # body omitted
end
 
# good
if x >= 10
  # body omitted
end
```

* Sử dụng until thay cho while với câu lệnh dạng phủ định

```
# bad
do_something while !some_condition
 
# good
do_something until some_condition
```

* Bỏ các dấu {} ngoài cùng của hash

```
# bad
user.set({ name: 'John', age: 45, permissions: { read: true } })
 
# good
user.set(name: 'John', age: 45, permissions: { read: true })
```

* Khi gọi method không có arguments đi dùng, hãy bỏ các dấu ngoặc

```
# bad
Kernel.exit!()
2.even?()
fork()
'test'.upcase()
 
# good
Kernel.exit!
2.even?
fork
'test'.upcase
```

* Đối với những đoạn code chỉ đơn giản, chỉ gồm 1 dòng, hãy sử dụng ```{...}``` thay cho ```do...end```

```
  names.each do |name|
    puts name
  end
 
  # good
  names.each { |name| puts name }
```

* Không phải lúc nào cũng cần sử dụng return. Hạn chế sử dụng nếu flow của source code không cần thiết nó

```
# bad
def some_method(some_arr)
  return some_arr.size
end
 
# good
def some_method(some_arr)
  some_arr.size
end
```

* Tránh sử dụng self nếu không cần thiết. Nó chỉ cần sử dụng nếu bạn muốn ghi dữ liệu

```
# bad
def ready?
  if self.last_reviewed_at > self.last_updated_at
    self.worker.update(self.content, self.options)
    self.status = :in_progress
  end
  self.status == :verified
end
 
# good
def ready?
  if last_reviewed_at > last_updated_at
    worker.update(content, options)
    self.status = :in_progress
  end
  status == :verified
end
```

* Không gán biến trong câu lệnh ``` if...else...end```
```
# bad (+ a warning)
  if v = array.grep(/foo/)
    do_something(v)
    ...
  end
 
  # good
  v = array.grep(/foo/)
  if v
    do_something(v)
    ...
  end
```

* Khai báo biến bẳng kí hiệu ```||=```. Tuy nhiên, không gán theo cách này với biến boolean

```
# gán giá trị  Bozhidar cho biến name nếu biến này là nil hay false
name ||= 'Bozhidar'
 
# bad
enabled ||= true
 
# good
enabled = true if enabled.nil?
```

* Sử dụng ```&&=``` để xử lý biến nếu cần điều kiện khi biến tồn tại. Việc sử dụng kí tự này sẽ không cần kiểm tra xem biến có tồn tại hay không

```
# bad
if something
  something = something.downcase
end
 
# good
something &&= something.downcase
```

* Không được có dấu cách sau tên hàm và trước dấu ```(```

```
# bad
f (3 + 2) + 1
 
# good
f(3 + 2) + 1
```

* Cách sử dụng lambda

```
# good
  l = ->(a, b) { a + b }
  l.call(1, 2)
 
  l = lambda do |a, b|
    tmp = a * 7
    tmp * b / 50
  end
```

* Sử dụng ```proc``` thay cho ```Proc.new```, ```proc.call()``` thay cho ```proc[]``` hay ````proc.()```

* Sử dụng kí tự ```_``` đối với những biến không sử dụng trong block
```
# bad
result = hash.map { |k, v| v + 1 }
 
# good
result = hash.map { |_, v| v + 1 }
```

* Sử dụng ```between``` hoặc ```include``` thay vì sử kiểm tra toán tử login thông thường

```
# bad
do_something if x >= 1000 && x <= 2000
 
# good
do_something if (1000..2000).include?(x)
 
# good
do_something if x.between?(1000, 2000)
```

* Sử dung những phương thức đã được Ruby định nghĩa sẵn thay vì sử dụng ```==```

```
 # bad
  if x % 2 == 0
  end
 
  if x % 2 == 1
  end
 
  if x == nil
  end
 
  # good
  if x.even?
  end
 
  if x.odd?
  end
 
  if x.nil?
  end
 
  if x.zero?
  end
 
  if x == 0
  end
```

* Hạn chế sử dụng các câu lệnh điều kiện lồng nhau. Việc đó làm cho source code rất khó theo dõi. Thay vào đó, bạn có thể sử dụng return khi có thể để giảm số lớp câu điều kiện

```
# bad
    def compute_thing(thing)
      if thing[:foo]
        update_with_bar(thing)
        if thing[:foo][:bar]
          partial_compute(thing)
        else
          re_compute(thing)
        end
      end
    end
 
  # good
    def compute_thing(thing)
      return unless thing[:foo]
      update_with_bar(thing[:foo])
      return re_compute(thing) unless thing[:foo][:bar]
      partial_compute(thing)
    end
```

## Naming

* Tất cả các cách đặt tên biến, tên hàm cần được viết bằng tiếng Anh, và chỉ sử dụng các kí tự ascii
* Đặt tên biến, tên hàm bằng chữ viết thường, cách nhau bởi dấu _

```
# good
:some_symbol
 
def some_method
  ...
end
```

* Đặt tên Class bằng cách viết hoa các chữ cái đầu tiên ClassName

* Đặt tên hằng số bằng các chữ viết hoa toàn bộ, cách nhau bởi dấu _

```
# bad
SomeConst = 5# good
SOME_CONST = 5
```

* Những hàm trả về giá trị boolean cần được kết thúc bởi dấu ?. Ví dụ ```Array#empty?```

* Đối với những hàm có thể gây ra hậu quả gì đó (ví dụ như thay đổi đối tượng self) nên được kết thúc với dấu ```!```

```
  # bad - Nếu đây chỉ là hàm update thông thường
  class Person
    def update!
    end
  end
 
  # good
  class Person
    def update
    end
  end
 
  # good
  class Person
    # phân biệt với hàm update ở dưới. Trong hàm này có xử lí 1 tác vụ gì khác
    def update!
    end
 
    def update
    end
  end
```

* Sử dụng flat_map thay cho ```map ... .flatten```

```
 # bad
  all_songs = users.map(&:songs).flatten.uniq
 
  # good
  all_songs = users.flat_map(&:songs).uniq
```

* Sử dụng reverse_each(Không tạo ra array mới) thay cho ```reverse.each```

```
  # bad
  array.reverse.each { ... }
 
  # good
  array.reverse_each { ... }
```

## Comments

* Mỗi comment nên cách dấu ```#``` một dấu cách

* Tránh những comment không cần thiết

```count += 1 # tăng giá trị biến đếm lên 1```

* Comment cũng cần được update. Những comment không được update nguy hiểm hơn cả không comment

* Tránh comment cho những đoạn code chưa được refactor, rườm rà. Hãy refactor trước để code có thể dễ hiểu.

* Đối với những comment dài, nên xuống dòng, và dòng dưới nên thụt vào 2 dấu cách

* Thêm TODO đối với những chức năng cần được bổ sung về sau

* Thêm FIXME đối với những chức năng cần được thay đổi, sửa

* Thêm OPTIMIZE đối với những đoạn code chưa tối ưu làm ảnh hưởng tới performance

* Thêm HACK đối với những đoạn code vi phạm practices và cần được refactor loại bỏ

* Thêm REVIEW đối với những chức năng cần được xác nhận lại

## Classes & Modules

* Sử dụng một cấu trúc thống nhất cho các class mà bạn định nghĩa.
```
class Person
  extend SomeModule
  include AnotherModule
 
  SOME_CONSTANT = 20
 
  attr_reader :attribute_name
 
  validates :attribute_name
 
  # public classes
  def some_method
  end
 
  # protected and private methos
  protected
  def some_protected_method
  end
 
  private
  def some_private_method
  end
end
```

* Sử dụng module thay cho class nếu chỉ định nghĩa funtions. class chỉ nên dùng khi chúng ta tạo đối tượng mới khi dùng

```
  # bad
  class SomeClass
    def self.some_method
      # body omitted
    end
 
    def self.some_other_method
    end
  end
 
  # good
  module SomeClass
    module_function
 
    def some_method
      # body omitted
    end
 
    def some_other_method
    end
  end

```

* Sử dụng ```attr_reader``` và ```attr_accessor``` khi có thể

```
# bad
class Person
  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end
 
  def first_name
    @first_name
  end
 
  def last_name
    @last_name
  end
end
 
# good
class Person
  attr_reader :first_name, :last_name
 
  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end
end
```

* Thiết kế class dựa theo nguyên lý SOLID

* Tránh sử dụng @ khi không cần thiết phải sử dụng ở bên ngoài class
* Tránh sử dụng @@ khi không cần thiết vì nó là biến toàn cục

```
class Parent
  @@class_var = 'parent'
 
  def self.print_class_var
    puts @@class_var
  end
end
 
class Child  "child"

```

* Định nghĩa lại các hàm to_s, as_json nếu bạn cần

```
 class Person
    attr_reader :first_name, :last_name
 
    def initialize(first_name, last_name)
      @first_name = first_name
      @last_name = last_name
    end
 
    def to_s
      "#{@first_name} #{@last_name}"
    end
 
    def as_json
      first_name: first_name,
      last_name: last_name
    end
  end
```

* Sử dụng ```def self.method``` để định nghĩa ```singleton methods```.

```
class TestClass
    # bad
    def TestClass.some_method
      # body omitted
    end
 
    # good
    def self.some_other_method
      # body omitted
    end
  end
```

## Exceptions

* Chỉ sử dụng raise khi bắt một exception. Còn nếu không, hãy sử dụng fail

```
  begin
    fail 'Oops'
  rescue => error
    raise if error.message != 'Oops'
  end
```

* Không return trong ensure block, Khi bạn sử dụng return trong đó, sẽ không exception nào được raise.

* Sử dụng tích hợp begin blocks nếu có thể

```
# bad
def foo
  begin
    # main logic goes here
  rescue
    # failure handling goes here
  end
end
 
# good
def foo
  # main logic goes here
rescue
  # failure handling goes here
end
```

* Không sử dụng exceptions khi nó đóng vai trò trong luồng xử lý chính

```
# bad
begin
  n / d
rescue ZeroDivisionError
  puts 'Cannot divide by 0!'
end
 
# good
if d.zero?
  puts 'Cannot divide by 0!'
else
  n / d
end
```

* Không rescuing Exception class.

```
 # bad
  begin
    exit
  rescue Exception
    puts "you didn't really want to exit, right?"
    # exception handling
  end
 
  # good
  begin
    # code obmitted
  rescue => e
    # exception handling
  end
```

* Nếu bạn có nhiều rescues, hãy sắp xếp chúng hợp lý.

```
begin
    # some code
  rescue StandardError => e
    # some handling
  rescue Exception => e
    # some handling
  end
Collections
```

* Khởi tạo mảng và bảng băm

```
# bad
arr = Array.new
hash = Hash.new
 
# good
arr = []
hash = {}
```

* Sử dụng %w() cho mảng các chữ, %i() cho các ký tự

```
# good
STATES = %w(draft open closed)
STATES = %i(draft open closed)
```

* Sử dụng first và last thay vì [0] và [-1]

* Sử dụng Set thay cho Array nếu bạn cần một mảng gồm những phần tử không lặp lại

* Sử dụng symbols thay cho các strings khi khai báo hash keys

```
# bad
hash = { 'one' => 1, 'two' => 2, 'three' => 3 }
hash = { :one => 1, :two => 2, :three => 3 }
 
# good
hash = { one: 1, two: 2, three: 3 }
```

* Sử dụng ```Hash#key?``` thay cho ```Hash#has_key?``` và ```Hash#value?``` thay cho ```Hash#has_value?```

```
 # bad
  hash.has_key?(:test)
  hash.has_value?(value)
 
  # good
  hash.key?(:test)
  hash.value?(value)
```

* Sử dụng Hash#fetch

```
batman = { name: 'Bruce Wayne' }
#bad
heroes[:supermann] # => nil
 
#good
heroes.fetch(:supermann)
 
#bad
batman[:is_evil] || true
 
#good
batman.fetch(:is_evil, true)

```

## String

* Nên sử dụng kiểu gọi string trong " " thay vì dùng kiểu nối string

```
# bad
email_with_name = user.name + ''
 
# good
email_with_name = "#{user.name} "
```

* Sử dụng ```' '``` thay vì sử dụng ```" "``` nếu bạn không cần gọi string thông qua biến, hay có những kí tự đặc biệt như ```/t /n '```

* Sử dụng ```<<``` thay cho ```+``` vì ```<<``` nhanh hơn, nhất là khi bạn phải xử lí nhiều string objects

```
# good and also fast
html = ''
html << 'Page title'

paragraphs.each do |paragraph|
  html << “#{paragraph}”
end
```
