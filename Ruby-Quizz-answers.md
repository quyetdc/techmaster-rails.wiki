```
colors = ['red', 'violet', 'blue']

colors.each_with_index { |val, index| colors[index] = [val, index+1]}

puts colors.to_s


puts " -------- "

def boiso a, b
  results = []
  (a..b).each do |num|
    results << num if (num % 3 == 0) || (num % 5 == 0)
  end

  results
end

puts (boiso 1, 10).to_s

puts ' -------- '

blockbusters = [['will smith', 'i am legend'], ['brad pitt', 'fight club'], ['frodo', 'the hobbit']]

hash_result = Hash.new

blockbusters.each do |arr|
 hash_result[arr[0]] = arr[1]
end

puts hash_result


puts ' --------- '

first = ["cool", "busta", "odb"]

second = ["puffy", "cool", "busta"]


ret = []
first.each { |i| ret << i unless second.include? i }

puts ret.to_s

puts ' ----- '

people = [
  {:name => "bob", :age => 42},
  {:name => "frank", :age => 13}
]

arr = []

people.each do |hash|
  arr << hash[:name]
end

puts arr.to_s

puts  ' ----- '


movie = {
  "dude" => [],
  "where's" => "",
  "my" => {},
  "car" => Object.new
}

puts movie.keys.join(" ")

puts ' ------- '

some_hash = {a: 123, b: 456}
ret = []
some_hash.each do |key, value|
  ret << [key, value]
end

puts ret.to_s


puts ' ----- '


h1 = {surfing: "fun"}
h2 = {rock_climbing: "scary"}

puts h1.merge h2


puts ' ----------- '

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

puts ' ---- '

class Computer
  def initialize
    @sound = "beep beep"
  end

  def self.about
    "Sometimes I go #{@sound}"
  end
end

p Computer.about

puts ' ------  '

class Chair
  AGE = "been around the block"
  def self.about
    "I'm old and I've #{AGE}"
  end
end

p Chair.about


puts ' ------- '

class Person
  def initialize(first_name, last_name)
    @first_name = first_name
    @last_name = last_name
  end

  def full_name
    "#{@first_name} #{@last_name}"
  end
end

module Name
  def name_with_country name, country
    name + ' is living in ' + country
  end
end


class Doctor < Person
  include Name
  def full_name
    super
  end
end


dr_phil = Doctor.new("Phil", "McGraw")
p dr_phil.name_with_country dr_phil.full_name, 'Vietnam'


puts ' ---- '

class FizzBuzz
	def initialize(a, b)
		if a < b
			@smaller = a
			@bigger = b
		else
			@smaller = b
			@bigger = a
		end 
	end
	

	def fizz_buzz
		puts "smaller: #{@smaller}"
		puts "bigger: #{@bigger}"
		arr = []
		(@smaller..@bigger).each do |number|
			if number % 3 == 0 && number % 5 == 0	
				arr << "FizzBuzz" 
			elsif number % 3 == 0
				arr << "Fizz" 
			elsif  number % 5 == 0
				arr << "Buzz"
			else
				arr << number
			end
		end

		arr
	end
end

fizz_buzz = FizzBuzz.new(2, 50)
p fizz_buzz.fizz_buzz

p ' ----- '


class Range
	def initialize(a, b)
		@smaller = a
		@bigger = b
	end

	def is_valid?
		return false if @smaller > @bigger
	end	

	def get_all_points
	    	if is_valid?	
			(@smaller..@bigger).to_a
		end
	end
end

class ClosedRange < Range
	def contains_range(range)
	end

	def overlaps_range(range)
	end
end

class OpenRange < Range
	def get_all_points
	    	if is_valid?	
			ret = supper
			ret.delete(@smaller)
			ret.delete(@bigger)
			ret
		end
	end
end

class HalfClosedRange < Range
end
```