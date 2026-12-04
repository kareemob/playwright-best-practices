# Why Test the API Inside Playwright

## Introduction

E2E Testing means working on the screen: you open the browser, click buttons, and verify visible text.

But Playwright can also test the API, without a browser at all, with the same tool. Same `test`, same `expect`, same `npx playwright test`.

The natural question: there are dedicated API tools, so why do it here?

The answer isn't "because Playwright can". The answer is that it changes the shape of your whole project: it unifies your tools, and it opens up the fastest way to prepare your Tests.

## Objectives

After reading this, you should be able to:

- Explain why testing the API inside Playwright saves you a tool, a repository, and a whole CI pipeline
- Understand the "set up via the API, verify via the UI" principle, and why it's the foundation of fast Tests
- Judge when Playwright is enough for the API and when you need a dedicated tool
- Know the building blocks of an API layer inside Playwright

## Reason One: One Tool Instead of Four

Picture the common situation at any company. You have:

- Playwright for E2E
- A Postman collection for the API
- An Excel file with test data
- A second CI pipeline for the API

Four tools, four places to fail, and four skills everyone on the team has to learn.

And the worst outcome of this situation is that the Postman collection stays on one machine and nobody runs it. That's not a guess; it's the most common thing that happens in testing teams. The Collection is written once, and forgotten a month later.

When you move the API tests inside Playwright, it becomes:

| Item | Before | After |
|---|---|---|
| Tool | Playwright + Postman | Playwright |
| Language | TypeScript + JS scripts in Postman | TypeScript |
| Settings | `playwright.config` + Postman variables | `playwright.config` |
| Report | HTML report + Newman report | One HTML report |
| CI | Two pipelines | `npx playwright test` |

One command runs both, and one report gathers them:

```
npx playwright test
```

And the moment something fails, there's one place to open. You don't ask yourself whether the problem is in the UI or the API: the report shows you both side by side.

> **Tip**
> The same applies to personal skill. What you know about Locators, Fixtures, and Config applies here literally. You're not learning a new tool; you're extending a tool you already know.

## Reason Two, the Most Important: Set Up via the API, Verify via the UI

This reason alone is worth the whole topic.

Let's go back to a simple Test: "deleting a todo removes it from the list". What has to happen before you check the deletion?

1. A user exists
2. The user is logged in
3. There's a todo in the list

The way through the screen:

```ts
// ❌ Three setup steps through the UI, none of them what you're testing
test('deleting a todo removes it from the list', async ({ page }) => {
  await registerPage.register('ahmad@test.com', 'P@ss123');   // ~4 seconds
  await loginPage.login('ahmad@test.com', 'P@ss123');         // ~3 seconds
  await todosPage.add('Buy milk');                            // ~2 seconds

  await todosPage.delete('Buy milk');
  await expect(todosPage.item('Buy milk')).toBeHidden();
});
```

Nine seconds of setup, and one second of actual verification. And more dangerous than the time: you now depend on three screens that have nothing to do with deletion. The registration form changed? The delete Test fails.

And the same thing through the API:

```ts
// ✅ Setup via the API, verification via the screen
test('deleting a todo removes it from the list', async ({ page, request }) => {
  const user = await authClient.registerRandomUser(request);
  await todoClient.add(request, user.token, 'Buy milk');

  await loginPage.loginAs(page, user);
  await todosPage.delete('Buy milk');
  await expect(todosPage.item('Buy milk')).toBeHidden();
});
```

Setup now takes fractions of a second, and no longer goes through any screen. The Test now checks one thing only, which is exactly what **Focused** and **Atomic** tests mean.

> **Important**
> This is the idea that ties everything together. We're not only learning to test the API because it needs testing; we're building the tools we'll use inside E2E. The `authClient` and `todoClient` that test the API are the same ones the E2E fixtures use (see `../playwright page object model/03-pom-vs-fixtures-vs-helpers.md`).

## The Building Blocks

Each piece builds on the one before it:

1. **The `request` fixture**: the tool itself: how to send a request and read the response.
2. **API Assertions**: `toBeOK` and verifying the `body` and the `status`.
3. **Testing `/api/register` and `/api/todos`**: registering, adding, and deleting directly through the API.
4. **The Auth Client and the Todo Client**: gathering repeated requests into clean Classes.
5. **The User Model and the Todo Model**: clear types instead of `any` floating around the code.
6. **`storageState`**: using the API to skip the login screen entirely.

Notice that the last three aren't "API testing" in the literal sense. They're infrastructure for E2E.

## Let's Be Honest: When Is a Dedicated Tool Better?

Playwright is excellent for the API, but it isn't a specialized API tool. And there are real cases where a dedicated tool fits better:

| Situation | Why Playwright isn't the choice |
|---|---|
| Contract Testing | You want a tool like Pact that verifies the contract between two services. Playwright doesn't have that concept. |
| Deep Schema validation | You can do it with a library like Zod, but tools like REST Assured or Karate have cleaner built-in support. |
| Performance and load testing | k6 and JMeter are built for this. Playwright isn't a load tool, and don't try to make it one. |
| A Backend team owns the API | If they write tests in their own language and never open Playwright, leave them with their tools. |
| Hundreds of data-driven cases | A huge Suite that's entirely data? A dedicated tool gives you clearer organization and reports. |

The practical rule is simple:

- **Is the API part of the user journey you're testing?** → Playwright. ✅
- **Is the API a product of its own, with its own team and independent tests?** → A dedicated tool. ✅

> **Warning**
> The common mistake is moving all of the company's API tests to Playwright because you just learned it. Don't. Playwright wins when the API and the UI are in the same project and serve the same journey. Otherwise, you're just moving work from one place to another.

## Summary

- One tool instead of four. Same runner, same config, same report, same CI pipeline, and `npx playwright test` runs the API and the UI together.
- The Postman collection nobody runs is the real problem. A test that isn't in CI might as well not exist.
- The biggest reason isn't the testing itself, it's setup: set up via the API, verify via the UI. That's how a Test becomes fast, Atomic, and Focused.
- `authClient` and `todoClient` aren't only for the API itself: they're the infrastructure the E2E tests use.
- Playwright isn't a performance or Contract Testing tool. For load use k6, and for contracts use a dedicated tool.
- The rule: the API is part of a journey you're testing → Playwright. The API is an independent product with an independent team → a dedicated tool.
