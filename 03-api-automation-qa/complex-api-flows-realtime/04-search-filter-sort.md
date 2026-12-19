# API-05: Search, Filter & Sort

## 1. What is Search, Filter & Sort?

These are query parameters used to retrieve specific records from an API instead of fetching the complete dataset.

- **Search:** Finds records based on a search keyword.
- **Filter:** Returns records matching specific conditions.
- **Sort:** Arranges the returned records in ascending or descending order.

## 2. Business Scenario

In the Biller application, there may be many billers providing services such as electricity, water, and gas.

An admin should be able to:
- View billers belonging to a particular category.
- Search billers by name.
- Sort billers based on supported fields.
- Apply multiple filters together.
- See a proper response structure when no matching records exist.

## 3. Endpoint Details

**Method:** GET

**Endpoint:** `/v1/billers`

**Base URL:**
`https://billpay-api.gauravkhurana-practice-api.workers.dev`

**Authentication:** `X-API-Key: demo-api-key-123`

| Parameter | Purpose |
|---|---|
| `category` | Filter billers by category |
| `search` | Search billers by name |
| `is_active` | Filter active/inactive billers |
| `fetch_bill_supported` | Filter billers based on bill-fetch support |
| `page` | Page number |
| `limit` | Number of records per page (maximum 100) |

## 4. What Should QA Validate?

1. **Category filter:** Pass `category=electricity` and verify all returned billers belong to the electricity category.
2. **Search:** Pass `search=power` and verify returned billers match the search keyword.
3. **Sorting:** Verify results are arranged in the requested order using the actual sorting parameters supported by the API.
4. **Multiple filters:** Combine category and search parameters and verify both conditions are applied.
5. **Empty results:** Search for a keyword that does not exist and verify the API returns a successful response with an empty data array and proper response structure.

## 5. Playwright Approach

We can use Playwright's `request` fixture to call the same endpoint with different query parameters.

- Send a request with a category filter and validate the returned records.
- Send a request with a search keyword and validate the matching results.
- Combine category and search parameters in one request.
- Validate sorting once the API's supported sort parameter and fields are confirmed.
- Search for a non-existing keyword and validate the empty response structure.

## 6. Sample Playwright Code

```typescript
import { test, expect } from '@playwright/test';

test('Verify Biller API search and filters', async ({ request }) => {

    const baseURL = 'https://billpay-api.gauravkhurana-practice-api.workers.dev';

    const headers = {
        'X-API-Key': 'demo-api-key-123',
        'Accept': 'application/json'
    };

    // 1. Filter billers by category
    const response1 = await request.get(`${baseURL}/v1/billers`, {
        headers,
        params: {
            category: 'electricity',
            page: 1,
            limit: 10
        }
    });

    expect(response1.status()).toBe(200);

    const body1 = await response1.json();

    expect(body1.success).toBe(true);
    expect(Array.isArray(body1.data)).toBe(true);

    // Verify every returned biller belongs to electricity
    for (const biller of body1.data) {
        expect(biller.category.toLowerCase()).toBe('electricity');
    }

    // 2. Search billers by name
    const response2 = await request.get(`${baseURL}/v1/billers`, {
        headers,
        params: {
            search: 'power',
            page: 1,
            limit: 10
        }
    });

    expect(response2.status()).toBe(200);

    const body2 = await response2.json();

    expect(body2.success).toBe(true);
    expect(Array.isArray(body2.data)).toBe(true);

    // 3. Combine category and search filters
    const response3 = await request.get(`${baseURL}/v1/billers`, {
        headers,
        params: {
            category: 'electricity',
            search: 'power',
            page: 1,
            limit: 10
        }
    });

    expect(response3.status()).toBe(200);

    const body3 = await response3.json();

    expect(body3.success).toBe(true);

    for (const biller of body3.data) {
        expect(biller.category.toLowerCase()).toBe('electricity');
    }

    // 4. Search for a non-existing biller
    const response4 = await request.get(`${baseURL}/v1/billers`, {
        headers,
        params: {
            search: 'xyznonexisting123',
            page: 1,
            limit: 10
        }
    });

    expect(response4.status()).toBe(200);

    const body4 = await response4.json();

    expect(body4.success).toBe(true);
    expect(Array.isArray(body4.data)).toBe(true);
    expect(body4.data.length).toBe(0);

});
```

**Note:** The code assumes the response uses `biller.category` and that an unmatched search returns `200` with an empty `data` array. Confirm these against the actual response contract before finalizing the assertions. If the search implementation matches fields beyond the biller name, validate against the documented search behavior.

## 7. Sorting Validation

Before writing the sorting assertion, check Swagger or the developer's API contract for:

- Sorting parameter name (for example, `sortBy`).
- Sort direction parameter (for example, `sortOrder`).
- Supported fields (for example, name or created date).
- Accepted values (`asc` / `desc`).

Then validate that the returned records are in the requested order.

## 8. Interview Explanation

"I test search and filtering by passing query parameters to the GET endpoint. First, I validate individual filters, such as category. Then I validate search using a partial keyword. After that, I combine multiple filters to ensure they work together.

I also validate sorting in both ascending and descending order based on the supported API parameters. Finally, I test a search that returns no matching records and verify that the API responds with the correct status code and an empty data array."