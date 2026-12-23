# Web Automation: SauceDemo Login with Visual Regression

UI test automation for the login page of [SauceDemo](https://www.saucedemo.com/) with **Selenium WebDriver**, **Mocha** and the **Page Object Model**. Every test also checks the page visually: it compares a screenshot against a stored baseline with **PixelMatch** and fails if more than 1% of the pixels differ.

| | |
| --- | --- |
| **Application under test** | https://www.saucedemo.com/ |
| **Stack** | JavaScript (Node.js), Selenium WebDriver 4, Mocha, PixelMatch, PNGJS |
| **Design** | Page Object Model, data-driven negative cases, fixed 1280×720 viewport so headless and headed runs render the same |

## Test cases

| ID | Type | Scenario | Expected result |
| --- | --- | --- | --- |
| TC01 | Positive | Log in as `standard_user` | Products page opens, inventory and cart are shown |
| TC02 | Negative | Wrong password | Error: `Username and password do not match any user in this service` |
| TC03 | Negative | Unregistered username | Same error as TC02 |
| TC04 | Negative | `locked_out_user` | Error: `Sorry, this user has been locked out.` |
| TC05 | Negative | Empty username | Error: `Username is required` |
| TC06 | Negative | Empty password | Error: `Password is required` |
| TC07 | Negative | Empty username and password | Error: `Username is required` |

Each test asserts the URL, the error text and visible elements, then runs the visual check.

### Visual baselines

| TC01 Login success | TC04 Locked-out user |
| --- | --- |
| ![TC01 baseline](visual/baseline/tc01-login-success.png) | ![TC04 baseline](visual/baseline/tc04-locked-out-user.png) |

All baselines are in [`visual/baseline/`](visual/baseline/). When a visual check fails, the difference image is written to `visual/diff/<name>.png`, with changed pixels in red.

## Project structure

```
WebAutomation/
├── config/config.js      # URL, viewport, visual regression thresholds
├── pages/                # Page Objects: BasePage, LoginPage, InventoryPage
├── tests/login.spec.js   # TC01 to TC07
├── utils/driver.js       # Chrome setup (same rendering headless and headed)
├── utils/visual.js       # Screenshot comparison with PNGJS and PixelMatch
└── visual/baseline/      # Reference screenshots (committed)
```

`visual/actual/` and `visual/diff/` are created during a run and are not committed.

## How to run

Requirements: Node.js 18 or newer and Google Chrome. Selenium Manager downloads the matching ChromeDriver.

```bash
git clone https://github.com/dikaapd/WebAutomation.git
cd WebAutomation
npm ci

npm test              # headless run, compared with the baselines
npm run test:headed   # same tests with the browser visible
npm run test:update   # create or refresh the baselines
```

Baselines depend on the operating system's font rendering. If you run the suite on a different OS than the one that made the baselines, run `npm run test:update` once first.

## Related projects

- [SauceDemo-WEB](https://github.com/dikaapd/SauceDemo-WEB): the full SauceDemo shopping flow, with test plan, test report and bug report
- [QA portfolio overview](https://github.com/dikaapd)
