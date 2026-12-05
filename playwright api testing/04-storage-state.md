# storageState: Speeding Up E2E by Skipping Login

## Introduction

You have fifty tests, and each one starts with the same steps: open the login page, type the email, type the password, click a button, wait for the page to load. Eight seconds per test.

Fifty tests × eight seconds = seven minutes lost every day on work that isn't what you're testing.

And there's a bigger problem than time: every login is an extra point of failure. The server slowed down? Fifty tests failed. The login page changed? Fifty tests failed, even though what you're testing has nothing to do with the login page.

The solution is called `storageState`, and it's the biggest speed and stability gain you can make in a Playwright project.

## Objectives

After reading this, you should be able to:

- Save the logged-in state and reuse it in every Test
- Prepare the state via the API instead of the screen
- Handle more than one user type in the same project
- Know when not to use it

## The Idea

When you log in, the browser stores something: a cookie, or a token in `localStorage`. That "something" is all that proves you're logged in.

`storageState` simply means: take a copy of that storage, save it to a file, and load it in every test.

So instead of every test logging in, the browser opens already logged in.

```ts
// Save
await page.context().storageState({ path: 'auth/user.json' });

// Load
const context = await browser.newContext({ storageState: 'auth/user.json' });
```

## The Full Shape: The Setup Project

The recommended approach: a file that runs once before all the Tests.

```ts
// auth.setup.ts
import { test as setup } from '@playwright/test';

const authFile = 'playwright/.auth/user.json';

setup('log in', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.USER_PASSWORD!);
  await page.getByRole('button', { name: 'Login' }).click();

  // Important: wait for confirmation that login actually succeeded before saving
  await page.waitForURL('**/todos');

  await page.context().storageState({ path: authFile });
});
```

And in the config, you link it as a dependency:

```ts
// playwright.config.ts
export default defineConfig({
  projects: [
    { name: 'setup', testMatch: /auth\.setup\.ts/ },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
      dependencies: ['setup'],
    },
  ],
});
```

`dependencies: ['setup']` tells Playwright: run the setup first, then run this project. These are the same projects covered in `../playwright configs/03-projects-multi-browser-strategy.md` (Use One: Setup Dependency).

Now every test starts logged in:

```ts
test('add a todo', async ({ page }) => {
  await page.goto('/todos');       // already logged in: no login
  await todosPage.add('Milk');
  await expect(todosPage.item('Milk')).toBeVisible();
});
```

> **Warning**
> Save the state after you confirm login succeeded. If you save right after clicking the button, you might save a half-ready state, and then every test fails mysteriously. The `waitForURL` line isn't decoration: it's what prevents this (see `../09-waiting-and-load-states.md`).

## The Fastest: Log In via the API

This is the step that makes the setup itself take a fraction of a second. Instead of opening a browser and filling a form, request the token from the API directly, using the same approach as the Auth Client (see `03-auth-tokens.md`):

```ts
import { test as setup, request } from '@playwright/test';

setup('log in via API', async ({ playwright }) => {
  const ctx = await playwright.request.newContext();
  const res = await ctx.post('/api/login', {
    data: { email: process.env.USER_EMAIL, password: process.env.USER_PASSWORD },
  });
  expect(res.ok()).toBeTruthy();

  await ctx.storageState({ path: 'playwright/.auth/user.json' });
  await ctx.dispose();
});
```

This is exactly the "set up via the API, verify via the UI" principle (see `01-why-api-testing-in-playwright.md`). `storageState` is its clearest application.

## More Than One User Type

A real project has different roles. Save a file for each role:

```ts
setup('admin login', async ({ page }) => { /* … */
  await page.context().storageState({ path: 'playwright/.auth/admin.json' });
});

setup('user login', async ({ page }) => { /* … */
  await page.context().storageState({ path: 'playwright/.auth/user.json' });
});
```

And in the config, one project per role, or inside a specific test file (see `../06-test-annotations-reference.md`, `test.use`):

```ts
test.use({ storageState: 'playwright/.auth/admin.json' });

test('admin sees the dashboard', async ({ page }) => {
  await page.goto('/admin');
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

## When Not to Use It

This is the point that separates correct use from laziness:

- **The login test itself.** Obviously: you can't skip the thing you're testing.
- **The Register test.** It creates a new user anyway.
- **The Logout and session-expiry tests.**
- **A test that changes the user's state**, like changing the password, because it invalidates the saved session and breaks other tests.

For these cases, clear the saved state explicitly:

```ts
test.use({ storageState: { cookies: [], origins: [] } });

test('user can log in', async ({ page }) => {
  await page.goto('/login');
  // … a completely clean browser
});
```

## Two Important Points

**1. The files never go to Git.**

```
playwright/.auth/
```

These are files containing real tokens. Pushing them to the repository is a credentials leak, even if the repository is private (see `../02-automation-project-structure.md`, Root Files).

**2. The token expires.**

If the token lives for an hour and the suite takes two, the last tests will fail mysteriously. The solution: `storageState` is regenerated on every run through the setup, so you don't store it between runs; you generate it fresh every time (see `03-auth-tokens.md`, The Token Expiring Mid-Run).

## The Gain in Numbers

Fifty tests, with login through the screen taking eight seconds:

| Approach | Time |
|---|---|
| Login in every test | 50 × 8 s = ~7 minutes |
| `storageState` via the screen | 8 s once = 8 seconds |
| `storageState` via the API | Under a second |

And on top of the time: fifty potential points of failure became one.

## Summary

- `storageState` saves the cookies and `localStorage` to a file and loads them in every test, so it starts logged in without going through the login page.
- The recommended shape: `auth.setup.ts` + `dependencies` in the config, so it runs once before everything.
- Save the state after confirming login succeeded (`waitForURL`), not right after clicking the button.
- The fastest is logging in via the API instead of the screen, which is exactly the "set up via the API, verify via the UI" principle.
- For multiple roles: one file per role, and `test.use({ storageState })` in the file that needs it.
- Don't use it in the login, register, logout, and password-change tests, and clear the state explicitly in them.
- `playwright/.auth/` must be in `.gitignore`: it contains real tokens.
