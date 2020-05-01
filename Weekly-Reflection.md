# Weekly Reflection

A week in the life of Enterprise Java. and provide a general overview of how things went: achievements and struggles. 

### Week 1 - 7 hours
Tasks Completed:
 * Finished Week 1 Activities and Exercise
 * Started on Week 2 Activities
 * Came up with an individual project called *AdHound*
 * Created a repository for the individual project 
 * Wrote the problem statement for the individual project
 * Found a topic for the Professional Development Presentation

For Professional Development Presentation topic I chose AWS CodePipelines, because I feel having an in-depth knowledge of deploying applications will help me in the future.

The struggles I faced was just re-familiarizing myself with the Java language, since I haven't touched it in about 6 months.
 
### Week 2 - 16 hours
Tasks Completed:
 * Finished Week 2 Activities and Exercise
 * Java Doc'd the code for Exercise 2
 * Presented a brief overview of my individual project to the class
 
Need to work on Project Technologies/Techniques, Design, and Project Plan for the individual project.
 
This week's struggle was with Exercise 2. Finding a good way to calculate the age of a user took some time, and reviewing Project 4 from the Advanced Java class so I could apply some of the code to this exercise was time consuming.

### Week 3 - 21 Hours
Tasks Completed:
* Finished Week 3 Activities and Exercise

The JUnit activity was held up because of properties in the settings.xml in IntellJ were conflicting with the properties in the POM file. The lesson learned was when you're dealing with multiple projects and using the settings.xml, don't keep keep a settings.xml file in the default location. Place it in the individual project directory.

Not related to class activities, but still related to web development. While working on a PHP and NodeJS project for a client I found out the importance of when making a variable name change be sure to do a find for the variable you are changing so you change all references to the old name. I spent at least 4 hours trying to figure out why a SQL statement wasn't working, and that was because I missed 1 reference to the variable that I changed the name to make it more relevant.

The captcha exercise proved to be harder than I thought, but it's done. The hardest part was to calculate the totals based on the specifications.

### Week 4 - 30 Hours
Tasks Completed:
* Finished Week 4 Activities
* Finished Week 4 Exercise, by adding the DOA and CRUD methods to my independent project. Just need to JavaDoc.
* Created screen designs for my independent project.
* Created a quick workflow for my independent project.
* Modified the AdHound database to have a user_roles table, and updated the ERG diagram.

This week was mostly dealt with working with the AdHound database and gaining some understanding of the OneToOne, OneToMany, and ManyToOne annotations. Also, when modifying the SQL file for the AdHound database I had a rookie moment when changing the user_users table to user_roles. I couldn't get the SQL file to import because I needed to move the user_roles block to the bottom of the file because of the foreign key constraints.

When adding the CRUD methods to the UserData DAO most of them worked right off the bat, except the delete. That was because I forgot to add "ON DELETE CASCADE" to the foreign key constraint of the user_roles table.

### Week 5 - 23 Hours
Tasks Completed:
* Finished Week 5 & 6 Activities and Exercise
* Created a OneToMany ManyToOne relationship for Hibernate to relate the users table to the locations table.
* Fixed a logging issue where my log files weren't being put into the projects logs directory.
* Created a generic CRUD file and cleaned up the code for the DAOs.
* Created tests for the Location data.
* Overrode the .equals for the User and Location entities so I can compare their objects.

This week was all about getting familiar with Hibernate and DAOs. Once I got the generic DAO created I learned to appreciate Hibernate a little more. The biggest blocker was understanding how to setup the OneToOne and OneToMany. Also, this week I played around with creating some tests to see if I could test automated results, which might not be the best way to handle some tests.

### Week 6 - 5 Hours
Tasks Completed:
* Created an HTML template to integrate with the JSPs

This week was all about the "view" of the independent project. Since I had to work on another project I didn't have too much time to work on anything else. The most difficult part was re-learning Bootstrap to get the dashboard of the project to look and act the way I want it to on both large and small screens.

### Week 7 - 37 Hours
Tasks Completed:
* Created a HTML template to integrate with the JSPs
* Finished working on displaying all location for a specific user and formatting of the table for displaying the data.
* Began implementing Hibernates validation into the user and location objects.
* Finished integrating the Hibernate validation response into the registration form.
* Setup the login form to use the user roles table, and setup the context.xml file to protect the dashboard directory.

This week focused heavily on validation. The setup the login form was pretty straight forward with the exception of having a typo in the HTML form that threw me off for a few hours because I thought the error was more on the back-end. Another form I worked on was the registration form, and since I wanted to validate data on the back-end I had to do some tweaking of the Bootstrap's front-end validation to integrate the warnings created by Hibernates built-in validation. My take-a-way from this week is to take more advantage of the logging capabilities to narrow down errors.

### Week 8 - 23 Hours
Week 8 turned out to be a week to get caught up on projects not related to the class, since I have one that is due in April and another that needs to get done as soon as possible. At least I can say I've been learning something that somewhat related to the class. The two projects I'm working on have given me the opportunity to learn how to deploy a website to Azure and GCP.

Update, since it was spring break I was able to take advantage of getting Week 8's exercise done. The biggest issue I had was passing the registration form data to PayPal. I tried to create the JSON using Java classes but PayPal would accept it for some odd reason. However, if I concatenated a string of JSON it would work.

### Week 9 - 20 Hours
Creating the API endpoints to GET data was relatively straight forward, but PUTting the database to update the database was a large challenge because two things have to happen when updating a location. First you have to get the user specific locations and then grab the location object of the location you want to update. Once that was established it was just a matter of calling the setters of the location object, and then passing the object to the DAO for CRUD processing.

### Week 10-11 - 18.5+ Hours
These 2 weeks were kind of a blur because I had some other projects to work on outside of class, but at least I was able to work on the team project a little bit.

### Week 12 - 25 Hours
Work on my CodePipeline presentation, and after about 16+ hours of looking at online tutorials and testing the AWS services I managed to put together an PowerPoint that properly walks you through the setup of using CodePipeline to deploy a simple website to an AWS EC2 instance.

### Week 13 - 21 Hours
This week focused on JMS, and it proved to be a challenge to get the returned message to display on a JSP. However, after hours of research and playing around with ActiveMQ it ended up being easier than I thought. The hardest part was understanding the queue, but once I got ActiveMQ up and running to act as the queue sending and retrieving messages started to click.