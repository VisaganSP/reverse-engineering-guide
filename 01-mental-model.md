# Module 1: The Mental Model

### Days 1–3 | How the web actually works under the hood

---

## Why This Module Matters

Before you can reverse engineer anything, you need to understand what's happening when you click a link, load a page, or tap a button in an app. Most people think of websites as "pages" — but that's like thinking of a phone call as "a ringtone." The ringtone is just the start.

---

## Day 1: The Client-Server Conversation

### The "Explain Like I'm a Child" Version

Imagine you're at a restaurant:
- **You** (the browser/client) look at the menu and decide what you want.
- **The waiter** (the internet/network) carries your order to the kitchen.
- **The kitchen** (the server) makes the food and sends it back.
- **The waiter** brings it to your table.

Every single thing that happens on the internet follows this pattern. When you type `medium.com` into your browser:

1. Your browser (client) says: "Hey medium.com, give me your homepage"
2. The internet routes that message to Medium's server
3. Medium's server says: "Here's some HTML, CSS, and JavaScript"
4. Your browser assembles those pieces into the page you see

**The key insight for RE:** The "order" (request) and the "food" (response) are just text messages with a very specific format. If you can read those messages, you understand everything.

### The Technical Version

```
┌──────────┐         HTTP Request          ┌──────────┐
│          │ ──────────────────────────────→│          │
│  CLIENT  │  GET /article/123 HTTP/1.1    │  SERVER  │
│ (Browser)│  Host: medium.com             │ (Medium) │
│          │  Cookie: session=abc123       │          │
│          │                                │          │
│          │         HTTP Response          │          │
│          │ ←──────────────────────────────│          │
│          │  HTTP/1.1 200 OK              │          │
│          │  Content-Type: application/json│          │
│          │  {"title": "My Article"...}   │          │
└──────────┘                                └──────────┘
```

**What's actually in the request:**
- **Method**: GET, POST, PUT, DELETE (the "verb" — what you want to do)
- **URL/Path**: `/article/123` (the "noun" — what resource you want)
- **Headers**: Metadata like who you are, what format you accept, your cookies
- **Body** (for POST/PUT): The data you're sending (like a form submission)

**What's actually in the response:**
- **Status code**: 200 (OK), 404 (not found), 401 (unauthorized), 403 (forbidden)
- **Headers**: Metadata like content type, caching rules, new cookies to set
- **Body**: The actual content (HTML page, JSON data, image bytes, etc.)

### Practice Exercise (Day 1)

1. Open Chrome → Press `F12` (or `Cmd+Option+I` on Mac)
2. Click the **Network** tab
3. Visit `https://jsonplaceholder.typicode.com/posts/1`
4. Click on the request that appears in the Network tab
5. Read through the **Headers** section — identify the method, URL, status code
6. Click the **Response** tab — this is the raw data the server sent back
7. Now visit `https://jsonplaceholder.typicode.com/posts` — how is the response different?

**Journal prompt:** What surprised you about what you saw in the Network tab?

---

## Day 2: What Browsers Actually Do

### The "ELI5" Version

Your browser is like a really talented actor who gets a script (HTML), costume instructions (CSS), and improv directions (JavaScript). The "page" you see isn't a page at all — it's a **live performance** being constructed in real-time from instructions.

This is why reverse engineering works: the instructions have to be delivered to your browser in a format your browser can read. And if your browser can read them, so can you.

### The Technical Version

When you visit a modern website like Medium, here's what actually happens:

```
Step 1: DNS Resolution
   medium.com → 104.16.121.127 (browser asks "what's the IP address?")

Step 2: TCP/TLS Handshake
   Your browser and the server agree on encryption (HTTPS = encrypted HTTP)

Step 3: Initial HTML Request
   GET / HTTP/1.1 → Server sends back a HTML skeleton

Step 4: Parse HTML, Discover Resources
   Browser reads HTML, finds <link>, <script>, <img> tags
   Each one triggers a NEW request

Step 5: Download CSS, JavaScript, Images
   Multiple parallel requests fire off
   CSS gets parsed into render rules
   JavaScript gets executed by the JS engine

Step 6: JavaScript Takes Over (SPA)
   On modern sites, JS makes ADDITIONAL requests to APIs
   These API calls return JSON data
   JS uses this data to build the page dynamically

Step 7: Render
   Browser combines DOM + CSS + JS state → pixels on screen
```

**The critical insight for RE:** Step 6 is where the gold is. Those API calls that JavaScript makes in the background — they're talking to the REAL backend. The HTML is often just a skeleton. The actual content flows through API calls.

### How SPAs Changed Everything

Old websites (2005): Server builds complete HTML → sends to browser → done.

Modern websites (2025): Server sends a tiny HTML shell + a huge JavaScript bundle. The JS runs in your browser, makes API calls, and builds the page. The "real" content is in the API responses.

```
Old Way:
  Browser → Server: "Give me the article page"
  Server → Browser: "<html>Here's the complete article with all HTML...</html>"

New Way (SPA):
  Browser → Server: "Give me the app shell"
  Server → Browser: "<html><div id='root'></div><script src='app.js'></script></html>"
  Browser runs app.js...
  app.js → API Server: "GET /api/articles/123"
  API Server → app.js: {"title": "...", "content": "...", "isPremium": true}
  app.js builds the page from this JSON data
```

