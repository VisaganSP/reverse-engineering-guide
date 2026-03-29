# Module 4: Intercepting Traffic

### Days 13–17 | Proxying, capturing, replaying requests

---

## Day 13: The Art of Interception

### The "ELI5" Version

Imagine every message between your browser and a server has to pass through a security guard (your proxy). The guard opens every envelope, reads it, and can even change the message before passing it on. That's interception.

### Setting Up Your Intercept Lab

```
Your Browser ──→ Proxy (Burp/mitmproxy) ──→ Internet ──→ Server
                     ↑
              You sit here,
              reading everything
```

**Option A: Burp Suite**
1. Start Burp → Proxy → Intercept → Turn "Intercept is on"
2. Open Burp's built-in browser (or configure your browser's proxy to 127.0.0.1:8080)
3. Every request pauses for your inspection

**Option B: mitmproxy**
```bash
# Start interactive mode
mitmproxy -p 8080

# Configure system proxy to 127.0.0.1:8080
# On Mac: System Preferences → Network → Advanced → Proxies → Web Proxy
# On Linux: export http_proxy=http://127.0.0.1:8080 https_proxy=http://127.0.0.1:8080
```

### Practice Exercise (Day 13)

1. Start Burp/mitmproxy
2. Configure proxy and install CA certificate
3. Browse to `https://httpbin.org/post` — but wait, that's GET-only
4. Using Burp Intercept, catch any request to httpbin and change the method from GET to POST
5. Add a body: `{"test": "intercepted"}` and add header `Content-Type: application/json`
6. Forward it — did httpbin process your modified request?

---

## Day 14: Replaying and Modifying Requests

### The Repeater Workflow (Burp)

The Repeater is your RE workbench. You send a captured request there and modify it endlessly:

```
1. Capture a request in Proxy → HTTP History
2. Right-click → Send to Repeater
3. In Repeater:
   - Modify any header, parameter, body
   - Click "Send"
   - See the response immediately
   - Modify again → Send again → Compare responses
```

**Real-world RE scenarios you solve with Repeater:**

```
Scenario: Finding hidden API parameters
  Original:  GET /api/user?id=123
  Try:       GET /api/user?id=123&include=email
  Try:       GET /api/user?id=123&fields=all
  Try:       GET /api/user?id=123&debug=true
  Try:       GET /api/user?id=123&verbose=1

Scenario: Testing authorization boundaries
  Original:  GET /api/user/123   (your user ID)
  Try:       GET /api/user/124   (another user's ID — IDOR check)
  Try:       GET /api/admin/dashboard  (does it exist?)

Scenario: Understanding the paywall
  Original:  GET /api/article/456 with Cookie: premium=false
  Try:       GET /api/article/456 with Cookie: premium=true
  Try:       GET /api/article/456 without Cookie header at all
  Try:       GET /api/article/456 with different User-Agent
```

### Practice Exercise (Day 14)

Use Repeater on the JSONPlaceholder API:
1. Capture a request to `https://jsonplaceholder.typicode.com/posts/1`
2. Send to Repeater
3. Change `/posts/1` to `/posts/2`, `/posts/100`, `/posts/999` — what happens?
4. Try `/users/1` — a completely different resource at the same API
5. Try `POST /posts` with a JSON body — you can create resources
6. Try `DELETE /posts/1` — you can delete resources
7. Map out all the endpoints you can find by experimentation

---

## Day 15: Response Modification

### Why Modify Responses?

Sometimes the server sends back the right data, but the client-side JavaScript hides it. By modifying the response before the browser's JS processes it, you can see what's really there.

**Classic example — a paywall:**
```json
// Original API response:
{
  "title": "Premium Article",
  "content": "This is the full article text that goes on for paragraphs...",
  "is_premium": true,
  "preview_only": true
}

// The frontend JS checks is_premium and preview_only
// If true, it blurs the content and shows a paywall overlay
// But the FULL CONTENT is already in the response!

// Modified response (change in Burp before browser receives it):
{
  "title": "Premium Article",
  "content": "This is the full article text that goes on for paragraphs...",
  "is_premium": false,
  "preview_only": false
}
// Now the frontend shows everything!
```

