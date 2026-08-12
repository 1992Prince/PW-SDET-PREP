# Reading Data — JSON, Array, CSV, Text File, DB

---

## 1. Array (Hardcoded)

**Steps:**

1. Define an array of objects directly in the spec file.
2. Loop with `for...of`.
3. Use each object's fields inside the test.

**Code:**

```ts
let testData = [
  { id: 'TC001', name: "Sarika", email: "sarika@example.com" },
  { id: 'TC002', name: "John", email: "john@example.com" },
];

for (const data of testData) {
  test(`Test ${data.id}`, async ({ page }) => {
    await page.goto("https://example.com");
    await page.getByTestId("form-email").fill(data.email);
  });
}
```

**Output:**

```
Test TC001 ✓
Test TC002 ✓
```

---

## 2. JSON File

**Steps:**

1. Each **spec file** usually has its own dedicated **JSON file** (e.g. `login.spec.ts` ↔ `login-data.json`, `product.spec.ts` ↔ `product-payload.json`).
2. Inside that JSON file, keep an **object of objects**:
   - Outer key = the **test name** (matches the test in the spec).
   - Inner value = the **payload** — can be a plain object, or an **array of objects** if that one test needs multiple records.
3. Import the JSON directly into the spec file — after import, it's automatically parsed and available as a plain **JS object** (no manual `JSON.parse()` needed).
4. Assign the relevant block to a local variable, e.g. `payload` — this is a copy, so you can safely modify it without touching the original JSON.
5. **Two usage patterns**, depending on the kind of script:
   - **Web (UI) scripts** — pull fields out one at a time and feed them straight into locators.
   - **API scripts** — either send the payload as-is, or build a fresh object from selected fields.
6. If the payload is **dynamic** (a value needs to be computed/generated at runtime — e.g. a timestamp, random ID, or a value from an earlier API call), update that value on the `payload` variable *before* using it, then pass the modified payload.

**JSON (`product-payload.json`):**

```json
{
  "TC001_CreateLaptop": {
    "year": 2026,
    "price": 3999.99,
    "CPU model": "i9"
  },
  "TC002_CreateDesktop": [
    { "year": 2025, "price": 2999.99 },
    { "year": 2024, "price": 1999.99 }
  ]
}
```

### 2a. Web (UI) script — field-by-field into locators

```ts
import productPayload from '../resources/product-payload.json';

test('TC001_CreateLaptop', async ({ page }) => {
  let payload = productPayload.TC001_CreateLaptop;

  await page.goto('https://example.com/add-product');
  await page.locator('#year').fill(String(payload.year));
  await page.locator('#price').fill(String(payload.price));
  await page.locator('#cpu').fill(payload['CPU model']); // bracket — key has a space
});
```

### 2b. API script — Option 1: pass payload directly

- The JS object is **auto-serialized** to a JSON string by Playwright's `request` fixture — no manual `JSON.stringify()` needed.

```ts
import productPayload from '../resources/product-payload.json';

test('TC001_CreateLaptop', async ({ request }) => {
  let payload = productPayload.TC001_CreateLaptop;

  const response = await request.post(url, { data: payload }); // sent as-is
  expect(response.status()).toBe(200);
});
```

### 2c. API script — Option 2: build a new object from selected fields

- Useful when the API expects a different shape than the JSON file, or you only want to send a subset of fields.

```ts
import productPayload from '../resources/product-payload.json';

test('TC001_CreateLaptop', async ({ request }) => {
  let payload = productPayload.TC001_CreateLaptop;

  let userPayload = {
    year: payload.year,
    price: payload.price,
    // pick only the fields the API needs
  };

  const response = await request.post(url, { data: userPayload });
  expect(response.status()).toBe(200);
});
```

### 2d. Dynamic payload — modify a value before sending

```ts
import productPayload from '../resources/product-payload.json';

test('TC001_CreateLaptop', async ({ request }) => {
  let payload = productPayload.TC001_CreateLaptop;

  payload.year = new Date().getFullYear();     // e.g. always current year
  payload['orderId'] = `ORD-${Date.now()}`;    // e.g. runtime-generated ID

  const response = await request.post(url, { data: payload }); // send modified payload
  expect(response.status()).toBe(200);
});
```

**Output (for 2b/2c/2d):**

```
year -> 2026
CPU model -> i9
payload (after dynamic update) -> { year: 2026, price: 3999.99, 'CPU model': 'i9', orderId: 'ORD-1737...' }
```

