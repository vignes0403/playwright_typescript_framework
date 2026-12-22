# Learn Tomorrow: Plain-English Reading Order

Use this reading order when you revisit the repository to see how each framework is wired from configuration down to tests.

---

## Part 1: `opencart-ui/` (Simpler Config-Driven POM)

Start here—it is smaller and teaches the core Page Object Model pattern without custom fixtures.

1. **`package.json` & `tsconfig.json`**  
   See the npm tag scripts (`@master`, `@sanity`, `@regression`, `@datadriven`, `@end-to-end`) and strict TypeScript compiler settings.
2. **`playwright.config.ts`**  
   See how Playwright finds `./tests`, configures Chromium, enables retries/traces/screenshots/videos, and wires `html`, `allure-playwright`, and `list` reporters.
3. **`test.config.ts`**  
   Central place for `appUrl`, login credentials, and expected product values.
4. **`utils/dataProvider.ts` & `utils/randomDataGenerator.ts`**  
   Small helpers that read `testdata/logindata.json` / `testdata/logindata.csv` and generate fake user details with `@faker-js/faker`.
5. **`pages/HomePage.ts` → `pages/LoginPage.ts` → `pages/MyAccountPage.ts`**  
   Read these three first to understand how locators and page actions are wrapped in plain TypeScript classes. Then skim `RegistrationPage.ts`, `SearchResultsPage.ts`, `ProductPage.ts`, `ShoppingCartPage.ts`, `CheckoutPage.ts`, and `LogoutPage.ts`.
6. **Tests in order of complexity:**
   - `tests/Login.spec.ts` (basic `beforeEach` setup + single login flow)
   - `tests/AccountRegistration.spec.ts` (uses `RandomDataUtil`)
   - `tests/LoginDataDriven.spec.ts` (loops over JSON and CSV rows via `DataProvider`)
   - `tests/SearchProduct.spec.ts`, `tests/AddToCart.spec.ts`, `tests/Logout.spec.ts`
   - `tests/EndToEndTest.spec.ts` (chains registration, search, cart, and checkout)

---

## Part 2: `hybrid-web-api-db/` (Fixture + `.env` + API + DB)

Once `opencart-ui/` feels clear, move here to see how the same OpenCart POM scales to custom Playwright fixtures, API testing, schema validation, and MySQL checks.

1. **`.env.example`, `package.json`, `tsconfig.json`, `playwright.config.ts`**  
   Notice how environment values moved out of a `.ts` config file into `.env` (loaded via `dotenv`), and how `package.json` splits runs into `test:api`, `test:web`, and `test:db`.
2. **`fixtures/pageFixtures.ts`**  
   Key upgrade over `opencart-ui/`: instead of instantiating page objects in every test's `beforeEach`, `test.extend<PageFixtures>(...)` injects ready-to-use page objects directly into tests.
3. **Utilities (`utils/`):**
   - `utils/dataGenerator.ts` — Faker data generator
   - `utils/DataReader.ts` — reads JSON, CSV (`csv-parse/sync`), and Excel (`xlsx`) from `testdata/`
   - `utils/helper.ts` — price parsing and default test values
   - `utils/dbClient.ts` — runs parameterized MySQL queries (`executeQuery`) using `mysql2/promise`
   - `utils/CustomReporter.ts` — optional custom HTML dashboard reporter (not wired into `playwright.config.ts` by default)
4. **Web UI layer (`pages/` & `tests/web/`):**
   - Skim `pages/HomePage.ts`, `pages/LoginPage.ts`, `pages/RegisterPage.ts`, `pages/ProductPage.ts`, `pages/CartPage.ts`
   - Read `tests/web/valid-login.spec.ts`, `tests/web/invalid-login.spec.ts`, `tests/web/login-data-driven.spec.ts`, then `tests/web/end-to-end-shopping.spec.ts`
5. **API layer (`api/` & `tests/api/`):**
   - `api/endpoints/routes.ts` — FakeStore API endpoint templates
   - `api/schemas/*.json` — JSON Schema definitions for products, users, and carts
   - `tests/api/auth.spec.ts` & `tests/api/products.spec.ts` — basic `request` fixture usage
   - `tests/api/schema-validation.spec.ts` — validates API JSON responses with `ajv`
   - `tests/api/product-crud-workflow.spec.ts`, `user-crud-workflow.spec.ts`, `cart-crud-workflow.spec.ts` — multi-step CRUD flows
6. **Full-stack DB E2E (`pages/Admin*.ts` & `tests/db/`):**
   - `pages/AdminLoginPage.ts`, `pages/AdminCustomersPage.ts`, `pages/AdminCustomerEditPage.ts`
   - `tests/db/customer-registration-e2e.spec.ts` — registers a customer in the storefront UI, verifies them in the OpenCart Admin portal, and confirms the record in MySQL via `executeQuery`.
