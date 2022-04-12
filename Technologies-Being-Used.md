## Front End 
The app will utilize HTML, CSS, and Bootstrap for front-end appearance.

## Server-side
The app will utilize PHP as a server-side language to provide functionality and transmit data queries. 
* PHP is an acronym for "PHP: Hypertext Preprocessor"
* PHP is a widely-used, open source scripting language
* PHP scripts are executed on the server
* PHP is free to download and use
* PHP code is executed on the server, and the result is returned to the browser as plain HTML
* PHP files have extension ".php"
* PHP files can contain text, HTML, CSS, JavaScript, and PHP code like this:
```
<!DOCTYPE html>
<html>
<body>

<?php
echo "My first PHP script!";
?>

</body>
</html>
```
This app will use PHP to:
* Generate dynamic page content
* Collect form data
* Add, delete, modify data in your database
* Control user-access
* Encrypt data

## Storage
The app will utilize a ClearDB MySQL database on Heroku for storage. Queries will be written in PHP and the database will be located on ~~Azure's cloud service~~ ClearDB.
** TODO: Add table Schema **

## Hosting
The app and database will both be hosted on ~~Azure~~ Heroku.

_Note: We switched to Heroku midway due to a lack of free credits on Azure. Heroku was a lot simpler and way less of a headache to setup._

Web app accessible [here. 🚀  ](https://lionsnap.herokuapp.com/index.php) 

## Repository & Development Process
This project code and information is located [on the repository home page](https://github.com/esthergiles/lion-snap-app). 👀  

**Our development process:**
1. Create an issue card with details and test cases about the feature and assigned a team member.
1. Using a cloned up to date local repo...
1. Check out a new branch associated with an issue card and make changes in the local environment. 
1. Push the test code back to the repository so it can be reviewed, tested, and approved by another team member. 
1. Once approved, merge the test branch with the master branch and close the testing branch and issue.
1. Once the new code is in the master branch, ~~Github workflow will deploy the code to Azure~~ Heroku automatic deployments will build the code so that edits can be seen live. (This takes a minute or two)
1. Check out this video on how we used [Heroku Pipelines for CI/CD.](https://www.loom.com/share/a69c8e875ce64f1f8321d1c00428c479)

*Since our workflow automatically deploys to our live URL, during development, code should only be pushed to the main branch if it has been tested locally and verified first.*

## Tools
* [Github](https://www.github.com/)
* [Github Desktop](https://desktop.github.com/)
* IDE (like Visual Studio Code)
* ~~Azure~~ [Heroku](https://www.heroku.com/)
* ClearDB MySQL
* XAMP for creating a local web server for testing during development
* PHPMyAdmin for creating a local Database to test queries during development
* Undecided: If we need to use some other testing something?