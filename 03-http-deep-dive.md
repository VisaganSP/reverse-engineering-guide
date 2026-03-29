# Module 3: HTTP Deep Dive

### Days 7–12 | Requests, responses, headers, cookies, sessions

---

## Day 7: Anatomy of an HTTP Request

### The "ELI5" Version

An HTTP request is like a formal letter. It has a specific structure — an opening line (what you want), a header section (who you are), and sometimes a body (the details).

### The Full Structure

```
POST /api/v1/articles HTTP/1.1          ← Request Line (method, path, version)
Host: medium.com                         ← Required: which server
User-Agent: Mozilla/5.0 (Macintosh...)   ← Who is making the request
Accept: application/json                 ← What format you want back
Content-Type: application/json           ← What format you're sending
Authorization: Bearer eyJhbGciOi...      ← Your identity proof
Cookie: sid=abc123; _ga=GA1.2.456        ← Stored session data
X-CSRF-Token: def789                     ← Security token
Referer: https://medium.com/            ← Where you came from
Origin: https://medium.com               ← Which site initiated this
                                          ← Empty line = headers done
{"query": "{ post(id: \"123\") { ... }"}  ← Request body
```

### Headers That Matter for RE

**Identity headers** — these tell the server who/what you are:
```
User-Agent        → Browser/OS fingerprint. Servers behave differently
                    based on this. Try sending a Googlebot UA sometime.

Authorization     → Usually "Bearer <token>" for API calls.
                    This is the key that unlocks authenticated endpoints.

Cookie            → Server-set data your browser sends back every time.
                    Often contains session IDs.

X-Forwarded-For   → Your IP (when behind a proxy/CDN).
```

**Content headers** — what you're sending/expecting:
```
Content-Type      → application/json, multipart/form-data, etc.
                    Changing this can unlock different API behaviors.

Accept            → What format you want. Some APIs return different
                    data for text/html vs application/json.

Accept-Language   → en-US, fr-FR, etc. Can change content/pricing!
```

**Security headers** — anti-RE protections:
```
X-CSRF-Token      → Cross-Site Request Forgery protection.
                    You need this to make POST requests work.

X-Request-ID      → Request tracking. Sometimes rate-limit key.

Sec-Fetch-Mode    → Browser tells server if this is navigate, cors, etc.
                    Some servers reject requests without proper Sec-* headers.
```

### Practice Exercise (Day 7)

1. Visit `https://httpbin.org/headers` in your browser (shows what headers your browser sends)
2. Now `curl https://httpbin.org/headers` — compare. What's different?
3. Make curl pretend to be your browser:
   ```bash
   curl -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" \
        -H "Accept: text/html,application/xhtml+xml" \
        https://httpbin.org/headers
   ```
4. Try `https://httpbin.org/get?name=visagan&role=pentester` — see how query params appear

---

## Day 8: Anatomy of an HTTP Response

### The Full Structure

```
HTTP/1.1 200 OK                          ← Status line
Content-Type: application/json            ← What format the body is in
Set-Cookie: session=xyz789; Path=/; HttpOnly  ← Server setting cookies
Cache-Control: no-store                   ← Caching instructions
X-RateLimit-Remaining: 97                 ← How many requests you have left
X-Powered-By: Express                     ← Leaks server technology!
Access-Control-Allow-Origin: *            ← CORS policy
                                          ← Empty line
{"data": {"article": {"title": "..."}}}   ← Response body
```

### Status Codes — What They Really Mean for RE

```
200 OK           → Success. You got what you asked for.
201 Created      → POST worked, resource created.
204 No Content   → Success, but nothing to return.

301 Moved        → Permanent redirect. Follow the Location header.
302 Found        → Temporary redirect. Common in OAuth flows.
304 Not Modified → Your cached version is still good.

400 Bad Request  → Your request format is wrong. Read the error body!
401 Unauthorized → Missing or invalid auth token. Need to log in.
403 Forbidden    → Valid auth, but you don't have permission.
404 Not Found    → Resource doesn't exist (or they're hiding it).
429 Too Many     → Rate limited! Slow down.

500 Server Error → Their code crashed. Sometimes leaks stack traces!
502 Bad Gateway  → Upstream server is down. Try again.
503 Unavailable  → Server is overloaded. Back off.
```

