### 1. Bài tập Ruby cơ bản

* Tìm những phần tử chung của 2 array ( không sử dụng built in method )

* Mini game Dự đoán số. Người dùng sẽ nhập một con số, máy tính sẽ đưa ra thông điệp con số chính xác / nhỏ hơn / lớn hơn so với con số ban đầu

* In ra bảng cửu chương sử dụng nested loop

### 2. Ruby Rspec

* Vì chúng ta sẽ dùng gem ```rspec``` để test code Ruby & Rails thay vì dùng Ruby Unit test
Các bạn tham khảo thêm về [RSpec](http://rspec.info/)

* Cài đặt gem rspec
```
gem instal rspec
```

* Bài toán của chúng ta là phân tích 1 số thành tích các số nguyên tố, và bái toán tính tích của hai số tự nhiên

* Tạo file ```multiple``` và ```multiple.rspec```, đặt trong cùng một thư mục

* Code
```
# multiple.rb

class Multiple
end

# multiple_rspec.rb
require_relative 'multiple'

describe "Multiple" do
  before do
    @multiple = Multiple.new() ## initialize Multiple object
  end

  describe "function list multiples of 3" do
    it "normal range" do
      results = @multiple.list_multiples(3, [5, 10]) ## 3: so chia, [5, 10]: range, can duoi 5, can tren 10
      expect(results).to eql([6, 9])
    end

    it "empty range" do
      results = @multiple.list_multiples(3, [])
      expect(results).to eql([])
    end

    it "invalid range" do
      results = @multiple.list_multiples(3, [10, 5])
      expect(results).to eql("invalid range")
    end
  end
end
```

* Tạo file ```factorize``` và ```factorize.rspec```, đặt trong cùng một thư mục

* Code

```
# factorize_rspec.rb

require_relative 'factorize'

RSpec.describe Factorize do
  describe 'valid input' do
    it 'when 2' do
      fact = Factorize.new(2)
      expect(fact.factorize).to eql([2])
    end

    it 'when 3' do
      fact = Factorize.new(3)
      expect(fact.factorize).to eql([3])
    end

    it 'when 4' do
      fact = Factorize.new(4)
      expect(fact.factorize).to eql([2, 2])
    end

    it 'when 10' do
      fact = Factorize.new(10)
      expect(fact.factorize).to eql([2, 5])
    end

    it 'when 11' do
      fact = Factorize.new(11)
      expect(fact.factorize).to eql([11])
    end

    it 'when 12' do
      fact = Factorize.new(12)
      expect(fact.factorize).to eql([2, 2, 3])
    end

    it 'when 60' do
      fact = Factorize.new(60)
      expect(fact.factorize).to eql([2, 2, 3, 5])
    end
  end

  describe 'invalid input' do
    it 'when negative' do
      expect { Factorize.new(-1) }.to raise_error()
    end

    it 'too large' do
      expect { Factorize.new(1001) }.to raise_error()
    end
  end
end
```

```
# factorize.rb

require 'prime'

class Factorize
  def initialize(n)
    raise 'number must be greater than 1' if n < 2
    raise 'number must be smaller than 1000' if n > 1000

    @number = n
    @factorized_arr = []
  end

  def factorize
    while @number != 1 do
      (2..@number).to_a.each do |n|
        next unless Prime.prime?(n)

        if @number % n == 0
          @number = @number / n
          @factorized_arr << n
          break
        end
      end
    end

    return @factorized_arr
  end
end

```

#3. Một số bài tập

```
Exercise 1:

	Viet chuong trinh in ra cac so tu N - M
	Với các số chia hết cho 3 --> in ra Fizz
	Với các số chia hết cho 5 --> Buzz
	Với các số vừa chia hết cho 3, vừa chia hết cho 5 --> FizzBuzz

	Example test cases:

	- N = 1, M = 1 
	  --> fizz_buzz(1, 1) #=> 1
	- N = 1, M = 3 
	  --> fizz_buzz(1, 3) #=> 1, 1, Fizz
	- N = 3, M =  5
	  --> fizz_buzz(3, 5) #=> Fizz, 4, Buzz
	- N = 1, M = 15
	  --> fizz_buzz(1, 15) #=> 1, 2, Fizz, 4 Buzz, Fizz, 7, 8, Fizz, Buzz, 11, Fizz, 13, 14, FizzBuzz
	- N = 3, M = 1
	  --> fizz_buzz(3, 1) #=> raise error
	- N < 1 #=> raise error
	- N = 98, M = 105 (ignore các số > 100)
	  --> fizz_buzz(98, 105) #=> 98. Fizz, Buzz


Exercise 2:

	Range (Định nghĩa ít nhất 2 loại Range)

	- ClosedRange.new(1, 3) #=> lower_end_point: 1, upper_end_point: 3 ([1, 3])
	- HalfClosedRange.new(1, 3) #=> [1, 3)
	- OpenRange.new(1, 3) #=> (1, 3) 
	- HalfOpenRange(1, 3) #=>  (1, 3]

	- [3, 1] #=> raise error
	- [3, 1) #=> raise error
	- (3, 1) #=> raise error
	- (3, 1] #=> raise error

	- get_all_points
		+ ClosedRange.new(1, 3).get_all_points() #=> 1, 2, 3
		+ HalfClosedRange.new(1, 3).get_all_points() #=> 1, 2
		+ OpenRange.new(1, 3).get_all_points() #=> 2
		+ HalfOpenRange.new(1, 3).get_all_points() #=> 2, 3

	- contains_range
		[2,5) doesn't contain [3,10)
		[3,5) doesn't contain [2,4)
		[2,10) contains [3,5]
		[3,5] contains [3,5) 	
	
	- overlaps_range (có phần tử chung)
		[2,5) doesn't overlap with [7,10)
		[2,10) overlaps with [3,5)
		[3,5) overlaps with [3,5)
		[2,5) overlaps with [3,10]
		[3,5) overlaps with (2,10)

```