**This is exactly how Medium works, and exactly how Freedium exploits it.** The paywall check often happens in the JavaScript (client-side), not in the API. The API might return the full content, and the JS decides whether to show it or blur it.

### Practice Exercise (Day 2)

1. Open Chrome DevTools → Network tab
2. Check the **"Fetch/XHR"** filter (this shows only API calls, not images/CSS/JS files)
3. Visit `https://medium.com` (or any Medium article)
4. Watch the XHR requests flow in — these are the API calls
5. Click on a few. Look at the **Request URL**, **Request Headers**, and **Response** body
6. Try to find a request that returns article content (look for GraphQL or REST endpoints)

**Journal prompt:** How many API calls did Medium make just to load one page? What data is in them?

---

## Day 3: The Layers of a Web Application

### The "ELI5" Version

Think of a website like an onion with layers:
- **Skin** (UI): The pretty buttons and text you see
- **Outer layer** (Frontend JS): The code running in YOUR browser that decides what to show
- **Middle layer** (API): The waiter passing messages between your browser and the server
- **Inner layer** (Backend): The server-side code that does the real work
- **Core** (Database): Where all the actual data lives

Reverse engineering means peeling back one layer at a time, starting from the skin.

### The Technical Stack

```
┌─────────────────────────────────────────────────┐
│  WHAT YOU CAN SEE & CONTROL (Client-Side)       │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  UI Layer (DOM, HTML, CSS)                │   │
│  │  → Inspect with: Elements tab             │   │
│  ├──────────────────────────────────────────┤   │
│  │  Frontend Logic (JavaScript)              │   │
│  │  → Inspect with: Sources tab, debugger    │   │
│  ├──────────────────────────────────────────┤   │
│  │  Network Communication (HTTP/WS)          │   │
│  │  → Inspect with: Network tab, proxy       │   │
│  ├──────────────────────────────────────────┤   │
│  │  Local Storage (cookies, localStorage)    │   │
│  │  → Inspect with: Application tab          │   │
│  └──────────────────────────────────────────┘   │
├─────────────────────────────────────────────────┤
│  WHAT YOU CAN'T DIRECTLY SEE (Server-Side)      │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  API Gateway / Load Balancer              │   │
│  │  → Infer from: response headers           │   │
│  ├──────────────────────────────────────────┤   │
│  │  Backend Application Logic                │   │
│  │  → Infer from: API behavior, errors       │   │
│  ├──────────────────────────────────────────┤   │
│  │  Database                                 │   │
│  │  → Infer from: data patterns, IDs         │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  (You can't see this directly, but you can       │
│   INFER a LOT from how the API behaves)          │
└─────────────────────────────────────────────────┘
```

### The Key Principle: Everything Client-Side Is Yours

This is the foundational truth of web RE:

> **Anything that runs in your browser, you control. Anything sent to your browser, you can read. Anything your browser sends, you can modify.**

The server has to trust that your browser is behaving "normally." But you can:
- Read all JavaScript code (it's delivered to you, after all)
- Intercept and modify any HTTP request before it leaves
- Intercept and modify any HTTP response before the JS processes it
- Change any variable in memory while the page is running
- Pretend to be a different browser, device, or user

This is not "hacking" — this is understanding that the client-server boundary is the security boundary. Anything on your side of that boundary is transparent to you.

### Practice Exercise (Day 3)

Let's peel some onion layers on a real site:

1. Go to `https://jsonplaceholder.typicode.com/` (safe practice API)
2. **UI Layer**: Right-click → "Inspect Element" on any text. See the DOM structure.
3. **Network Layer**: Open Network tab, visit `/posts/1`. See the HTTP conversation.
4. **Data Layer**: Look at the response JSON. Understand the schema (what fields exist, what types).
5. **Try modifying**: In the Console tab, type:
   ```javascript
   fetch('https://jsonplaceholder.typicode.com/posts/1')
     .then(r => r.json())
     .then(data => console.log(data))
   ```
   You just made the same API call the website makes, but from your own code.
6. Now try modifying the request:
   ```javascript
   fetch('https://jsonplaceholder.typicode.com/posts', {
     method: 'POST',
     headers: { 'Content-Type': 'application/json' },
     body: JSON.stringify({ title: 'My Post', body: 'Hello', userId: 1 })
   }).then(r => r.json()).then(data => console.log(data))
   ```
   You just created a post via the API without using the UI.

**Journal prompt:** If you can call an API directly from the console, why does the UI even exist? What does this mean for "paywalls" that only exist in the UI?

---

## Module 1 Summary

| Concept | One-liner |
|---------|-----------|
| Client-Server model | Everything is a request-response conversation |
| HTTP | The language browsers and servers speak |
| SPAs | Modern sites are JS apps that call APIs for data |
| Client-side = yours | Everything in your browser is readable and modifiable |
| APIs are the real interface | The UI is just a pretty wrapper around API calls |

**Next:** [Module 2: Your Toolkit →](./02-toolkit.md)
