# Playwright Automation Practice Frameworks

> **Note:** This is a personal practice repository containing two Playwright + TypeScript test automation frameworks.

## Folder Structure

```text
git_framework/
├── .gitignore
├── README.md
├── LEARN_TOMORROW.md
├── opencart-ui/                # OpenCart Web UI POM framework (config-driven)
│   ├── pages/                  # Page Object classes
│   ├── tests/                  # UI test specs (@master, @sanity, @regression, @datadriven, @end-to-end)
│   ├── testdata/               # JSON and CSV test data
│   ├── utils/                  # DataProvider (JSON/CSV) and RandomDataUtil
│   ├── test.config.ts          # App URL, credentials, and product test config
│   ├── playwright.config.ts    # Playwright config (Chromium, html/allure/list reporters)
│   ├── tsconfig.json
│   └── package.json
└── hybrid-web-api-db/          # Hybrid Web + API + MySQL DB framework (fixture & .env driven)
    ├── api/
    │   ├── endpoints/          # FakeStore API route constants (routes.ts)
    │   └── schemas/            # JSON schemas for Ajv response validation
    ├── fixtures/               # Custom Playwright page object fixtures (pageFixtures.ts)
    ├── pages/                  # Storefront and Admin Page Object classes
    ├── prompts/                # Authoring prompts and context notes
    ├── testdata/               # JSON, CSV, and XLSX login datasets
    ├── tests/
    │   ├── api/                # FakeStore API & schema validation specs
    │   ├── db/                 # UI + Admin + MySQL end-to-end spec
    │   └── web/                # OpenCart Web UI specs
    ├── utils/                  # DataReader, dataGenerator, dbClient, helper, CustomReporter
    ├── .env.example            # Template of required environment variables
    ├── playwright.config.ts    # Playwright config (Chromium, dotenv, html/list reporters)
    ├── tsconfig.json
    └── package.json
```

## Setup

### 1. `opencart-ui/`

```bash
cd opencart-ui
npm install
```

Target URL and credentials are configured in `opencart-ui/test.config.ts` (currently pointing to `https://naveenautomationlabs.com/opencart`).

### 2. `hybrid-web-api-db/`

```bash
cd hybrid-web-api-db
npm install
cp .env.example .env
```

Fill in the blank values in `hybrid-web-api-db/.env`:
- **Web UI variables:** `APP_ENV`, `WEB_APP_URL`, `APP_EMAIL`, `APP_PASSWORD`
- **API variables (FakeStore API):** `API_BASE_URL`, `USERNAME`, `PASSWORD`, `USER_ID`, `PRODUCT_ID`, `CART_ID`, `LIMIT`, `START_DATE`, `END_DATE`
- **DB & Admin variables (MySQL + OpenCart Admin):** `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_PORT`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`

> Note: `.env` is ignored by Git via the root `.gitignore`. Only commit `.env.example`.

## Run Commands

### `opencart-ui/`

```bash
cd opencart-ui
npx tsc --noEmit
npx playwright test --list
npm run test:master
npm run test:sanity
npm run test:regression
npm run test:datadriven
npm run test:master:headed
npm run test:end-to-end
```

### `hybrid-web-api-db/`

```bash
cd hybrid-web-api-db
npx tsc --noEmit
npx playwright test --list
npm test
npm run test:api
npm run test:web
npm run test:db
```
