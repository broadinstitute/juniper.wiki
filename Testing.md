Integration E2E tests are located in the `e2e-tests/` directory. These tests use [Playwright](https://playwright.dev/) to interact with UI in a desktop or mobile web browser.

#### Constants
1. Externalize strings to constants file. It would be easy for improvement to support for internationalization.

*** [POM](https://playwright.dev/docs/pom)

This E2E test framework uses the Page Object Model (POM) to easy maintainance and reduces code duplication. Each web page of an application is represented as a class file.

#### Guidelines
1. Write locators for finding web weblements for reusability and make the test code clean.
2. Do not write complext logics functions for application page business logics.
3. Externalize strings in functions at the class level or to a outside constants file.