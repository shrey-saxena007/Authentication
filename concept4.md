# Token Based Auth

> Token-based auth = **the server does NOT remember you**.
> You carry proof that you are authenticated.

---

## First, fix the terminology (again, super important)

Token-based authentication is really:

> **Token-based authentication state management**

The **authentication method** is still:

* username + password
* OTP
* Google login

The **difference** is what happens **after** that.

---

## Big picture

```
Client ──(token)──► Server
Server ──(verify token)──► User identity
```

No session lookup.
No server memory.

---

## Step 0: Before login

Client is anonymous.

```http
GET /public
```

No token → public access only.

---

## Step 1: User authenticates (credentials)

Same as session flow.

```http
POST /login
{
  "email": "user@example.com",
  "password": "••••"
}
```

Server:

* validates credentials
* identifies user

Up to here: **identical to session-based auth**.

---

## Step 2: Server issues a token (this is the fork)

Instead of creating a session, the server **creates a token**.

### Example: JWT payload

```json
{
  "sub": "42",
  "email": "user@example.com",
  "role": "admin",
  "iat": 1700000000,
  "exp": 1700000900
}
```

Server **signs** this data using a secret or private key.

Important:

* No DB storage
* Token contains identity
* Signature prevents tampering

---

## Step 3: Token sent to client

Response:

```http
HTTP/1.1 200 OK
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Client stores it:

* Memory
* Secure storage
* Cookie (HttpOnly)

---

## Step 4: Authenticated requests

Every request:

```http
GET /orders
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## Step 5: Server verifies token (every request)

Server:

1. Extracts token
2. Verifies signature
3. Checks expiry
4. Reads user identity
5. Attaches user to request

No DB hit needed.

```js
req.user = {
  id: 42,
  role: "admin"
}
```

---

## Step 6: Authorization

Same as sessions.

```js
if (req.user.role !== "admin") {
  return 403;
}
```

---

## Logout in token-based systems (important difference)

### Session logout

* Delete session → instantly invalid

### Token logout

* Client deletes token
* Server **cannot force invalidate** access token

This is why:

* Access tokens are **short-lived**

---

## Access token vs Refresh token (core concept)

### Access Token

* Short life (5–15 minutes)
* Sent on every request

### Refresh Token

* Long life (days/weeks)
* Used only to get new access token

Flow:

```
Access token expires
→ Client sends refresh token
→ Server issues new access token
```

---

## Refresh token storage

Server usually stores:

```text
refreshTokenId → userId
```

This is the **only state** in token systems.

Allows:

* Logout
* Token rotation
* Device-level control

---

## Token rotation (important security)

Each refresh:

* old refresh token invalidated
* new one issued

Prevents token replay attacks.

---

## Token-based auth vs session-based (request flow)

### Session

```
Cookie → session lookup → user
```

### Token

```
Authorization header → signature verify → user
```

---

## Why token-based auth exists

### Advantages

✅ Stateless
✅ Horizontal scaling
✅ Mobile & API friendly
✅ Microservices ready

### Disadvantages

❌ Revocation is harder
❌ Token leakage impact
❌ More complex design

---

## Where token-based auth is used

| System               | Tokens |
| -------------------- | ------ |
| Mobile apps          | ✅      |
| SPAs                 | ✅      |
| Public APIs          | ✅      |
| Microservices        | ✅      |
| Server-rendered apps | ⚠️     |

---

## Security rules (non-negotiable)

* HTTPS always
* Short-lived access tokens
* Secure refresh tokens
* Never log tokens
* Rotate refresh tokens
* Validate expiry and signature

---

## Mental model (this locks it in)

* **Session** = server remembers you 🧠
* **Token** = you carry ID 🪪
* **Cookie** = envelope
* **Authorization header** = hand-delivery

---

## One sentence summary

> **Token-based authentication works by issuing a signed token after login, which the client sends on every request and the server verifies without storing session state.**

---

If you want to go even deeper, next best topics are:

* JWT internals (HMAC vs RSA)
* Token revocation strategies
* CSRF vs tokens
* Why access tokens should be short-lived
* Designing OTP + JWT auth
* Token auth in microservices