---

## 3. CSV File

**Steps:**

1. Install `papaparse` for parsing.
2. Read the raw file with `fs.readFileSync(path, "utf-8")`.
3. Pass content to `Papa.parse()` with `header: true` (first row → object keys).
4. Take `.data` — array of objects, one per row.
5. Loop with `for...of` like the array approach.

**CSV (`registration.csv`):**

```
id,name,email
TC001,Sarika,sarika@example.com
TC002,John,john@example.com
```

**Code:**

```ts
import Papa from "papaparse";
import fs from "fs";

function readCSV(filePath: string) {
  const csvData = fs.readFileSync(filePath, "utf-8"); // string — Papa.parse converts it to an array
  const parsed = Papa.parse(csvData, { header: true, skipEmptyLines: true });
  return parsed.data;
}

const testdata = readCSV("testdata/registration.csv");

for (const data of testdata as any[]) {
  test(`Test ${data.id}`, async ({ page }) => {
    await page.goto("https://example.com");
    await page.getByTestId("form-email").fill(data.email);
  });
}
```

**Output:**

```ts
[
  { id: 'TC001', name: 'Sarika', email: 'sarika@example.com' },
  { id: 'TC002', name: 'John', email: 'john@example.com' }
]
```

---

## 4. Text File

**Steps:**

1. Import `fs`.
2. Read file with `fs.readFileSync(path, "utf-8")` — always pass encoding, else you get a `Buffer`, not a string.
3. Check what got printed / its type.
4. If you need to modify content — e.g. replace some text — use `replaceAll()` and print before/after.

**Text file (`dummy.txt`):**

```
Vitamins are important.
Vitamins boost immunity.
```

**Code — read and check type:**

```ts
import fs from "fs";

const data = fs.readFileSync("./dummy.txt", "utf-8");
console.log(typeof data);   // "string"
console.log(data);
```

**Output:**

```
string
Vitamins are important.
Vitamins boost immunity.
```

*(If you skip `"utf-8"` → `fs.readFileSync("./dummy.txt")` → `typeof data` is `"object"`, and `console.log(data)` prints a raw `Buffer`, e.g. `<Buffer 56 69 74 61 ...>` — not readable.)*

**Code — replace content and print result:**

```ts
try {
  const data = fs.readFileSync("./dummy.txt", "utf-8");
  const updated = data.replaceAll("Vitamins", "Minerals"); // replaceAll returns a NEW string — original `data` is untouched
  console.log(updated);
} catch (error) {
  console.log("Error reading file:", error.message);
}
```

**Output:**

```
Minerals are important.
Minerals boost immunity.
```

---

## 5. Database (DB) Connectivity

**Steps:**

1. Create a reusable **DB utility function** (kept outside the spec file, e.g. `db/dbClient.ts`) so DB logic isn't duplicated across tests.
2. Inside it — open a connection with host/port/user/password/database.
3. Execute the query (static or parametrized).
4. **Always close the connection** after the query, even if it fails — otherwise connections leak during a test run.
5. Return the rows.
6. In the spec file, import and call this function, then assert/use the returned rows as test data.

**DB utility (`db/dbClient.ts`):**

```ts
import * as mysql from 'mysql2/promise';

export async function fetchUsers() {
  const connection = await mysql.createConnection({
    host: 'localhost',
    port: 3306,
    user: 'root',
    password: 'root123',
    database: 'testdb'
  });

  const [rows] = await connection.execute(
    'SELECT user_id, status FROM user_account'
  );

  await connection.end(); // always close the connection
  return rows;
}
```

**Spec file:**

```ts
import { test, expect } from '@playwright/test';
import { fetchUsers } from '../db/dbClient';

test('DB-driven test', async () => {
  const rows = await fetchUsers();

  for (const row of rows as any[]) {
    test.step(`Validate user ${row.user_id}`, async () => {
      expect(row.status).toBe('active');
    });
  }
});
```

**Output:**

```ts
[
  { user_id: 101, status: 'active' },
  { user_id: 102, status: 'active' }
]
```

---

## One-line summary for all 5

> Whatever the source — array, JSON, CSV, text file, or DB — the pattern is the same: normalize the data into an **array of objects** (or a payload object), then loop with `for...of` and generate one `test()` per record. Only the *reading* step changes.
