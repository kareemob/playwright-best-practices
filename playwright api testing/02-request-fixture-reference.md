# Complete `request` Fixture Reference

## Introduction

The `request` fixture, API Assertions, testing `/api/register` and `/api/todos`, the `authClient` and `todoClient`, and the Models: this document gathers the syntax behind all of them.

It's a reference. Not something you read once and forget: it's the page you come back to every time you write a request and don't remember where the headers go, or why the query string isn't showing up.

Bookmark it.

## Objectives

After reading this, you should be able to:

- Find the syntax of any request in seconds without opening the documentation
- Know every option you can pass and when to use it
- Tell the difference between the `request` fixture, `page.request`, and `newContext`
- Read the response the right way and write an Assertion with a useful failure message

## The Methods

They all return `Promise<APIResponse>`, and they all take the same shape: a URL, and an optional options object.

| Method | Syntax | When |
|---|---|---|
| `get` | `request.get(url, options)` | Reading data |
| `post` | `request.post(url, options)` | Creating |
| `put` | `request.put(url, options)` | Full replacement |
| `patch` | `request.patch(url, options)` | Partial update |
| `delete` | `request.delete(url, options)` | Deleting |
| `head` | `request.head(url, options)` | Headers only, no body |
| `fetch` | `request.fetch(url, { method: 'PURGE' })` | Any other method |

```ts
const res = await request.get('/api/todos');
const res = await request.post('/api/login', { data: { email, password } });
const res = await request.patch('/api/todos/12', { data: { done: true } });
const res = await request.delete('/api/todos/12');
```

> **Tip**
> URLs can be relative if you set `baseURL` in `playwright.config`. That way you write `/api/todos` instead of the full URL, and you can switch between development and production from one place (see `../playwright configs/01-playwright-config-map.md`).

## The Options Object

This is what you usually forget. All options are optional.

| Option | Type | What it does |
|---|---|---|
| `data` | object / string / Buffer | The body. An object is sent as JSON automatically |
| `params` | object | The query string |
| `headers` | object | Extra headers for this request |
| `form` | object | A body in `x-www-form-urlencoded` format |
| `multipart` | object | File uploads: `multipart/form-data` |
| `timeout` | number | Request timeout in milliseconds (0 = no timeout) |
| `failOnStatusCode` | boolean | Throws an error automatically if the response isn't successful |
| `ignoreHTTPSErrors` | boolean | Ignores an invalid SSL certificate |
| `maxRedirects` | number | Number of allowed redirects |

### `data`: The Body

```ts
// Object → sent as JSON, and Content-Type is set on its own
await request.post('/api/todos', {
  data: { title: 'Buy milk', done: false },
});

// Raw text
await request.post('/api/raw', {
  data: '{"title":"First task"}',
  headers: { 'Content-Type': 'application/json' },
});
```

### `params`: The Query String

```ts
await request.get('/api/todos', {
  params: { page: 2, done: false, q: 'حليب' },
});
// → /api/todos?page=2&done=false&q=%D8%AD%D9%84%D9%8A%D8%A8
```

Don't build the query string manually. `params` does the encoding for you, and that matters with non-Latin text such as Arabic.

### `headers`

```ts
await request.get('/api/todos', {
  headers: {
    Authorization: `Bearer ${user.token}`,
    'Accept-Language': 'ar',
  },
});
```

### `form`: A Traditional Form

```ts
await request.post('/api/login', {
  form: { email: 'ahmad@test.com', password: 'P@ss123' },
});
```

Use it when the API expects `x-www-form-urlencoded`, not JSON. Not every API accepts JSON, and the errors here come out as vague 400s.

### `multipart`: Uploading a File

```ts
await request.post('/api/avatar', {
  multipart: {
    userId: '42',
    file: {
      name: 'avatar.png',
      mimeType: 'image/png',
      buffer: Buffer.from(await fs.promises.readFile('tests/fixtures/avatar.png')),
    },
  },
});
```

### `failOnStatusCode`

```ts
// Throws immediately if the response is 4xx or 5xx
await request.post('/api/todos', {
  data: { title: 'Buy milk' },
  failOnStatusCode: true,
});
```

> **Tip**
> Set it to `true` in setup steps, not in the Tests themselves. When setup fails, you want it to blow up immediately with a clear message. In the Test, you want to check the `status` yourself with `expect`.

## Reading the Response: `APIResponse`

