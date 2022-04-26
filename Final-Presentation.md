# [Meet the Team](https://github.com/esthergiles/lion-snap-app/wiki/Meet-The-Team)
# Why behind the product
* What is SNAP?
* Why did we want to build an online resource?
    * Safety on campus
    * International students
    * Scheduling a future request in case of no service or in a public space like the library or class.
    * Weather
    * Escort Safety > user would be logged in with their UNA portal.
# Current System:
![image](https://user-images.githubusercontent.com/89217674/165360304-5b28ab66-de70-4c12-acec-42c525e983fd.png)
# Our Application:
![image](https://user-images.githubusercontent.com/89217674/165360701-de65fcf6-16cf-4d26-a247-af60928d3bfb.png)
![image](https://user-images.githubusercontent.com/89217674/165364381-7b9c65fe-d145-4fd7-ad03-aa404a9fbeb9.png)



# Our Application
## [Demo working prototype](https://lionsnap.herokuapp.com/) (walk through a scenario)

## Where is everything deployed?
1. Both the front end and the ClearDB database are on Heroku.
## Functionality
**As a ** Student I **Enter email address ** To view my reservations.
+++ Show the data in the DB
From here the Student could manage their reservation.
# Under the Hood
![image](https://user-images.githubusercontent.com/89217674/165384741-645194cb-0615-4d86-94a1-eeed4ef1b1b2.png)

The code for this view all requests function is located on [manage.php](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/manage.php#L61-L68)
* Notice the form action is sending the data with id email to [display_requests.php](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L1-L8) via a POST.
* The data is assigned to a variable named [$search and used to perform a sql query](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L5-L6) .
* The query data is then stored in a variable [$result](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L7).
* To display the results to the screen:
    * First, a [table and header](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L81-L93) are printed using HTML
    * Then a [php while loop](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L94-L118) is used to cycle through the $results variable and print data.
* Notice the [edit and delete icons](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L109-L110) are actually anchor tags that pass the id of the table row into the URL string to
    * [update.php](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L109-L110)
    * [delete.php](https://github.com/esthergiles/lion-snap-app/blob/5c5a00177191adad4d9641038cdba3851d95c7bf/display_requests.php#L109-L110)
# Repository
* [Wiki pages](https://github.com/esthergiles/lion-snap-app/wiki)
* [Issue Cards](https://github.com/esthergiles/lion-snap-app/issues)
* [Pull Requests](https://github.com/esthergiles/lion-snap-app/pulls)
* [Project Board](https://github.com/esthergiles/lion-snap-app/projects/1)
* [Sprint 3](https://github.com/esthergiles/lion-snap-app/wiki/Sprint-3:-The-Future)
* [Our Dev Process](https://github.com/esthergiles/lion-snap-app/wiki/Technologies-Being-Used#repository--development-process)
* [Other Stories and Adversities](https://github.com/esthergiles/lion-snap-app/wiki/Other-Stores-&-Adversities)