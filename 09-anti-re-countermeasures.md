# Module 9: Anti-RE Countermeasures

### Days 46–50 | Fingerprinting, CAPTCHAs, rate limits, evasion

---

## Day 46: How Sites Detect and Block RE

### The Arms Race

Sites don't just sit there waiting to be reverse engineered. They actively fight back:

```
Layer 1: Rate Limiting
  "Too many requests from this IP" → 429 status code
  
Layer 2: Browser Fingerprinting
  "This doesn't look like a real browser" → Block/CAPTCHA
  
Layer 3: Bot Detection (Cloudflare, Akamai, etc.)
  "This traffic pattern is automated" → Challenge page
  
Layer 4: Certificate Pinning (mobile)
  "This TLS certificate isn't ours" → Refuse connection
  
Layer 5: Code Obfuscation
  "Make the JS unreadable" → Harder to understand logic
  
Layer 6: Request Signing
  "Requests must include a computed signature" → Can't replay without knowing algorithm
  
Layer 7: Device/Session Attestation
  "Prove you're a real device" → Hardware-backed verification
```

### How Rate Limiting Works

```
Common patterns:
  X-RateLimit-Limit: 100        → 100 requests per window
  X-RateLimit-Remaining: 0      → You've used all 100
  X-RateLimit-Reset: 1640000000 → Resets at this timestamp
  
Implementation types:
  Per-IP:        Track by source IP address
  Per-User:      Track by auth token / session
  Per-Endpoint:  Different limits for different APIs
  Sliding Window: Rolling 60-second window
  Token Bucket:   Refill at steady rate
```

### Practice Exercise (Day 46)

1. Write a script that hits an API endpoint in a loop
2. Watch for 429 responses
3. Read the rate limit headers
4. Calculate the exact rate limit (requests per minute/hour)
5. Implement proper backoff: `time.sleep(retry_after)`

---

## Day 47: Browser Fingerprinting

### What Sites Check to Detect Bots

```javascript
// Navigator properties
navigator.userAgent          // Browser identification string
navigator.platform           // "MacIntel", "Win32", "Linux x86_64"
navigator.language           // "en-US"
navigator.hardwareConcurrency // CPU cores (bots often have 1-2)
navigator.webdriver          // TRUE if controlled by automation (Selenium!)

// Screen properties
screen.width, screen.height  // Bots often have unusual sizes
window.innerWidth/Height     // Viewport size
window.devicePixelRatio      // Retina detection

// Canvas fingerprint
// Render text to a hidden canvas → hash the pixels
// Every browser/GPU combination produces a slightly different hash

// WebGL fingerprint
// Query GPU renderer info → unique per hardware

// Audio fingerprint
// Process audio through AudioContext → unique per system

// Font enumeration
// Check which fonts are installed → unique per system

// Timing
// Human clicks have natural delays (100-500ms)
// Bot clicks are instantly sequential (1-5ms)
```

### The webdriver Detection Problem

```javascript
// Sites check this:
if (navigator.webdriver === true) {
    // This is Selenium/Puppeteer → block!
}

// Selenium/Puppeteer sets this automatically
// To bypass:
Object.defineProperty(navigator, 'webdriver', { get: () => false });
```

### Practice Exercise (Day 47)

1. Visit `https://bot.sannysoft.com/` — see your fingerprint
2. Visit `https://browserleaks.com/` — detailed fingerprint analysis
3. Compare your normal browser vs incognito vs Puppeteer/Selenium
4. Note which properties differ — these are what bot detectors look at

---

## Day 48: Dealing with Cloudflare and WAFs

### How Cloudflare Challenge Works

```
1. First request to protected site
2. Cloudflare returns a JavaScript challenge page
3. Browser executes JS (proves it's a real browser)
4. Cloudflare sets a cf_clearance cookie
5. Subsequent requests include this cookie
6. Cloudflare lets them through
```

### Approaches for Cloudflare-Protected Sites

```
Approach 1: Use a real browser (Playwright/Puppeteer)
  → Passes challenges naturally but slow and resource-heavy

Approach 2: Solve the challenge once, extract cookies
  → Use the cf_clearance cookie in subsequent curl/Python requests
  → Cookie expires, need to re-solve periodically

Approach 3: cloudscraper library (Python)
  → Emulates enough browser behavior to pass basic challenges
  pip install cloudscraper

Approach 4: Use the mobile API instead
  → Mobile apps often hit different endpoints without WAF
  
Approach 5: Find the origin IP (bypass CDN entirely)
  → Use tools like Censys, Shodan, or DNS history
  → Connect directly to the server behind Cloudflare
```

