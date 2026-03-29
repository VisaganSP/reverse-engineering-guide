# Module 6: Authentication & Sessions

### Days 26–31 | Tokens, OAuth, JWTs, cookie mechanics

---

## Day 26: How Login Actually Works

### The "ELI5" Version

Logging in is like checking into a hotel. You show your ID (username/password) at the front desk (login endpoint). They give you a room key card (session token). From then on, you show the key card, not your ID, for everything.

### The Three Common Auth Patterns

```
Pattern 1: Session Cookies (Traditional)
  POST /login {user, pass} → Set-Cookie: session=abc123
  Every request after → Cookie: session=abc123
  Server looks up "abc123" in its database → knows who you are

Pattern 2: JWT Tokens (Modern APIs)
  POST /auth/token {user, pass} → {"access_token": "eyJhb..."}
  Every request after → Authorization: Bearer eyJhb...
  Server decodes the token itself → no database lookup needed

Pattern 3: OAuth 2.0 (Third-party login)
  "Login with Google" → redirect to Google → Google asks "allow?"
  → redirect back with code → exchange code for token
  Used by: most "Login with X" buttons
```

### Practice Exercise (Day 26)

1. Log into any website with DevTools Network tab open
2. Find the login request — what does it send? What comes back?
3. Identify the auth pattern: cookie-based or token-based?
4. Find where the session/token is stored (Cookie? localStorage? Memory?)

---

## Day 27: JWT Deep Dive

### What JWTs Look Like

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiIxMjMiLCJyb2xlIjoiZnJlZSIsImlhdCI6MTcwMH0.signature

Three parts separated by dots:
  Header.Payload.Signature

Header (base64):   {"alg": "HS256", "typ": "JWT"}
Payload (base64):  {"userId": "123", "role": "free", "iat": 1700}
Signature:         HMAC-SHA256(header + "." + payload, SECRET_KEY)
```

**The critical RE insight:** The header and payload are just Base64-encoded JSON. Anyone can read them. The signature prevents tampering, but the data inside is transparent.

```bash
# Decode a JWT's payload
echo "eyJ1c2VySWQiOiIxMjMiLCJyb2xlIjoiZnJlZSIsImlhdCI6MTcwMH0" | base64 -d
# Output: {"userId":"123","role":"free","iat":1700}

# Or use jwt.io — paste any JWT to decode it instantly
```

### What JWT Payloads Reveal

```json
{
  "sub": "user_12345",          // Subject (user ID)
  "email": "user@example.com",  // Often included
  "role": "free",               // Authorization level!
  "plan": "basic",              // Subscription tier!
  "exp": 1700000000,            // Expiry timestamp
  "iat": 1699990000,            // Issued at
  "iss": "api.target.com",      // Who issued it
  "aud": "web-client",          // Intended audience
  "permissions": ["read:posts"] // Specific permissions!
}
```

### Practice Exercise (Day 27)

1. Find a JWT on any website you use (check localStorage, cookies, or Authorization headers)
2. Decode it at https://jwt.io
3. What information does it contain? User ID? Role? Expiry?
4. Check when it expires — is it short-lived (minutes) or long-lived (days)?
5. Look for a "refresh token" flow — does the app silently get new tokens?

---

## Day 28: OAuth 2.0 Flow Analysis

### The Full OAuth Dance

```
┌──────┐     ┌──────────┐     ┌──────────┐
│ User │     │ App      │     │ Google   │
│      │     │ (Medium) │     │ (OAuth)  │
└──┬───┘     └────┬─────┘     └────┬─────┘
   │  Click        │                │
   │ "Login with   │                │
   │  Google"      │                │
   │──────────────→│                │
   │               │  302 Redirect  │
   │               │───────────────→│
   │               │                │  "Allow Medium
   │               │                │   to access
   │←──────────────┼────────────────│   your account?"
   │  "Yes, allow" │                │
   │──────────────→│                │
   │               │←───────────────│
   │               │  code=AUTHCODE │
   │               │                │
   │               │  POST /token   │
   │               │  code=AUTHCODE │
   │               │───────────────→│
   │               │←───────────────│
   │               │  access_token  │
   │               │  refresh_token │
   │               │                │
   │  Logged in!   │                │
   │←──────────────│                │
