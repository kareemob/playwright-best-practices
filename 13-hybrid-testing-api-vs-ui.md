# Hybrid Testing: When to Use the API and When to Use the UI

## Introduction

You have two tools in the same box. You can test through the screen with `page`, and you can test through the API with `request`. Both in the same project, with the same Runner, and the same Report.

But the question you have to answer before every Test you write is: **where does this scenario belong?**

The wrong answer costs you from both sides. If you test everything through the screen, the suite becomes slow and fragile. And if you test everything through the API, all the Tests pass while you don't know whether the button can even be clicked.

This document is the decision framework. Not a personal opinion: rules you can always apply to any scenario you see.

## Objectives

After reading this, you should be able to:

- Judge any scenario: API, UI, or hybrid
- Know what only the screen can prove, and what the API proves faster and more reliably
- Apply the pyramid idea inside the E2E project itself
- Write a complete hybrid Test for a Todo application

## What Only the Screen Can Prove

Some things have no other way to be tested. The API can be 100% correct and the user still can't use the application.

- **That the button actually gets clicked.** An element covered by an overlay, disabled, or off-screen: the API knows nothing about it (see `playwright actions/01-actionability-checks.md`).
- **That the element actually renders.** `/api/todos` returned ten tasks, and the list on the screen is empty because of a JavaScript error.
- **That the frontend calls the right endpoint.** The most common bug isn't in the backend: it's that the frontend forgot to call, or called with the wrong payload.
- **The error message that reaches the user.** The API returns 422. So what does the user see? A clear message? Or a white screen?
- **The full journey from a human's seat.** Login → add a task → refresh the page → the task is still there.

Whenever the question is "**can the user do it?**", the answer is on the screen, and there's no substitute.

## What the API Proves Faster and More Reliably

On the other hand, there are things for which the screen is the worst place to test.

- **Data correctness.** Was `createdAt` saved correctly? Is `userId` linked to the right user? The screen doesn't even display these.
- **Validation rules.** A short password, an email without @, an empty field, a thousand-character text. Twenty cases, each one a single `POST`.
- **The permissions matrix.** A regular user trying to reach another user's data. This is the most dangerous category of bugs in any application, and the fastest to test through the API, because the screen doesn't even show the button for you to click.
- **Status Codes.** 401 vs 403 vs 404. The screen might show the same message for all three.
- **Anything data-driven.** Twenty cases through the API take seconds. The same through the screen take minutes, and each one is an extra point of failure.

> **Tip**
> One quick check: **if the scenario has no shape on the screen, it has no place on the screen.** "The token expires after an hour" has no shape. Go to the API.

## The Pyramid, but Inside the E2E Project

You've probably heard of the testing pyramid: lots of Unit, less Integration, little E2E. That's discussed at the organization level, and you usually don't control it.

The idea that makes the difference: there's another pyramid **inside the Playwright project itself**, and that one you control completely.

```
        ▲   Full UI journeys  ← very few (5–10)
       ▲▲▲  Hybrid Tests      ← medium (20–40)
      ▲▲▲▲▲ API Tests         ← the majority (60–70%)
```

- **The base of the pyramid: API Tests.** Validation, permissions, status codes, edge cases. Fast, stable, and cheap.
- **The middle: hybrid Tests.** Set up via the API, verify via the screen. This is the category you'll write most in real work.
- **The top: full UI journeys.** The critical paths that really run from scratch: registration, login, payment. Five journeys are enough, not eighty.

> **Important**
> The top isn't "the most important". The top is the **most expensive**. Every full UI journey costs you run time and a chance of Flakiness. Keep it for the paths that, if they broke, the company would lose money (see `12-what-to-automate.md`).

## A Todo Application: The Table

Let's apply this to a Todo project:

| Scenario | Where? | Why |
|---|---|---|
| Registering a new user | UI | A critical path, and we need to confirm the form actually submits |
| Duplicate email rejected | API | A validation rule, with no extra value on the screen |
| Error message for a short password | UI | The message itself is what's required: the user has to see it |
| Adding a todo shows it in the list | Hybrid | Set up the user via the API, verify it appears on the screen |
| Deleting a todo | Hybrid | Delete from the screen, confirm the deletion via the API |
| Another user's todo can't be deleted | API | Permissions: it has no shape on the screen at all |

Notice that "duplicate email" and "short password" are both validation rules, but they belong in different places. The difference is that the second requires a message the user sees. The first requires that the server rejects.

**The question isn't "is this validation?". The question is "who benefits from the check?"**

## A Complete Hybrid Test

This is the shape you'll write most often. Setup via the API, action via the screen, and confirmation via the API:

```ts
import { test, expect } from '../fixtures';
import { authClient } from '../api/authClient';
import { todoClient } from '../api/todoClient';
import { TodosPage } from '../pages/TodosPage';

test('deleting a todo removes it from the UI and the database', async ({ page, request }) => {
  // 1) Setup: via the API, fractions of a second
  const user = await authClient.registerRandomUser(request);
  const todo = await todoClient.create(request, user.token, 'Buy milk');

  // 2) Action and verification: via the screen, because that's where the user is
  const todosPage = new TodosPage(page);
  await todosPage.gotoAs(user);
  await todosPage.delete('Buy milk');
  await expect(todosPage.item('Buy milk')).toBeHidden();

  // 3) Confirmation: via the API, because the screen isn't enough
  const remaining = await todoClient.list(request, user.token);
  expect(remaining.find((t) => t.id === todo.id)).toBeUndefined();
});
```

The third step is what makes the difference. The element disappeared from the screen; that doesn't mean it was deleted. The frontend might have removed it locally and never called the API. The user refreshes the page and finds the task came back.

That's a real bug that happens a lot, and a Test that only checks the screen won't catch it.

> **Warning**
> Don't reverse the order. If you confirm via the API before checking the screen, it might pass because the request went through, and you won't know whether the screen updated. **The screen first, then the API.**

## How This Fits With Everything Else

This isn't a new idea; it's the natural result of what's already in this knowledge base:

- **Atomic, focused, and clean tests:** setup via the API is what makes every Test independent and clean. A new user for every Test in under a second (see `08-fixtures-instead-of-hooks.md`).
- **`storageState`:** skipping the login screen is the first and biggest application of the idea. Log in via the API, and start the Test already inside (see `playwright api testing/04-storage-state.md`).
- **Clients and Models:** these aren't architectural decoration. They're what make the single setup line possible (see `playwright api testing/03-auth-tokens.md` and `playwright page object model/03-pom-vs-fixtures-vs-helpers.md`).

And the rule that sums it all up:

**Set up via the API, verify via the UI, and confirm via the API when the screen isn't enough.**

## Summary

- The screen proves one thing that has no substitute: that the user can. The button gets clicked, the element renders, the frontend calls the right endpoint, and the message arrives.
- The API proves correctness and precision faster: data correctness, validation, permissions, status codes, and anything with twenty cases.
- Inside the Playwright project there's a pyramid of its own: a majority of API Tests, a hybrid middle, and only about five full UI journeys.
- The quick decision check: if the scenario has no shape on the screen, it has no place on the screen.
- The hybrid shape is three steps: setup via the API → action and verification on the screen → confirmation via the API. And the order matters: the screen before the API.
- An element disappearing from the screen isn't proof that it was deleted. Without the confirmation step, you miss one of the most common bugs.
- The final rule: set up via the API, verify via the UI, and confirm via the API when the screen isn't enough.
