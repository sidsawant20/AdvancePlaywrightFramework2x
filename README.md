# Advance Playwright Framework 2x

A modern, scalable **end-to-end test automation framework** built on top of [Playwright](https://playwright.dev/) for web UI and API testing. Designed with a clean, layered architecture that separates concerns — pages, API clients, fixtures, test data, configuration, and utilities — so teams can grow their test suites without accumulating technical debt.

---

## ✨ Features

- **Playwright Test Runner** — the de-facto standard for reliable end-to-end testing with auto-waiting, retries, and parallel execution
- **UI + API testing** in one framework — dedicated `api/` layer for backend coverage alongside page-based UI tests
- **Page Object Model (POM)** — maintainable page abstractions that keep selectors and flows out of your tests
- **Custom fixtures** — reusable, type-safe test fixtures for consistent setup and teardown
- **Data-driven testing** — external test data via JSON, CSV, and Excel (`xlsx`), plus `@faker-js/faker` for realistic generated data
- **Environment-aware configuration** — switch between `qa`, `staging`, `dev`, `prod`, and `api` environments via a single env var
- **Rich reporting** — HTML report, Allure, list reporter, and a custom reporter hook
- **CI/CD ready** — GitHub Actions workflow with browser installs, retries, and artifact upload
- **Retries & diagnostics** — automatic screenshots on failure, videos, and traces for every test run

---

## 🧱 Tech Stack

| Category | Tooling |
|---|---|
| Test runner | [@playwright/test](https://www.npmjs.com/package/@playwright/test) ^1.62.1 |
| Language | TypeScript with `@types/node` |
| Data generation | [@faker-js/faker](https://fakerjs.dev/) ^10.6.0 |
| Data parsing | `csv-parse`, `xlsx`, `jsonpath-plus` (query JSON responses) |
| Schema validation | `ajv` + `ajv-formats` |
| Reporting | [allure-playwright](https://www.npmjs.com/package/allure-playwright) ^3.11.0 + HTML/list/custom reporters |
| Logging | `winston` |
| Environment | `dotenv` |

---

## 📁 Project Structure

```
advanceplaywrightframework2x/
├── .github/
│   └── workflows/
│       └── playwright.yml        # CI pipeline (push + PR)
├── docs/                         # Project documentation
├── rules/                        # Shared automation rules / conventions
├── src/
│   ├── api/                      # API request layers, endpoints, schemas
│   ├── config/                   # Environment & app configuration
│   ├── fixtures/                 # Custom Playwright fixtures
│   ├── pages/                    # Page Object Model classes
│   ├── testdata/                 # External test data (JSON / CSV / Excel)
│   ├── tests/                    # Test specs (testDir)
│   ├── utils/                    # Helpers, custom reporter, logger
│   └── example.spec.ts           # Sample spec
├── .env                          # Local environment variables (gitignored)
├── .gitignore
├── package.json
├── playwright.config.ts          # Playwright configuration
└── tsconfig.json
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+ (LTS recommended)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/sidsawant20/AdvancePlaywrightFramework2x.git
cd AdvancePlaywrightFramework2x

# Install dependencies
npm install

# Install Playwright browsers
npx playwright install
```

### Configuration

1. Copy `.env.example` to `.env` (if provided) or create your own:

   ```bash
   cp .env.example .env
   ```

2. Set the target environment. The default is `qa`:

   ```bash
   # Windows (PowerShell)
   $env:TTA_ENV = "qa"

   # macOS / Linux
   export TTA_ENV=qa
   ```

3. Optionally override the base URL for the selected environment:

   ```
   QA_BASE_URL=https://app.thetestingacademy.com
   STG_BASE_URL=https://stage.thetestingacademy.com
   PROD_BASE_URL=https://app.thetestingacademy.com
   DEV_BASE_URL=http://localhost:3000
   API_BASE_URL=https://restful-booker.herokuapp.com
   BASE_URL=                 # takes precedence over everything
   ```

### Running Tests

```bash
# Run the full suite
npx playwright test

# Run a specific spec file
npx playwright test src/tests/login.spec.ts

# Run tests matching a title pattern
npx playwright test -g "login"

# Run in headed mode (watch the browser)
npx playwright test --headed

# Run on a specific browser (see projects in playwright.config.ts)
npx playwright test --project=chromium

# Debug mode with the Playwright inspector
npx playwright test --debug
```

### Test Reports

After a run, open the HTML report:

```bash
npx playwright show-report
```

Each run also produces:

- **HTML report** — interactive summary with steps, screenshots, and traces
- **Allure report** — when configured via `allure-playwright`
- **Video** — recorded for every test (`video: 'on'`)
- **Trace** — captured for every test (`trace: 'on'`) for deep debugging in Trace Viewer
- **Screenshot** — captured automatically on failure

---

## 🏗️ Architecture

The framework follows a layered, page-object-based architecture:

```
┌─────────────────────────────────────────────┐
│                 Test Specs                  │  src/tests/
├─────────────────────────────────────────────┤
│                Custom Fixtures              │  src/fixtures/
├─────────────────────────────────────────────┤
│   Page Objects          API Clients         │  src/pages/ · src/api/
├─────────────────────────────────────────────┤
│     Test Data · Config · Utils · Logger     │  src/testdata/ · src/config/ · src/utils/
└─────────────────────────────────────────────┘
```

- **Tests** describe business scenarios and assert outcomes.
- **Fixtures** inject page objects, API clients, and test data into tests with proper setup/teardown.
- **Page Objects** encapsulate selectors and user interactions for UI tests.
- **API layer** wraps HTTP endpoints for backend tests and data setup.
- **Test Data & Config** keep data and environment specifics out of test logic.
- **Utils** provide cross-cutting concerns: custom reporting, logging, data parsing, and JSON querying.

---

## 🌍 Environment Management

The base URL is resolved at config load time from `TTA_ENV`:

| `TTA_ENV` | Default base URL |
|---|---|
| `qa` (default) | `https://app.thetestingacademy.com` |
| `stg` / `stage` / `staging` | `https://stage.thetestingacademy.com` |
| `prod` / `production` | `https://app.thetestingacademy.com` |
| `dev` / `local` | `http://localhost:3000` |
| `api` | `https://restful-booker.herokuapp.com` |

Any of these can be overridden with the matching `*_BASE_URL` env var, and `BASE_URL` overrides all of them.

---

## ⚙️ Playwright Configuration Highlights

Defined in [`playwright.config.ts`](playwright.config.ts):

| Setting | Value | Notes |
|---|---|---|
| `testDir` | `./src/tests` | Where specs live |
| `timeout` | 60 s | Per-test timeout |
| `expect.timeout` | 10 s | Assertion timeout |
| `fullyParallel` | `true` | Run specs in parallel |
| `retries` | `2` (CI) / `0` (local) | Flake resilience in CI |
| `screenshot` | `only-on-failure` | Auto-capture failures |
| `video` | `on` | Record every test |
| `trace` | `on` | Full trace for debugging |
| Projects | `chromium` (Desktop Chrome) | Add more browsers as needed |

---

## 🤖 CI/CD

The included [GitHub Actions workflow](.github/workflows/playwright.yml) runs on every push/PR to `main` or `master`:

1. Checks out the code
2. Sets up Node.js (LTS)
3. Installs dependencies (`npm ci`)
4. Installs Playwright browsers with OS dependencies
5. Runs the full suite (`npx playwright test`) — tests **retry twice** in CI
6. Uploads the `playwright-report/` artifact (retained 30 days)

---

## 📚 Documentation

Additional project documentation and conventions live in the `docs/` and `rules/` directories as the project grows.

---

## 🗂️ Directory Naming Conventions

| Directory | Intended content |
|---|---|
| `src/api/` | API endpoint wrappers, request builders, response models, schema validators |
| `src/config/` | Environment resolvers, app-level configuration |
| `src/fixtures/` | Custom Playwright fixtures (e.g., `test` with page objects + API context) |
| `src/pages/` | Page Object classes, one per page/component |
| `src/testdata/` | Static test data files (`.json`, `.csv`, `.xlsx`) |
| `src/tests/` | Spec files, organized by feature/module |
| `src/utils/` | Reusable helpers, custom reporters, logger, data utilities |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes
4. Push and open a Pull Request against `main`

Follow the existing folder conventions (see above) and keep tests in `src/tests/`.

---

## 📄 License

Distributed under the [ISC License](LICENSE).
