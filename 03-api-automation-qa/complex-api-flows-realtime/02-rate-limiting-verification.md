# **API-08: Rate Limiting Verification**

## **1. What is API Rate Limiting?**

- Rate limiting is a mechanism used to restrict the number of requests a client can send to an API within a specific time period.
- For example, if an API allows 100 requests per minute, requests within this limit are accepted. Requests exceeding the limit may receive **HTTP 429 – Too Many Requests**.
- The client must wait until the permitted retry time or rate-limit window resets before sending more requests.

## **2. What is Its Business Purpose?**

In our Biller application, customers use APIs to retrieve biller information, fetch bills and initiate payments.

Rate limiting is important because it:

- **Prevents server overload:** Protects application servers from excessive requests.
- **Protects database resources:** Prevents unnecessary database queries caused by repeated API calls.
- **Maintains application availability:** Ensures genuine customers can continue using the application.
- **Prevents API abuse:** Helps control excessive or automated requests from clients.
- **Ensures fair usage:** Prevents one client from consuming all available resources.

**What happens if rate limiting is not working?**

- Excessive requests may overload the API server and database.
- Genuine customers may experience slow response times.
- Application services may become unavailable.
- Infrastructure costs may increase.
- If limits are configured incorrectly, genuine customers may also get blocked from accessing services.

## **3. Our Biller Application – API Details**

**Endpoint:** `GET /v1/billers`

**Purpose:** Retrieves a paginated list of billers. It supports filtering by category, active status, search and bill-fetch support.

**Authentication:** Requires an API key through the `X-API-Key` header.

Example request:

```
curl -X GET \
'https://billpay-api.gauravkhurana-practice-api.workers.dev/v1/billers?page=1&limit=10&search=airtel' \
-H 'accept: application/json' \
-H 'X-API-Key: demo-api-key-123'
```

**Rate-limit headers available in the successful response:**

| Header                | Example        | Purpose                                            |
| --------------------- | -------------- | -------------------------------------------------- |
| X-RateLimit-Limit     | 100            | Maximum allowed requests                           |
| X-RateLimit-Remaining | 99             | Remaining requests in current window               |
| X-RateLimit-Reset     | Unix timestamp | Indicates when the limit resets                    |
| Retry-After           | Example: 30    | Indicates how many seconds to wait before retrying |

Note: The supplied Swagger response confirms the first three headers. The `Retry-After` header is mentioned in the challenge requirements, but its actual response example needs confirmation from the development team.

## **4. How QA Approaches Rate-Limit Testing**

Before starting automation, QA gathers the requirements from Confluence, API documentation, acceptance criteria or the development team.

**Information we collect:**

1. **Rate limit configuration:** How many requests are allowed? Example: 100 requests per minute.
2. **Time window:** Is the limit calculated per minute, hour or another duration?
3. **Limit scope:** Is the limit applied per API key, IP address, user or client?
4. **Applicable APIs:** Does rate limiting apply only to `/v1/billers` or other APIs too?
5. **429 response:** What response body and headers should be returned when the limit is exceeded?
6. **Retry-After:** How long should the client wait before retrying?
7. **Reset behaviour:** When should the client be allowed to send requests again?
8. **Test environment:** Which environment and API key should QA use for testing?

We also coordinate with developers to ensure that our test execution does not affect other testers or applications sharing the same API quota.

## **5. What QA Validates**

**1. Normal Requests (Within the Limit)**

- Send requests within the configured limit.
- Verify HTTP 200.
- Validate the biller response.
- Verify `X-RateLimit-Limit` and `X-RateLimit-Remaining`.

**2. Remaining Request Count**

- Send multiple requests sequentially.
- Verify that the remaining request count decreases as expected.
- Ensure the limit is not exceeded prematurely.

**3. Exceeding the Rate Limit**

- Send requests beyond the configured threshold.
- Verify that the API returns HTTP 429 (Too Many Requests).
- Validate the response body and rate-limit headers.

**4. Retry-After Header**

- Verify that the `Retry-After` header is returned when required.
- Validate its value and format.
- Wait for the specified duration before retrying.

**5. Rate Limit Reset**

- Wait until the configured rate-limit window resets.
- Send another API request.
- Verify that the API returns HTTP 200 again.
- Validate that the remaining request count has been reset appropriately.

