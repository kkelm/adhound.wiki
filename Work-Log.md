## Week 1
2020-01-23
- Finished Exercise 1 - Had an issue with the wrong version of Tomcat, and needed to rollback 1 version. Created templates for the header and footer, and added a CSS file and my logo. (4 Hours)

2020-01-24
- Added a dependency for JSTL to the POM file, and finished watching the videos for week 1. (3 Hours)

## Week 2
2020-01-26
- Started writing the problem statement and the setup of the independent project by creating a GitHub repository and project in IntelliJ. (4 hours)

2020-01-27
- Setup the settings.xml with the properties for the dependencies in the POM file for the individual project. (1 Hour)

2020-01-28
- Added information about my Professional Development Presentation to the student repository.
- Working on Exercise 2 and need to calculate age. (2.5 Hours)

2020-02-01
- Create a user search method to search the sample database for users by first and last name. Added a doPost method to handle the post request. Still need to format the JSP. (5 Hours)
- Formatted the JSP layout (1 Hour)
- Improved the SQL select statement so 1 search term can be matched in 2 columns. Just need to Java Doc yet. (1 Hour)
- Refactored the UserData and SearchUser classes to reduce the amount of code, and finished Java Doc. (1.5 Hours)

## Week 3
2020-02-02
- Created a Database class, created an AdHound database, and worked on a method to run a SQL file that creates the tables for the database. (2 Hours)

2020-02-03
- Finished Week 3 Activites for Log4J and Activity 1, and watch the first 3 videos for Week 3. (4 Hours)

2020-02-04
- Finished Week 3 Activites for JUnit and watch the 4th video for Week 3. (2 Hours)
- Finished the 1st half and started work on the 2nd half of the Week 3 exercise. (3 hours)

2020-02-05
- Working on Week 3 Captcha exercise, and got the file to read via a BufferedReader and added the values to an ArrayList of integers. (2 Hours)
- Working on Week 3 Captcha exercise, and added tests for FileNotFound and array values match the same type. (1 Hour)

2020-02-07
- Worked on entering project information for AdHound into Jira. Created components in Jira which hold tasks that need to be done, along with some time estimates. Still need to enter information for database, web services, and more user account information. (3 Hours)

2020-02-08
- Worked on Week 3's Exercise and got the tests to pass. Just need to refactor if needed, run a couple more tests, and JavaDoc. (4 Hours)

## Week 4
2020-02-09
- Finished refactoring Week 3 Exercise due to the additional tests, and added a screenshot of the log and coverage information. (6 Hours)

2020-02-10
- Worked on mockups of the screen designs for AdHound, and started work on the project plan. (4 Hours)

2020-02-11
- Continued work on the project plan and uploaded the mockups and ERG to GitHub. (4 Hours)
- Put together a quick workflow. (1 Hour)
- Added user_roles table to the database, updated the ERG, and updated some screen designs. (3 Hours)

2020-02-13
- Worked on Week 4 Activity, continuing the activity by applying it to my project, and still laying out the login page. (6 Hours)
- Fixed the annotation for the user state by changing it to OneToOne. (1 Hour)

2020-02-15
- Update the user data DAO with a method to search for a user by ID. Ran into some dependency issues when writing the test, and fixed them. (2 Hours)
- Added the CRUD code to my project for Week 4's Exercise. Found out foreign key constraints can be a pain when you're trying to delete. Especially when you're buidling your own SQL file. (3 Hours)

## Week 5
2020-02-16
- Added a screenshot for Week 4 Exercise and JavaDoc'd the UserData DAO and its tests. Also wrote up a Weekly Reflection for Week 4. (1 Hour)

2020-02-17
-Started watching Week 5 videos and working on logging and tests. (4 Hours)

2020-02-18
- Fixed the logging for the tests because the log files weren't getting created in the the right directory. The property.filename wasn't getting referenced. (1 Hour)
- Created a UserRole class and refactored the UserData DAO so when a user is added to the database the user also gets assign a default role of Distributor. Also, JavaDoc'd the State and UserRole classes. (2 Hours)
- Created a CrudService service to handle the CRUD methods. It's not pretty, will need to refactor to make it more readable, and will have to add the other CRUD methods. (2 Hours)

2020-02-19
- Worked on the CRUD service to make the CRUD methods more generic, and applied it to the UserData DAO. (2 Hours)
- Reworked the CrudService so the CRUD methods can be separate from methods more specifc to a class. Also, created a registration form and tied it to the controller. (7 Hours)

2020-02-20
- Created an entity for locations and tied it to a user using @OneToMany and @manytoone, and created a test for the insert of a location. Need to create tests for the rest of location CRUD. (2 Hours)
- Created tests for CUD of user locations. The tests are based of a specific user's locations. (2 Hours)

2020-02-21
- Reworked the User and Location test to compare the whole entity instead of just a property. (3 Hours)

2020-02-22
- Fixed a Git commit issue that was caused by my adhound.log file being 700Mb. Which was probably from a loop I had in my Location test file. (2 Hours)
- Finished Week 6 Activities and Exercise, but had issues with changing the root MySQL password on AWS so I had to reintall MySQL on AWS. Got the independent project deployed, but still working on the Maven profiles. Also, I will need to start working on the View side of things this coming week. (7 Hours)

