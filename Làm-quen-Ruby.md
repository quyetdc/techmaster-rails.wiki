### 1. Cài đặt Ruby

Trong khóa học, chúng ta sẽ thực hành trên Hệ điều hành là Ubuntu ( Hoặc các hệ điều hành nhân Linux khác ). Quá trình làm Ruby, Rails sẽ sử dụng khá nhiều tới Terminal. Các bạn có thể mở terminal trên Ubuntu: ```CTRL + ALT + T```

* Install [RVM](https://rvm.io/rvm/install) - Ruby version manager
 * Thiết lập pg key để contact server

 ```
  gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
 ```
 * Cài đặt RVM

 ```
 sudo apt-get update
 sudo apt-get install curl
 \curl -L https://get.rvm.io | bash -s stable
 ```
 * Source RVM. Các bạn gõ lệnh sau trên terminal mới
 ```
 source ~/.rvm/scripts/rvm
 ```

* Cài đặt Ruby, Rails

 * Kiểm tra requirements
 ```
 rvm requirements
 ```
 * Cài đặt Ruby version 2.3
 ```
 rvm install 2.3
 rvm use 2.3 --default
 ```

 * Cài đặt Rails và gán với gem set là current
 ```
 rvm rubygems current
 gem install rails
 ```

### 2. Code Ruby Online

We can use [Repl.it](https://repl.it/languages/ruby)

Or play around with Ruby here:
[http://tryruby.org](http://tryruby.org/levels/2/challenges/1)

### 3. Một số lệnh / bài toán cơ bản:

```
name = "Quyet"
reverse_name = "Quyet".reverse

# comment

# print sth
puts name

# array
a = [1, 2, 3]

# number:
n1 = 10
n2 = 20

# Toán tử:
n1 + n2
n2 % n1

# Conditional statements

if x < 10 then
  ...
elsif x < 20 
  ...
else
  ...
end


# Loop example:
for i in a
  puts i
end

a.each do |i|
  puts i if i % 3 == 0
end

# boolean
true, false, nil

# Hash
person = Hash.new
person["last_name"] = "Rodriguez"
person[:first_name] = "Alice"
order = {"item" => "Corn Flakes", "weight" => 18}

# Method
def fac(x)
  if x <= 0 then
    return 1
  end

  return x*fac(x-1)
end

#############################
#           Class           #
#############################

# Class definition
# Methods in Class
# Initialize Class object
# Calling Methods in Class
# Class Inheritance
# Class Attributes
# Mixin: Module & Class

class SampleClass
  # duoc goi khi minh goi .new	
  def initialize(x, y)
  	puts 'Welcome Initialize Method'
  	@x = x
  	@y = y
  end	

  def sum
  	z = @x + @y
  	puts z
  end
end

# Khoi tao 1 object cua class SampleClass
# a = SampleClass.new(5, 10)
# a.sum

class Range
  attr_accessor :is_valid_or_not

  def initialize(lower_end_point, upper_end_point)
  	@lower_end_point = lower_end_point
  	@upper_end_point = upper_end_point		

  	# @is_valid_or_not = nil
  end

  private

  def is_valid?
  	if @lower_end_point <= @upper_end_point
  		self.is_valid_or_not = true
  	end

  	return self.is_valid_or_not
  end  
end


# module MyRange
#   def total_numbers(lower_end_point, upper_end_point)
#   	puts (lower_end_point..upper_end_point).count
#   end
# end

class ClosedRange < Range
  # include MyRange

  def list_numbers
  	if is_valid?  	  
  	  puts (@lower_end_point..@upper_end_point).to_a.to_s
  	else
  	  puts 'Invalid Range'
  	end
  end
end

closed_range = ClosedRange.new(5, 10)
closed_range.list_numbers

puts closed_range.is_valid_or_not

closed_range.is_valid_or_not = false

puts closed_range.is_valid_or_not

class OpenRange < Range
  def list_numbers
  	if is_valid?  	  
  	  open_arr = (@lower_end_point..@upper_end_point).to_a
	  open_arr.delete(@lower_end_point)
	  open_arr.delete(@upper_end_point)
	  puts open_arr.to_s
  	else
  	  puts 'Invalid Range'
  	end
  end
end

# closed_range.total_numbers(closed_range.lower_end_point, closed_range.upper_end_point)

# open_range = OpenRange.new(5, 10)
# open_range.list_numbers

# invalid_range = ClosedRange.new(5, 3)
# puts  invalid_range.is_valid?
# invalid_range.list_numbers
```

### 4. Một số bài tập cơ bản

* xử lí array & string

```
input = ['Linh', 'Thanh']
## output = 'Hi Linh, Thanh! Welcome to Ruby on Rails class'
```

* Đếm số chữ số của 1 số

* Tìm những phần tử chung của 2 array ( không sử dụng built in method )

* Tìm chuỗi đảo ngược của 1 chuỗi kí tự ( không sử dụng built in method )

* Mini game Dự đoán số. Người dùng sẽ nhập một con số, máy tính sẽ đưa ra thông điệp con số chính xác / nhỏ hơn / lớn hơn so với con số ban đầu

* In ra bảng cửu chương sử dụng nested loop