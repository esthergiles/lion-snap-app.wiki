## Front End 
The app will utilize HTML, CSS, and Bootstrap for front-end appearance.
** TODO: Add Mockup **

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
The app will utilize a database in SQL server for storage. Queries will be written in PHP and the database will be located on Azure's cloud service.
** TODO: Add table Schema **

## Hosting
The app and database will both be hosted on Azure utilizing team members' free student credits. 
Web app will be accessible [here. 🚀  ](https://lionsnapapp.azurewebsites.net/) 

## Repository & Development Process
This project code and information is located [here](https://github.com/esthergiles/lion-snap-app). 👀  

**Our development process when interacting with the repository will be as follows:**
1. An issue card with necessary details and test cases will first be created and assigned to a team member.
1. The team member will checkout a new branch associated with an issue card and make requested changes in their local environment. 
1. That test code will then be pushed back to the repository where it will be reviewed, tested, and approved by another team member. 
1. Once the code has been approved, it will be merged into the master branch and the testing branch and the corresponding issue closed.
1. Github workflow will deploy the code to Azure so that edits can be seen live on app.

*Since our workflow automatically deploys to our live URL, during development, code will only be pushed to the main branch if it has been tested locally and verified first.*

## Tools
* Github
* Github Desktop
* IDE (like Visual Studio Code, if you hate your life Vim, and if you have transcended us mere mortal coders a basic text editor)
* Azure for hosting
* XAMP for creating a local web server for testing during development
* PHPMyAdmin for creating a local Database to test queries during development
* Undecided: Some kind of Testing software?