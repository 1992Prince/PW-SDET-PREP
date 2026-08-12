# Authentication vs. Authorization

### Authentication (Who are you?)

Authentication means verifying the identity of the user or system before allowing access.

* **Example:** Login using username/password, OTP, or token.
* **👉 Easy line:** Authentication = Verify identity.

### Authorization (What can you access?)

Authorization happens after authentication. It decides which APIs, pages, or resources the user is allowed to access.

* **Example:** An Admin can delete users, but a normal user cannot.
* **👉 Easy line:** Authorization = Decide permissions.

---

## Types of Authentication Mechanisms

### 1. Basic Authentication

* The client sends a username and password.
* Credentials are Base64 encoded (not encrypted).
* Sent in the `Authorization` header.
* Not secure unless used with HTTPS.

> **Interview line:** "Username and password are Base64 encoded and sent with every request."

### 2. Digest Authentication

* More secure than Basic Authentication.
* The password is never sent directly.
* The server sends a challenge (nonce) and the client sends a hashed response.

> **Interview line:** "Password is not sent directly; a challenge-response mechanism makes it more secure."

### 3. X-API-Key Authentication

* The server provides a shared API Key.
* The client sends it in the `X-API-Key` header.
* Commonly used for server-to-server communication or public APIs.

> **Interview line:** "Instead of validating a username/password every time, the client sends a pre-shared API key."

### 4. Cookie-Based Authentication

* Mostly used in web applications.
* After login, the server creates a session and sends a cookie.
* The browser automatically sends the cookie with every subsequent request.

> **Interview line:** "The user logs in once, and then the browser automatically sends the session cookie with future requests."

### 5. Bearer Token Authentication ⭐ (Most Common)

The client first calls the login/authentication API. The server validates the credentials and returns a token. The client then sends that token in every subsequent request.

> **Interview line:** "This is the authentication we use in our project. We first call the login API, receive a token, and then send that Bearer token in every API request."

**How it looks in your project:**
When performing E2E automation testing, an HTTP request to fetch policy data from your microservices architecture looks like this at the protocol level:

```http
GET /api/v1/policies/78910 HTTP/1.1
Host: auto-insurance-api.internal
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

If you are scripting this via Playwright, the request implementation looks like this:

```javascript
const response = await request.get('https://auto-insurance-api.internal/api/v1/policies/78910', {
  headers: {
    'Authorization': `Bearer ${accessToken}`,
    'Accept': 'application/json'
  }
});
```

### 6. OAuth 2.0 ⭐⭐ (Very Common)

An industry-standard authentication and authorization framework. The user does not share their credentials with the third-party application; instead, they log in through providers like Google, Microsoft, GitHub, or LinkedIn. The application receives an access token instead of the user's password.

* **Example:** Logging in with Google on BookMyShow. BookMyShow never sees your Google password.
* **In Postman:** You provide a Client ID, Client Secret, and required auth details. The server returns an Access Token with an expiry time.

> **Interview line:** "OAuth 2.0 lets users log in using Google or Microsoft without sharing their password with the application. The application only receives a temporary access token."

**How an OAuth 2.0 Request Looks & The "Auth Parameter" Explained:**
When requesting an OAuth 2.0 token, the most critical "auth parameter" is the `grant_type`. This tells the authorization server exactly *how* the application is proving it has permission to get a token.

Here is what a standard token request looks like using a POST call:

```http
POST /oauth/token HTTP/1.1
Host: auth.provider.com
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET
```

**Allowed and Common Values for `grant_type`:**

* **`authorization_code` (Very Common):** Used for standard web applications where a user logs in via a browser (like "Sign in with Google"). This is the most secure and widely used flow for user-facing apps.
* **`client_credentials` (Very Common):** Used for server-to-server or microservices communication where there is no physical user typing in a password. The application uses its own Client ID and Secret to authenticate itself.
* **`refresh_token` (Common):** Used to exchange an expiring access token for a fresh one without making the user log in again.
* **`password` (Less Common / Legacy):** Also known as Resource Owner Password Credentials. The user provides their actual username and password directly to the client app. This is highly discouraged in modern systems.
* **`implicit` (Deprecated):** Previously used for Single Page Applications (SPAs) but is no longer recommended due to security vulnerabilities.

---

## OAuth 1.0 vs OAuth 2.0

| Feature              | OAuth 1.0                                                   | OAuth 2.0                                                   |
| -------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| **Complexity** | More complex                                                | Simpler and easier                                          |
| **Tokens**     | Uses request signatures                                     | Uses access tokens (like Bearer tokens)                     |
| **Security**   | Better intrinsic security, but harder to implement properly | Highly secure when enforced over HTTPS; widely adopted      |
| **Usage**      | Rarely used today (Mostly legacy systems)                   | Industry standard (Used by Google, Microsoft, GitHub, etc.) |



# Getting a Bearer Token in Playwright

When automating API tests in Playwright, you use the `request.post()` method from the `APIRequestContext`.

To replicate the OAuth 2.0 `password` grant type (where data is sent as `application/x-www-form-urlencoded`), Playwright provides a built-in `form` option. Using `form` automatically sets the correct `Content-Type` header and encodes the data for you.

Here is the complete code to fetch the token and use it in a subsequent request.

```javascript
import { test, expect } from '@playwright/test';

test('Fetch Bearer Token and use it for an API request', async ({ request }) => {
  
  // 1. Call the authentication endpoint to get the token
  const tokenResponse = await request.post('https://auth.yourcompany.com/oauth/token', {
    // Using 'form' automatically sets Content-Type to 'application/x-www-form-urlencoded'
    form: {
      grant_type: 'password',
      username: 'testuser@example.com',
      password: 'Test@1234',
      client_id: 'your_client_id_here',
      client_secret: 'your_client_secret_here'
    }
  });

  // Verify the auth request was successful (Status 200-299)
  expect(tokenResponse.ok()).toBeTruthy();

  // 2. Parse the JSON response to extract the token
  const responseBody = await tokenResponse.json();
  const accessToken = responseBody.access_token;
  
  // (Optional) Log to verify it was extracted correctly
  console.log('Successfully retrieved Access Token:', accessToken);

  // 3. Pass the token in the Authorization header of your next request
  const policyResponse = await request.get('https://auto-insurance-api.internal/api/v1/policies/78910', {
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Accept': 'application/json'
    }
  });

  // Verify the protected endpoint allowed access
  expect(policyResponse.ok()).toBeTruthy();
  
  const policyData = await policyResponse.json();
  console.log('Policy Details:', policyData);
});

response will be like
{
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer",
    "expires_in": 3600,
    "refresh_token": "def50200..."
}
```

### Pro-Tips for E2E Automation:

* **Global Setup:** If your test suite has multiple test files, do not request a new token inside every single test block. Use Playwright's `globalSetup` to fetch the token once before the test suite runs, save it to `process.env.ACCESS_TOKEN`, and reuse it across your tests.
* **JSON Payloads:** If your authentication API requires a JSON body instead of form URL-encoded data (common in custom login APIs), simply replace `form: { ... }` with `data: { ... }` in the `request.post` options. Playwright will automatically set the `Content-Type` to `application/json`.
