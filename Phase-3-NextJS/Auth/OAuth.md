# OAuth 2.0 / OpenID Connect Flows

OAuth 2.0 is an authorization framework that lets third-party applications obtain limited access to user resources. OpenID Connect (OIDC) builds on top of OAuth 2.0 to add **identity verification**.

---

## Core Concepts

| Term              | Description                                                |
| ----------------- | ---------------------------------------------------------- |
| Resource Owner    | The user who owns the data                                 |
| Client            | Your Next.js app requesting access                         |
| Authorization Server | Provider's auth server (Google, GitHub, etc.)           |
| Resource Server   | API that holds user data                                   |
| Access Token      | Token to access protected resources                        |
| ID Token          | JWT containing user identity (OIDC)                        |
| Refresh Token     | Long-lived token to obtain new access tokens               |

---

## Authorization Code Flow

The most secure and common flow for server-rendered apps like Next.js.

### Sequence Diagram

```
┌────────┐     ┌──────────┐     ┌──────────────────┐     ┌─────────────┐
│ Browser │     │ Next.js  │     │ Auth Server      │     │ Resource    │
│         │     │ Server   │     │ (Google/GitHub)  │     │ Server      │
└────┬────┘     └────┬─────┘     └────────┬─────────┘     └──────┬──────┘
     │               │                    │                       │
     │ 1. Click      │                    │                       │
     │ "Sign in"     │                    │                       │
     │──────────────>│                    │                       │
     │               │                    │                       │
     │               │ 2. Redirect to     │                       │
     │               │ /authorize?        │                       │
     │               │ client_id=...&     │                       │
     │               │ redirect_uri=...&  │                       │
     │               │ scope=openid email │                       │
     │<──────────────│ state=random&      │                       │
     │               │ code_challenge=... │                       │
     │               │                    │                       │
     │ 3. User logs in and consents       │                       │
     │───────────────────────────────────>│                       │
     │               │                    │                       │
     │ 4. Redirect back with code         │                       │
     │<───────────────────────────────────│                       │
     │ /api/auth/callback?code=abc&state= │                       │
     │               │                    │                       │
     │──────────────>│                    │                       │
     │               │ 5. Exchange code   │                       │
     │               │ for tokens         │                       │
     │               │───────────────────>│                       │
     │               │                    │                       │
     │               │ 6. Return:         │                       │
     │               │ access_token,      │                       │
     │               │ id_token,          │                       │
     │               │ refresh_token      │                       │
     │               │<───────────────────│                       │
     │               │                    │                       │
     │               │ 7. Fetch user info │                       │
     │               │────────────────────────────────────────────>
     │               │                    │                       │
     │               │ 8. User data       │                       │
     │               │<────────────────────────────────────────────
     │               │                    │                       │
     │ 9. Set session│                    │                       │
     │ cookie        │                    │                       │
     │<──────────────│                    │                       │
```

### Key Steps:

1. User clicks "Sign in" → app redirects to provider's `/authorize` endpoint
2. User authenticates with the provider
3. Provider redirects back with an **authorization code**
4. Server exchanges the code for **tokens** (access, ID, refresh)
5. Server creates a session for the user

> [!tip] The authorization code is short-lived and single-use. The actual tokens are never exposed to the browser — they're exchanged server-to-server.

---

## PKCE Extension (Proof Key for Code Exchange)

PKCE protects against authorization code interception attacks. Required for public clients and recommended for all clients.

```ts
// How PKCE works conceptually:

// 1. Client generates a random code_verifier
const codeVerifier = generateRandomString(128);

// 2. Client computes code_challenge = SHA256(code_verifier)
const codeChallenge = base64url(sha256(codeVerifier));

// 3. Auth request includes code_challenge
// GET /authorize?...&code_challenge=abc&code_challenge_method=S256

// 4. Token exchange includes code_verifier
// POST /token { code, code_verifier: "original_random_string" }

// 5. Server verifies SHA256(code_verifier) === code_challenge
```

> [!tip] Auth.js v5 uses PKCE by default for all OAuth providers. You don't need to implement it manually.

---

## ID Tokens vs Access Tokens

### ID Token (OIDC)

- A **JWT** containing the user's identity claims
- Issued by the authorization server
- Used to identify **who the user is**
- Verified by your app (the client)

```json
{
  "iss": "https://accounts.google.com",
  "sub": "110169484474386276334",
  "aud": "your-client-id",
  "email": "user@example.com",
  "name": "John Doe",
  "picture": "https://...",
  "iat": 1706000000,
  "exp": 1706003600
}
```

