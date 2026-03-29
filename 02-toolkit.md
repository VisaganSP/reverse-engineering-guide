# Module 2: Your Toolkit

### Days 4–6 | Setting up DevTools, Burp Suite, mitmproxy

---

## Day 4: Chrome DevTools — Your Best Friend

DevTools isn't just for web developers. For reverse engineering, it's your primary window into everything a website does.

### The Tabs That Matter for RE

**Network Tab (★★★★★ — Most Important)**
This shows every single HTTP request the browser makes. Every image, every API call, every script download.

Key features to master:
```
Filter buttons:
  [All] [Fetch/XHR] [JS] [CSS] [Img] [Media] [Font] [Doc] [WS]
                ↑
        This is your goldmine — shows only API calls

Preserve log:    ☑ Check this! Otherwise requests disappear on page navigation
Disable cache:   ☑ Check this to see fresh requests every time
Throttling:      Useful to slow things down so you can watch request sequence
```

**How to read a request entry:**
```
Name            │ Status │ Type │ Size    │ Time  │ Waterfall
────────────────┼────────┼──────┼─────────┼───────┤
graphql         │ 200    │ xhr  │ 14.5 KB │ 230ms │ ████░░
article/abc123  │ 200    │ xhr  │ 45.2 KB │ 180ms │ ███░░░
_next/data/...  │ 200    │ xhr  │ 2.1 KB  │ 90ms  │ ██░░░░

Click any row to see:
├── Headers    → Request method, URL, all headers, cookies
├── Payload    → What the browser SENT (POST body, query params)
├── Preview    → Formatted response (pretty-printed JSON)
├── Response   → Raw response body
├── Timing     → How long each phase took
└── Cookies    → Cookies sent and received
```

**Console Tab (★★★★☆)**
Your JavaScript playground. You can:
- Call `fetch()` to replay or modify API calls
- Access page variables with `window.*`
- Run the site's own functions
- Monitor events

**Sources Tab (★★★★☆)**
Shows all JavaScript files loaded by the page. This is where you:
- Read the site's client-side code
- Set breakpoints to pause execution
- Step through code line by line
- Find hardcoded API keys, endpoints, secret URLs

**Application Tab (★★★☆☆)**
Shows stored data:
- Cookies (session tokens, tracking IDs)
- localStorage / sessionStorage (cached data, user preferences, tokens)
- IndexedDB (larger structured data)
- Service Workers (background scripts)

### Practice Exercise (Day 4)

Master the "Copy as cURL" workflow — this is the bread and butter of web RE:

1. Open DevTools → Network tab → enable "Preserve log"
2. Visit any website that requires login (use a throwaway account on something)
3. Find an authenticated API request in the XHR filter
4. Right-click the request → **"Copy" → "Copy as cURL"**
5. Paste it in your terminal — it runs the exact same request with all cookies and headers
6. Modify the cURL command — change a parameter, remove a header — see what breaks

This workflow is how Freedium's developers figured out Medium's API.

---

## Day 5: Burp Suite Community Edition

Burp Suite is a proxy that sits between your browser and the internet. It intercepts every request, lets you read it, modify it, and then forward it.

### Why a Proxy When You Have DevTools?

DevTools is read-only for network traffic (mostly). Burp lets you:
- **Modify requests** before they reach the server
- **Modify responses** before they reach the browser
- **Replay requests** with different parameters
- **Automate** testing with Intruder and Repeater
- **Decode** encoded data automatically

### Installation

```bash
# Download from https://portswigger.net/burp/communitydownload
# It's a Java application, works on Mac/Windows/Linux

# On Mac with Homebrew:
brew install --cask burp-suite

# Start it, select "Temporary project" → "Use Burp defaults"
```

### Setup: Making Burp Work with HTTPS

The tricky part: Burp needs to decrypt HTTPS traffic. It does this by acting as a "man in the middle" — generating its own certificates on the fly.

```
Normal HTTPS:
  Browser ←──encrypted──→ Server
  (You can't read the traffic)

With Burp Proxy:
  Browser ←──encrypted──→ BURP ←──encrypted──→ Server
  (Burp decrypts, shows you, re-encrypts)
```

