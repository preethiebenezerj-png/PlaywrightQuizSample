# UniQuiz Automation Testing Guide

## 📁 Project Structure

```
PlayWrightAutomation/
├── tests/
│   ├── 01-create-quiz.spec.ts       # Create Quiz tests
│   ├── 02-edit-quiz.spec.ts         # Edit Quiz tests
│   ├── 03-start-quiz.spec.ts        # Start Quiz tests
│   ├── 04-player-quiz.spec.ts       # Player interaction tests
│   └── utils/
│       └── test-helpers.ts           # Shared utilities
├── test-results/                     # Test reports
│   ├── results.json
│   └── junit.xml
├── playwright-report/                # HTML report
├── playwright.config.ts              # Playwright configuration
├── package.json
└── README.md

```

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Credentials
Update `tests/utils/test-helpers.ts` with your credentials:
```ts
export const CONFIG = {
  email: 'your-email@company.com',
  password: 'your-password',
  // ...
};
```

### 3. Run Tests

## 📋 Test Organization

### Test Tags
All tests are tagged for easy filtering:
- `@smoke` - Critical path tests (fast)
- `@regression` - Full feature tests
- `@manual` - Tests requiring manual setup

### Test Naming Convention
- `QC-XXX` - Quiz Creation tests
- `QE-XXX` - Quiz Edit tests
- `QS-XXX` - Quiz Start tests
- `QP-XXX` - Quiz Player tests

## ▶️ Running Tests

### Run All Tests
```bash
npx playwright test
```

### Run Smoke Tests Only (Fast)
```bash
npx playwright test --grep @smoke
```

### Run Regression Tests (Comprehensive)
```bash
npx playwright test --grep @regression
```

### Run Specific Module
```bash
# Create Quiz tests
npx playwright test tests/01-create-quiz.spec.ts

# Edit Quiz tests
npx playwright test tests/02-edit-quiz.spec.ts

# Start Quiz tests
npx playwright test tests/03-start-quiz.spec.ts

# Player tests
npx playwright test tests/04-player-quiz.spec.ts
```

### Run Specific Test
```bash
npx playwright test --grep "QC-001"
```

### Run Tests in Headed Mode (See Browser)
```bash
npx playwright test --headed
```

### Run Tests in Debug Mode
```bash
npx playwright test --debug
```

### Run Tests in CI Mode
```bash
CI=true npx playwright test
```

## 📊 Test Reports

### View HTML Report
```bash
npx playwright show-report
```

### JSON Report
Test results are saved in:
```
test-results/results.json
```

### JUnit Report (for CI/CD)
Test results are saved in:
```
test-results/junit.xml
```

## 🔄 CI/CD Integration

### GitHub Actions Example
```yaml
name: Playwright Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npx playwright install
      - run: CI=true npx playwright test
      - uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

## 🛠️ Common Commands

| Command | Purpose |
|---------|---------|
| `npm test` | Run all tests |
| `npm run test:smoke` | Run smoke tests |
| `npm run test:regression` | Run regression tests |
| `npm run test:headed` | Run tests in headed mode |
| `npm run test:debug` | Run tests in debug mode |
| `npm run report` | Show HTML report |
| `npm run update-snapshots` | Update visual snapshots |

## 📝 Creating New Tests

### 1. Create Test File
Create file in `tests/` folder:
```ts
tests/05-new-feature.spec.ts
```

### 2. Import Utilities
```ts
import { test, expect } from '@playwright/test';
import { login, getAppFrame, waitForAndClickButton } from '../utils/test-helpers';
```

### 3. Define Test Suite with Tags
```ts
test.describe('Feature Name @smoke @regression', () => {
  
  test.beforeEach(async ({ page }) => {
    await login(page);
  });

  test('FT-001: Test description', async ({ page }) => {
    // Test code here
  });
});
```

### 4. Use Shared Helpers
```ts
const appFrame = await getAppFrame(page);
await waitForAndClickButton(appFrame, 'Button Name', 10000);
```

## 🔍 Debugging Failed Tests

### 1. Check Error Context
Failed tests create error context files:
```
test-results/example-test-chromium/error-context.md
```

### 2. View Screenshots/Videos
```
test-results/example-test-chromium/screenshot.png
test-results/example-test-chromium/video.webm
```

### 3. Run in Debug Mode
```bash
npx playwright test --debug --grep "test-name"
```

### 4. Add Debugging Info
```ts
test('Test name', async ({ page }) => {
  // Add logs
  console.log('Step 1: Login');
  await login(page);
  
  // Take screenshots
  await page.screenshot({ path: 'debug.png' });
  
  // Use inspector
  await page.pause();
});
```

## ⚙️ Configuration Tips

### Increase Timeout for Slow Tests
```ts
test.setTimeout(120000); // 2 minutes
```

### Skip Test
```ts
test.skip('Test name', async ({ page }) => {
  // This test will be skipped
});
```

### Mark as Only
```ts
test.only('Test name', async ({ page }) => {
  // Only this test will run
});
```

### Retry Failed Tests
In `playwright.config.ts`:
```ts
retries: process.env.CI ? 2 : 0
```

## 📚 Best Practices

1. **Use Shared Utilities** - Don't repeat code, use helper functions
2. **Meaningful Test Names** - Use clear, descriptive test names
3. **Stable Selectors** - Use role-based selectors over CSS/XPath when possible
4. **Proper Waits** - Always wait for elements before interacting
5. **Error Handling** - Use try/catch for optional elements
6. **Clean Test Data** - Reset/cleanup data after tests
7. **Modular Tests** - Keep tests focused and independent
8. **Logging** - Add console.log for debugging

## 🚨 Troubleshooting

### Tests Timeout Frequently
- Increase timeout in config
- Check if Office 365 API is slow
- Add explicit waits before interactions

### Can't Find Element
- Use Playwright Inspector to pick locator
- Check if element is in iframe
- Verify role-based selectors match actual DOM

### Login Fails
- Verify credentials in CONFIG
- Check if MFA is enabled
- Disable MFA for test account

### Tests Pass Locally but Fail in CI
- CI runs headless mode only
- Network speeds may differ
- Check for hardcoded timeouts

## 📞 Support

For issues or questions:
1. Check error logs in `test-results/`
2. Review screenshots/videos
3. Run in debug mode
4. Check Playwright documentation: https://playwright.dev

---

**Happy Testing! 🎭**
