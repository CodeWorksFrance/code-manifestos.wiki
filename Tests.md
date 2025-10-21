# Tests

## End-to-end tests for Web UI

Recommendations:

## Use Playwright or something similar, NOT Selenium

Why?

Playwright's API guides you to write non-flaky tests, by only exposing methods such as `getByRole` or `getByLabel` - Selenium's API is too broad and easier to misuse.

## Use data-testId as soon as using locators gets awkward

Why ?

It's much simpler to patch the front-end to add the `data-testId` in the correct location than wasting time coming up withe the correct chain of loctors. Plus, it helps breaking silos.
