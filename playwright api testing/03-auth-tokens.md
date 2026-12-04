# Handling Auth Tokens: Practical Patterns

## Introduction

You built the `authClient`, and now you have a new user in every Test. But the moment you try to add a todo via the API, you get back `401 Unauthorized`.

The reason is simple: the API doesn't know who you are. You have to prove it, and in most modern applications that proof is called a **Token**.

This document is about the token: where it lives after login, how to pass it, how to build an authenticated context once, and what to do when it expires mid-run.

> **Important**
> Don't confuse this with `storageState`. `storageState` saves the browser session so the screen starts logged in. This document is about the token you pass in API requests. Both solve the same problem in two different worlds, and in a real project you'll use both.

## Objectives

After reading this, you should be able to:

- Find the token after login, wherever it lives
- Pass it as a header the right way
- Build an authenticated request context and wrap it in a Fixture
- Handle the token expiring mid-run
- Protect credentials and never push them to Git

## First Question: Where Is the Token?

After `/api/login` succeeds, the token is in one of three places. And before writing any code, open the browser's **Network** tab and see exactly where.

### 1. In the Response Body: The Most Common

```ts
const res = await request.post('/api/login', {
  data: { email: 'ahmad@test.com', password: 'P@ss123' },
});

const { token } = await res.json();
```

### 2. In the `Set-Cookie` Header

```ts
const cookies = res.headersArray()
  .filter((h) => h.name.toLowerCase() === 'set-cookie')
  .map((h) => h.value);
```

Here you usually don't need to touch it at all: use `page.request` or a context that carries cookies, and it gets passed on its own (see `02-request-fixture-reference.md`, The Three Contexts).

### 3. In `localStorage`: After Logging In Through the Screen

```ts
await loginPage.loginAs(page, user);

const token = await page.evaluate(() => localStorage.getItem('token'));
```

This is the only case where you need a browser to reach the token. If you can avoid it and get it from the API directly, do that: faster and more stable.

## Passing It as a Header

The standard form:

```ts
await request.post('/api/todos', {
  headers: { Authorization: `Bearer ${user.token}` },
  data: { title: 'Buy milk' },
});
```

And that's exactly what the `todoClient` hides from you:

```ts
// clients/todoClient.ts
export const todoClient = {
  async add(request: APIRequestContext, token: string, title: string) {
    const res = await request.post('/api/todos', {
      headers: { Authorization: `Bearer ${token}` },
      data: { title },
      failOnStatusCode: true,
    });
    return res.json();
  },
};
```

> **Warning**
> Watch the word `Bearer` and the space after it. The mistake that stops people for a whole hour is sending the token alone without `Bearer`, and the API returns 401 with no explanation. If the token is correct and the response is 401, check the format before you doubt the token.

## Cleaner: A Ready Authenticated Context

Passing the header in every request works, but it repeats. The alternative: a request context that carries the token from the start.

```ts
const apiContext = await playwright.request.newContext({
  baseURL: process.env.BASE_URL,
  extraHTTPHeaders: {
    Authorization: `Bearer ${user.token}`,
    Accept: 'application/json',
  },
});

// No header on any request: it's added on its own
await apiContext.post('/api/todos', { data: { title: 'Buy milk' } });
await apiContext.get('/api/todos');

await apiContext.dispose();
```

Every request from `apiContext` goes out authenticated. And that makes the Test code much cleaner.

### Even Cleaner: Wrap It in a Fixture

This is the final shape you'll use in a real project:

```ts
// fixtures.ts
type ApiFixtures = {
  user: User;
  api: APIRequestContext;
};

export const test = base.extend<ApiFixtures>({
  user: async ({ request }, use) => {
    const user = await authClient.registerRandomUser(request);
    await use(user);
    await authClient.deleteUser(request, user);
  },

  api: async ({ playwright, user }, use) => {
    const ctx = await playwright.request.newContext({
      baseURL: process.env.BASE_URL,
      extraHTTPHeaders: { Authorization: `Bearer ${user.token}` },
    });
    await use(ctx);
    await ctx.dispose();          // cleanup guaranteed
  },
});
```

And the usage:

