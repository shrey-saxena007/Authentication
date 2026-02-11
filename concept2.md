# Authentication

Authentication is basically the answer to one question:

> **“Who are you?”**

Before any system lets you **do** anything, it first wants to know **who is making the request**. That process is **authentication**.

I’ll break this down cleanly, from basics → real-world systems → backend/API level → common methods → common mistakes.

---

## 1. Authentication vs Authorization (important first)

People mix these up all the time.

| Concept            | Question it answers         | Example                   |
| ------------------ | --------------------------- | ------------------------- |
| **Authentication** | Who are you?                | “I am Shrey”              |
| **Authorization**  | What are you allowed to do? | “Shrey can issue refunds” |

👉 **Authentication always comes first**.
You cannot authorize an unknown user.

---

## 2. What happens during authentication (high level flow)

Typical flow:

1. User claims an identity
   → username / email / phone / userId
2. User proves the identity
   → password / OTP / token / biometric
3. System verifies the proof
4. System marks the user as **authenticated**
5. System issues some **proof of authentication** (session / token)

That proof is then sent with every request.

---

## 3. Authentication in real life analogy

Think of an airport:

* **Authentication** = Showing your passport
* **Authorization** = Boarding pass + seat + visa
* **Session/Token** = Boarding stamp on your hand

No passport → nothing else matters.

---

## 4. Authentication in a backend system (API level)

Let’s say your Flutter app calls a backend API.

### Step-by-step

1. User logs in
2. Backend validates credentials
3. Backend returns a **token**
4. App stores token securely
5. App sends token with every request

Example:

```http
GET /orders
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Backend:

* extracts token
* verifies it
* identifies user
* allows request to proceed

---

## 5. Common authentication methods

### 1️⃣ Username + Password

Oldest and most common.

**Flow**

* User sends password
* Server hashes it
* Compares with stored hash

❌ Passwords are never stored in plain text
✅ Always hashed (bcrypt, argon2, scrypt)

---

### 2️⃣ OTP-based authentication (very common in India 🇮🇳)

Used by:

* Swiggy
* Zomato
* Uber
* WhatsApp

**Flow**

1. User enters phone number
2. Server sends OTP
3. User submits OTP
4. Server verifies OTP
5. Server authenticates user

✅ No password to remember
❌ OTP interception risk if poorly implemented

---

### 3️⃣ Token-based authentication (JWT, opaque tokens)

Once authenticated, the system issues a token.

#### JWT (JSON Web Token)

Structure:

```
HEADER.PAYLOAD.SIGNATURE
```

Payload may contain:

```json
{
  "userId": "123",
  "role": "admin",
  "exp": 1700000000
}
```

Backend verifies signature → trusts the data.

✅ Stateless
✅ Fast
❌ Hard to revoke instantly

---

### 4️⃣ Session-based authentication

Mostly used in web apps.

**Flow**

1. User logs in
2. Server creates session in DB/Redis
3. Session ID sent as cookie
4. Browser sends cookie automatically

✅ Easy to revoke
❌ Doesn’t scale well for APIs/mobile

---

### 5️⃣ OAuth / Social login (Google, Apple, GitHub)

You don’t authenticate the user yourself.

**Flow**

1. User logs in via Google
2. Google confirms identity
3. Google gives your app a token
4. You trust Google

Used when:

* You don’t want to manage passwords
* You want faster onboarding

---

### 6️⃣ API Key authentication (machine-to-machine)

Used by:

* Internal services
* Cron jobs
* Third-party APIs

```http
X-API-Key: sk_test_123456
```

❌ No user identity
❌ No fine-grained control
✅ Simple

---

## 6. Authentication in microservices

Usually:

* **Auth Service** handles login
* Issues token
* Other services just **verify token**

Flow:

```
Client → Auth Service → Token
Client → Order Service (with token)
Client → Payment Service (with token)
```

No service re-checks password.

---

## 7. Authentication in mobile apps (Flutter example)

Typical stack:

* OTP / password login
* JWT access token
* Refresh token

Tokens stored in:

* Secure Storage (Keychain / Keystore)

Every API call:

```dart
headers: {
  "Authorization": "Bearer $accessToken"
}
```

---

## 8. What authentication does NOT do

Authentication does NOT:

* Check permissions
* Validate business rules
* Protect against logic bugs

Those belong to **authorization** and **validation**.

---

## 9. Common authentication mistakes (very important)

❌ Storing passwords in DB
❌ Sending tokens in query params
❌ Long-lived access tokens
❌ No token expiry
❌ Logging tokens in logs
❌ Using HTTP instead of HTTPS
❌ Mixing auth logic with business logic

---

## 10. Authentication in your kind of projects (based on your chats)

From what you’ve been working on:

* OTP-based login
* JWT tokens
* Flutter frontend
* Node/Go backend

You’re likely using:

* **Authentication** → OTP + token
* **Authorization** → role checks (`admin`, `user`)
* **Session replacement** → JWT

That’s a **modern, correct setup**.

---

## 11. One-line summary

> **Authentication is the process of verifying the identity of a user or system before allowing access to resources.**

---

If you want, next we can go into:

* Authentication **vs** Authorization in code
* JWT internals (how signature works)
* OTP system design (rate limits, expiry, replay attack)
* Refresh tokens
* Auth middleware in Node / Go
* Authentication in OpenTelemetry (ties nicely with your earlier question)

