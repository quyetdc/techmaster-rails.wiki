For external resources, we should places them inside the directory ```vendor/assets```

The first thing, is to copy your template into ```vendor/assets``` directory, and create new ```.scss``` and ```.js``` files to includes your resources

Example:
* I copy all css resources to ``` vendor/assets/stylesheets ```, and create a new file called ``` book_template.css.scss```
```
# vendor/assets/stylesheets/books_template.css.scss
/*
 *= require bootstrap
 *= require bootstrap-slider
 *= require color
 *= require component
 *= require jquery.bxslider
 *= require responsive
 *= require shortcode
 *= require style
 *= require themetypo
 *= require widget
 */
```

* Then, I do the similar things for js resources. I copy all js resources files to ``` vendor/assets/javascripts ``` and create new file

```
# vendor/assets/resoures/book_template.js
//= require bootstrap.min
//= require bootstrap-slider
//= require classie
//= require functions
//= require jquery.bxslider.min
//= require jquery.counterup.min
//= require jquery.dlmenu
//= require modernizr.custom
//= require waypoints.min

```
 * Next, we need to include these files in our main application files
```
# app/assets/stylesheets/application.css
/* 
 *
 *= require books_template
 *= (and many other files) 
 */

```

```
# app/assets/javascripts/application.js
//= require jquery
//= require jquery_ujs
//= require turbolinks
//= require books_template.js
//= require_tree .
```

* We will need to copy necessary images to ```vendor/images/ ``` and change the images we use in css and in view files

```
.some-class {
   background: image-url('some-image') center center;
}
```

```
<%= image_tag 'some-image' %>
```

also, don't forget to configure the ```application.rb``` to load these images files when precompiling

```
# config/application.rb
config.assets.precompile += %w(*.png *.jpg *.jpeg *.gif)

```

- Add fonts heroku

+ Add fonts -> app/assets/fonts
+ Add this to assets configuration
Rails.application.config.assets.precompile << /\.(?:svg|eot|woff|ttf)$/

+ Add this to your application.scss
```

@font-face {
  font-family: "Atlassian Icons";
  src: font-url( asset-path("atlassian-icons.eot") );
  src: font-url( asset-path("atlassian-icons.woff") ) format("woff"),
  font-url( asset-path("atlassian-icons.ttf") ) format("truetype"),
  font-url( asset-path("atlassian-icons.svg") ) format("svg");
  font-weight: normal;
  font-style: normal;
}
```
