# Response Validation in Playwright

## What Can We Validate?

1. **Status Code** — HTTP response code (200, 404, 500, etc.)
2. **Status Text** — Response status message ("OK", "Not Found", etc.)
3. **Response Body** — JSON or text content
4. **Response Headers** — Individual or all headers
5. **Response Time** — Latency measurement
6. **JSON Fields** — Top-level and nested properties
7. **Arrays** — Validate array elements by index
8. **Cookies** — Response cookies
9. **Content-Type** — Response media type
10. **API Success** — `response.ok()` check

---

## Validation Methods

### 1. `response.status()`

- **Returns:** `number` (HTTP status code)
- **Async:** ❌ No
- **Usage:**
  ```ts
  expect(response.status()).toBe(200);
  ```

### 2. `response.statusText()`

- **Returns:** `string` (e.g., "OK", "Not Found")
- **Async:** ❌ No
- **Usage:**
  ```ts
  expect(response.statusText()).toBe("OK");
  ```

### 3. `response.ok()`

- **Returns:** `boolean` (true if status 2xx, false otherwise)
- **Async:** ❌ No
- **Usage:**
  ```ts
  expect(response.ok()).toBeTruthy();
  ```

### 4. `response.json()`

- **Returns:** `Promise<any>` (JavaScript object/array)
- **Async:** ✅ **Yes** — **requires `await`**
- **Important:** Converts response body to JS object
- **Usage:**
  ```ts
  const body = await response.json();
  expect(body.firstname).toBe("Prince");
  expect(body.booking.firstname).toBe("Prince"); // Nested access
  expect(body[0].id).toBe(1); // Array access
  ```

### 5. `response.text()`

- **Returns:** `Promise<string>` (response as string)
- **Async:** ✅ **Yes** — **requires `await`**
- **Usage:**
  ```ts
  const text = await response.text();
  expect(text).toContain("expected text");
  ```

### 6. `response.body()`

- **Returns:** `Promise<Buffer>` (binary data)
- **Async:** ✅ **Yes** — **requires `await`**
- **Usage:**
  ```ts
  const buffer = await response.body();
  ```

### 7. `response.headers()`

- **Returns:** `object` (all headers as key-value pairs)
- **Async:** ❌ No
- **Usage (All Headers):**
  ```ts
  const headers = response.headers();
  console.log(headers);
  ```
- **Usage (Specific Header):**
  ```ts
  expect(response.headers()["content-type"]).toContain("application/json");
  // OR
  const headers = response.headers();
  expect(headers["content-type"]).toContain("application/json");
  ```

### 8. `response.headersArray()`

- **Returns:** `Array<{name: string, value: string}>`
- **Async:** ❌ No
- **Usage:**
  ```ts
  const headersArray = response.headersArray();
  console.log(headersArray);
  ```

---

## Response Time Validation

Playwright has **no direct API** for response time.

**Solution:** Capture timestamps manually.

```ts
const start = Date.now();
const response = await request.get("/booking");
const end = Date.now();

expect(end - start).toBeLessThan(3000);
```

---

## Complete Response Validation Example

```ts
const response = await request.get("/booking/1");

// Status & Success
expect(response.status()).toBe(200);
expect(response.ok()).toBeTruthy();

// Body validation (requires await)
const body = await response.json();
expect(body.firstname).toBe("Prince");
expect(body.booking.id).toBe(1); // Nested

// Headers validation
expect(response.headers()["content-type"]).toContain("application/json");

// Response time
const start = Date.now();
// ... request already made above
expect(Date.now() - start).toBeLessThan(5000);
```

---

## Quick Reference: Async vs Sync

| Method             | Async           | Await           |
| ------------------ | --------------- | --------------- |
| `status()`       | ❌ No           | ❌ No           |
| `statusText()`   | ❌ No           | ❌ No           |
| `ok()`           | ❌ No           | ❌ No           |
| `json()`         | ✅**Yes** | ✅**Yes** |
| `text()`         | ✅**Yes** | ✅**Yes** |
| `body()`         | ✅**Yes** | ✅**Yes** |
| `headers()`      | ❌ No           | ❌ No           |
| `headersArray()` | ❌ No           | ❌ No           |

---

## Key Points for Interviews

- **`response.json()` returns a Promise** → always use `await`
- **Once parsed**, you can access nested properties directly: `body.booking.firstname`
- **`response.headers()`** returns object (not async) → use directly
- **Response time** → manually measure with `Date.now()`
- **Most common validations:** status + body + content-type