```

### RE Opportunities in OAuth

- The redirect URL often contains tokens in the URL fragment or query params
- Token exchange requests reveal client_id and sometimes client_secret
- Scope parameters show what permissions are granted
- State parameter should be present (CSRF protection) — its absence is a vulnerability

### Practice Exercise (Day 28)

1. Use "Login with Google/GitHub" on any site with DevTools open
2. Watch the Network tab carefully — trace every redirect
3. Find the authorization code in the redirect URL
4. Find the token exchange request
5. Map the entire OAuth flow request-by-request

---

## Day 29: Session Hijacking Concepts

### How Sessions Can Be Stolen (and defended against)

Understanding these attacks helps you understand why certain security measures exist:

```
Attack: Cookie theft via XSS
  If JavaScript can read cookies, injected scripts steal them
  Defense: HttpOnly flag (browser won't give cookie to JS)

Attack: Session fixation
  Attacker sets your session ID before you log in
  Defense: Regenerate session ID on login

Attack: Token in URL
  Token appears in Referer header, browser history, server logs
  Defense: Use Authorization header, not query params

Attack: Token replay
  Stolen token used from another device
  Defense: Short expiry, IP binding, refresh tokens
```

### Practice Exercise (Day 29)

On a test account you control:
1. Find your session token/cookie
2. Open a private/incognito window
3. Manually set the same cookie (via DevTools Application tab)
4. Refresh — are you logged in? (This demonstrates why HttpOnly and Secure matter)
5. Try the same with curl — does the session transfer?

---

## Day 30: Token Refresh Mechanisms

### How Long-Lived Sessions Work

```
Access Token:  Short-lived (15 min to 1 hour)
               Used for every API call
               If stolen, damage is time-limited

Refresh Token: Long-lived (days to months)
               Used ONLY to get new access tokens
               Stored more securely (HttpOnly cookie)

Flow:
  1. Login → get access_token + refresh_token
  2. Use access_token for API calls
  3. access_token expires (401 response)
  4. POST /auth/refresh with refresh_token
  5. Get new access_token
  6. Continue API calls
```

### Observing Refresh in the Wild

With DevTools open, look for:
- 401 responses followed immediately by a request to `/auth/refresh` or `/token`
- The response to that refresh request contains a new access_token
- The original request is retried with the new token

### Practice Exercise (Day 30)

1. Stay logged into a site with DevTools open for a while
2. Watch for token refresh cycles
3. Time how long access tokens last
4. Note what endpoint handles refresh
5. Document the full token lifecycle

---

## Day 31: Bypassing Client-Side Auth Checks

### The Fundamental Problem (for the app developer)

The server must send data to the client. The client decides what to display. But the client is controlled by the user.

```
Server response: {"content": "Full article...", "tier": "premium"}

Client JS does:
  if (user.tier !== "premium") {
    showPaywall();
    blurContent();
  }

But the data is already there in the response!
```

### Common Client-Side Auth Patterns and How They're Discovered

```
Pattern: Feature flags in API response
  {"features": {"canExport": false, "darkMode": true}}
  → Modify response to set all flags to true

Pattern: Role check in JavaScript
  if (window.__user.role === 'admin') { showAdminPanel(); }
  → In Console: window.__user.role = 'admin'; then re-trigger the check

Pattern: CSS-based hiding
  .premium-content { display: none; }
  → In Elements tab, just remove the CSS rule

Pattern: Blurred/overlaid content
  Content exists in DOM but is covered by a paywall div
  → Delete the overlay element, remove blur filter
```

### Practice Exercise (Day 31)

1. Find any site with a freemium model (free + premium content)
2. Inspect what happens when you hit the paywall — does the content exist in the DOM?
3. Check the API response — is full content returned even for free users?
4. Try modifying the DOM to remove the paywall overlay
5. Document what you find — is the protection client-side or server-side?

---

## Module 6 Summary

| Concept | Key Takeaway |
|---------|-------------|
| Session cookies | Portable identity; copy the cookie = become the user |
| JWTs | Self-contained tokens; payload is readable by anyone |
| OAuth 2.0 | Complex redirect dance; many observable steps |
| Token refresh | Short + long token pattern; watch for 401 → refresh cycle |
| Client-side auth | If the data is in the response, the paywall is cosmetic |

**Next:** [Module 7: JavaScript Reversing →](./07-javascript-reversing.md)
