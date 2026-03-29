# Module 10: Capstone Projects

### Days 51–60 | Real-world RE projects to build your portfolio

---

## Overview

Each project takes roughly 2–3 days of 1-hour sessions. Pick the ones that excite you most. These are all educational exercises using public APIs and your own accounts.

---

## Project 1: API Mapper (Days 51–53)

### Goal
Build a Python tool that takes a website URL and automatically discovers its API endpoints.

### Specification

```python
# What you'll build:
# $ python api_mapper.py https://target.com
#
# Output:
# [DISCOVERED] GET  /api/v1/users          (200, JSON, public)
# [DISCOVERED] GET  /api/v1/posts          (200, JSON, public)
# [DISCOVERED] POST /api/v1/posts          (401, requires auth)
# [DISCOVERED] GET  /api/v1/admin          (403, forbidden)
# [DISCOVERED] GET  /graphql               (200, GraphQL endpoint)
# [FOUND]      /swagger.json               (API documentation!)
```

### Implementation Steps

**Day 51: JavaScript scraping + common path checking**
1. Fetch the homepage HTML
2. Extract all `<script src="...">` URLs
3. Download each JS file
4. Extract URL patterns with regex: `/(api|v\d+|graphql)/[a-zA-Z0-9/_-]+`
5. Also check a wordlist of common API paths

**Day 52: Endpoint validation + classification**
1. For each discovered path, make a HEAD or GET request
2. Record status code, content type, response size
3. Classify: public (200), auth-required (401), forbidden (403), not-found (404)
4. For GraphQL endpoints, try introspection

**Day 53: Report generation**
1. Generate a clean markdown report of all findings
2. Include response samples for interesting endpoints
3. Flag potential security concerns (exposed swagger, 403 vs 404 enumeration)

---

## Project 2: Traffic Analyzer (Days 51–53)

### Goal
Build a tool that reads HAR files (exported from DevTools) and produces an API analysis report.

### Specification

```python
# $ python har_analyzer.py capture.har
#
# === API Analysis Report ===
# 
# Unique Endpoints: 23
# Auth Patterns: Bearer token in Authorization header
# Session Cookies: sid, _csrf
# 
# Endpoint Map:
#   GET  /api/feed         → 200 (15 calls, avg 234ms)
#   POST /api/graphql      → 200 (8 calls, avg 456ms)
#   GET  /api/user/me      → 200 (3 calls, avg 89ms)
#
# Potential Issues:
#   - API key found in query string: /api/data?key=sk-live-xxx
#   - No CSRF token on POST /api/comment
#   - Version header leaks: X-Powered-By: Express 4.18.2
```

### Implementation Steps

