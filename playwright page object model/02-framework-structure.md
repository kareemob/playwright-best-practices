# Framework Structure: Base Page, Components, and Helpers

## Introduction

Why the Page Object Model, and what it costs, is covered in `01-why-page-object-model.md`. Now the practical question: **where does your code go?**

This question seems simple until you open a project with forty files and don't know where to put a `uniqueEmail()` function. In `BasePage`? In `TodosPage`? In the `utils.ts` file that has become the graveyard for everything?

This document is about structure: what a Base Page really is, what a Component is, and where Helpers live, and how to avoid everything ending up in one huge file.

## Objectives

After reading this, you should be able to:

- Build a clear folder structure for any Playwright project
- Tell the difference between a Base Page and a Base Test, and know when you need each
- Write a Component Class tied to a Locator, not to a whole page
- Judge where any piece of code correctly belongs

## The Structure: The Full Shape

This is the same shape you'll find in real projects:

```
tests/
  login.spec.ts
  register.spec.ts
  add-todo.spec.ts
  delete-todo.spec.ts
pages/
  LoginPage.ts
  RegisterPage.ts
  TodosPage.ts
components/
  HeaderComponent.ts
  TodoItemComponent.ts
helpers/
  data.ts
  format.ts
api/
  clients/
    authClient.ts
    todoClient.ts
  models/
    User.ts
    Todo.ts
fixtures/
  index.ts
playwright.config.ts
```

Each folder answers a question:

- **`tests/`**: what are we testing?
- **`pages/`**: what does the screen know?
- **`components/`**: what repeats inside screens?
- **`helpers/`**: pure logic with no browser
- **`api/`**: how do we talk to the server?
- **`fixtures/`**: how do these things reach the Test?

## The Base Page: What Actually Goes In It

`BasePage` is the class every page inherits from. And the only question that matters: **what does every page, without exception, share?**

The answer is shorter than you'd expect:

```ts
// pages/BasePage.ts
import { Page } from '@playwright/test';
import { HeaderComponent } from '../components/HeaderComponent';

export abstract class BasePage {
  readonly header: HeaderComponent;

  constructor(protected readonly page: Page, private readonly path: string) {
    this.header = new HeaderComponent(page.getByRole('banner'));
  }

  async goto() {
    await this.page.goto(this.path);
  }
}
```

Only three things: the `page` instance, `goto`, and the `header` that really exists on every screen. And that's the **maximum**, not the minimum.

### How It Turns into a God Object

It starts like this, and three months later it becomes this:

```ts
// ❌ It became a dumping ground
export abstract class BasePage {
  async goto() { /* … */ }
  async waitForToast() { /* … */ }
  async openUserMenu() { /* … */ }
  async acceptCookies() { /* … */ }
  async uploadAvatar() { /* … */ }
  async switchLanguage() { /* … */ }
  async exportToCsv() { /* … */ }
}
```

`uploadAvatar` exists on every page, even though it only belongs to the profile page. And any change to it becomes a change to everything.

> **Warning**
> The practical test: before adding a method to `BasePage`, ask: "Does this apply to **every** page I have?" If the answer is "most of them", the answer is no. Put it in a Component or in the page it belongs to.

## The Base Test: Something Completely Different

There's constant confusion between the two, and the difference is clear:

| | Base Page | Base Test |
|---|---|---|
| Deals with | A screen | The Test lifecycle |
| Gives you | Locators and Actions | Setup and cleanup |
| Shape | `class extends` | `base.extend` |

In Playwright, the Base Test isn't a class at all: it's the `test` extended with Fixtures (see `../08-fixtures-instead-of-hooks.md`):

```ts
// fixtures/index.ts
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { TodosPage } from '../pages/TodosPage';

type Pages = {
  loginPage: LoginPage;
  todosPage: TodosPage;
};

export const test = base.extend<Pages>({
  loginPage: async ({ page }, use) => await use(new LoginPage(page)),
  todosPage: async ({ page }, use) => await use(new TodosPage(page)),
});

export { expect } from '@playwright/test';
```

**Inheritance is for pages, Fixtures are for Tests.** Don't mix them: one describes the shape of the application, and the other describes how the Test runs.

## The Component: Tied to a Locator, Not a Page

This is the point that separates a clean structure from one that collapses.

A Component takes a **root Locator**, not a Page:

```ts
// components/TodoItemComponent.ts
import { Locator } from '@playwright/test';

export class TodoItemComponent {
  constructor(private readonly root: Locator) {}

  private checkbox = () => this.root.getByRole('checkbox');
  private deleteBtn = () => this.root.getByRole('button', { name: 'Delete' });

  title() { return this.root.getByRole('heading'); }

  async complete() { await this.checkbox().check(); }
  async remove()   { await this.deleteBtn().click(); }
}
```

