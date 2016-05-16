### HTML
Là ngôn ngữ trình bày nội dung của mọi trang web. HTML có một cú pháp chung nhất:

```
<ten_tag> nội dung </ten_tag>
```

### Một số thẻ cơ bản

* Ví dụ 1: Các bạn có thể tạo 1 file ```.html``` và copy nội dung vào, rồi mở bằng browser, hoặc gán nội dung vào 1 page của simple pages hôm trước

```

<!-- Tell browser: Read this as html -->
<!DOCTYPE html>

<!-- Start HTML document -->
<html>

<!-- Thứ tự các tag đóng / mở cần đúng -->
<strong><i>Interesting! Right?</i></strong>

<!-- End HTML document -->
</html>

```

* Thẻ ```<head>```

```
<!-- Thẻ head chứa các nội dung của page, ví dụ: title -->
<head>
  <title>
     Testing Title, Interesting, right?
  </title>
</head>
```

* Thẻ ```<body>```

```
<!-- Chứa content của page -->
<body>
  <!-- Thẻ h1 .. h6 là thẻ headings, số càng nhỏ chữ càng to -->
  <h1> This is the first Heading </h1>
  <p> The first paragraph </p>
  <p> The second paragraph </p>
  <strong><i>Interesting! Right?</i></strong>
</body>
```

* Thẻ ``` <a> ``` và ``` <img> ```

```
<!-- a tag - Link to other url -->
<a href="http://www.colindao.wordpress.com">My Favorite Site!</a>

<!-- link to image url -->
<img src="http://s3.amazonaws.com/codecademy-blog/assets/ninja_zpsa5dbe37a.jpg" />

<!-- Click to image -->
<a href="colindao.worldpress.com">
  <img src="http://s3.amazonaws.com/codecademy-blog/assets/ninja_zpsa5dbe37a.jpg" />
</a>
```

* List
```
<!-- ordered list (theo thứ tự) -->
<ol>
  <li>Motor</li>
  <li>Car</li>
  <li>Bicycle</li>
</ol>

<!-- unordered list -->
<ul>
  <li>Motor</li>
  <li>Car</li>
  <li>Bicycle</li>
</ul>
```

* Example 1: Simple About Page
 • Include your avatar
 • Link to your facebook, your blog
 • Your name and email address, Phone number

* Inside CSS Style

```
<ol style="background-color: yellow">
  <li>The Hawthorn Football Club</li>
  <li>San Franscisco 49ers</li>
  <li>Barcelona FC</li>
</ol>
```

* Table

```
<table> <!-- Declare table -->
  <thead> <!– heading for each column -->
    <tr> <!-- Declare table rows -->
      <th>Famous Monster</th> <!-- declare table header cell -->
      <th>Birth Year</th>
    </tr>
  </thead>

  <tbody> <!-- Table body -->
    <tr>
      <td>King Kong</td> <!-- declare table standard cell -->
      <td>1933</td>
    </tr>
  </tbody>  
</table>
```

* Example 2: Tạo Page Images cho simple pages của buổi hai
 
  * Table images gồm nhiều cột, nhiều colum
  * Mỗi cell là 1 clickable image ( click image -> link image )
  * Border: dash 
  ...


#### Phụ lục 1: Form tags ( sẽ dùng nhiều cho Rails form view )

```
<!DOCTYPE html>

<html lang="en">
	<head>
		<meta charset="utf-8">
		<link rel="stylesheet" href="css/form_demo_style.css" />
		<title> Demo Html5 Form </title>
	</head>	

	<body>
		<p> Hello! </p>
		<form id="myform">
			<label for="date-input">please chooes a date</label>
			<input type="date" id="date-input"/>
			</br>
			<br/>		
			<label for="time-input">please chooes a time</label>
			<input type="time" id="time-input"/>
			</br>
						<br/>
			<label for="month-input">please chooes a month</label>
			<input type="month" id="month-input"/>
			</br>
						<br/>
			<label for="month-input">please chooes a week</label>
			<input type="week" id="week-input"/>
			</br>
						<br/>
			<label for="range-input">Range</label>
			<input type="range" id="range-data" min="1" max="10"/>
			<br/>
						<br/>
			<label for="color-input">Color</label>
			<input type="color" id="color-data"/>
			<br/>
						<br/>
			<label for="search-data">Search: </label>
			<input type="search" id="search-data" placeholder="Enter search term" />
			<br/>
						<br/>
			<label for="tel-data">Telephone: </label>
			<input type="tel" id="tel-data" required />
			<br/>			
						<br/>
			<label for="email-data">Email: </label>
			<input type="email" id="email-data" required />
			<br/>
						<br/>

			<label for="list-data">Data list: </label>
			<input type="text" list="myDataList"/>
			<datalist id="myDataList">
				<option label="Mr" value="Mr."></option>
				<option label="Mrs" value="Mrs."></option>
				<option label="Ms" value="Ms."></option>
			</datalist>
			<br/>
						<br/>		

			<label for="progress-data">Data list: </label>
			<progress value="5" max="20" id="progress-data"></progress>
						<br/>
						<br/>					

			<label for="meter-data">Meter: </label>
			<meter id="meter-data" min="10" max="100" value="50" low="20" high="70" optimum="50"></meter>
						<br/>
						<br/>											
			<input type="submit" value="Submit" />
		</form>


		<!-- input outside the form but tide to the form -->
		<label for="outsideText-data">other text: </label>
		<input type="text" id="outsideText-data" form="myform" />
	</body>

</html>

```