```python
# cloudscraper example
import cloudscraper

scraper = cloudscraper.create_scraper()
response = scraper.get("https://protected-site.com/api/data")
print(response.json())
```

### Practice Exercise (Day 48)

1. Visit a Cloudflare-protected site in DevTools
2. Watch the challenge flow in the Network tab
3. Identify the cf_clearance cookie
4. Try using that cookie in curl — does it work?
5. Try cloudscraper on a protected site

---

## Day 49: Request Signing and Anti-Tampering

### How Request Signing Works

Some APIs require a computed signature in each request to prove it hasn't been tampered with.

```
Client knows a SECRET_KEY (embedded in app/JS)

For each request:
  1. Take the request params: method=GET, path=/api/data, timestamp=1700000
  2. Concatenate: "GET|/api/data|1700000"
  3. Compute: HMAC-SHA256("GET|/api/data|1700000", SECRET_KEY)
  4. Add header: X-Signature: a1b2c3d4e5...
  
Server does the same computation and compares signatures.
If they don't match → request rejected.
```

### How to Reverse Engineer Request Signing

```
Step 1: Find the signing code in JavaScript
  Search for: HMAC, SHA256, signature, sign, hash, digest

Step 2: Understand the input format
  What gets signed? What order? What separator?

Step 3: Find the key
  Sometimes hardcoded in JS, sometimes derived from session

Step 4: Replicate in your own code
  Implement the same algorithm in Python/Node
```

```python
# Replicating a discovered signing scheme:
import hmac
import hashlib
import time

SECRET = "discovered_secret_key"

def sign_request(method, path, body=""):
    timestamp = str(int(time.time()))
    message = f"{method}|{path}|{timestamp}|{body}"
    signature = hmac.new(
        SECRET.encode(),
        message.encode(),
        hashlib.sha256
    ).hexdigest()
    return {"X-Signature": signature, "X-Timestamp": timestamp}
```

### Practice Exercise (Day 49)

1. Search for "hmac" or "signature" in any site's JavaScript
2. If you find signing logic, trace through it step by step
3. Identify: what inputs, what algorithm, what key
4. Try to replicate it in Python

---

## Day 50: Ethical and Legal Boundaries

### What's Legal (varies by jurisdiction, not legal advice)

```
Generally OK:
  ✓ Inspecting your own traffic (it's YOUR browser)
  ✓ Reading publicly accessible JavaScript (it's sent to you)
  ✓ Calling APIs that respond to unauthenticated requests
  ✓ Security research under responsible disclosure
  ✓ Building interoperable tools (often protected)
  ✓ Academic research and education

Gray area:
  ⚠ Bypassing technical access controls (CFAA concerns)
  ⚠ Scraping at scale (ToS violation, not always illegal)
  ⚠ Using discovered vulnerabilities (responsible disclosure is key)

Generally not OK:
  ✗ Accessing other people's data without authorization
  ✗ Circumventing DRM (DMCA concerns)
  ✗ Selling access to bypassed paid content
  ✗ Causing denial of service through aggressive testing
```

### The Professional Pentester's Mindset (You Already Know This)

- Always get written authorization before testing
- Scope your work clearly
- Report vulnerabilities through proper channels
- Don't access, store, or share others' personal data
- Document everything

### Practice Exercise (Day 50)

Write a personal "Rules of Engagement" document for your RE practice:
- What sites will you practice on? (Own projects, CTFs, authorized targets)
- What will you do if you find a vulnerability?
- What data will you never access or store?

---

## Module 9 Summary

| Countermeasure | How It Works | How RE Handles It |
|---------------|-------------|------------------|
| Rate limiting | Request counting per IP/user | Respect limits, add delays |
| Fingerprinting | Detecting non-browser clients | Use real browsers, match fingerprint |
| WAF/Cloudflare | JS challenges, bot detection | cloudscraper, real browser, mobile API |
| Certificate pinning | Hardcoded cert verification | Frida, modified APK |
| Request signing | HMAC signatures on requests | Reverse the JS signing code |
| Obfuscation | Unreadable code | Deobfuscation tools, patience |

**Next:** [Module 10: Capstone Projects →](./10-capstone-projects.md)