**Step-by-step:**
1. In Burp, go to **Proxy → Proxy settings** → confirm it's listening on `127.0.0.1:8080`
2. Configure your browser to use proxy `127.0.0.1:8080` (or use Burp's built-in Chromium browser)
3. Visit `http://burpsuite` in the proxied browser → download the CA certificate
4. Install the CA certificate in your browser/OS trust store
5. Now HTTPS traffic flows through Burp and you can read everything

### The Key Burp Tools

```
┌─────────────────────────────────────────────────────┐
│  Proxy → Intercept                                   │
│  Pauses every request. You read it, modify it,       │
│  then click "Forward" to send it.                    │
│  Use: Testing what happens when you change params    │
├─────────────────────────────────────────────────────┤
│  Proxy → HTTP History                                │
│  Logs everything that passed through the proxy.      │
│  Use: Browsing all traffic after the fact            │
├─────────────────────────────────────────────────────┤
│  Repeater                                            │
│  Send a request, modify it, send it again.           │
│  Use: Testing API endpoints with different inputs    │
├─────────────────────────────────────────────────────┤
│  Decoder                                             │
│  Decode Base64, URL encoding, hex, etc.              │
│  Use: Reading encoded tokens and parameters          │
├─────────────────────────────────────────────────────┤
│  Comparer                                            │
│  Diff two responses side by side.                    │
│  Use: Spot what changes between free vs paid         │
└─────────────────────────────────────────────────────┘
```

### Practice Exercise (Day 5)

1. Install Burp Suite Community
2. Set up the proxy and CA certificate
3. With Intercept ON, visit `https://httpbin.org/get`
4. In Burp, you'll see the request paused. Read every header.
5. Modify the `User-Agent` header to say `"MyCustomBot/1.0"` → Forward
6. Check the response — httpbin echoes back your headers. Did your change work?
7. Right-click the request → "Send to Repeater"
8. In Repeater, change the URL path to `/headers`, `/ip`, `/user-agent` — send each one
9. You're now manually talking to a server without a browser

---

## Day 6: mitmproxy and curl — The CLI Power Tools

### mitmproxy: Burp's Command-Line Cousin

```bash
# Install
pip install mitmproxy   # or: brew install mitmproxy

# Run the interactive console UI
mitmproxy -p 8080

# Or the web UI version
mitmweb -p 8080

# Or just dump traffic to console
mitmdump -p 8080
```

**Why use mitmproxy over Burp?**
- Scriptable with Python (automate RE tasks)
- Lighter weight (no Java, no GUI overhead)
- Better for mobile app RE (easier proxy setup)
- Free and open source

**Example: Writing a Python script to log all API endpoints:**
```python
# save as log_apis.py
from mitmproxy import http

def response(flow: http.HTTPFlow):
    if "api" in flow.request.url or "graphql" in flow.request.url:
        print(f"{flow.request.method} {flow.request.url}")
        print(f"  Status: {flow.response.status_code}")
        print(f"  Size: {len(flow.response.content)} bytes")
        print()

# Run with: mitmdump -s log_apis.py -p 8080
```

### curl: The Swiss Army Knife

curl is the most important CLI tool for RE. Every "Copy as cURL" from DevTools gives you a curl command.

```bash
# Basic GET request
curl https://api.example.com/data

# With headers (mimicking a browser)
curl -H "Authorization: Bearer TOKEN123" \
     -H "Content-Type: application/json" \
     https://api.example.com/data

# POST with JSON body
curl -X POST https://api.example.com/data \
     -H "Content-Type: application/json" \
     -d '{"key": "value"}'

# Show response headers too
curl -i https://api.example.com/data

# Verbose mode — shows EVERYTHING (TLS handshake, all headers)
curl -v https://api.example.com/data

# Follow redirects
curl -L https://short.url/abc

# Save response to file
curl -o response.json https://api.example.com/data

# Send cookies
curl -b "session=abc123; user=visagan" https://api.example.com/data
```

### jq: Parse JSON Like a Pro

```bash
# Pretty print JSON
curl -s https://jsonplaceholder.typicode.com/posts/1 | jq .

# Extract specific field
curl -s https://jsonplaceholder.typicode.com/posts/1 | jq '.title'

# Filter arrays
curl -s https://jsonplaceholder.typicode.com/posts | jq '.[0:3] | .[].title'

# Find keys (great for discovering API response structure)
curl -s https://api.example.com/data | jq 'keys'
```

### Practice Exercise (Day 6)

Build a mini-RE workflow:

1. Open Chrome DevTools on any site → find an interesting API call
2. Right-click → "Copy as cURL"
3. Paste in terminal → run it → see the raw response
4. Pipe it through jq: `<your curl command> | jq .`
5. Experiment: remove cookies from the curl command — does it still work?
6. Experiment: change the User-Agent — does the response change?
7. Experiment: add `Accept: text/html` vs `Accept: application/json` — different response?

**Journal prompt:** Of the three tools (DevTools, Burp, curl), which feels most natural to you? Why?

---

## Module 2 Summary

| Tool | When to Reach for It |
|------|---------------------|
| Chrome DevTools | Always first. Quick inspection of any website. |
| Copy as cURL | Bridge from browser observation to CLI reproduction. |
| Burp Suite | When you need to modify requests/responses in flight. |
| mitmproxy | When you need scriptable/automatable interception. |
| curl + jq | When you're replaying and analyzing API calls. |

**Next:** [Module 3: HTTP Deep Dive →](./03-http-deep-dive.md)