1. Parse the HAR file (it's JSON)
2. Group requests by endpoint (ignore unique IDs in URLs)
3. Analyze headers for auth patterns, leaked info
4. Calculate timing statistics
5. Generate the report

---

## Project 3: Your Own "Freedium" (Days 54–56)

### Goal
Build a simple proxy service that fetches content from a public API and displays it in a clean format. Use a public, free API — not a paywalled one.

### Specification

```
User enters: https://your-tool.com/https://dev.to/username/article-slug

Your tool:
1. Extracts the DEV.to article URL
2. Calls the DEV.to public API to get article data
3. Renders it in your own clean, minimal template
4. Serves it to the user
```

### Implementation Steps

**Day 54: API reverse engineering**
1. Use DEV.to (fully public API, no ethical concerns)
2. Open DevTools, browse articles, find the API endpoints
3. Document: how to get article by slug, author info, comments

**Day 55: Build the backend**
```python
from flask import Flask, render_template_string
import requests

app = Flask(__name__)

@app.route('/<path:article_url>')
def proxy(article_url):
    # Parse the DEV.to URL to extract the article slug
    # Call DEV.to API
    # Parse response
    # Render in clean template
    pass
```

**Day 56: Build the frontend + deploy**
1. Create a clean reading template (minimal CSS)
2. Handle errors gracefully
3. Deploy to a free tier (Railway, Fly.io, etc.)

---

## Project 4: JWT Inspector Browser Extension (Days 54–56)

### Goal
Build a Chrome extension that automatically detects and decodes JWTs in HTTP traffic.

### Specification

```
When browsing any site:
- Extension watches for JWTs in cookies, localStorage, and Authorization headers
- Decodes the header and payload
- Shows a popup with the decoded contents
- Highlights interesting fields (role, expiry, permissions)
- Warns if token is expired
```

### Implementation Steps

**Day 54: Build the content script**
1. Scan `document.cookie` for JWT-shaped strings (three base64 parts separated by dots)
2. Scan `localStorage` for JWTs
3. Decode and display

**Day 55: Build the popup UI**
1. Create extension popup with decoded JWT display
2. Color-code fields (red for expired, yellow for admin roles)
3. Show time until expiry

**Day 56: Add network monitoring**
1. Use chrome.webRequest API to watch Authorization headers
2. Log all JWTs seen across requests
3. Build a timeline of token refreshes

---

## Project 5: Mobile API Documenter (Days 57–59)

### Goal
Intercept traffic from a mobile app, automatically generate API documentation.

### Specification

```bash
# Run mitmproxy with your custom addon:
mitmdump -s api_documenter.py -p 8080

# Use the mobile app normally for 10 minutes

# Output: api_documentation.md with:
# - Every endpoint discovered
# - Request/response schemas (auto-inferred from JSON)
# - Auth requirements
# - Example requests as curl commands
```

### Implementation Steps

**Day 57: mitmproxy addon**
```python
from mitmproxy import http
import json

endpoints = {}

class APIDocumenter:
    def response(self, flow: http.HTTPFlow):
        if flow.response and flow.response.headers.get("content-type", "").startswith("application/json"):
            key = f"{flow.request.method} {flow.request.path}"
            endpoints[key] = {
                "method": flow.request.method,
                "url": flow.request.url,
                "status": flow.response.status_code,
                "request_headers": dict(flow.request.headers),
                "response_sample": flow.response.text[:500],
            }

addons = [APIDocumenter()]
```

**Day 58: Schema inference**
1. Parse JSON responses
2. Infer field types and structure
3. Detect patterns (pagination, IDs, timestamps)

**Day 59: Documentation generation**
1. Generate clean markdown docs
2. Include curl examples
3. Group endpoints by resource type

---

## Project 6: RE Challenge Lab (Day 60)

### Goal
Test yourself against purpose-built RE challenges.

### Resources

```
Web RE Challenges:
  https://portswigger.net/web-security     → Burp Suite labs (free)
  https://overthewire.org/wargames/        → Progressive difficulty
  https://ctftime.org/                     → CTF competitions
  https://hackthebox.com/                  → Machines to hack (legally)
  https://tryhackme.com/                   → Guided RE rooms

API-Specific:
  https://crackmes.one/                    → Binary RE challenges
  https://github.com/OWASP/crAPI           → Completely Ridiculous API
  https://github.com/payatu/diva-android   → Damn Insecure Vulnerable App

Practice Targets (public APIs, ethical):
  https://jsonplaceholder.typicode.com     → Fake REST API
  https://reqres.in                         → Test API with auth
  https://httpbin.org                       → Request/response testing
  https://swapi.dev                         → Star Wars API
```

### Day 60 Challenge

1. Go to OWASP crAPI (completely ridiculous API)
2. Deploy it locally with Docker
3. Use everything you've learned to find and exploit vulnerabilities
4. Document your findings as a professional penetration test report

---

## What's Next After 60 Days

```
Path A: Bug Bounty Hunting
  → Apply RE skills to find vulnerabilities in production apps
  → Platforms: HackerOne, Bugcrowd, Intigriti
  → Your pentesting background + RE skills = strong combo

Path B: Security Research
  → Deep dive into specific technologies (WebAssembly RE, gRPC RE)
  → Publish findings, give talks, build a reputation
  → Your FAIP patent work shows you can think at this level

Path C: Tool Building
  → Build RE automation tools (like Freedium, but for legit purposes)
  → API documentation generators, security scanners
  → Great SaaS potential for Visainnovations

Path D: Binary RE (going deeper)
  → Learn Ghidra, IDA Pro for compiled binary analysis
  → ARM reverse engineering for IoT devices
  → Malware analysis
```

---

## Final Summary: The RE Mindset

```
1. Everything client-side is yours to read and modify
2. APIs are the real interface — UIs are just wrappers
3. Traffic doesn't lie — capture and analyze it
4. Code shipped to users contains secrets
5. Automation beats manual work at scale
6. Document everything — your future self will thank you
7. Stay ethical — the skills are powerful, use them responsibly
```

Congratulations on completing the guide. You now have the foundation to reverse engineer virtually any web or mobile application. The rest is practice.

**← [Back to Roadmap](./00-ROADMAP.md)**
