Một số bài tập Ruby:

**1. Cơ bản**

Đoạn code đưới đây đầu ra là gì
```
#1.1
puts "unicorn".reverse()

#1.2
puts :unicorn.reverse()

#1.3
[:a, :b, :c].include?(:a)

#1.4
["Too", "Weird", "To", "Live,", "Too", "Rare", "To", "Die"].join(" ")

#1.5
[2, 4, 6, 8].map { |number| number ** 2 }

#1.6
[2, 4, 6, 8].map do |number|
  number ** 2
end

#1.7
warty_newt = { "type" => "Amphibian", "diet" => "Carnivore", "life_span" => "25 years" }
warty_newt["type"]

#1.8
warty_newt = { type:  "Amphibian", diet: "Carnivore" }
warty_newt[:type]

#1.9
warty_newt = { "type" => "Amphibian", "diet" => "Carnivore", "life_span" => "25 years" }
warty_newt["weight"] = "0.3 ounces"

#1.10
snowy_owl = {
  "type"=>"Bird",
  "diet"=>"Carnivore",
  "life_span"=>"10 years"
}
snowy_owl.select do |key, value|
  key == "type"
end

```

**2. Array**

2.1. Sự khác nhau trong 2 ví dụ dưới là gì?

```
# Example #1:
my_array = [10, 20, 30]
my_array[0] = "bob"
my_array #=> ['bob', 20, 30]

# Example #2:
another_arr = [10, 20, 30]
another_arr.map {|num| num == 10 ? "bob" : num} #=> ['bob', 20, 30]
```

2.2 
```
colors = ['red', 'violet', 'blue']
```

Từ Array colors hãy tạo ra array mới
```
[['red', 1], ['violet', 2], ['blue', 3]]
```

2.3. Cho 2 số tự nhiên a và b (a<b). Viết hàm để tạo ra array gồm các số chia hết cho 3 hoặc 5 trong khoảng từ a đến b


2.4. Cho Array

```
blockbusters = [['will smith', 'i am legend'], ['brad pitt', 'fight club'], ['frodo', 'the hobbit']]
```

Hãy tạo ra hash
```
{"will smith" => "i am legend", "brad pitt" => "fight club", "frodo" => "the hobbit"}
```

2.5. Cho 2 array

```
first = ["cool", "busta", "odb"]
second = ["puffy", "cool", "busta"]
```
Tạo Array chứa các phần tử của array đầu tiên nhưng không chứa các phần tử của array thứ hai

**3. Hash**

3.1 
```
people = [
  {:name => "bob", :age => 42},
  {:name => "frank", :age => 13}
]
```

Tạo một array có các name của people đặt trong array. Kết quả sẽ là: ["bob", "frank"]


3.2
```
cities = {
  santa_cruz: "chill",
  new_york: "intense"
}
```
Từ cities hash ở trên hãy in ra:
```
"santa_cruz is chill"
"new_york is intense"
```

3.3
```
movie = {
  "dude" => [],
  "where's" => "",
  "my" => {},
  "car" => Object.new
}
```

Từ hash trên hãy in ra chuỗi string "dude where's my car".

3.4
```some_hash = {a: 123, b: 456}```

Chuyển đổi some_hash thành ``` [[:a, 123], [:b, 456]] ```

3.5
```
h1 = {surfing: "fun"}
h2 = {rock_climbing: "scary"}
```
Từ h1 and h2 to construct the following hash: ```{:surfing => "fun", :rock_climbing => "scary"}```

**4. Class**

4.1
Giải thích / đọc hiểu doạn Code dưới đây
```
class Dog
  def initialize
    @bark = "ruff ruff"
  end

  def speak
    "I like to #{@bark}"
  end
end

fido = Dog.new
puts fido.speak()
```

4.2
Out put của đoạn Code dưới đây
```
class Computer
  def initialize
    @sound = "beep beep"
  end

  def self.about
    "Sometimes I go #{@sound}"
  end
end

p Computer.about
```

4.3
Đoạn code dưới đây in ra gì
```
class Chair
  AGE = "been around the block"
  def self.about
    "I'm old and I've #{AGE}"
  end
end

p Chair.about
```

4.4
Đoạn code dưới đây sẽ cho ra output như thế nào

```
class Person
  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  def full_name
    "#{@first_name} #{@last_name}"
  end
end

class Doctor < Person
  def full_name
    "Dr. #{super}"
  end
end

dr_phil = Doctor.new("Phil", "McGraw")
p dr_phil.full_name
```

4.5
module & class

```
module Purr; end
class Cat
  include Purr
end
```
