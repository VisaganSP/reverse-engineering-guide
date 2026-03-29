# Module 7: JavaScript Reversing

### Days 32–38 | Deobfuscation, source maps, webpack bundles

---

## Day 32: Reading Minified JavaScript

### The "ELI5" Version

When websites ship JavaScript, they "minify" it — remove all spaces, rename variables to single letters, and cram everything into one line. It's like taking a novel and removing all paragraph breaks and replacing character names with letters. The story is the same, but it's much harder to read.

Your job: turn it back into something readable.

### Before and After Minification

```javascript
// Original (readable):
function getUserProfile(userId) {
    const response = await fetch(`/api/users/${userId}`);
    const userData = await response.json();
    if (userData.isPremium) {
        showPremiumContent(userData.articles);
    }
    return userData;
}

// Minified (what you see in Sources tab):
function a(b){const c=await fetch(`/api/users/${b}`);const d=await c.json();if(d.isPremium){e(d.articles)}return d}
```

### Tool 1: Chrome's Built-in Pretty Print

In Sources tab, click the `{}` button at the bottom of any minified file. Instant formatting.

### Tool 2: Online Beautifiers

```
https://beautifier.io/        → JS, CSS, HTML beautifier
https://prettier.io/playground → More opinionated formatting
```

### Tool 3: Source Maps (The Holy Grail)

Source maps are files that map minified code back to the original source. Developers use them for debugging. Sometimes they accidentally deploy them to production.

```bash
# Check if source maps exist:
# 1. Look at the end of any .js file for:
//# sourceMappingURL=app.js.map

# 2. Or check for the header:
curl -sI https://target.com/js/app.js | grep -i sourcemap

# 3. Try appending .map to any JS file URL:
curl -s https://target.com/js/app.js.map | head -100
```

If source maps exist, Chrome DevTools automatically uses them — you see the original, beautiful, commented source code in the Sources tab with original file names and directory structure.

### Practice Exercise (Day 32)

1. Visit any modern website → Sources tab
2. Find the main JavaScript bundle (usually a large file under js/ or _next/ or static/)
3. Click `{}` to pretty-print it
4. Check for source maps (look for `sourceMappingURL` or try `.map` URLs)
5. If source maps exist, explore the original source tree in the Sources tab's left panel

---

## Day 33: Understanding Webpack Bundles

### What Webpack Does

Modern web apps are built from hundreds of files, then Webpack (or Vite, Rollup, etc.) bundles them into a few big files. The bundle has a specific structure:

```javascript
// Webpack bundle structure (simplified):
(function(modules) {
    // Module loader
    function __webpack_require__(moduleId) {
        var module = { exports: {} };
        modules[moduleId].call(module.exports, module, module.exports, __webpack_require__);
        return module.exports;
    }
    // Entry point
    __webpack_require__(0);
})([
    /* module 0 */ function(module, exports, require) { /* app entry point */ },
    /* module 1 */ function(module, exports, require) { /* api client code */ },
    /* module 2 */ function(module, exports, require) { /* auth logic */ },
    // ... hundreds more modules
]);
```

### Finding Interesting Modules

Search the pretty-printed bundle for:
```
Strings to search:         What you'll find:
─────────────────────────────────────────────────
"/api/"                    API endpoint paths
"Authorization"            Auth token handling
"Bearer "                  Token format
"premium"                  Paywall logic
"subscribe"                Payment/subscription logic
"graphql"                  GraphQL queries
"mutation"                 Write operations
"secret"                   Hardcoded secrets (bad practice but common)
"API_KEY"                  API keys
"password"                 Auth logic
"isAdmin"                  Role checking
"feature"                  Feature flags
"experiment"               A/B test logic
```

### Practice Exercise (Day 33)

1. Visit a site, find its main JS bundle in Sources tab
2. Pretty-print and search for the strings above
3. Find at least 3 API endpoints embedded in the code
4. Find the auth/token handling logic
5. Find any feature flag or A/B testing code

---

## Day 34: JavaScript Deobfuscation

### Common Obfuscation Techniques

```javascript
// String array obfuscation:
// Original: fetch("/api/users")
// Obfuscated:
var _0x1a2b = ['\x2f\x61\x70\x69\x2f\x75\x73\x65\x72\x73'];
fetch(_0x1a2b[0]);
// The hex escapes are just "/api/users" encoded character by character

// Control flow flattening:
// Original: if (a) { doX(); } else { doY(); }
// Obfuscated:
var _state = 0;
while (true) {
    switch (_state) {
        case 0: _state = a ? 1 : 2; break;
        case 1: doX(); _state = 3; break;
        case 2: doY(); _state = 3; break;
        case 3: return;
    }
}

// Dead code injection — meaningless code mixed in:
if (false) { console.log("never runs"); }
var _dummy = Math.random() > 2 ? "fake" : null;
```

### Deobfuscation Tools

```
Automatic:
  https://deobfuscate.io/          → General purpose JS deobfuscator
  https://obf-io.deobfuscate.io/   → For obfuscator.io output
  https://www.seosniffer.com/javascript-deobfuscator

Manual technique — Console evaluation:
  // If you see: var a = '\x2f\x61\x70\x69'
  // Just paste in Console: '\x2f\x61\x70\x69'
  // Output: "/api"

AST-based (advanced):
  https://astexplorer.net/    → Parse JS into Abstract Syntax Tree
  babel + custom plugin       → Programmatic transformation
```