## Week 6
2020-02-27
- Worked on the layout for the main template and integrating Bootstrap and FontAwesome. (4 Hours)
- Touched up the responsiveness of the main template. (1 Hour)

## Week 7
2020-03-01
- Ran around in circles the past 2 days trying to figure out how to link my CSS, JS, and image file to my JSPs. (8 Hours)

2020-03-02
- Finish figured out the issue with the JS, CSS, and images not showing up in the JSP. It had to do with the servlet-mapping property in the web.xml. (4 Hours)

2020-03-03
- Worked on displaying all location for a specific user and formatting of the table for displaying the data. Also, reworked the web.xml so I don't need the servlet-mapping. (3 Hours)
- Updated the AdHound database with the lastest development version, and started on Week 7 Activity and Exercise. (2 Hours)

2020-03-04
- Working on Week 7 by watching the videos and applying it to my independent projects. (4 Hours)

2020-03-05
- Fixed the login issue by correctly the typo in the login form. I was using j_username for the password textbox. (2 Hours)
- Started implementing Hibernates validation to validate the user and typing it to the registration form. Currently the validation works, and just need to work on the displaying of the error messages. They are hidden on the registration form. (4 Hours)

2020-03-06
- Finished the Hibernate validation on the registration page. Just need to deploy to AWS. (2 Hours)

2020-03-09
- Worked on how to display an error message if an exsisting username is found during registration. Deployed Week 7's exercise to AWS. Still need to work displaying an error message for duplicate username. (5 Hours)
- Found a way to check duplicate usernames using the SQL constraint by casting ConstraintViolationException on the returned exception. (3 Hours)

## Week 8
2020-03-19
- Working applying Week 8's exercise to my project. Just having trouble with the business cycles JSON property coming through in the code. (6 Hours)

2020-03-21
- Worked on the authentication process to connect to PayPal. Fixed my JDK target version in IntelliJ, it was pointing to 1.7 causing an error with default methods. (7 Hours)

2020-03-22
- Created a service for PayPal with a method to get an access token. (1 Hour)
- Working on the test for subscribing. (3 Hours)

2020-03-23
- Week 8 worked on integrating PayPal by creating POJOs for the returned JSON, and created method to get an access token, plan/subscription, and a subscribe method that gets a URL to redirect the user to PayPal so they can pay for the subscription. (7 Hours)

## Week 9
2020-03-25
- Had to fix my POM because I was using the wrong Maven compiler. Worked on the return URL for when the user pays for the subscription. Need to work on adding and deleting a location before I deploy to AWS. (5 Hours)

2020-03-26
- Discovered the locations page was pulling up 1 users locations, added additional user authentication to get the user ID so the locations are user specific. (2 Hours)
- Created an add location form, and just need to get the front-end vadilation to show up because the CSS isn't changing. (2 Hours)

2020-03-27
- Fixed the problem with the error messages not displaying in the add location form. The JS at the bottom of the page needs to grab the form by an ID. (1 Hour)
- Created services to get user specific locations and location. (4 Hours)

2020-03-28
- Integrated the locations GET API endpoints with the controllers, and started work on the update location form. Need to work on the API endpoint to update location information. (3 Hours)

2020-03-29
- Finished implementing the PUT for editing locations using the API. (3 Hours)

## Week 9-11

2020-04-11
- Worked on getting caught up with the work that the others have done. Created a template for the index.jsp, updated my local database with the latest version, and added Bootstrap 4 with related files to the project. (2.5 Hours)

2020-04-12
- Worked on getting all of the data from the COUNTY_COVID_DATA table, and wrote a test. What took so long was that I played around with reconstructing the JSON that was getting passed from the get all DAO method. (9 Hours)

2020-04-13
- Needed to commit a last minute change to all service before I merge master into all service.

- Trying to display the county information on the front-end, but having trouble looping through the data. I can only select properties directly. (6 Hours)

- Removed AllService class and tests.

- Created an HTML page for the guide/documentation. (1 Hour)

2020-04-14
- Added JavaDoc files.

- Updated the index.jsp and change the hibernate file to use the same code as the other guys.

- Updated the Home class and brought the code from the HTML file into the JSP.

## Week 12

2020-04-18
- Got the profiles working and fixed the PayPal plan data because there were missing properties in the POJO. (Hours 2)

2020-04-19
- Improved the properties profiles by getting the password info out of the src directory. Created the ability to delete a location via the API. (2 Hours)

- Added the delete location functionality to the website. (2 Hours)

2020-04-22
- Added location contacts to the location object. Need to make a form to add contacts. (2 Hours)

- Pulled the location data out of the user entity, and now its in the location entity. So now you can get user specific locations using the location entity. (3 Hours)

- Add a list of contacts to the view location page. And fixed the location contacts in the location object. (2 Hours)

2020-04-23
- Created functionality to add a location contact. (2 Hours)

## Week 13

2020-04-26
- Got the message listeners talking one another, and stops after the string length is greater than 100. Over thought the exercise because I thought the new message had to show up in the JSP. (13 Hours)

2020-04-27
- Playing around with ActiveMQ. (5 Hours)

- Finished Week 13 Exercise. (3 Hours)