```ts
test('adding a todo via the API', async ({ api }) => {
  const res = await api.post('/api/todos', { data: { title: 'Buy milk' } });
  await expect(res).toBeOK();
});
```

One line in the Test, and behind it: a new user, a fresh token, an authenticated context, and cleanup when finished. Isolation and authentication are now part of the structure, not work you have to remember every time (see `../08-fixtures-instead-of-hooks.md`).

## Why Not Put the Token in the Config

The first idea that comes to people's minds:

```ts
// ❌ playwright.config.ts
use: {
  extraHTTPHeaders: {
    Authorization: `Bearer ${process.env.API_TOKEN}`,
  },
}
```

It works today, and it'll wear you out tomorrow. Three problems:

1. **A static token expires.** A week later you find the whole suite red, and the cause isn't in the code.
2. **One user for everyone.** Every Test runs with the same account, which breaks the Atomic and Clean principles.
3. **It leaks easily.** Someone pastes the token into the config instead of `.env`, and it goes to Git.

**The rule:** `extraHTTPHeaders` in the config is for **static** headers, like `Accept-Language` or a test environment key. The token is generated at runtime, in the Fixture. ✅

## The Token Expiring Mid-Run

The symptom is very clear when you see it: the suite is running green, and halfway through everything becomes 401. No code changed, and no Test is broken; the token simply expired.

It happens in three cases:

- The token lives for an hour, and the suite takes two.
- You generated the token once in `globalSetup` and shared it with everyone.
- You stored the token in a file from an old run.

The solutions, in order:

| Problem | Solution |
|---|---|
| One token for the whole suite | Generate it per Test in the Fixture, or `scope: 'worker'` if it's expensive |
| A long suite | Split it, or increase the token lifetime in the test environment |
| A sudden 401 on one request | Regenerate the token once and retry |
| A token stored in a file | Never store it between runs |

And the shape of the retry inside the client:

```ts
async function withRetryOn401(user: User, send: (token: string) => Promise<APIResponse>) {
  let res = await send(user.token);

  if (res.status() === 401) {
    user.token = await authClient.login(user.email, user.password);   // new token
    res = await send(user.token);
  }

  return res;
}
```

> **Tip**
> Don't generalize this trick. Put it in the client only, and only once. If you put it everywhere, a real 401 (an actual authentication failure in the application) will hide behind it and you'll never discover it.

## Credentials Never Go to Git

This point isn't up for debate. No password, no token, and no API key in the code.

```ts
// playwright.config.ts
import dotenv from 'dotenv';
dotenv.config();
const email = process.env.ADMIN_EMAIL!;
const password = process.env.ADMIN_PASSWORD!;
```

And in `.gitignore`:

```
.env
.env.local
playwright/.auth/
```

And commit a `.env.example` file with the project containing the names without values, so whoever comes after you knows what they need:

```
BASE_URL=
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

And on CI, the values come from the platform's Secrets, not from a committed file (see `../playwright configs/05-playwright-github-actions.md`):

```
ADMIN_PASSWORD=${{ secrets.ADMIN_PASSWORD }} npx playwright test
```

> **Warning**
> "The repository is private, so there's no problem" is an argument that falls apart the moment someone leaves the company, the repository is opened up, or someone copies the code to their machine. And worse: a token that was pushed once stays in Git history even if you delete it in the next commit. Don't push it in the first place.

## Summary

- The token is in one of three places: the response body (most common), `Set-Cookie`, or `localStorage`. Open the Network tab and look before you guess.
- The standard form is `Authorization: Bearer <token>`. Forgetting the word `Bearer` gives a vague 401: check it before you doubt the token.
- Cleaner than passing it in every request: an authenticated context via `playwright.request.newContext({ extraHTTPHeaders })`.
- Cleaner still: wrap it in a Fixture, with a new user, a token, a context, and cleanup all tied together.
- Don't put the token in the config. It expires, shares one user across all Tests, and leaks. The config is for static headers only.
- A token expiring mid-run shows up as a sudden 401 in the middle of a green suite. Generate the token at runtime, and regenerate it once on 401, in the client only.
- `.env` + `dotenv` + `.gitignore` + CI secrets. Whatever gets pushed to Git stays in its history.
