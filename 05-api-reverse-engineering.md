# Module 5: API Reverse Engineering

### Days 18–25 | Finding hidden endpoints, reconstructing APIs

---

## Day 18: The Systematic Approach to API RE

### The Method

API RE isn't random poking. It's a systematic process:

```
Step 1: OBSERVE     → Record all traffic while using the app normally
Step 2: CATALOG     → List every endpoint, method, parameter
Step 3: CLASSIFY    → Group endpoints by function (auth, data, admin)
Step 4: EXPERIMENT  → Test each endpoint with modified inputs
Step 5: DOCUMENT    → Build your own API documentation
Step 6: REPRODUCE   → Write scripts that call the API independently
```

### Day 18 Exercise: Full Traffic Capture

1. Open DevTools → Network tab → Preserve log → Fetch/XHR filter
2. Use a website normally for 10 minutes (browse, click, search, etc.)
3. In Network tab, right-click → "Save all as HAR with content"
4. Open the HAR file (it's JSON) and examine it:
   ```bash
   cat traffic.har | jq '.log.entries[] | {url: .request.url, method: .request.method, status: .response.status}' | head -50
   ```
5. You now have a complete map of every API call the app makes

---

## Day 19: Endpoint Discovery Techniques

### Technique 1: Traffic Analysis (passive)
Just use the app and record. This catches 80% of endpoints.

### Technique 2: JavaScript Source Mining
The frontend code contains endpoint URLs as strings:

```javascript
// In the Sources tab, search (Ctrl+Shift+F) for:
"/api/"
"endpoint"
"fetch("
"axios."
"baseURL"
".post("
".get("
"graphql"
```

### Technique 3: Swagger/OpenAPI Discovery
Many APIs accidentally leave documentation exposed:
```bash
# Try these URLs on any API
curl https://target.com/swagger.json
curl https://target.com/openapi.json
curl https://target.com/api-docs
curl https://target.com/v1/swagger.json
curl https://target.com/docs
curl https://target.com/.well-known/openapi.json
```

### Technique 4: robots.txt and sitemap.xml
```bash
curl https://target.com/robots.txt    # Often lists hidden paths
curl https://target.com/sitemap.xml   # Site structure map
```

### Technique 5: Version Enumeration
```bash
# If /api/v2/users exists, try:
curl https://target.com/api/v1/users    # Older version, might be less restricted
curl https://target.com/api/v3/users    # Newer version, might have new features
curl https://target.com/api/beta/users  # Beta endpoints
```

### Practice Exercise (Day 19)

Pick a public API (GitHub, Spotify, Reddit) and try to discover endpoints:
1. Use the site normally with Network tab recording
2. Search the JavaScript sources for API URLs
3. Check for swagger.json / openapi.json
4. Check robots.txt
5. Document every endpoint you find in a spreadsheet/markdown table

---

## Day 20: GraphQL Reverse Engineering

### Why GraphQL is RE Gold

GraphQL APIs are often easier to reverse engineer than REST because:
1. There's usually ONE endpoint (`/graphql`)
2. Introspection can reveal the ENTIRE schema
3. The query language is self-documenting

### Full Introspection Query

```bash
curl -X POST https://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "{ __schema { queryType { fields { name description args { name type { name kind ofType { name } } } } } mutationType { fields { name description args { name type { name kind ofType { name } } } } } } }"
  }' | jq .
```

This returns every query and mutation the API supports, with argument types.

### When Introspection is Disabled

Many production APIs disable introspection. Alternatives:
```
1. Field suggestion attacks:
   Send a query with a typo: { uzer { name } }
   Some APIs respond: "Did you mean 'user'?"
   This reveals field names!

2. JavaScript source mining:
   Search the frontend JS for GraphQL query strings
   They contain field names and types

3. Error message analysis:
   Send partial queries and read error messages
   "Field 'secretField' not found on type 'User'"
   Now you know 'secretField' exists on 'User'
```

### Practice Exercise (Day 20)

Use the GitHub GraphQL API (free with a GitHub account):
```bash
# Get a personal access token from GitHub Settings → Developer Settings

curl -X POST https://api.github.com/graphql \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ viewer { login name repositories(first: 5) { nodes { name stargazerCount } } } }"}'
```

Explore the schema via introspection and find interesting queries.

---

## Day 21–22: Case Study — How Freedium Reverse Engineered Medium

### Step-by-Step Recreation

This is exactly the RE process Freedium's developers followed:

**Step 1: Traffic capture**
Open Medium article with DevTools, record all XHR traffic. Medium's frontend makes GraphQL calls to fetch article data.

**Step 2: Identify the key request**
Among dozens of requests, find the one that returns article content. It's a POST to a GraphQL endpoint with a query containing the article ID.

**Step 3: Reproduce outside the browser**
Copy as cURL → paste in terminal → verify it works standalone.

**Step 4: Strip down to essentials**
Remove headers one by one. Which ones are required? Usually just:
- The Content-Type header
- Sometimes a CSRF token or specific cookie
- The GraphQL query body

**Step 5: Parameterize**
Replace the hardcoded article ID with a variable. Now you have a reusable script.

**Step 6: Handle the response**
The API returns JSON with the article content. Parse it and render it in your own template.

```python
# Simplified version of what Freedium does:
import requests

def get_article(article_id):
    response = requests.post(
        "https://medium.com/_/graphql",
        json={
            "query": """
                query { post(id: "%s") {
                    title
                    content { bodyModel { paragraphs { text type } } }
                    creator { name }
                }}
            """ % article_id
        },
        headers={
            "Content-Type": "application/json",
            # ... other required headers
        }
    )
    return response.json()
```

**Step 7: Build the frontend**
Take the parsed content and render it as HTML with your own styling. That's what freedium.cfd shows you.

### Practice Exercise (Day 21–22)

Do a mini version of this process on a public site:
1. Pick any website with a public API (Reddit, Hacker News, DEV.to)
2. Use the site normally, capture the API calls
3. Reproduce the key calls with curl
4. Write a Python script that fetches and displays content
5. You've just reverse-engineered an API from scratch

---

## Day 23–24: Building Your Own API Client

### From RE to Working Code

Once you understand an API through RE, build a proper client:

```python
import requests
import json

class ReversedAPIClient:
    def __init__(self, base_url):
        self.base_url = base_url
        self.session = requests.Session()
        # Set default headers to mimic a browser
        self.session.headers.update({
            'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)',
            'Accept': 'application/json',
        })

    def get_resource(self, resource_id):
        """Fetched via RE of the /api/resource endpoint"""
        resp = self.session.get(f"{self.base_url}/api/resource/{resource_id}")
        resp.raise_for_status()
        return resp.json()

    def search(self, query, page=1):
        """Discovered undocumented search endpoint via JS source mining"""
        resp = self.session.get(
            f"{self.base_url}/api/internal/search",
            params={"q": query, "page": page, "limit": 20}
        )
        return resp.json()
```

### Practice Exercise (Day 23–24)

Build a complete client for Hacker News:
1. RE the API by observing `https://news.ycombinator.com` traffic
2. Discover endpoints for stories, comments, users
3. Build a Python class that can fetch top stories, get comments, search
4. Add error handling (rate limits, auth failures)
5. Write a CLI tool that displays top stories in your terminal

---

## Day 25: API Documentation from RE

### Creating Professional RE Documentation

```markdown
# [Target] API Documentation (Reverse Engineered)
## Base URL: https://api.target.com/v2

### Authentication
- Type: Bearer token in Authorization header
- Token obtained via: POST /auth/login
- Token expiry: 3600 seconds (observed from token refresh pattern)

### Endpoints

#### GET /articles/{id}
- Auth required: No (public content), Yes (premium content)
- Parameters:
  - id (path): Article UUID
  - fields (query, optional): Comma-separated field names
- Response: ArticleObject
- Notes: Returns full content even for premium if auth token present

#### POST /graphql
- Auth required: Depends on query
- Body: {"query": "...", "variables": {...}}
- Discovered queries:
  - post(id) → full article
  - userProfile(username) → user data
  - relatedPosts(postId, limit) → recommendations
```

### Practice Exercise (Day 25)

Document all the API endpoints you've discovered this week in proper markdown format. Include method, path, parameters, auth requirements, and example responses.

---

## Module 5 Summary

| Technique | Application |
|-----------|------------|
| Systematic observation | Record and catalog all API traffic |
| JS source mining | Find endpoints embedded in frontend code |
| GraphQL introspection | Discover entire API schema automatically |
| Request reproduction | Recreate API calls outside the browser |
| API client building | Turn RE findings into reusable code |
| Documentation | Create professional API docs from RE work |

**Next:** [Module 6: Authentication & Sessions →](./06-auth-and-sessions.md)
