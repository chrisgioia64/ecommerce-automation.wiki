Below is the architecture of the modules.

![Module](https://github.com/chrisgioia64/ecommerce-automation/blob/master/img/Test%20Dependencies.jpg)

Each module corresponds to a TestNG test runner as specified in the `testng.xml` in the root of the project directory.

### Registration
Uses an excel spreadsheet `account.xlsx` to attempt to register users as specified in `users` tab. Test cases for each registered user are specified in `Registration test cases` tab.

### [Login](https://github.com/chrisgioia64/ecommerce-automation/blob/master/src/test/java/ecommerce/tests/RegistrationTest.java)