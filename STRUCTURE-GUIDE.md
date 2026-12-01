# Test Suite Organization Guide

## 🏗️ Architecture Overview

### Before (Old Structure)
```
tests/
└── example.spec.ts    (1000+ lines, all tests in one file, no reusability)
```

### After (New Structure)
```
tests/
├── 01-create-quiz.spec.ts      (~60 lines, focused, reusable)
├── 02-edit-quiz.spec.ts        (~80 lines, focused, reusable)
├── 03-start-quiz.spec.ts       (~90 lines, focused, reusable)
├── 04-player-quiz.spec.ts      (~120 lines, focused, reusable)
└── utils/
    └── test-helpers.ts          (~300 lines, shared utilities)
```

## ✨ Key Improvements

### 1. **Code Reusability**
**Before:**
```ts
// Repeated in every test
await hostDropdown.click();
await hostDropdown.pressSequentially('preethi', { delay: 100 });
await page.waitForTimeout(2000);
const hostResult = appFrame.getByRole('menuitemcheckbox', { name: 'Preethi Bharath' });
await hostResult.waitFor({ state: 'visible', timeout: 20000 });
await hostResult.click();
```

**After:**
```ts
// Reusable helper
await selectHost(appFrame, hostDropdown, page, 'Preethi Bharath', 'preethi');
```

### 2. **Maintainability**
- **Centralized Configuration** - Change timeouts in one place
- **Shared Utilities** - Update logic once, applies everywhere
- **Consistent Naming** - Same helpers across all tests
- **Clear Documentation** - Each function has purpose and usage

### 3. **Scalability**
- Add new modules easily without duplication
- Test tags (@smoke, @regression) for selective execution
- Parallel test execution support
- CI/CD integration ready

### 4. **Debugging**
- Console logs at each step with clear context (🔐, 👤, ✏️, etc.)
- Better error messages with retry logic
- Structured test reports (HTML, JSON, JUnit)
- Video/screenshot capture on failure

## 📊 Test Suite Organization

### By Module
Each major feature gets its own test file:

```
01-create-quiz.spec.ts     - Quiz creation flow
02-edit-quiz.spec.ts       - Quiz editing flow
03-start-quiz.spec.ts      - Quiz launching flow
04-player-quiz.spec.ts     - Player interaction flow
05-analytics.spec.ts       - (Future) Analytics module
06-reports.spec.ts         - (Future) Reports module
```

### By Test Type
Tests are tagged for selective execution:

```
@smoke                  - Fast, critical path tests (5-10 min)
@regression             - Full feature tests (30-45 min)
@performance            - (Future) Performance tests
@accessibility          - (Future) A11y tests
```

### Test Naming Convention
Tests follow a naming pattern for easy identification:

```
Module Code - Test #: Description

QC-001: Create a new quiz with all fields
QE-002: Edit quiz question and options
QS-003: Verify join code is generated
QP-004: Player can view results after quiz
```

## 🔧 Utilities Overview

### Helper Functions

#### Login & Setup
```ts
login(page)                    // Handle entire login flow with MFA bypass
getAppFrame(page)              // Get iframe reference
```

#### UI Interactions
```ts
waitForAndClickButton()        // Wait + click with timeout
fillTextbox()                  // Type in textbox with waits
selectDropdownOption()         // Open dropdown and select option
findAndClickRowByText()        // Find and click table rows
```

#### Quiz Operations
```ts
selectHost()                   // Select person from people picker (with retry)
fillOptions()                  // Fill A, B, C, D options in loop
selectAnswer()                 // Select correct answer from dropdown
```

#### Verification
```ts
verifySuccessNotification()    // Check success toast after redirect
verifyElementVisible()         // Generic visibility assertion
```

## 📈 Test Execution Flow

### Smoke Test Suite (Quick Check)
```
1. Login (skip MFA)
2. QC-001: Create basic quiz
3. QS-001: Start quiz
   ↓
Estimated: 5-7 minutes
✓ Validates core functionality
```

### Regression Test Suite (Full Check)
```
1. Login (skip MFA)
2. QC-001: Create quiz (all fields)
3. QC-002: Create minimal quiz
4. QC-003: Validation checks
5. QE-001: Edit quiz title
6. QE-002: Edit options
7. QE-003: Delete quiz
8. QS-001: Start quiz
9. QS-002: Session creation
10. QS-003: Join code generation
11. QS-004: Pause/Resume
12. QP-001: Player joins
13. QP-002: Player answers
14. QP-003: Player submits
15. QP-004: Player views results
   ↓
Estimated: 30-45 minutes
✓ Validates all features + edge cases
```

