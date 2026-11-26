# demoblaze-playwrighit

Demoblaze Playwright Test Suite

End-to-end, API, integration, mock and visual regression tests for the Demoblaze demo web shop, written in Playwright + TypeScript and run in GitHub Actions.

Playwright Tests

What's covered
Area	What is tested
E2E (UI) - Home page, sign up, contact, about us, cart (add, delete, total price) and checkout
Auth - Valid/invalid login, empty fields, closing the login modal, log out
API	- Product details, product list, categories, pagination, login and sign up endpoints
Integration	- UI actions send the correct request payload to the API (login, sign up, pagination, categories)
Mock - Server errors (500), no connection, slow API responses, empty cart, large amounts, using page.route
Visual regression - Screenshot comparison of the home page, navigation, footer, modals and cart

Project structure
├── pages/                  # Page Object Model classes (one per page or modal)
├── tests/
│   ├── fixtures/           # Custom fixtures that inject page objects into tests
│   ├── e2e/                # UI end-to-end tests (run as a logged-in user)
│   ├── auth/               # Login and logout tests
│   ├── api/                # API tests using Playwright's request context
│   ├── integration/        # Checks that UI actions send the correct API requests
│   ├── mock/               # Tests with mocked network responses
│   └── visual/             # Visual regression tests and baseline screenshots
├── data/                   # JSON test data used for mocking
├── global-setup.ts         # Logs in once and saves the session (storageState)
├── playwright.config.ts    # Projects, retries, reporters, trace/screenshot/video settings
└── .github/workflows/      # CI pipeline

Key design decisions
Page Object Model with fixtures: page objects are created through test.extend, so each test only asks for what it needs ({ loginPage, cartPage }).
Login once, reuse the session: a setup project logs in and saves the session with storageState. E2E tests depend on it and start already logged in.
Separate Playwright projects for each test type, so they can be run independently with their own settings.
Debugging on failure: traces are recorded on the first retry, and screenshots and videos are kept for failed tests.


CI (GitHub Actions)

The workflow in .github/workflows/playwright.yml runs on every push and pull request to main:

Installs dependencies and the Chromium browser
Reads BASE_URL, USERNAME and PASSWORD from GitHub Secrets
Runs the e2e, auth, API, integration and mock tests (2 retries on CI)
Uploads the HTML report as an artifact (kept for 30 days), even when tests fail

Visual regression tests are not run in CI yet: the baseline screenshots were generated on macOS, and rendering differs on the Linux CI runner.

