API Automation – Interview Preparation Checklist
1. Core Playwright API Concepts
- [ ] request fixture and APIRequestContext
  - What is request?
  - What is APIRequestContext?
  - Difference between both and when to use them.
  - Creating and managing API request contexts.
- [ ] Automating REST Methods
  - GET, POST, PUT, PATCH and DELETE.
  - Request options and payload handling.
  - CRUD operations (Create, Read, Update, Delete).
- [ ] Serialization and Deserialization
  - Converting JavaScript objects into JSON for requests.
  - Parsing JSON responses into JavaScript objects.
- [ ] Response Validations
  - Response body validation.
  - Status code and status text validation.
  - Response headers validation.
  - Response data and individual field validation.
  - Positive, negative and boundary validations.
- [ ] Schema Validation
  - Validate response structure.
  - Validate required properties and data types.
  - Validate nested objects and arrays.
- [ ] Authentication
  - Basic authentication.
  - Bearer token authentication.
  - API key authentication.
  - OAuth 2.0 (conceptual understanding).
  - Passing authentication through request options.
  - Prepare real project stories explaining authentication implementation.
  - Automating token generation and retrieval — Pending.
- [ ] API Chaining
  - Capture data from one API response.
  - Pass response data into subsequent API requests.
  - Example: POST → GET → PUT → DELETE.
- [ ] Mocking in Playwright
  - Why API mocking is required.
  - Request interception.
  - Mocking API responses.
  - Validating application behaviour using mocked responses.
2. Advanced API Automation Topics
- [ ] Retry and retry-limit handling.
- [ ] Pagination.
- [ ] Health-check automation.
- [ ] API chaining.
- [ ] Schema validation.
- [ ] Mocking.
- [ ] CRUD workflow automation.
- [ ] Headers and response headers validation.
- [ ] Request and response debugging.
- [ ] API test data management.
- [ ] API automation strategies.
- [ ] Important API validations.
3. Framework Implementation and Utilities
- [x] apiClientUtility – Created.
  - Explain why the utility was created.
  - Explain its architecture and reusable methods.
  - Explain how test scripts consume the utility.
- [ ] Authentication utility.
  - Automatically fetch authentication token.
  - Store and reuse the token.
  - Handle token expiration and refresh where applicable.
4. Debugging, Request Tracking and Defect Reporting
Be prepared to explain how you debug API failures and track requests.

Debugging:
- Identify the failed API request.
- Validate request method and endpoint.
- Inspect request headers and payload.
- Verify authentication and token validity.
- Inspect response status, headers and body.
- Check response time.
- Analyse logs and request/response details.
- Track requests using correlation ID or request ID.
- Identify whether the issue is related to test scripts, test data, environment or application code.
Defect Reporting:

Know what information should be included while raising an API defect:
1. Defect summary.
2. Environment and build details.
3. API endpoint and HTTP method.
4. Request headers and payload (mask sensitive information).
5. Steps to reproduce.
6. Expected result.
7. Actual result.
8. Response status code.
9. Response headers and body.
10. Timestamp and correlation/request ID.
11. Logs or screenshots, wherever applicable.
12. Severity and business impact.
5. Where Topics Are Covered
Topic	Project / Framework	Status
Retry-limit	NaveenPWPractice	Covered
Pagination	NaveenPWPractice	Covered
Health check	NaveenPWPractice	Covered
API chaining	NaveenPWPractice	Covered
Schema validation	OpenCart_Automation	Covered
Mocking	OpenCart_Automation	Covered
API Client Utility	Framework implementation	Created
Automated token fetching	Authentication automation	Pending

6. API Automation Strategy and Important Validations
Prepare to explain the following:
- How would you design an API automation framework from scratch?
- How do you decide which APIs should be automated?
- What is your approach to API test coverage?
- How do you prioritise critical APIs?
- How do you integrate API automation into CI/CD pipelines?
- How do you manage authentication and test data?
- How do you handle dependent APIs?
- How do you validate APIs beyond status code validation?
- How do you handle flaky API tests?
- How do you report and analyse API automation results?
Important validations to cover:
Validation	What to verify
Status validation	Expected HTTP status code
Body validation	Expected response data
Schema validation	Structure and data types
Header validation	Content-Type, Cache-Control, etc.
Business validation	Business rules and expected outcomes
Data validation	Data consistency across APIs
Negative validation	Invalid input and error responses
Boundary validation	Minimum, maximum and empty values
Performance validation	Response time against defined expectations
Security validation	Authentication and authorisation behaviour

7. Final Interview Preparation Priority
Suggested preparation order:
1. Playwright API fundamentals and REST methods.
2. Request and response validations.
3. CRUD operations and API chaining.
4. Authentication and token management.
5. Schema validation and mocking.
6. Pagination, retry-limit and health checks.
7. API framework architecture and apiClientUtility.
8. Debugging, request tracking and defect reporting.
9. API automation strategy and CI/CD integration.
10. Real project scenarios and implementation stories.