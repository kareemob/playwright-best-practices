# POM vs Fixtures vs Helpers

## Introduction

You have three tools for sharing code: the Page Object, the Fixture, and the Helper. All of them prevent duplication, and all of them look like an acceptable solution to any problem.

And that's where the real problem starts. When any tool seems to solve any problem, you choose by mood, and six months later you have a Page Object that logs in, a Helper that opens a browser, and a Fixture full of Locators.

This document settles the decision. Each tool answers a single question, and once you know the question, the choice becomes automatic.

## Objectives

After reading this, you should be able to:

- Know the question each of the three tools answers
- Diagnose existing code and know whether it's in the wrong place
- Use a decision table instead of intuition
- Combine the three together in the modern, established shape

## Each Tool and the Question It Answers

| Tool | Answers | Contains |
|---|---|---|
| Page Object | "What does this screen know?" | Locators and Actions |
| Fixture | "What must be ready before the Test and cleaned up after it?" | Lifecycle and Dependency Injection |
| Helper | "What's the repeated pure logic?" | Stateless functions with no `page` |

The sentence to remember: **the Page Object knows about the screen, the Fixture knows about time, and the Helper knows about nothing.**

## The Same Problem, Three Ways

Let's take a real problem: every Test needs a new user, logged in, and standing on the Todos page.

### ❌ Way One: Page Object

```ts
// pages/LoginPage.ts
export class LoginPage {
  async createUserAndLogin() {
    const email = `user${Date.now()}@example.test`;
    await this.page.request.post('/api/register', {
      data: { email, password: 'P@ss123' },
    });
    await this.login(email, 'P@ss123');
    await this.page.goto('/todos');
  }
}
```

It works. But `LoginPage` now does three things that have nothing to do with the login page: it generates data, calls the API, and navigates you to another page.

The page now knows about things outside its screen. And once that happens, nobody can guess what's inside any method.

### ❌ Way Two: Helper

```ts
// helpers/auth.ts
export async function setupLoggedInUser(page: Page) {
  const email = `user${Date.now()}@example.test`;
  await page.request.post('/api/register', { data: { email, password: 'P@ss123' } });
  await page.getByLabel('Email').fill(email);
  await page.getByRole('button', { name: 'Login' }).click();
  await page.goto('/todos');
}
```

And the usage:

```ts
test.beforeEach(async ({ page }) => {
  await setupLoggedInUser(page);
});
```

A bit better, but it has two problems. It takes `page`, so it isn't a Helper at all. And there's no cleanup: the user stays in the database when the Test finishes.

### ✅ Way Three: Fixture

```ts
// fixtures/index.ts
export const test = base.extend<{ user: User }>({
  user: async ({ request }, use) => {
    const user = await authClient.registerRandomUser(request);
    await use(user);
    await authClient.deleteUser(request, user);   // cleanup
  },
});
```

Here everything is in its place: setup and cleanup are tied to the Test's lifecycle, and the Test asks for `user` and forgets about it.

### So Where's the Right Helper?

The Helper is part of the story, but in a smaller place than you'd expect:

```ts
// helpers/data.ts
export function uniqueEmail(prefix = 'user') {
  return `${prefix}+${Date.now()}@example.test`;
}
```

This is a real Helper: it takes a value, returns a value, and knows nothing about Playwright. You can call it from a Fixture, from a Page Object, and from `authClient`, because it depends on nothing.

> **Important**
> The decisive test for a Helper: **if you removed Playwright from the project, would the function still work?** If yes, it's a Helper. If not, it's a Page Object or a Fixture.

## Decision Table

Answer the first three columns, and take the answer from the last one:

| Knows about the screen? | Sets up and cleans up? | Repeated across files? | Choice |
|---|---|---|---|
| ✅ | ❌ | ✅ | Page Object |
| ✅ | ❌ | ❌ | Keep it inside the spec |
| ❌ | ✅ | ✅ | Fixture |
| ❌ | ✅ | ❌ | `beforeEach` in the same file |
| ❌ | ❌ | ✅ | Helper |
| ✅ | ✅ | ✅ | Fixture that returns a Page Object ← the most common shape |
| ❌ | ❌ | ❌ | Write it directly in the Test |

