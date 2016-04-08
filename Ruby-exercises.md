1. Đếm số chữ số của số tự nhiên N

2. Lập trình thuật toán Fibonacci

3. Tìm phần tử chung của 2 Array

4. Tìm các chữ cái bị trùng lặp trong chuỗi string

5. Tạo chuỗi đảo ngược của một chuỗi string

6. Phân tích 1 số thành tích của các số nguyên tố

7. Với 2 số tự nhiên N và M, viết chương trình in ra các số từ N -> M ( giả sử N < M), và
 * Với các số chia hết cho 3 --> in ra Fizz
 * Với các số chia hết cho 5 --> Buzz
 * Với các số vừa chia hết cho 3, vừa chia hết cho 5 --> FizzBuzz

 Example test cases:
```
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
```

8. Viết test + code
```
# Định nghĩa các loại Range dưới đây

	- ClosedRange.new(1, 3) #=> lower_end_point: 1, upper_end_point: 3 ([1, 3])
	- HalfClosedRange.new(1, 3) #=> [1, 3)
	- OpenRange.new(1, 3) #=> (1, 3) 
	- HalfOpenRange(1, 3) #=>  (1, 3]

# 1 số Test cases khi initialize

	- [3, 1] #=> raise error
	- [3, 1) #=> raise error
	- (3, 1) #=> raise error
	- (3, 1] #=> raise error

# 1 số methods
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