## 🚀 Running Different Suites

### Quick Smoke Test (CI/CD Pre-check)
```bash
npm run test:smoke
```
- Runs: @smoke tagged tests only
- Time: ~5 minutes
- Purpose: Verify basic functionality before PR merge

### Full Regression Test (Nightly/Before Release)
```bash
npm run test:regression
```
- Runs: @regression tagged tests only
- Time: ~40 minutes
- Purpose: Comprehensive validation

### Specific Module Testing (Development)
```bash
npm run test:create-quiz      # Just Create Quiz tests
npm run test:edit-quiz        # Just Edit tests
npm run test:start-quiz       # Just Start Quiz tests
npm run test:player           # Just Player tests
```
- Time: ~10 minutes per module
- Purpose: Focused development/debugging

### Debug Mode (Troubleshooting)
```bash
npx playwright test --debug --grep "QC-001"
```
- Opens Playwright Inspector
- Pauses at each step
- Purpose: Understand test behavior

## 🔄 Adding New Modules

### Step 1: Create Test File
```bash
touch tests/05-new-feature.spec.ts
```

### Step 2: Add Test Template
```ts
import { test } from '@playwright/test';
import { login, getAppFrame, ... } from './utils/test-helpers';

test.describe('Feature Name @smoke @regression', () => {
  test.beforeEach(async ({ page }) => {
    await login(page);
  });

  test('NF-001: Test description', async ({ page }) => {
    const appFrame = await getAppFrame(page);
    // Test code using shared helpers
  });
});
```

### Step 3: Add New Helpers to Utils (if needed)
```ts
export async function newFeatureHelper(frame, data) {
  // Reusable logic for this feature
}
```

### Step 4: Add NPM Script (optional)
In `package.json`:
```json
"test:new-feature": "playwright test tests/05-new-feature.spec.ts"
```

### Step 5: Run Tests
```bash
npm run test:new-feature
```

## 📊 Reporting & CI/CD

### Reports Generated
```
playwright-report/          # HTML report (open in browser)
├── index.html
└── test traces

test-results/               # Machine-readable reports
├── results.json            # Full test results
├── junit.xml               # For Jenkins/CI
└── error-context.md        # Failure details
```

### GitHub Actions Integration
```yaml
- name: Run Smoke Tests
  run: npm run test:smoke
  
- name: Upload Report
  uses: actions/upload-artifact@v3
  with:
    name: playwright-report
    path: playwright-report/
```

## 🎯 Best Practices

### 1. **Test Independence**
- Each test should be runnable standalone
- No test should depend on previous test's state
- Clean up data after test completion

### 2. **Clear Assertions**
```ts
// ❌ Bad
await expect(element).toBeVisible();

// ✓ Good
await expect(successNotification).toBeVisible({ timeout: 10000 });
console.log('✓ Success notification displayed');
```

### 3. **Meaningful Logs**
```ts
// ❌ Bad
console.log('Test running');

// ✓ Good
console.log('🔐 Logging in...');
console.log('👤 Selecting host...');
console.log('✓ Host selected successfully');
```

### 4. **Error Handling**
```ts
// Handle optional elements gracefully
try {
  await waitForAndClickButton(appFrame, 'Optional Button');
} catch (e) {
  console.log('Optional element not found - skipping');
}
```

### 5. **Reuse Over Repeat**
```ts
// ✓ Good: Use shared helper
await fillTextbox(appFrame, 'Enter text', 'Quiz Title');

// ❌ Bad: Repeat code
const textbox = appFrame.getByRole('textbox', { name: 'Enter text' });
await textbox.fill('Quiz Title');
```

## 📚 Documentation

- **TEST-GUIDE.md** - How to run tests
- **STRUCTURE-GUIDE.md** - This file (architecture overview)
- **Code Comments** - In each test file

## 🎓 Examples

### Creating a New Test
See `tests/01-create-quiz.spec.ts` - Complete example with all best practices

### Adding New Helpers
See `tests/utils/test-helpers.ts` - How to structure reusable code

### Integration with CI/CD
See `README.md` - GitHub Actions configuration

---

**Next Steps:**
1. Migrate existing tests to new structure
2. Add tags to categorize tests
3. Set up CI/CD pipeline
4. Add additional modules as needed
5. Monitor and optimize test execution time