### How to Modify Responses in Burp

```
Proxy → Options → Match and Replace Rules
  Type: Response body
  Match: "is_premium":true
  Replace: "is_premium":false
  ☑ Enabled

Or manually:
  Proxy → Intercept → turn on response interception:
  Proxy → Options → Intercept Server Responses → check the box
```

### Practice Exercise (Day 15)

1. Create a simple test HTML file that simulates a paywall:
   ```html
   <!-- Save as test.html, open in browser through Burp proxy -->
   <div id="content">Secret premium content here!</div>
   <div id="paywall" style="display:none">SUBSCRIBE TO READ</div>
   <script>
     fetch('/api/check').then(r => r.json()).then(data => {
       if (data.premium) {
         document.getElementById('paywall').style.display = 'block';
         document.getElementById('content').style.filter = 'blur(5px)';
       }
     });
   </script>
   ```
2. The concept: even when the paywall overlay shows, the content is in the DOM
3. In DevTools Console: `document.getElementById('content').style.filter = 'none'`
4. That's it — you just "bypassed" a client-side paywall

---

## Day 16: Traffic Diffing — Spot the Difference

### The Technique

Comparing two nearly identical requests/responses to find what actually matters.

```
Workflow:
  1. Make a request as a free user → save the response
  2. Make the SAME request as a premium user → save the response
  3. Diff them — what changed?

  The differences reveal:
  - Which fields control access
  - Which headers are checked
  - Which cookies matter
```

**Tools for diffing:**

```bash
# CLI diff
diff <(curl -s 'url' -H 'Cookie: free_session') \
     <(curl -s 'url' -H 'Cookie: premium_session')

# Or use Burp Comparer:
# Right-click request → Send to Comparer (as request/response)
# Do the same for second request
# Click "Words" or "Bytes" to see diff
```

### Practice Exercise (Day 16)

1. Use `https://httpbin.org/anything` (echoes everything back)
2. Make two requests with different cookies, headers, parameters
3. Diff the responses
4. Understand exactly what the server saw differently between the two

---

## Day 17: Automated Request Fuzzing

### The "ELI5" Version

Fuzzing is like trying every key on a keyring to see which one opens the lock. You automate sending hundreds of slightly different requests to discover hidden features, parameters, or endpoints.

### Burp Intruder Basics

```
1. Capture a request
2. Send to Intruder
3. Mark the positions to fuzz with § markers:
   GET /api/§endpoint§ HTTP/1.1

4. Set your payload list:
   users
   admin
   posts
   articles
   config
   debug
   health
   graphql
   swagger
   docs

5. Start attack → Burp tries each payload
6. Sort results by Status Code or Response Length
   Different lengths = interesting responses!
```

### Wordlists for API Discovery

```bash
# Common API paths to try
/api/v1/         /api/v2/         /api/internal/
/graphql         /graphiql        /playground
/swagger         /swagger.json    /openapi.json
/docs            /redoc           /api-docs
/debug           /health          /status
/admin           /config          /.env
/sitemap.xml     /robots.txt      /.well-known/
```

### Practice Exercise (Day 17)

1. Use Burp Intruder (or write a bash loop) to enumerate endpoints:
   ```bash
   for path in users posts comments albums photos todos; do
     status=$(curl -s -o /dev/null -w "%{http_code}" \
       "https://jsonplaceholder.typicode.com/$path")
     echo "$path → $status"
   done
   ```
2. Find all valid endpoints on jsonplaceholder
3. For each valid endpoint, discover what parameters it accepts
4. Document your findings — you just mapped an API through RE

---

## Module 4 Summary

| Technique | What You Learned |
|-----------|-----------------|
| Request interception | Pause, read, modify any request in flight |
| Repeater workflow | Modify and resend requests for experimentation |
| Response modification | Change server responses before the browser sees them |
| Traffic diffing | Compare free vs premium to find the difference |
| Endpoint fuzzing | Automated discovery of hidden API paths |

**Next:** [Module 5: API Reverse Engineering →](./05-api-reverse-engineering.md)
