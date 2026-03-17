# Tests

## End-to-end tests for Web UI

Recommendations:

### Use Playwright or something similar, NOT Selenium

Why?

Playwright's API guides you to write non-flaky tests, by only exposing methods such as `getByRole` or `getByLabel` - Selenium API is too broad and easier to misuse.

Also, Playwright uses implicit timeouts by default, which means writing tests for "modern" Web Apps (using Angular, Vue or React) is much easier.

### Use data-testId as soon as using locators gets awkward

Why ?

It's much simpler to patch the front-end to add the `data-testId` in the correct location than wasting time coming up withe the correct chain of locators. Plus, it helps breaking silos.

### Don't use codegen

It's much easier to have maintainable and readable automated tests if you _do not_ use code generation to produce them.

Instead, follow the [Page Object design pattern](https://playwright.dev/docs/pom) so that updating the tests when the UI changes is easy.
