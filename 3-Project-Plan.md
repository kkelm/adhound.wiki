A Minimum Viable Product (MVP) will consist of giving a user the ability to register, login, and view a run report. The project is broken up into the following components which eventually will come together to produce a run report.
- Database [ERG Diagram](https://github.com/kkelm/adhound/wiki/5-Database-Design)
- Web Services
- User Account
- Locations
- Advertisers
- Advertisements
- Panels/Boards
- Run Report

### Project Technologies/Techniques
* Security/Authentication
  * Tomcat's JDBC Realm Authentication
  * Distributor Administration Role: create/read/update/delete (CRUB) of all data
  * Distributor Role: create locations, create advertisers, create ads, create panel, edit entered data, and view a run report
* Database
  * MySQL
  * Store users and roles
  * Store all data for the locations, advertisers, ads, panel and run reports
* ORM Framework
  * Hibernate 5
* Dependency Management
  * Maven
* CSS
  * Bootstrap
* Data Validation
  * Bootstrap Validator for front end
  * Explore Hibernate's validation
* Logging
  * Configurable logging using Log4J2. In production, only errors will normally be logged, but logging at a debug level can be turned on to facilitate trouble-shooting.
* Hosting
  * AWS
* Independent Research Topic/s
  * Hibernate Validation
  * Hibernate Search
* Unit Testing
  * JUnit tests to achieve 80%+ code coverage
* IDE
  * IntelliJ IDEA

### Project Timeline
- [x] Create project repository on GitHub
- [x] Create project structure in intellij and push
- [x] Add link to list of indie projects in student repo.
- [x] Complete Problem Statement
- [ ] Determine possible Web Services or APIs to use
- [ ] List technologies, versions and how they will be used
- [x] Weekly journal entry
- [x] Write project plan
- [ ] Document application flow in text and pictures - [Screen Designs](https://github.com/kkelm/adhound/wiki/4-Screen-Designs) 
- [ ] Triple-check for Checkpoint 1: Problem statement, project plan, screen design and time log pushed to GitHub. 