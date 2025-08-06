## 1.1 Prototype
[mockup](https://www.figma.com/proto/HyIKyoaXYgNiqHfuC59Uev/Untitled?node-id=9-385&t=Xg6lQOq0djEXlNWI-1)
## 1.2 Prototype Testing
| Test Case ID | Scenario | Test Steps | Expected Result | Obtained Result | Status | Comments |
|--------------|----------|------------|------------------|------------------|--------|----------|
| US01-CP1 | The administrator can register with a valid email and password. | 1. Go to the registration screen.<br>2. Enter a valid email.<br>3. Enter a valid password.<br>4. Click on 'Register'. | The system should display a success message and allow access to the admin panel. | [Record result] | Pending | |
| US01-CP2 | The administrator can log in with valid credentials. | 1. Go to the login screen.<br>2. Enter a valid email and password.<br>3. Click on 'Login'. | The system should authenticate and redirect to the admin panel. | [Record result] | Pending | |
| US02-CP1 | The administrator views a list of users. | 1. Log in as an administrator.<br>2. Navigate to the admin view. | A list of registered users is displayed. | [Record result] | Pending | |
| US02-CP2 | The administrator connects a new database. | 1. Log in as an administrator.<br>2. Go to the "Database Connections" section.<br>3. Enter valid credentials and connection URI.<br>4. Click 'Connect'. | The database is successfully connected and saved. | [Record result] | Pending | |
| US04-CP1 | The user registers with a valid email and password. | 1. Go to the registration screen.<br>2. Enter a valid email and password.<br>3. Click on 'Register'. | The user is registered and a success message is shown. | [Record result] | Pending | |
| US05-CP1 | The user views connected data sheets. | 1. Log in as a user.<br>2. Go to the 'Explore Data' section. | Available sheets are displayed in table format. | [Record result] | Pending | |
| Test Case ID | Scenario | Test Steps | Expected Result | Obtained Result | Status | Comments |
|--------------|----------|------------|------------------|------------------|--------|----------|
| US06-CP1 | The user searches using natural language. | 1. Log in as a user.<br>2. Go to the search bar.<br>3. Type a question in natural language (e.g., “Show me sales for July”).<br>4. Press enter or click search. | The system interprets the intent and returns correct data. | [Record result] | Pending | |
| US07-CP1 | The system transforms natural language into SQL. | 1. Perform a natural language search.<br>2. Inspect the backend process (admin/dev mode). | The system generates the SQL in the background without exposing it to the user. | [Record result] | Pending | |
| US08-CP1 | The system shows query results in a table. | 1. Perform a search.<br>2. Wait for results to be displayed. | The results appear in a clear, organized table. | [Record result] | Pending | |
| US08-CP2 | Pagination is available when there are many results. | 1. Perform a query with many rows.<br>2. Scroll through the table. | Pagination controls are shown and function correctly. | [Record result] | Pending | |
| US09-CP1 | The system suggests a graph based on results. | 1. Perform a query suitable for visualization.<br>2. Go to the 'Visualizations' tab. | A recommended chart type (e.g., bar, pie) is displayed. | [Record result] | Pending | |
| US09-CP2 | The user can choose between graph types. | 1. After viewing a result, open visualization options.<br>2. Select different graph types. | The system updates the visualization accordingly. | [Record result] | Pending | |
| US10-CP1 | The user exports data to CSV or Excel. | 1. Perform a query.<br>2. Click the 'Export' button.<br>3. Choose CSV or Excel. | The selected file is downloaded with correct data. | [Record result] | Pending | |
