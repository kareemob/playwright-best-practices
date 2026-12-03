# Why the Page Object Model, and What Its Problems Are

## Introduction

Picture a project where Login, Register, adding a todo, and deleting a todo are all automated, and all the Tests pass.

But open any of those files and look. You'll find the same line repeated in five places: `page.getByLabel('Email')`. The same button, the same field, the same URL.

Now imagine a developer changes the label from `Email` to `Email Address`. How many files do you have to open?

This document answers two questions: why the Page Object Model, and what it costs. Because it has a real cost, and most people who teach it only talk about the first half.

## Objectives

After reading this, you should be able to:

- Explain the real problem the Page Object Model solves
- Know four problems it brings with it that people rarely talk about
- Decide when a Page Object is worth it, and when it's overkill
- Review someone else's Framework and see whether POM has become a burden instead of a help

## The Problem: Duplication Isn't in the Code, It's in the Knowledge

Let's look at the current shape. These are five files from a project:

```ts
// tests/login.spec.ts
await page.getByLabel('Email').fill('ahmad@test.com');
await page.getByLabel('Password').fill('P@ss123');
await page.getByRole('button', { name: 'Login' }).click();

// tests/add-todo.spec.ts
await page.getByLabel('Email').fill('ahmad@test.com');
await page.getByLabel('Password').fill('P@ss123');
await page.getByRole('button', { name: 'Login' }).click();
await page.getByPlaceholder('New todo').fill('Buy milk');

// tests/delete-todo.spec.ts
await page.getByLabel('Email').fill('ahmad@test.com');
// … and the same thing in two more files
```

The problem isn't that you wrote the line five times. The problem is that **your knowledge of the screen's shape is now spread across five files.**

And that knowledge changes. The developer changes the label, adds a field, moves the button. And every change on their side becomes fifteen edits on yours: in five files, in three places per file.

The Page Object Model says one simple thing: **put the knowledge of the screen in one place.**

```ts
// pages/LoginPage.ts
export class LoginPage {
  constructor(private page: Page) {}

  private email    = () => this.page.getByLabel('Email');
  private password = () => this.page.getByLabel('Password');
  private submit   = () => this.page.getByRole('button', { name: 'Login' });

  async login(user: User) {
    await this.email().fill(user.email);
    await this.password().fill(user.password);
    await this.submit().click();
  }
}
```

The label changed? One line. That's the gain, and it's a real gain.

## Cost One: Indirection

Read this line:

```ts
await todosPage.add('Buy milk');
```

What actually happens? Does it type in a field? Press Enter? Click a button? Wait for something?

You don't know. You have to open `TodosPage.ts` to find out. And if `add` calls `waitForList`, which calls something in `BasePage`, you're now jumping between three files to understand one line.

And this hurts most during Debugging. The Test failed, and the Report says "`add` failed". Fine, but where inside `add`?

> **Tip**
> Use `test.step` inside the Page Object for its major steps. That way the Report shows you the details even though the code is hidden. Indirection becomes bearable when the Report makes up for it (see `../07-organizing-test-suite.md`, Question Three).

## Cost Two: The God Object

`TodosPage` starts with three methods. Six months later it's 600 lines.

Why? Because there's no rule saying what goes in and what doesn't. Every time someone needed something on the Todos page, they put it here. Now it has filtering, sorting, exporting, settings, and half the Assertions too.

And it gets worse than length: it becomes the file the whole team fights over in Git. Three people working on three features, and they're all editing the same file. Merge conflicts every day.

❌ One page that holds everything
✅ A page + small Components, each one responsible for one part (see `../02-automation-project-structure.md`, `components/`)

## Cost Three: Fragile Inheritance

This is the most dangerous one, because it looks elegant at the start.

```ts
// ❌ Everything inherits from here
export class BasePage {
  async goto(path: string) { /* … */ }
  async waitForToast() { /* … */ }
  async openUserMenu() { /* … */ }
  async acceptCookies() { /* … */ }
}

export class LoginPage extends BasePage {}
export class TodosPage extends BasePage {}
```

The problem: `LoginPage` inherited `openUserMenu`, even though there's no user menu on the login page at all. You now have methods that exist in places where they make no sense.

And worse: the day you modify `waitForToast` for one page, you break all the pages. A local change became a global change.

> **Warning**
> `BasePage` starts with a method or two, and ends up as a dumping ground. Anything that doesn't apply to every page without exception has no place in it.

## Cost Four: Premature Abstraction

This Test:

```ts
test('login page opens', async ({ page }) => {
  await page.goto('/login');
  await expect(page.getByRole('heading', { name: 'Login' })).toBeVisible();
});
```

Two lines. Clear. They don't need `LoginPage`, `BasePage`, or `HeaderComponent`.

If you wrapped them in three classes, you haven't "organized" anything; you've turned something readable into something you have to trace.

**The rule: abstraction comes after duplication, not before it. Repeat twice, and abstract on the third.**

## The Table: Cost vs Gain

| Problem | POM solution | Cost |
|---|---|---|
| Locator duplicated in five files | One place for Locators | You don't see the Locator while reading the Test |
| Screen change = 15 edits | One edit | You have to open another file to understand the line |
| Long, unreadable Test | Steps with clear names | The Page Object grows into a God Object |
| Every page repeats the same setup | A shared `BasePage` | Fragile inheritance: one change breaks everything |
| The team writes in different styles | A unified pattern | Premature abstraction complicates simple things |

Every row here is a real gain and a real cost. Whoever tells you POM has no downsides either hasn't built a large Framework, or has forgotten the pain.

## When It's Worth It, and When It Isn't

**✅ Use a Page Object when:**

- **More than one spec touches the same screen.** This is the first and most important condition.
- **The screen is relatively stable.** A screen that changes every week makes you edit the Page Object every week too.
- **The team is more than one person.** POM is a shared language, and its value grows with the number of people.
- **The Test needs more than five or six steps** on the same screen.

**❌ Don't use it when:**

- **Only one spec touches the screen.** Locators inside the Test are clearer.
- **You're trying something out (a spike)** and will delete the code in two days.
- **The Test is two lines,** and the Page Object would be longer than the Test itself.
- **The screen is still under development** and its shape changes daily.

> **Important**
> The Page Object Model is a pattern, not a law. Its goal is to make maintenance cheaper. The day you find yourself fighting the Framework instead of writing Tests, the Framework has become the problem, not the solution.

## Introducing It Step by Step

Don't apply the final shape all at once. Move the way a real project moves:

1. Set up the folders and understand what goes where
2. Move the Login Locators into a Constructor
3. Look at another way of writing Page Classes
4. Clean up the remaining Tests
5. Add Components when the page grows
6. Move `goto` inside the Pages
7. Hide the Implementation from the Test completely

At each step, look at the Test before and after. That way you feel the difference instead of memorizing a pattern.

## Summary

- The Page Object Model solves one core problem: knowledge of the screen's shape spread across many files. One change in the application used to cost fifteen edits.
- Cost one is Indirection: `todosPage.add()` doesn't tell you what it does, and Debugging becomes jumping between files. Make up for it with `test.step`.
- Cost two is the God Object: the page grows to 600 lines and becomes the daily Merge Conflicts file. Split it into Components.
- Cost three is fragile inheritance: `BasePage` piles up, and a small change in it breaks every page. Only put in it what truly applies to every page.
- Cost four is premature abstraction. A two-line Test doesn't need three classes. Repeat twice, abstract on the third.
- POM is worth it when more than one spec touches the screen, the screen is stable, and the team is more than one person. Otherwise, Locators inside the Test are clearer and more honest.