### Practice Exercise (Day 34)

1. Take this obfuscated snippet and deobfuscate it manually:
   ```javascript
   var _0x4f2a=["\x68\x74\x74\x70\x73\x3A\x2F\x2F","\x61\x70\x69\x2E","\x65\x78\x61\x6D\x70\x6C\x65","\x2E\x63\x6F\x6D\x2F\x76\x31"];
   var url=_0x4f2a[0]+_0x4f2a[1]+_0x4f2a[2]+_0x4f2a[3];
   ```
   (Hint: paste each hex string in the Console)
2. Try https://deobfuscate.io/ on some obfuscated JS you find in the wild

---

## Day 35–36: Debugging Live JavaScript

### Setting Breakpoints

In the Sources tab, click on any line number to set a breakpoint. When execution hits that line, everything pauses and you can inspect all variables.

**Types of breakpoints:**
```
Line breakpoint:     Click on line number
Conditional:         Right-click line → "Add conditional breakpoint"
                     Break only when: userId === "admin"
XHR/Fetch:           Sources → XHR/fetch Breakpoints → add URL pattern
                     Breaks whenever a matching network request is made
DOM:                 Elements tab → right-click element → Break on...
                     Breaks when the element is modified
Event listener:      Sources → Event Listener Breakpoints
                     Break on click, submit, load, etc.
```

### The Debugger Workflow for RE

```
1. Set an XHR breakpoint for the API URL you're interested in
2. Trigger the action (click a button, load a page)
3. Execution pauses at the fetch/XHR call
4. Look at the Call Stack (right panel) — trace back through the code
5. Step through with:
   F10 = Step Over (next line)
   F11 = Step Into (go inside a function)
   Shift+F11 = Step Out (exit current function)
6. Hover over variables to see their values
7. Use the Console while paused to inspect anything in scope
```

### Overriding Functions at Runtime

```javascript
// In Console — override any function:

// Save original
const originalFetch = window.fetch;

// Replace with logging version
window.fetch = function(...args) {
    console.log('FETCH:', args[0], args[1]);
    return originalFetch.apply(this, args).then(response => {
        const clone = response.clone();
        clone.json().then(data => console.log('RESPONSE:', data));
        return response;
    });
};

// Now every fetch() call gets logged with full details
```

### Practice Exercise (Day 35–36)

1. On any website, set an XHR breakpoint for "api" or "graphql"
2. Trigger API calls by interacting with the site
3. When it breaks, trace through the call stack
4. Find where authentication headers are added to the request
5. Find where the response is processed (this is where paywall decisions happen)
6. Use the Console override technique to log all fetch calls

---

## Day 37–38: Extracting Hardcoded Secrets

### What to Look For

Developers sometimes embed sensitive data directly in JavaScript:

```javascript
// API keys (search for common patterns):
const API_KEY = "sk-live-abc123def456";
headers: { "X-API-Key": "abc123" }

// Internal endpoints:
const INTERNAL_API = "https://internal-api.company.com";
const ADMIN_URL = "/admin/super-secret-panel";

// Feature flags and configuration:
window.__CONFIG__ = {
    features: { newPaywall: false, betaEditor: true },
    apiBase: "https://api.internal.com/v3",
    debugMode: false
};

// GraphQL queries with full field lists:
const GET_USER = gql`
    query GetUser($id: ID!) {
        user(id: $id) {
            name email role subscription { tier expiresAt }
            privateData { ssn address }  // oops, exposed field names
        }
    }
`;
```

### Systematic Secret Hunting

```bash
# Download all JS files from a site:
curl -s https://target.com | grep -oP 'src="[^"]*\.js"' | \
  sed 's/src="//;s/"//' | while read js; do
    curl -s "https://target.com$js" >> all_scripts.js
done

# Search for secrets:
grep -iE '(api.?key|secret|token|password|auth|bearer|private)' all_scripts.js
grep -oE 'https?://[a-zA-Z0-9./-]+' all_scripts.js | sort -u  # All URLs
grep -oE '"[A-Za-z0-9_-]{20,}"' all_scripts.js  # Long string constants
```

### Practice Exercise (Day 37–38)

1. Pick 3 popular websites
2. Download their JS bundles
3. Search for API URLs, keys, configuration objects
4. Document what you find (never exploit — just document for learning)
5. Note which sites have source maps exposed vs fully obfuscated bundles

---

## Module 7 Summary

| Technique | Application |
|-----------|------------|
| Pretty-printing | First step to reading any minified code |
| Source maps | Recover original source code if exposed |
| Bundle analysis | Find modules, endpoints, secrets in webpack bundles |
| Deobfuscation | Reverse string encoding, control flow flattening |
| Live debugging | Breakpoints and stepping through running code |
| Runtime overrides | Replace functions to log/modify behavior |
| Secret hunting | Find API keys, endpoints, configs in JS |

**Next:** [Module 8: Mobile App RE →](./08-mobile-app-re.md)