## **6. What Happens If QA Finds a Failure?**

If any rate-limit validation fails, QA follows this approach:

1. Capture the endpoint, HTTP method and environment.
2. Record the configured request limit and time window.
3. Capture the number of requests sent.
4. Record expected and actual HTTP status codes.
5. Capture response headers, especially `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` and `Retry-After`.
6. Capture request IDs, timestamps and execution logs.
7. Raise a defect in JIRA and share the issue with the development team.

**Example defect scenarios:**

| Scenario            | Expected behaviour             | Actual issue                    |
| ------------------- | ------------------------------ | ------------------------------- |
| Exceeding the limit | HTTP 429                       | API continues returning 200     |
| Remaining count     | Decreases correctly            | Incorrect remaining count       |
| Retry-After         | Correct retry duration         | Missing or incorrect header     |
| Reset               | Requests accepted after reset  | API continues returning 429     |
| Normal usage        | Requests accepted within quota | API blocks requests prematurely |

**Example defect title:**

`API Rate Limiting – Biller API continues accepting requests beyond the configured limit`

**Business impact:** Excessive API requests may overload application resources and affect genuine customers accessing biller services.

## **7. Playwright Automation Approach**

We maintain rate-limit tests separately from regular business API tests because they involve repeated requests and controlled traffic generation.

Suggested folder structure:

```
tests/
│
├── api/
│   ├── billers.spec.ts
│   └── rate-limit.spec.ts
│
├── smoke/
│
└── regression/
```

**Automation execution approach:**

1. Configure the API base URL and authentication key.
2. Send requests sequentially using Playwright's API request fixture.
3. Validate successful responses within the allowed limit.
4. Continue sending requests until HTTP 429 is received.
5. Validate rate-limit headers and `Retry-After`.
6. Wait for the rate-limit window to reset.
7. Send another request and verify HTTP 200.

**Important:** Execute these tests in a controlled QA environment using a dedicated API key. Rate-limit tests should generally be part of dedicated API/non-functional testing rather than every regular smoke or regression execution.

## **8. Interview Perspective – How to Explain This?**

**Question: How do you validate API rate limiting in your project?**

**Answer:**

"In our Biller application, we have APIs to retrieve billers, fetch bills and initiate payments. We validate API rate limiting to ensure that excessive requests do not overload our application servers or affect genuine customers.

Before automation, we gather the rate-limit configuration from Confluence and the development team, including the maximum request count, time window, expected 429 response and retry behaviour.

Using Playwright API automation, we send multiple requests to the biller endpoint and validate successful responses within the configured limit. Once the threshold is exceeded, we verify HTTP 429 and validate the rate-limit response headers, including the remaining request count and Retry-After.

We then wait for the rate limit to reset and verify that the API starts accepting requests again.

If any validation fails, we capture the request details, response headers, timestamps and execution logs, raise a defect in JIRA and share it with the development team.

This helps ensure API availability, resource protection and a consistent customer experience."

**Key takeaway:** Rate limiting is not just about checking HTTP 429. It is about ensuring that the application can handle excessive traffic responsibly while allowing genuine customers to continue using business services.

Absolutely. Section 9 should explain our simple Playwright validation approach like this:

### **9. How do we validate API rate limiting using Playwright?**

We use a simple `for` loop to send repeated requests to the same API endpoint.

**Our approach:**

1. Take the API endpoint and send requests repeatedly inside a `for` loop.
2. For each response:
   - If the status is **429**, save that response and break the loop.
   - Otherwise, validate that the status is **200** and continue sending requests.
3. Once we receive `429`, validate the rate-limit headers and their values.

**Headers to validate:**

- `x-ratelimit-limit` – Maximum number of requests allowed.
- `x-ratelimit-remaining` – Number of requests remaining.
- `x-ratelimit-reset` – When the rate limit resets.
- `retry-after` – How long the client should wait before retrying, if provided by the API.

**Why this approach?**

It is simple and easy to explain in an interview. We keep sending requests until the API blocks further requests, then validate the `429` response and its rate-limit headers.

I found your earlier general API notes, but couldn't identify the specific Biller API Markdown file to update. **Please attach or point me to that Markdown file**, and I'll insert this as Section 9 while preserving the rest of its content.