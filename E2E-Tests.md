Integration E2E tests are located in the `e2e-tests/` directory. These tests use [Playwright](https://playwright.dev/) to interact with UI in a desktop or mobile web browser.

### POM

This E2E test framework uses the [Page Object Model](https://playwright.dev/docs/pom) for easy maintainance and reduces code duplication. Each web page of an application is represented as a class file.

### Designs

#### Constants
1. Externalized strings to constants file. Future improvement to support for internationalization.

#### Writing guidelines for POM classes
1. Write locators for finding web elements for reusability and make the test code clean.
2. Do not write getter functions for web element locators because they clutter up classes.
2. Do not write complex logics functions for application business logics.
3. Externalize strings in functions at the class level or to a outside constants file.

##### UI components
1. navbar.ts
2. footer.ts
3. textbox.ts
4. radiogroup.ts
5. Question.ts