The second-to-last row is the one you'll land on in most real cases. And it's not a contradiction; it's composition.

## The Modern Shape: A Fixture That Gives You a Page Object

A fixture can depend on another fixture (see `../08-fixtures-instead-of-hooks.md`). Here we compose all the layers.

```ts
// fixtures/index.ts
import { test as base } from '@playwright/test';
import { authClient } from '../api/clients/authClient';
import { LoginPage } from '../pages/LoginPage';
import { TodosPage } from '../pages/TodosPage';
import { User } from '../api/models/User';

type Fixtures = {
  user: User;
  loginPage: LoginPage;
  todosPage: TodosPage;
};

export const test = base.extend<Fixtures>({
  // 1. The API Client creates a user, and deletes it afterwards
  user: async ({ request }, use) => {
    const user = await authClient.registerRandomUser(request);
    await use(user);
    await authClient.deleteUser(request, user);
  },

  // 2. A Page Object with no setup: just handed over
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  // 3. A Page Object ready and logged in
  todosPage: async ({ page, user, loginPage }, use) => {
    await loginPage.goto();
    await loginPage.login(user);

    const todosPage = new TodosPage(page);
    await todosPage.waitForLoaded();
    await use(todosPage);
  },
});

export { expect } from '@playwright/test';
```

And the Test becomes:

```ts
import { test, expect } from '../fixtures';

test('adding a todo shows it in the list', async ({ todosPage }) => {
  await todosPage.add('Buy milk');
  await expect(todosPage.item('Buy milk').title()).toBeVisible();
});
```

Two lines. And behind them: a new user via `/api/register`, login, waiting for the page, and deleting the user when finished.

Notice how every layer stayed clean:

- `authClient` knows only about the API
- `LoginPage` knows only about the login screen
- `TodosPage` knows only about the Todos screen
- The Fixture knows only about order and time

None of them knows more about the others than necessary.

> **Tip**
> Keep the Page Object **dumb on purpose**. It doesn't know how to log in, generate data, or call an API. It only knows the shape of its screen. The Fixture is what arranges them together.

## The Four Common Mistakes

**❌ A Page Object with Assertions for everything.** The Page Object returns a Locator, and `expect` stays in the Test, because the Test is what decides what success is.

**❌ A Fixture with Locators.** If you find `page.getByRole` inside a fixture, that's screen knowledge; it belongs in a Page Object.

**❌ A Helper that takes `page`.** Every time you see `function doSomething(page: Page)`, that's a Page Object or a Fixture dressed up as a Helper.

**❌ A Fixture for everything.** If the setup is specific to one file and won't be repeated, `beforeEach` is shorter and more explicit. Fixtures are for setup repeated across files.

> **Warning**
> The most costly mistake: a Page Object that does `login()` inside every method. You think you're making things easier, but you're actually making every Test pay for a hidden login, and you lose the ability to test anything without logging in.

## A Quick Test for Any Code

Before putting any function somewhere, go through the three in order:

1. **Does it touch `page` or a locator?** If not → Helper. Done.
2. **Does it have setup before and cleanup after?** If yes → Fixture.
3. **Otherwise** → Page Object or Component.

Three questions, and you reach the answer in seconds, without a Code Review debate about personal taste.

## Summary

- Each tool has one question: the Page Object knows about the screen, the Fixture knows about time, and the Helper knows about nothing.
- The decisive test for a Helper: if you removed Playwright, would the function still work? If not, it isn't a Helper.
- Setup with cleanup = always a Fixture. The Page Object doesn't clean up, and the Helper has no lifecycle at all.
- The most common and most correct shape: a Fixture that returns a ready Page Object, built on a user fixture, built on `authClient`. Every layer knows only its own job.
- Keep the Page Object dumb on purpose: it doesn't log in, generate data, or call an API. The Fixture is the conductor.
- Assertions stay in the Test. The Page Object returns a Locator, and the Test decides what success is.
- Three questions settle any debate: Does it touch `page`? Does it have cleanup? Is it repeated across files?