**RE tip:** 403 vs 401 is very revealing. 401 means "who are you?" (no auth), 403 means "I know who you are but you can't have this" (auth works, permission doesn't). If you get 403 on an endpoint, the endpoint EXISTS and your auth is valid — you just need a higher privilege level.

### Response Headers That Leak Info

```
Server: nginx/1.19.0          → They're running nginx version 1.19.0
X-Powered-By: Express         → Backend is Node.js/Express
X-AspNet-Version: 4.0.30319   → .NET framework version
Via: 1.1 cloudfront           → Using AWS CloudFront CDN
X-Cache: Hit from cloudfront  → This response was cached by CDN
X-Request-Id: abc-def-123     → Unique request ID (useful for debugging)
X-RateLimit-Limit: 100        → You get 100 requests per window
X-RateLimit-Remaining: 42     → 42 left
X-RateLimit-Reset: 1640000000 → Rate limit resets at this Unix timestamp
```

### Practice Exercise (Day 8)

Explore different status codes hands-on:

```bash
# 200 — normal success
curl -i https://httpbin.org/status/200

# 301 — redirect (follow with -L)
curl -i https://httpbin.org/redirect/1
curl -iL https://httpbin.org/redirect/1    # follows redirect

# 404 — not found
curl -i https://httpbin.org/status/404

# 418 — I'm a teapot (yes, this is real)
curl -i https://httpbin.org/status/418

# See response headers from a real site
curl -sI https://medium.com | head -20
```

---

## Day 9: Cookies — The Memory of the Web

### The "ELI5" Version

Cookies are like a wristband at a waterpark. The first time you visit, the server gives you a wristband (Set-Cookie). Every time you go on a ride (make a request), you show your wristband (Cookie header). The server reads it and knows who you are.

### How Cookies Actually Work

```
First visit:
  Browser → Server: GET /login (with username/password)
  Server → Browser: 200 OK
                    Set-Cookie: session=abc123; Path=/; HttpOnly; Secure; SameSite=Lax

Every subsequent request:
  Browser → Server: GET /dashboard
                    Cookie: session=abc123
  Server reads "session=abc123", looks up in its database → "ah, this is Visagan"
```

### Cookie Attributes That Matter for RE

```
Name=Value      → The actual data (e.g., session=abc123)

Path=/          → Cookie sent for all paths. Path=/api means only for /api/*

Domain=.medium.com → Sent to medium.com AND all subdomains

Expires=<date>  → When the cookie dies. No expiry = session cookie (dies when browser closes)

HttpOnly        → JavaScript CANNOT read this cookie (document.cookie won't show it)
                  Important: DevTools Application tab STILL shows it
                  curl with -b flag STILL sends it

Secure          → Only sent over HTTPS

SameSite=Strict → Not sent on cross-site requests (CSRF protection)
SameSite=Lax    → Sent on top-level navigations but not XHR/fetch
SameSite=None   → Sent everywhere (must also be Secure)
```

### Why Cookies Matter for RE

When you "Copy as cURL" from DevTools, the `Cookie` header is included. That's your authenticated session. As long as the cookie is valid, you can make requests from curl/Python/anything as if you were logged in.

```bash
# This curl command IS your browser session
curl 'https://medium.com/api/graphql' \
  -H 'Cookie: sid=abc123; uid=456' \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ post(id: \"xyz\") { title content } }"}'
```

### Practice Exercise (Day 9)

1. Open DevTools → Application tab → Cookies
2. Visit a few sites and examine their cookies
3. For each cookie, identify: Is it HttpOnly? Secure? What's the expiry?
4. In Console, try `document.cookie` — which cookies are visible? Which are hidden (HttpOnly)?
5. Copy a site's cookies and use them in curl:
   ```bash
   curl -b "cookie_name=cookie_value" https://that-site.com/some-endpoint
   ```

---

## Day 10: Content Types and Encodings

### Common Content Types You'll Encounter

```
application/json              → Most modern APIs. {"key": "value"}
application/x-www-form-urlencoded → Classic form data. key=value&key2=value2
multipart/form-data           → File uploads. Binary-safe.
text/html                     → Web pages.
application/graphql           → GraphQL queries (Medium uses this).
application/x-protobuf        → Protocol Buffers (Google services).
application/grpc              → gRPC (binary, harder to RE).
text/event-stream             → Server-Sent Events (streaming).
```

### Encodings You Need to Decode

```
Base64:
  eyJhbGciOiJIUzI1NiJ9 → {"alg":"HS256"}
  Tool: echo "eyJhbGciOiJIUzI1NiJ9" | base64 -d

URL Encoding:
  hello%20world → hello world
  %2F → /     %3A → :     %40 → @
  Tool: python3 -c "from urllib.parse import unquote; print(unquote('hello%20world'))"

Hex:
  48656c6c6f → Hello
  Tool: echo "48656c6c6f" | xxd -r -p

HTML Entities:
  &amp; → &    &lt; → <    &#x27; → '

Unicode Escapes:
  \u0048\u0065\u006c\u006c\u006f → Hello
```

### Practice Exercise (Day 10)

Decode these (use CLI tools or CyberChef at https://gchq.github.io/CyberChef/):
1. `aHR0cHM6Ly9tZWRpdW0uY29tL0BmcmVlZGl1bQ==` (Base64)
2. `%7B%22user%22%3A%22visagan%22%7D` (URL encoded)
3. `eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjoiYWRtaW4ifQ.somerandomsignature` (JWT — decode the first two parts as Base64)

---

## Day 11: GraphQL — The Modern API Format

### Why You Need to Know This

Medium, GitHub, Facebook, Shopify, and hundreds of other major sites use GraphQL. It's the most common API format you'll encounter when doing web RE.

### The "ELI5" Version

With REST APIs, each URL gives you a fixed set of data. With GraphQL, there's ONE URL and you tell it exactly what data you want, like ordering from a customizable menu.

### How GraphQL Looks in the Wild

```
Request:
  POST /graphql HTTP/1.1
  Content-Type: application/json

  {
    "query": "query { post(id: \"abc123\") { title content author { name } isPremium } }",
    "variables": {}
  }

Response:
  {
    "data": {
      "post": {
        "title": "How to Reverse Engineer APIs",
        "content": "Full article text here...",
        "author": { "name": "Someone" },
        "isPremium": true
      }
    }
  }
```

**The RE goldmine with GraphQL:** Many GraphQL APIs support **introspection** — you can ask the API to describe ALL its available queries, mutations, and types. It's like the API giving you its own documentation.

```bash
# Introspection query — ask the API to describe itself
curl -X POST https://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ __schema { types { name fields { name type { name } } } } }"}'
```

### Practice Exercise (Day 11)

1. Use the public Star Wars GraphQL API: `https://swapi-graphql.netlify.app/.netlify/functions/index`
2. Send an introspection query:
   ```bash
   curl -X POST 'https://swapi-graphql.netlify.app/.netlify/functions/index' \
     -H 'Content-Type: application/json' \
     -d '{"query": "{ __schema { queryType { fields { name description } } } }"}'
   ```
3. Use what you discover to query for specific data (films, characters, planets)
4. This is exactly the RE technique used on Medium's API — discover what queries exist, then call them

---

## Day 12: WebSockets and Streaming

### When HTTP Isn't Enough

Regular HTTP is request-response: browser asks, server answers, connection closes. But some features need a persistent, two-way connection — that's WebSockets.

**Where you'll see WebSockets:**
- Chat applications (Slack, Discord)
- Real-time dashboards
- Live notifications
- Collaborative editing (Google Docs)
- Streaming data (stock tickers)

### How to Spot and Inspect WebSockets

In DevTools Network tab, filter by **"WS"**. WebSocket connections show as a single entry, but if you click it, you see a **Messages** tab showing every frame sent in both directions.

```
Message format is usually JSON:
  → {"type": "subscribe", "channel": "article_updates"}     (client sent)
  ← {"type": "data", "payload": {"views": 1234}}            (server sent)
  ← {"type": "data", "payload": {"views": 1235}}            (server sent)
  → {"type": "ping"}                                         (keepalive)
  ← {"type": "pong"}
```

### Server-Sent Events (SSE)

One-way streaming from server to browser. Used for real-time feeds, AI chat streaming (like this conversation), live scores.

```
EventStream format:
  data: {"chunk": "Hello"}
  data: {"chunk": " world"}
  data: [DONE]
```

### Practice Exercise (Day 12)

1. Visit a site that uses WebSockets (try `https://www.tradingview.com/` or any chat app)
2. Open DevTools → Network → filter by WS
3. Click the WebSocket connection → Messages tab
4. Watch the frames flow in real-time
5. Note the message format — is it JSON? Binary? What patterns do you see?

**Journal prompt:** After this module, what do you now "see" when you visit a website that you didn't see before?

---

## Module 3 Summary

| Concept | Key Takeaway |
|---------|-------------|
| HTTP Request anatomy | Method + Path + Headers + Body — you control all of it |
| HTTP Response analysis | Status codes, leaked headers, response body = your intel |
| Cookies | Portable session identity — copy them and you ARE that user |
| Content types | Know JSON, form-urlencoded, GraphQL, protobuf |
| Encodings | Base64, URL encoding, hex — learn to decode on sight |
| GraphQL | One endpoint, flexible queries, introspection = self-documenting |
| WebSockets | Persistent real-time channel, inspect via WS filter |

**Next:** [Module 4: Intercepting Traffic →](./04-intercepting-traffic.md)
