# API-02: Pagination & Limit Testing

## 1. What is Pagination?

Pagination is used to divide a large set of records into smaller pages instead of returning all records in a single API response.

For example, if an application has 5,306 users, we can fetch 5 or 10 users per request rather than retrieving all 5,306 records at once.

This improves:
- API response time.
- Server and database performance.
- Network usage.
- User experience when displaying large datasets.

## 2. Business Scenario

In the Biller application, there may be thousands of registered users.

When an admin opens the user management screen, the application should not fetch all users at once. It should fetch a limited number of records per page.

For example:
- Page 1 → First 5 users.
- Page 2 → Next 5 users.
- Page 3 → Next 5 users.

## 3. Endpoint Details

**Endpoint:** `GET /v1/users`

**Base URL:**
`https://billpay-api.gauravkhurana-practice-api.workers.dev`

**Authentication:** `X-API-Key: demo-api-key-123`

| Parameter | Description |
|---|---|
| `page` | Page number (1-based) |
| `limit` | Number of records per page (maximum 100) |
| `kyc_status` | Filter users by pending, verified, or rejected |
| `search` | Search by email, name, or phone |

## 4. What Should QA Validate?

1. **Limit validation:** Pass `limit=5` and verify exactly 5 records are returned.
2. **Page validation:** Fetch page 1 and page 2 and verify they contain different users.
3. **Pagination metadata:** Validate `page`, `limit`, `total`, `totalPages`, `hasNext`, and `hasPrev`.
4. **Maximum limit:** Pass `limit=100` and verify the API returns no more than 100 records.
5. **Invalid limit:** Pass `limit=0` and verify the expected validation response.
6. **Out-of-range page:** Pass `page=999` and verify the expected behavior when the requested page has no records.

## 5. Boundary Testing

| Scenario | Expected validation |
|---|---|
| `limit=5` | Exactly 5 records |
| `page=2` | Different records from page 1 |
| `limit=0` | Validation error, according to API contract |
| `limit=100` | Maximum 100 records |
| `page=999` | No records if the page is out of range, assuming the API returns an empty page |

**Note:** Confirm the exact expected status code for `limit=0` and `page=999` with the API contract or developer. The Swagger response shared so far does not specify these boundary responses.

## 6. Playwright Approach

We can use Playwright's `request` fixture to call the API directly.

- Send a GET request with `limit=5`.
- Validate the response status and number of records.
- Send another request with `page=2`.
- Compare user IDs from page 1 and page 2.
- Validate pagination metadata.
- Test boundary values such as `limit=0`, `limit=100`, and `page=999`.

## 7. Sample Playwright Code

```typescript
import { test, expect } from '@playwright/test';

test('Verify Users API pagination and limit', async ({ request }) => {

    const baseURL = 'https://billpay-api.gauravkhurana-practice-api.workers.dev';

    const headers = {
        'X-API-Key': 'demo-api-key-123',
        'Accept': 'application/json'
    };

    // 1. Fetch page 1 with limit 5
    const response1 = await request.get(`${baseURL}/v1/users`, {
        headers,
        params: { page: 1, limit: 5 }
    });

    expect(response1.status()).toBe(200);

    const body1 = await response1.json();

    // Verify exactly 5 users
    expect(body1.data.length).toBe(5);

    // 2. Fetch page 2 with limit 5
    const response2 = await request.get(`${baseURL}/v1/users`, {
        headers,
        params: { page: 2, limit: 5 }
    });

    expect(response2.status()).toBe(200);

    const body2 = await response2.json();

    // Verify page 2 contains different users
    const page1Ids = body1.data.map((user: any) => user.id);
    const page2Ids = body2.data.map((user: any) => user.id);

    expect(page1Ids).not.toEqual(page2Ids);

    // 3. Validate pagination metadata
    const pagination = body1.meta.pagination;

    expect(pagination.page).toBe(1);
    expect(pagination.limit).toBe(5);
    expect(pagination.total).toBeGreaterThan(0);
    expect(pagination.totalPages).toBe(Math.ceil(pagination.total / 5));
    expect(pagination.hasNext).toBe(true);
    expect(pagination.hasPrev).toBe(false);

    // 4. Verify maximum limit = 100
    const response3 = await request.get(`${baseURL}/v1/users`, {
        headers,
        params: { page: 1, limit: 100 }
    });

    expect(response3.status()).toBe(200);

    const body3 = await response3.json();

    expect(body3.data.length).toBe(100);
    expect(body3.meta.pagination.limit).toBe(100);

    // 5. Verify invalid limit = 0
    const response4 = await request.get(`${baseURL}/v1/users`, {
        headers,
        params: { page: 1, limit: 0 }
    });

    expect(response4.status()).toBe(400);

    // 6. Verify out-of-range page = 999
    const response5 = await request.get(`${baseURL}/v1/users`, {
        headers,
        params: { page: 999, limit: 5 }
    });

    expect(response5.status()).toBe(200);

    const body5 = await response5.json();

    expect(body5.data.length).toBe(0);

});
```

**Important:** The `400` response for `limit=0` and the `200` with an empty array for `page=999` are assumed expectations in this example. Confirm them against the actual API behavior before finalizing the assertions.

## 8. Interview Explanation

"I validate pagination by calling the same GET endpoint with different page and limit parameters. First, I pass `limit=5` and verify that exactly five records are returned. Then I request page 2 and compare the user IDs to ensure that the records are different.

I also validate the pagination metadata, including the current page, limit, total records, total pages, and navigation flags such as `hasNext` and `hasPrev`.

Finally, I test boundary conditions like `limit=0`, `limit=100`, and `page=999` to ensure the API handles invalid and out-of-range values correctly."