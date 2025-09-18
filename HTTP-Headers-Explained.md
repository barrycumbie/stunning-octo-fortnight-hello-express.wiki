 HTTP headers are **key-value pairs** included in requests and responses,
carrying metadata that controls how the client and server communicate.

<img width="800" alt="http headers" src="https://github.com/user-attachments/assets/46f30841-d1b4-4e48-9d64-6364009b918f" />


------------------------------------------------------------------------

## 1. What are HTTP Headers?

-   HTTP is a text-based protocol.
-   A request/response has three parts:
    1.  **Start line**
    2.  **Headers**
    3.  **Body** (optional)

Headers look like:

    Header-Name: Header-Value

**Example (request):**
```
    GET /login HTTP/1.1
    Host: example.com
    Content-Type: application/json
    Authorization: Bearer abcd1234
```
------------------------------------------------------------------------

## 2. Types of HTTP Headers

### A. Request Headers

Sent by the **client**: - `Host` → Domain of the server. - `User-Agent`
→ Client software info (browser, app). - `Accept` → Accepted response
types. - `Authorization` → Credentials (tokens, Basic auth). -
`Content-Type` → Body format (JSON, form-data). - `Cookie` → Stored
cookies sent to server.

### B. Response Headers

Sent by the **server**: - `Content-Type` → Response format. -
`Set-Cookie` → Store cookies in the client. - `Cache-Control` → Caching
rules. - `Content-Length` → Size of body in bytes. - `Location` →
Redirect target.

### C. Entity Headers

Describe body data: - `Content-Encoding` → gzip, deflate, br. -
`Content-Language` → Content language (`en`, `fr`). -
`Content-Disposition` → Inline or attachment.

### D. General Headers

Apply to both: - `Date` → When sent. - `Connection` → keep-alive /
close.

------------------------------------------------------------------------

## 3. Real Example

### Request

```
    POST /login HTTP/1.1
    Host: api.example.com
    Content-Type: application/json
    Authorization: Basic dXNlcjpwYXNz

    { "username": "alice", "password": "secret" }
```

### Response
```
    HTTP/1.1 200 OK
    Date: Mon, 18 Sep 2025 12:00:00 GMT
    Content-Type: application/json
    Set-Cookie: sessionId=abc123; HttpOnly; Secure

    { "message": "Login successful", "userId": 42 }
```
------------------------------------------------------------------------

## 4. Special Categories

-   **Security headers**:
    -   `Strict-Transport-Security`
    -   `X-Frame-Options`
    -   `Content-Security-Policy`
-   **CORS headers**:
    -   `Access-Control-Allow-Origin`
    -   `Access-Control-Allow-Methods`

------------------------------------------------------------------------

✅ **In short:** HTTP headers define how requests and responses are
interpreted --- for authentication, caching, security, and content
handling.
