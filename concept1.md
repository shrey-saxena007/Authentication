# Seesions, Coookies and Tokens

I’ll explain **sessions**, **cookies**, and **tokens** separately, then show **how they work together**, and finally **when to use what**.

---

## 1. Cookies 🍪

### What a cookie is

A **cookie** is just a **small piece of data** stored in the **browser** and automatically sent with every request to the same domain.

That’s it. No magic.

Example:

```http
Cookie: sessionId=abc123
```

### Key points

* Stored on **client (browser)**
* Automatically attached to requests
* Domain-scoped
* Can have expiry

### Important cookie flags (very important for auth)

* `HttpOnly` → JS cannot read it (protects from XSS)
* `Secure` → sent only over HTTPS
* `SameSite` → CSRF protection (`Strict`, `Lax`, `None`)

### Cookie itself is NOT authentication

A cookie is just a **container**.
What matters is **what you store inside it**.

---

## 2. Sessions 🧠

### What a session is

A **session** is **server-side stored authentication state**.

The server remembers:

```
sessionId → userId
```

### How sessions work (classic web apps)

1. User logs in
2. Server creates a session:

   ```text
   sessionId = xyz789
   userId = 42
   ```
3. Server stores it in:

   * Memory
   * Redis
   * Database
4. Server sends `sessionId` to browser via cookie
5. Browser sends cookie on every request
6. Server looks up session → identifies user

### Visual flow

```
Browser --cookie--> Server
Server --lookup session--> User
```

### Characteristics

✅ Easy to revoke
✅ Simple mental model
❌ Server must store sessions
❌ Scaling is harder (sticky sessions / Redis)

---

## 3. Tokens 🔑

### What a token is

A **token** is a **self-contained proof of authentication**.

Instead of the server remembering you,
**the client carries the proof**.

Example:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Types of tokens

* JWT (most common)
* Opaque tokens
* Access tokens
* Refresh tokens

---

### JWT token example

JWT has:

```
HEADER.PAYLOAD.SIGNATURE
```

Payload:

```json
{
  "userId": "42",
  "role": "admin",
  "exp": 1700000000
}
```

Server:

* verifies signature
* trusts payload
* no DB lookup needed

### Characteristics

✅ Stateless
✅ Scales extremely well
❌ Hard to revoke instantly
❌ Must manage expiry carefully

---

## 4. Sessions vs Tokens (core difference)

| Feature     | Sessions | Tokens    |
| ----------- | -------- | --------- |
| Stored on   | Server   | Client    |
| State       | Stateful | Stateless |
| Scaling     | Harder   | Easy      |
| Revocation  | Easy     | Hard      |
| Mobile apps | ❌        | ✅         |
| APIs        | ❌        | ✅         |

---

## 5. Cookies vs Tokens (very common confusion)

This is critical:

> **Cookies and tokens are not competitors.**

They solve **different problems**.

### Cookie = transport

### Token = identity proof

You can store:

* session ID in a cookie
* JWT in a cookie
* JWT in local storage
* JWT in memory

---

## 6. Common combinations in real systems

### 1️⃣ Session + Cookie (traditional web apps)

```
Cookie → sessionId
Session → user data
```

Used by:

* Old-school MVC apps
* Admin panels

---

### 2️⃣ Token + Authorization header (mobile + APIs)

```
Authorization: Bearer <token>
```

Used by:

* Flutter apps
* React SPAs
* Public APIs

---

### 3️⃣ Token + HttpOnly Cookie (modern secure web apps)

JWT stored in cookie:

```http
Set-Cookie: accessToken=jwt; HttpOnly; Secure; SameSite=Lax
```

Best of both worlds:

* No JS access
* Auto sent
* CSRF protection needed

---

## 7. Access token vs Refresh token

### Access Token

* Short-lived (5–15 mins)
* Sent on every request

### Refresh Token

* Long-lived (days/months)
* Used only to get new access token
* Stored very securely

Flow:

```
Access token expires → refresh token used → new access token
```

---

## 8. Mobile apps (Flutter specific)

Typical setup:

* Access token in memory
* Refresh token in secure storage
* Authorization header used

Cookies are rarely used in mobile apps.

---

## 9. Security pitfalls (learn these early)

❌ Storing JWT in localStorage (XSS risk)
❌ Long-lived access tokens
❌ No refresh token rotation
❌ No HTTPS
❌ Logging cookies or tokens
❌ Using cookies without SameSite

---

## 11. One-liner summary

> **Sessions store auth state on the server, cookies transport identifiers, and tokens carry authentication proof on the client.**

---

