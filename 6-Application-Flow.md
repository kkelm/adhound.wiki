### User Registration
1. User clicks on the register button (available on the login screen).
1. User fills out the registration form and submits.
1. Request goes to registration servlet.
1. Servlet creates a user object and then creates user in the database.
1. Response to user confirming addition (show a message on the jsp)

### User Login
1. User chooses login on the login screen.
1. User enters username and password on form and submits. 
1. If user is authenticated, the server will handle allowing access to edit 
pages.  JDBCRealm used for authentication (users, users_roles, and roles table).
1. If authentication fails, show error message/page.
1. If authentication is successful, then the user is taken to the dashboard.

### Locations
1. User clicks on the Locations button.
1. User clicks on the Add Location button in the upper right-hand corner.
1. User fills in the required information into the location form.
1. If authentication fails, show error message/page.
1. If authentication is successful, then the user is taken to the list of available locations.

### Advertisers
1. User clicks on the Advertisers button.
1. User clicks on the Add Advertiser button in the upper right-hand corner.
1. User fills in the required information into the advertiser form.
1. If authentication fails, show error message/page.
1. If authentication is successful, then the user is taken to the list of available advertisers.

### Advertisements
1. User clicks on the Ads button.
1. User clicks on the Add Advertisement button in the upper right-hand corner.
1. User fills in the required information into the advertisement form.
1. If authentication fails, show error message/page.
1. If authentication is successful, then the user is taken to the list of available advertisements.

### Panels/Boards
1. User clicks on the Panels button.
1. User clicks on the Add Panel button in the upper right-hand corner.
1. User fills in the required information into the panel form.
1. If authentication fails, show error message/page.
1. If authentication is successful, then the user is taken to the list of available panels.

### Create Run Report
1. User clicks on the Reports button.
1. User clicks on the Add Report button in the upper right-hand corner.
1. User selects the type of report.
1. User selects the required information into the report form.
    1. Location
    1. Location Level
    1. Location Room
    1. Location Wall
    1. Panel
    1. Ads for the Panel
  - Repeat steps 2-6
1. If authentication fails, show error message/page.
1. If authentication is successful, then the user is taken to the list of available panels.

### View Run Report
#### Option 1
1. User clicks on the Reports button.
1. User clicks on the run report from the list of reports.
#### Option 2
1. User clicks on the Locations button.
1. User clicks on a location.
1. User clicks on a report listed below the location information.