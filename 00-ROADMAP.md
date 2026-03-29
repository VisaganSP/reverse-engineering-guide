# Reverse Engineering: From UI to Bits

### A Complete Self-Study Guide for 1-Hour Daily Sessions

---

## What You'll Learn

By the end of this guide, you'll be able to look at **any website or app**, understand how it talks to its servers, what data it sends, how authentication works under the hood, and how to reconstruct its private APIs — the same skills used to build tools like Freedium.

---

## Table of Contents

| Phase | Module | Focus | Days | File |
|-------|--------|-------|------|------|
| **1** | [The Mental Model](./01-mental-model.md) | How the web actually works under the hood | Day 1–3 | `01-mental-model.md` |
| **2** | [Your Toolkit](./02-toolkit.md) | Setting up DevTools, Burp Suite, mitmproxy | Day 4–6 | `02-toolkit.md` |
| **3** | [HTTP Deep Dive](./03-http-deep-dive.md) | Requests, responses, headers, cookies, sessions | Day 7–12 | `03-http-deep-dive.md` |
| **4** | [Intercepting Traffic](./04-intercepting-traffic.md) | Proxying, capturing, replaying requests | Day 13–17 | `04-intercepting-traffic.md` |
| **5** | [API Reverse Engineering](./05-api-reverse-engineering.md) | Finding hidden endpoints, reconstructing APIs | Day 18–25 | `05-api-reverse-engineering.md` |
| **6** | [Authentication & Sessions](./06-auth-and-sessions.md) | Tokens, OAuth, JWTs, cookie mechanics | Day 26–31 | `06-auth-and-sessions.md` |
| **7** | [JavaScript Reversing](./07-javascript-reversing.md) | Deobfuscation, source maps, webpack bundles | Day 32–38 | `07-javascript-reversing.md` |
| **8** | [Mobile App RE](./08-mobile-app-re.md) | APK teardown, certificate pinning bypass | Day 39–45 | `08-mobile-app-re.md` |
| **9** | [Anti-RE Countermeasures](./09-anti-re-countermeasures.md) | Fingerprinting, CAPTCHAs, rate limits, evasion | Day 46–50 | `09-anti-re-countermeasures.md` |
| **10** | [Capstone Projects](./10-capstone-projects.md) | Real-world RE projects to build your portfolio | Day 51–60 | `10-capstone-projects.md` |

---

## How to Use This Guide

**Time commitment:** 1 hour per day, 5–6 days per week.

**Each day's session follows this pattern:**
- **10 min** — Read the concept/theory
- **20 min** — Follow the hands-on walkthrough
- **25 min** — Do the practice exercise
- **5 min** — Write 3 bullet points of what you learned (in a journal/notes file)

**Prerequisites:**
- A laptop with Chrome/Firefox
- Basic understanding of HTML, CSS, JavaScript
- Comfort with the terminal/command line
- Curiosity and patience

**Important:** This guide teaches skills for understanding how software works — for security research, building interoperable tools, and education. Always respect terms of service and legal boundaries. Your pentesting background already gives you the ethical framework here.

---

## The Big Picture

Here's what reverse engineering really is, in one sentence:

> **Reverse engineering is reading the conversation between two pieces of software that wasn't meant for you to see.**

Every website, every app, every service — they're all just two computers talking to each other using structured messages. The "magic" of RE is learning to eavesdrop on that conversation, understand its grammar, and eventually speak the same language yourself.

```
┌─────────────────────────────────────────────────────────┐
│                    THE RE STACK                          │
│                                                         │
│   UI Layer        → What you see (buttons, pages)       │
│   Network Layer   → What gets sent (HTTP requests)      │
│   Data Layer      → What's inside (JSON, protobuf)      │
│   Auth Layer      → Who you are (tokens, cookies)       │
│   Logic Layer     → How it decides (JS, server code)    │
│   Binary Layer    → The raw bits (compiled code)        │
│                                                         │
│   This guide goes top → bottom, one layer at a time.    │
└─────────────────────────────────────────────────────────┘
```

---

## Quick Reference: Tool Cheatsheet

| Tool | What It Does | When You Need It |
|------|-------------|-----------------|
| Chrome DevTools | Inspect network, DOM, JS | Always — your daily driver |
| Burp Suite Community | Intercept/modify HTTP traffic | API analysis, auth testing |
| mitmproxy | CLI proxy for HTTP/HTTPS | Scripting, automation |
| Postman / Insomnia | Replay and test API calls | Reconstructing APIs |
| Frida | Runtime instrumentation | Mobile app RE, hooking |
| jadx | Decompile Android APKs | Mobile RE |
| jq | Parse JSON on command line | Analyzing API responses |
| curl | Make HTTP requests from CLI | Quick testing, scripting |
| Wireshark | Packet-level network capture | Deep network analysis |
| JS Beautifier | De-minify JavaScript | Reading obfuscated code |

---

## Start Here

Open [01-mental-model.md](./01-mental-model.md) and begin Day 1.
