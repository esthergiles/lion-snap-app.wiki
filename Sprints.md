_**EDIT: After this sprint, we ran out of free Azure credits and decided to merge our app over to Heroku. We are now using ClearDB for storage and Heroku for hosting. Heroku's automatic deployment is used for CD. We learned a lot from this sprint!**_ 😬

A sprint is a short, time-boxed period when a scrum team works to complete a set amount of work. Sprints are at the very heart of scrum and agile methodologies, and getting sprints right will help your agile team ship better software with fewer headaches.  

## TEAM SPRINT REVIEW (PRODUCT DEMO)
### System Architecture (Blueprint)
* **User** >>_interacts with a_ >> 

    * **Web Browser UI** >> _Which communicates with a_ >> 

        * **Azure  MySQL Flexible Server** >> _which makes requests to a_ >> 

            * **Azure MySQL Database**
### Front-End Infrastructure
This is what the user will interact with to submit reservations. <br>Right now, this is just a basic one field form focusing on getting the data to go full circle. <br>We will add more features in the next sprint.

1.  [index.php](https://github.com/esthergiles/lion-snap-app/blob/master/index.php)
```html  
<form action="print.php" method="post">
        Enter your name: 
        <input type="text" name="name"/>
        <input type="submit" name="SubmitButton"/>
        </form> 
```
Form action goes to the file location, to the 'print.php' file by using the superglobal POST method. Form data is then entered under the variable "name" and submitted while passing on the data values to print.php in sessions. <br> <br>
2. **Connecting the HTML to PHP**
```php
$new_name = $_POST['name'];
```
Calling the superglobal 'name' data in sessions and setting it equal to a local variable in print.php. <br><br>
3. Samantha also put work into laying the groundwork for our actual interface. <br>The code for this has not been merged with master branch, but it can be found in the [5-form-input branch](https://github.com/esthergiles/lion-snap-app/tree/5-form-input).
<br>![](https://media.discordapp.net/attachments/953075315645755414/956957053233004664/379EA83A-BFAE-411F-B849-A647A3E9007E.jpeg?width=351&height=468)
![](https://media.discordapp.net/attachments/953075315645755414/956957099215183872/998D8747-6207-4358-890C-FA37A259F505.jpeg?width=351&height=468)

### Back-End Infrastructure
1. **Connecting to the DB** [print.php](https://github.com/esthergiles/lion-snap-app/blob/master/print.php)
```
mysqli_real_connect($conn, $host, $username, $password, $db_name, 3306, NULL, MYSQLI_CLIENT_SSL);
```
Establishing the database connection. <br> <br>
2. **Print from DB** [print.php](https://github.com/esthergiles/lion-snap-app/blob/master/print.php)
```
printf("Names Entered: \n");
$res = mysqli_query($conn, 'SELECT * FROM Test2 ');
while ($row = mysqli_fetch_assoc($res))
{
    echo $row['EnteredName']. "<br>";
}
```
Selects database Test2 query of everything by using the '*'. Then prints out the 'EnteredName' variable in the database and displays it. <br> <br>
3. **Insert into DB** _(Not working yet)_ <br>[print.php](https://github.com/esthergiles/lion-snap-app/blob/master/print.php)
<br> _We have been able to insert hardcoded data into the database from the PHP file and then read it back to the screen. The data has been persistent so we know it is being recorded. We are having issues grabbing input from the user and passing it to the database._
<br> This snippet of code would be used to take the input from the user in index.php and send it to the database. 
* The input would be stored in variable $new_name.
* Test2 is the table name
* EnteredNames is the field in the table.
* $conn is the database connection variable
```
//Create an Insert prepared statement and run it

if ($stmt = mysqli_prepare($conn, "INSERT INTO Test2 (EnteredName) VALUES (?)")) {
mysqli_stmt_bind_param($stmt, 'ssd', $new_name);
mysqli_stmt_execute($stmt);
printf("Insert: Affected %d rows\n", mysqli_stmt_affected_rows($stmt));
mysqli_stmt_close($stmt);
}
```
4. **Closing Database Connection** [print.php](https://github.com/esthergiles/lion-snap-app/blob/master/print.php)
```
mysqli_close($conn);
```
Closes the database connection. Not doing so can overload the database and then crash the program. <br> <br>
5. **Back-End components?** Maybe that's the word for it? I dunno...the servers we are running everything on.
![components](https://user-images.githubusercontent.com/47467263/160168533-7a0a94ee-321b-4568-8b7f-458dc223a488.JPG)
* **Lionsnapp App Service Plan:** This is the container in which the web application runs.<br> Our app is running on a Linux machine, with 1 VM, and set at the smallest scale possible. The App Service Plan can hold multiple apps.
* **Lionsnapp App Service:** This is the actual web application. When the app runs, it runs on all the VM instances configured in the App Service plan
* **Lionsnap-server:** This is the MySQL flexible server that is used to communicate with our database. This server can communicate with multiple databases.
* **LionSnap-VNet:** This is the Virtual Network that all our these services use to securely communicate with each other. This allows our application to access our database.

### CI/CD Build and Deployment Process
* To learn a little more about continuous integration and continuous delivery we opted to try out Github Actions and workflows.
* Each GitHub Actions workflow is triggered when a specified event occurs in the repository.
* We set up a workflow in [master_lionsnap.yml](https://github.com/esthergiles/lion-snap-app/blob/master/.github/workflows/master_lionsnap.yml) to deploy merged pull requests to the master branch to production.
```
on:
  push:
    branches:
      - master
```
* There are 2 jobs, build and deploy.
* Each of these jobs specifies a list of steps to follow to automate the build and deployment.
* For instance, build has a step for checking if the composer exists.
```
      - name: Check if composer.json exists
        id: check_files
        uses: andstor/file-existence-action@v1
        with:
          files: 'composer.json'
```
* deploy specifies where to
```
      - name: 'Deploy to Azure Web App'
        uses: azure/webapps-deploy@v2
        id: deploy-to-webapp
        with:
          app-name: 'lionsnap'
          slot-name: 'Production'
          publish-profile: ${{ secrets.AZUREAPPSERVICE_PUBLISHPROFILE_A521A05C636E4D5586A40F83CBBB9B38 }}
          package: .
```
### Next Up
1. Continue working on the insert command.
1. Create VM in azure on the same Virtual Network as the server and database to query the database and create tables.<br>We have been using PHP through our application to create tables right now because in order to communicate with the database you have to be on the same virtual network. This is janky, and we need a better option.
1. Create a test deployment container and workflow.
1. Incorporate the UI code into the master branch.







