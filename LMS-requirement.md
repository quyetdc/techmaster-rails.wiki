Mình có thêm 1 requirement dự án mới ở mức độ trung bình để các bạn luyện tập

We are going to create a web page for the new way of teaching - learning between teachers and students. The web needs to be deployed on Heroku and it should work well

The app should have UI similar to this
https://blackrockdigital.github.io/startbootstrap-sb-admin-2/pages/index.html
You can take a look at this

The app needs some functions like

* Allow Teachers to register / login / log out / edit profile, but need to be approved by admin so we can make sure that not everyone can be a lecturer.
* Allow Teachers to create courses. Course might have start date, end date, name, code, description, image, limited number of students. Image should be uploaded to cloud if possible.
* Allow Teacher to create classes / lessons, which should belongs_to a specific course. Each class should have name, a pdf / tutorial file, video url ...

* Allow Student to register / login / log out / edit profile as a student on our web page. With students views, permission on some actions will be hide / disabled both from front end and back - end ( by managing role - permission - type of user … )
* Allow Student to see which courses are available on the system if it has slots
* Allow Student to join a class. 

* The app should have fake but nice database in seeds file / or you create manually on your demo link
* If the app provide functions for discussion in each courses, and in each class ( a question might be available on class only, or on the courses ) should be welcome
* Functions like exercises / marks / attendance are welcome
* Function like Teachers create activities for each courses and notify to student will be welcome
*Anything you want to make the app better will be welcome

