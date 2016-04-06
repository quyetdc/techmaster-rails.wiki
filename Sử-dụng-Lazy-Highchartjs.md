**[Ví Online](/quyetdc/techmaster-rails/wiki/Yêu-cầu-của-dự-án-Ví-Online)**

Để thể hiện được mức độ chi - tiêu theo từng tháng, chúng ta sẽ sử dụng tới một thư viện JS support biểu đồ, và đó là [highchartjs](http://www.highcharts.com/demo)

![](https://github.com/quyetdc/techmaster-rails/blob/master/images/highchartjs.png)

Chúng ta sẽ sử dụng gem [lazy-highchart](https://github.com/michelson/lazy_high_charts/blob/master/spec/dummy_rails/README.md)

```
# Gemfile
# ...

gem 'lazy_high_charts'

# ...
```

```
# app/assets/javascripts/application.js
# ...
//= require highcharts/highcharts
//= require_tree .
```

```bundle install ``` như vậy chúng ta đã add xong thư viện vào project!

**Tạo Chart**

```lazy-highchart ``` cho phép chúng ta setup các thông số cho highchart thông qua biến hằng trong controller

```
class PagesController < ApplicationController
  def welcome
    @chart = LazyHighCharts::HighChart.new('graph') do |f|
      f.title(text: "Population vs GDP For 5 Big Countries [2009]")
      f.xAxis(categories: ["United States", "Japan", "China", "Germany", "France"])
      f.series(name: "GDP in Billions", yAxis: 0, data: [14119, 5068, 4985, 3339, 2656])
      f.series(name: "Population in Millions", yAxis: 1, data: [310, 127, 1340, 81, 65])

      f.yAxis [
                  {title: {text: "GDP in Billions", margin: 70} },
                  {title: {text: "Population in Millions"}, opposite: true},
              ]

      f.legend(align: 'right', verticalAlign: 'top', y: 75, x: -50, layout: 'vertical')
      f.chart({defaultSeriesType: "column"})
    end
  end
end
```

```
# app/views/pages/welcome.html.erb
<%= high_chart("dashboard", @chart) %>
```

BANG! vậy là chúng ta có được sample chart rất cool

**Gán dữ liệu cho biểu đồ**

Bài toán cơ bản đầu tiên là chúng ta cần vẽ biểu đồ ```thu - chi``` của từng tháng từ đầu năm tới tháng hiện tại

* Tạo mới trường ```issued_at:datetime``` cho ```incomes``` và ```costs```
* Cho phép user gán giá trị cho ```issue_at``` thông qua ```date_select``` helper
* Tạo ```TimeHelper``` class và ```include``` trong ```PagesController```. Trong helper đó chúng ta định nghĩa một hàm lấy tên của các tháng từ đầu năm tới hiện tại, để hiển thị ở ```trục x``` của biểu đồ

```
@chart = #...
            f.xAxis(categories: this_year_months)
         #...
```

* Tính toán incomes cho từng tháng từ đầu năm tới hiện tại, và gán các giá trị vào một mảng. Sử dụng [Date class](http://ruby-doc.org/stdlib-2.3.0/libdoc/date/rdoc/Date.html) để tìm ngày đầu tiên và ngày cuối cùng của từng tháng, tính toán tổng sử dụng Active Record query

```
Income.where("? < issued_at AND issued_at < ?", first_day_of_month, last_day_of_month).sum(:amount)
```

* Update các thiết lập của chart trong ``` PagesController#welcome```

```
class PagesController < ApplicationController
  include IncomesHelper
  include CostsHelper
  include TimeHelper

  def welcome
    current_month = Time.now.month
    this_year_months = months_until_now

    @chart = LazyHighCharts::HighChart.new('graph') do |f|
      f.title(text: "Your Finance This Year")
      f.xAxis(categories: this_year_months)
      f.series(name: "Incomes", data: months_incomes((1..current_month).to_a))
      f.series(name: "Costs", data: months_costs((1..current_month).to_a), color: '#FF0000')
      f.yAxis [
                  {title: {text: "Amount in USD", margin: 70} }
              ]

      f.legend(align: 'right', verticalAlign: 'top', y: 75, x: -50, layout: 'vertical')
      f.chart({defaultSeriesType: "column"})
    end
  end
end
```

**Tạo pie chart**
So với ```graph```, ```pie chart``` có một chút thay đổi trong ```params chart```
ví dụ pie chart trong dự án

```
   _ics = Income.joins(:categories)
               .where('incomes.issued_at > ? AND incomes.issued_at < ?', first_moment_of_month, last_moment_of_month)
               .select('categories.name as category_name, incomes.amount as income_amount')
               .group('categories.name')
               .sum('incomes.amount')
   
    # note: select trong câu lệnh trên trong trường hợp này không cần thiết
    
    # binding.pry
    # { next: 1000, shopping: 1000 }

    data = []

    _ics.each do |key, value|
      data << { name: key, y: value }
      # data truyền cho pie chart là một array của các hash, mỗi hash sẽ gồm 2 cặp key - value như trên
    end

    if data.count > 0
      @incomes_chart = LazyHighCharts::HighChart.new('pie') do |f|
        f.title(text: "Your Finance in #{params[:month]}, #{params[:year]}")
        f.series(name: "Incomes", data: data)

        f.legend(align: 'right', verticalAlign: 'top', y: 75, x: -50, layout: 'vertical')
        f.chart({defaultSeriesType: "pie"})
      end
    end
```
**Bonus**

Vì hệ thống ``` Ví online ``` có hệ thống user và categories. Nên khi query chúng ta chỉ lấy các giá trị do current_user  tạo, và thêm 2 dropdown box cho user chọn, ``` tháng - năm ``` và ``` category ``` 