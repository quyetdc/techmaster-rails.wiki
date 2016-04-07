Một số bài tập Ruby:

**Cơ bản**

1. Đoạn code đưới đây đầu ra là gì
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

2. 

**Array**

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