Why does this matter? Because there are ten todos on the page, and each has a Delete button. If the Component took a Page, it would hit Strict Mode immediately (see `../11-strict-mode.md`).

And when it takes a Locator, every query inside it is scoped to that element:

```ts
// pages/TodosPage.ts
export class TodosPage extends BasePage {
  constructor(page: Page) {
    super(page, '/todos');
  }

  item(title: string) {
    return new TodoItemComponent(
      this.page.getByRole('listitem').filter({ hasText: title })
    );
  }

  async add(title: string) {
    await this.page.getByPlaceholder('New todo').fill(title);
    await this.page.getByRole('button', { name: 'Add' }).click();
  }
}
```

And usage in the Test becomes close to natural language:

```ts
await todosPage.add('Buy milk');
await todosPage.item('Buy milk').complete();
await expect(todosPage.item('Buy milk').title()).toBeVisible();
```

> **Tip**
> The rule: **a Component takes a Locator, a Page takes a Page.** If you find yourself passing a Page to a Component, it usually isn't a Component; it's another page.

## Helpers: Pure Logic Only

A Helper is a function that knows nothing about the browser. Input, output, done:

```ts
// helpers/data.ts
export function uniqueEmail(prefix = 'user') {
  return `${prefix}+${Date.now()}@example.test`;
}

// helpers/format.ts
export function toIsoDate(date: Date) {
  return date.toISOString().split('T')[0];
}
```

Notice: there's no `page`, no `request`, and no `await` in either of them. That's the standard.

### A Helper That Touches the Page Isn't a Helper

```ts
// ❌ This doesn't belong here
export async function loginAndGoToTodos(page: Page, user: User) {
  await page.goto('/login');
  await page.getByLabel('Email').fill(user.email);
  await page.getByRole('button', { name: 'Login' }).click();
  await page.goto('/todos');
}
```

This function knows about the screen, so it belongs in `LoginPage`. Or, if it's setup repeated in every Test, it belongs in a Fixture.

**Any function that takes `page` as a parameter is a sign you put it in the wrong place.**

## Composition Over Inheritance

This is the most important rule in all of structure, and it solves most God Object problems.

❌ **Inheritance:** the page becomes a type of the Base:

```ts
export class TodosPage extends PageWithHeader {
  // inherited openUserMenu, logout, and switchLanguage
  // and can't inherit from anything else
}
```

✅ **Composition:** the page owns the Component:

```ts
export class TodosPage {
  readonly header: HeaderComponent;
  readonly filters: FiltersComponent;

  constructor(private readonly page: Page) {
    this.header  = new HeaderComponent(page.getByRole('banner'));
    this.filters = new FiltersComponent(page.getByTestId('filters'));
  }
}
```

The practical difference: with composition you can own more than one Component, remove one without breaking anything, and use the same `HeaderComponent` in ten pages without an inheritance chain. And usage becomes clearer too: `todosPage.header.logout()` instead of `todosPage.logout()`, which doesn't tell you where it came from.

## The Table: Where Does Your Code Go?

| Your code… | Location |
|---|---|
| Knows the Locators of a whole screen | `pages/` |
| Knows a part that repeats inside screens | `components/` |
| Pure logic with no `page` or `request` | `helpers/` |
| Talks to the server (HTTP) | `api/clients/` |
| Describes a data shape (User, Todo) | `api/models/` |
| Prepares something before the Test and cleans up after | `fixtures/` |
| An Assertion specific to a single screen | Inside the spec itself |

> **Important**
> If you can't find a place for your code in the table, don't create a `utils.ts` file. That file starts with two functions and ends with two hundred, and becomes the place nobody dares to open. Ask yourself first: is it screen knowledge? Lifecycle? Or pure logic?

## Summary

- Structure answers questions; it doesn't just arrange files: `pages` = screen knowledge, `components` = repeating parts, `helpers` = pure logic, `fixtures` = lifecycle.
- Only what applies to every page goes into the Base Page: the `page`, `goto`, and the `header`. Anything else turns it into a God Object.
- The Base Test isn't a class: it's `base.extend` with Fixtures. Inheritance for pages, Fixtures for Tests.
- A Component takes a root Locator, not a Page. That way every query inside it is scoped, and you don't hit Strict Mode when there are ten similar elements.
- A Helper never touches `page`. Any function that takes `page` as a parameter belongs in a Page Object or a Fixture, not in `helpers/`.
- Composition over inheritance: let `TodosPage` own `HeaderComponent` instead of inheriting from it. You can own more than one, and remove any of them without breaking the chain.
- Don't create `utils.ts`. Code without a clear place is usually code you haven't fully understood yet.