| Method | Returns | Note |
|---|---|---|
| `status()` | `number` | For example `200`. Not an async function |
| `statusText()` | `string` | For example `'Created'` |
| `ok()` | `boolean` | `true` if the status is between 200 and 299 |
| `json()` | `Promise<any>` | Parses the body as JSON |
| `text()` | `Promise<string>` | The body as text |
| `body()` | `Promise<Buffer>` | The raw body: for files and images |
| `headers()` | `object` | The response headers as an object |
| `headersArray()` | `array` | Useful when the same header repeats |
| `url()` | `string` | The final URL after redirects |
| `dispose()` | `Promise<void>` | Releases the body from memory |

```ts
const res = await request.post('/api/login', {
  data: { email: 'ahmad@test.com', password: 'P@ss123' },
});

console.log(res.status());          // 200
console.log(res.ok());              // true
const body = await res.json();      // { token: '…', user: { … } }
console.log(res.headers()['content-type']);
```

> **Warning**
> `status()`, `ok()`, and `headers()` don't need `await`: they're ready values. But `json()`, `text()`, and `body()` are Promises. Forgetting `await` with `json()` gives you a Promise object instead of the data, and the Assertion fails with a strange message.

## The Three Contexts: The Most Important Difference

### 1. The `request` Fixture: The Default

```ts
test('the todo list is empty for a new user', async ({ request }) => {
  const res = await request.get('/api/todos');
  await expect(res).toBeOK();
});
```

- Completely isolated: it has nothing to do with the browser.
- Takes `baseURL` and `extraHTTPHeaders` from the config.
- **Doesn't have the browser's cookies**, even if the `page` is logged in.
- Playwright creates it and disposes of it for you.

### 2. `page.request`: Shares the Page's Session

```ts
test('deleting a todo via the API is reflected on the screen', async ({ page }) => {
  await loginPage.loginAs(page, user);          // login through the screen

  // Same cookies as the page: no need to pass a token
  const res = await page.request.delete('/api/todos/12');
  await expect(res).toBeOK();

  await page.reload();
  await expect(todosPage.item('Buy milk')).toBeHidden();
});
```

This is the core difference: `page.request` **shares cookies and the session** with the page. So if the user is logged in in the browser, the request goes out logged in too, with no extra work.

| | `request` | `page.request` |
|---|---|---|
| Browser cookies | ❌ No | ✅ Yes |
| Needs a browser | ❌ No | ✅ Yes |
| Use | Independent setup and verification | A change inside a running UI journey |

### 3. `playwright.request.newContext()`: A Context You Build

```ts
test('a request with custom headers', async ({ playwright }) => {
  const ctx = await playwright.request.newContext({
    baseURL: 'https://staging.example.com',
    extraHTTPHeaders: { Authorization: `Bearer ${token}` },
  });

  const res = await ctx.get('/api/todos');
  await expect(res).toBeOK();

  await ctx.dispose();     // ← required
});
```

Use it when you want settings different from the config: another environment, or a special token. And pay attention: you created it, so you're the one who has to call `dispose()`.

## The Right Assertion

```ts
// ✅ The best
await expect(res).toBeOK();

// ❌ Works, but its failure message isn't helpful
expect(res.ok()).toBeTruthy();
```

The difference is in the message when it fails. The second says "expected true, received false" and nothing else. `toBeOK()` prints the method, the URL, the status, and the response body, so you know what happened without running the Test again.

```ts
const res = await request.post('/api/todos', { data: { title: 'Buy milk' } });

await expect(res).toBeOK();
expect(res.status()).toBe(201);

const todo = await res.json();
expect(todo.title).toBe('Buy milk');
expect(todo).toHaveProperty('id');
```

> **Important**
> `toBeOK()` is the only one that needs `await` before `expect`, because it reads the body to build the failure message. The other Assertions on values are normal, without `await`.

## Summary

- All methods have the same shape: `request.method(url, options)`, returning an `APIResponse`. And `fetch` for the rare cases.
- The options you forget: `params` for the query string, `form` for forms, and `multipart` for files. Don't build a query string manually.
- `status()`, `ok()`, and `headers()` without `await`; `json()`, `text()`, and `body()` with it.
- `request` is isolated and doesn't have the browser's cookies. `page.request` shares the page's session, and that's the difference that saves you from passing the token.
- `playwright.request.newContext()` when you want different settings, and it requires `dispose()` afterwards.
- Use `await expect(res).toBeOK()`, not `expect(res.ok()).toBeTruthy()`. The clearer message saves you a full run.
- `failOnStatusCode: true` in setup steps so they blow up early, not in the Tests themselves.
