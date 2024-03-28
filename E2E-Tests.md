Integration E2E tests are located in the `e2e-tests/` directory. These tests use [Playwright](https://playwright.dev/) to interact with UI in a desktop or mobile web browser.

### Fluent POM

This E2E test framework uses the [Page Object Model](https://playwright.dev/docs/pom) for easy maintainance and reduces code duplication. Each web page of an application is represented as a class file. The fluent pattern allows functions chaining to make code more readable.

#### Guidelines for strings and constants
1. Externalize strings to resource files for reuse, fast editing and localization.

#### Writing guidelines for POM class
1. Create common reusable functions in an abstract base class to eliminate duplicated code.
2. Write web element locators for keeping tests clean.
3. **No** getter functions for web element locators because they clutter up file.
4. **No** complex logics functions for application business logics.
5. **No** long xpath/css selectors because they are brittle.

### Libraries and Utils

#### Custom widgets

A widget class is a reusable class which represents a common page control. Examples of widgets are
1. navbar.ts
2. footer.ts
3. textbox.ts
4. radiogroup.ts
5. question.ts

### Writing guidelines for tests
1. Use `await test.step` to group relevant steps to make tests and logs easy to read and understand.
2. Use `expect` (`import { expect } from '@playwright/test'`) to assert each step is working expectely. Ensures error is detected right as it occur.
2. **No** xpath/css selectors
3.  
