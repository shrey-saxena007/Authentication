# Token Based Auth in detail

### Step 1 — User verifies identity

User sends:

* username + password
  OR
* phone + OTP

Server validates credentials.

If valid → server creates a **token**.

---

# 🏗 Step 2 — How Server Creates a Token

A JWT token has **3 parts**:

```
HEADER.PAYLOAD.SIGNATURE
```

Each part is Base64URL encoded.

Example:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJ1c2VySWQiOiIxMjM0Iiwicm9sZSI6InVzZXIiLCJleHAiOjE3MDAwMDAwMDB9.
AbCdEfGhIjKlMnOpQrStUvWxYz
```

---

# 🧩 Part 1 — Header

Header tells:

* Which algorithm is used
* Type of token

Example (before encoding):

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Common algorithms:

* HS256 → HMAC with secret key
* RS256 → RSA public/private key

---

# 📦 Part 2 — Payload (Very Important)

This contains **claims** (data about user).

Example:

```json
{
  "userId": "1234",
  "role": "admin",
  "email": "user@gmail.com",
  "iat": 1700000000,
  "exp": 1700003600
}
```

### Common Claims:

| Claim | Meaning           |
| ----- | ----------------- |
| sub   | Subject (user id) |
| iat   | Issued at         |
| exp   | Expiration time   |
| iss   | Issuer            |
| role  | Custom claim      |

⚠️ Important:
Payload is **NOT encrypted**
It is only Base64 encoded.
Anyone can decode it.
So never store password inside token.

---

# 🔏 Part 3 — Signature (Security Part)

This is what makes JWT secure.

Server does:

```
HMACSHA256(
    base64Url(header) + "." + base64Url(payload),
    SECRET_KEY
)
```

So final token becomes:

```
header.payload.signature
```

If someone changes payload → signature will not match.

That’s how server detects tampering.

---

# 🔑 Secret Key

Server has something like:

```
JWT_SECRET = "my_super_secret_key_123"
```

This key:

* Is NEVER sent to client
* Stays on server
* Used to sign tokens

If attacker doesn’t know secret → they cannot forge valid token.

---

# 📤 Step 3 — What Is Sent to Client?

Server sends:

```
{
  "accessToken": "<JWT_TOKEN>",
  "refreshToken": "<optional>"
}
```

Client stores token in:

* LocalStorage (not safest)
* HttpOnly Cookie (best for web)
* Secure Storage (mobile apps)

---

# 🔥 How Signing Differs (HS256 vs RS256)

## HS256 (Symmetric)

* One secret key
* Same key signs and verifies

```
sign(token, SECRET)
verify(token, SECRET)
```

Simple and common.

---

## RS256 (Asymmetric)

Uses:

* Private key → sign
* Public key → verify

```
sign(token, PRIVATE_KEY)
verify(token, PUBLIC_KEY)
```

Used in:

* Microservices
* OAuth
* Google login

Why?
You can share public key safely.

---

# 🧠 Why Token-Based is Called Stateless

Because:

* Server does NOT store session
* No session database
* Token itself has user info

---
---
---
---
---
---
---
---
---
---
---
---
---
---
---

# So both access token and refresh token has user info like userId, role, permission?

> ❌ No — Access token and Refresh token should NOT contain the same level of user information.

---

# 🎯 1️⃣ Access Token — Contains User Info

Access token is used to authorize API requests.

So it usually contains:

```json
{
  "sub": "userId123",
  "role": "admin",
  "permissions": ["read", "write"],
  "iat": 1700000000,
  "exp": 1700000900
}
```

Why?

Because when a request comes:

```
GET /orders
Authorization: Bearer <access_token>
```

Server reads token → extracts:

* userId
* role
* permissions

And decides whether to allow access.

So yes:

✅ Access token contains user identity + authorization data.

---

# 🔁 2️⃣ Refresh Token — Should Be Minimal

Refresh token is NOT used to access APIs.

It is only used to get a new access token.

So it usually contains:

```json
{
  "sub": "userId123",
  "iat": 1700000000,
  "exp": 1700600000,
  "tokenId": "random-uuid"
}
```

Notice:

❌ No role
❌ No permissions
❌ No extra user data

Why?

Because:

* Refresh token should be minimal
* Less data = less attack surface
* If stolen, damage should be limited

---

# 🔐 Best Practice Architecture

## Option 1 — Stateless Refresh Token (Simple)

Refresh token is JWT containing:

* userId
* expiry

Server verifies and issues new access token.

👉 Easy but harder to revoke individually.

---

## Option 2 — Refresh Token Stored in DB (Recommended)

Refresh token contains:

```json
{
  "sub": "userId123",
  "jti": "unique-token-id",
  "exp": ...
}
```

And server stores in DB:

| jti | userId | expiry | revoked |
| --- | ------ | ------ | ------- |

When refresh request comes:

1. Verify signature
2. Check DB if jti is valid
3. Issue new access token
4. Optionally rotate refresh token

This allows:

* Logout from one device
* Token revocation
* Detect reuse attacks

---

# 🔥 Real-World Example

### Access Token (15 minutes)

```
{
  sub: "123",
  role: "admin",
  permissions: ["create", "delete"],
  exp: 15min
}
```

### Refresh Token (7 days)

```
{
  sub: "123",
  jti: "abc-uuid-xyz",
  exp: 7days
}
```

When access token expires:

```
POST /refresh
{
  refreshToken: "..."
}
```

Server:

* Verifies refresh token
* Fetches user from DB
* Generates new access token with latest role/permissions

This ensures authorization is always fresh.

---

# 💡 Production-Level Insight

In high-security systems:

* Access token → fully stateless JWT
* Refresh token → random opaque string stored in DB (not even JWT)

Example:

```
refresh_token = "83ksjdfh8934hkjhdf"
```

Server stores hash in DB.

That’s even safer.

---