### Access Token

- Used to access **protected resources** (APIs)
- Can be a JWT or opaque string
- Has a **scope** defining what it can access
- Sent to the **resource server**, not your app

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR...
```

### Comparison

| Feature       | ID Token             | Access Token           |
| ------------- | -------------------- | ---------------------- |
| Purpose       | Identity             | Authorization          |
| Audience      | Your app             | Resource server (API)  |
| Format        | Always JWT           | JWT or opaque          |
| Contains      | User claims          | Scopes/permissions     |
| Validated by  | Client               | Resource server        |

> [!warning] Never send an ID token to an API as a bearer token. ID tokens are for your app; access tokens are for APIs.

---

## Refresh Token Rotation

Refresh tokens are long-lived and allow obtaining new access tokens without re-authentication.

### Why Rotation?

- A stolen refresh token can be used indefinitely
- Rotation invalidates old refresh tokens when a new one is issued
- If a stolen token is used after rotation, the server detects replay and revokes all tokens

```
1. Client uses refresh_token_v1 → gets access_token + refresh_token_v2
2. Client uses refresh_token_v2 → gets access_token + refresh_token_v3
3. Attacker uses stolen refresh_token_v1 → REJECTED (already rotated)
   → Server revokes ALL tokens for this grant
```

### Implementation in Auth.js

```ts
// auth.ts
callbacks: {
  async jwt({ token, account }) {
    if (account) {
      token.accessToken = account.access_token;
      token.refreshToken = account.refresh_token;
      token.expiresAt = account.expires_at! * 1000;
      return token;
    }

    // Return token if not expired
    if (Date.now() < (token.expiresAt as number)) {
      return token;
    }

    // Refresh the token
    try {
      const response = await fetch("https://oauth2.googleapis.com/token", {
        method: "POST",
        body: new URLSearchParams({
          client_id: process.env.GOOGLE_CLIENT_ID!,
          client_secret: process.env.GOOGLE_CLIENT_SECRET!,
          grant_type: "refresh_token",
          refresh_token: token.refreshToken as string,
        }),
      });

      const tokens = await response.json();

      return {
        ...token,
        accessToken: tokens.access_token,
        refreshToken: tokens.refresh_token ?? token.refreshToken,
        expiresAt: Date.now() + tokens.expires_in * 1000,
      };
    } catch {
      return { ...token, error: "RefreshTokenError" };
    }
  },
}
```

---

## How Auth.js Handles OAuth

Auth.js abstracts the entire OAuth flow:

1. **Provider config** — you supply `clientId` and `clientSecret`
2. **Route handlers** — `GET /api/auth/signin` shows provider buttons
3. **Authorization redirect** — Auth.js builds the `/authorize` URL with PKCE, state, nonce
4. **Callback handling** — `GET /api/auth/callback/google` exchanges code for tokens
5. **User creation** — adapter creates/updates user in your database
6. **Session creation** — JWT or database session is created
7. **Cookie set** — encrypted session cookie is sent to the browser

```ts
// This is all you need for OAuth:
import Google from "next-auth/providers/google";

export const { handlers, auth } = NextAuth({
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      authorization: {
        params: {
          prompt: "consent",
          access_type: "offline", // Needed for refresh tokens
          response_type: "code",
        },
      },
    }),
  ],
});
```

> [!tip] Set `access_type: "offline"` for Google to get refresh tokens. Without it, you only get a short-lived access token.

---

## Common OAuth Scopes

| Provider | Scope             | Access To                        |
| -------- | ----------------- | -------------------------------- |
| Google   | `openid`          | ID token                         |
| Google   | `email`           | User's email                     |
| Google   | `profile`         | Name, picture                    |
| GitHub   | `read:user`       | User profile                     |
| GitHub   | `user:email`      | User's email addresses           |
| GitHub   | `repo`            | Repository access                |

---

## Key Takeaways

- Authorization Code Flow is the standard for server-side apps — the code is exchanged server-to-server
- PKCE prevents code interception — Auth.js uses it by default
- ID tokens identify the user; access tokens authorize API access — don't mix them
- Refresh token rotation prevents stolen tokens from being reused
- Auth.js handles the entire OAuth lifecycle — you just configure providers
- Always request `offline` access if you need refresh tokens
- OAuth is for **authorization**; OIDC adds **authentication** on top
