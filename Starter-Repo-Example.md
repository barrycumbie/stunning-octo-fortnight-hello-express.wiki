A ready-to-use GitHub starter for your onboarding demo app, aligned to **ABET (CIS) Outcome 6 – Application of Knowledge.**

---

## 📁 Repository Structure

```bash 
cis486-week1-starter/
├─ .github/
│ └─ workflows/
│ └─ ci.yml # Optional: runs npm ci && npm test (tests are optional in Week 1)
├─ public/
│ ├─ index.html # Minimal front end that fetches from /hello
│ └─ main.js # Front-end fetch logic
├─ .gitignore # Node/VSC/OS junk ignored
├─ app.js # Express server (single-file for clarity)
├─ package.json # Scripts + deps
├─ README.md # What & Why is this APP? 
└─ POSTMAN_collection.json # Quick collection to test API endpoint(s)
```
---

## 🧑‍💻 Quick Start 

- 0) Prereqs: Node LTS installed. In VS Code, install the ESLint + REST Client (optional) extensions.
- 1) Clone your repo

```bash
git clone <your-assigned-repo-url>
cd <your-assigned-repo-url>
```

### 2) Install
`npm ci` (👈🏻 "clean install", or can just `npm i express`, or any package to trigger your `pkg.json`

#### 3) Run the server (dev mode uses nodemon for auto-restart)
`npm run dev`
 or
`npm start`

### 4) Visit the front end

> Open http://localhost:3000 (served from /public)


#### 📦 package.json
```json
{
  "name": "cis486-week1-starter",
  "version": "1.0.0",
  "private": true,
  "description": "CIS 486 Week 1 Onboarding Demo App (Node + Express + Front-end fetch)",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "echo \"(Week 1) No tests yet — add Jest later if desired.\" && exit 0"
  },
  "dependencies": {
    "express": "^4.19.2"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  },
  "engines": {
    "node": ">=18"
  }
}
```

#### 🖥️ app.js (Express Server)

```js
const express = require("express");
const path = require("path");

const app = express();
const PORT = process.env.PORT || 3000;

// Serve static files
app.use(express.static(path.join(__dirname, "public")));

// Simple API endpoint
app.get("/hello", (req, res) => {
  res.json({ message: "Hello CIS 486! Your API is running.", timestamp: new Date().toISOString() });
});

// Health endpoint (useful for Render/uptime checks)
app.get("/health", (req, res) => {
  res.json({ status: "ok" });
});

app.listen(PORT, () => {
  console.log(`✅ Server running on http://localhost:${PORT}`);
});
```


#### 🌐 public/index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CIS 486 – Week 1 Demo</title>
  <style>
    body { font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; margin: 2rem; }
    code { background: #f4f4f4; padding: 0.2rem 0.4rem; border-radius: 4px; }
    .card { border: 1px solid #ddd; border-radius: 8px; padding: 1rem; }
    .ok { color: green; }
  </style>
</head>
<body>
  <h1>CIS 486 – Week 1 Onboarding Demo</h1>
  <p>This page fetches from <code>/hello</code> on your Express server.</p>

  <div class="card">
    <button id="fetchBtn">Fetch /hello</button>
    <pre id="output">(Click the button to fetch from the API)</pre>
  </div>

  <script src="./main.js"></script>
</body>
</html>
```

#### 📑 public/main.js
```html
const btn = document.getElementById("fetchBtn");
const out = document.getElementById("output");

btn.addEventListener("click", async () => {
  out.textContent = "Fetching...";
  try {
    const res = await fetch("/hello");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    out.textContent = JSON.stringify(data, null, 2);
  } catch (err) {
    out.textContent = `Error: ${err.message}`;
  }
});
```

## Optional / Advanced 

### 🧪 .github/workflows/ci.yml

```yml
name: Node CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      - run: npm ci
      - run: npm test
```

### 🧰 POSTMAN_collection.json 

```json
{
  "info": {
    "name": "CIS486 Week1",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "GET /hello",
      "request": {
        "method": "GET",
        "header": [],
        "url": {
          "raw": "http://localhost:3000/hello",
          "protocol": "http",
          "host": ["localhost"],
          "port": "3000",
          "path": ["hello"]
        }
      }
    },
    {
      "name": "GET /health",
      "request": {
        "method": "GET",
        "header": [],
        "url": {
          "raw": "http://localhost:3000/health",
          "protocol": "http",
          "host": ["localhost"],
          "port": "3000",
          "path": ["health"]
        }
      }
    }
  ]
}
```

### 🧹 .gitignore (<= used GitHub's default Node.js `.gitignore` template 

```bash 
# Node
node_modules/
.env
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# OS
.DS_Store
Thumbs.db
```

<!--
# VS Code
.vscode/
📜 README.md 
CIS 486 – Week 1 Onboarding Demo App
Goal: Ship a tiny full-stack demo that proves you can support the delivery and use of an IS: API endpoint + front-end fetch + repo hygiene.
✅ Requirements
A working Express server exposing GET /hello (and optional /health).
A static front end (in /public) that fetches /hello and shows the JSON.
Your work pushed to GitHub with: meaningful commits + a README with setup steps.
🧪 How to Run
npm ci
npm run dev  # or npm start
# open http://localhost:3000
Use the included POSTMAN_collection.json to test /hello.
🧠 Reflection
Add a section to this README titled Reflection (5–8 sentences):
What pieces did you connect (front end ↔ back end)?
What tripped you up and how did you fix it?
Why are commits, issues, and docs part of “Knowledge Management”?
📊 Rubric (ABET – Application of Knowledge)
System Delivery (runs, endpoint reachable)
Use of IS Tools (Node, GitHub, repo hygiene)
Knowledge Application (explain how parts connect)
Professional Practices (commit messages, README clarity)
Scoring: Exemplary / Proficient / Developing / Beginning
🌐 Deploy Later (Optional)
Week 1 runs locally only. We’ll deploy to Render in a later module.


--- 

## Instructor Stuff
🎯 ABET Criterion 6 Mapping
Outcome: Apply IS knowledge to support the delivery, use, and management of information systems.
Evidence:

Delivery: Working API endpoint and static client verify an IS can be delivered locally.
Use: Front-end consumption of /hello demonstrates users can consume the service.
Management: GitHub repo with commits + README establishes maintainability.
🧭 Instructor Notes
Start with a 5-min standup: name, prior stack, one skill they bring.
KM anchor: “GitHub is a knowledge system – issues/commits/README create organizational memory.”
Live-code the endpoint and the fetch on the projector; have students follow.
Encourage 3–5 commits (setup, endpoint, front-end fetch, README update).
End with a retro: What went well? What was confusing?
➕ Optional Extensions
Add /echo?name=Ford → { greeting: "Hello, Ford" }
Add POST /notes storing to in-memory array, render on page
Add Jest + Supertest CI tests
📝 Submission Checklist
 Repo cloned, code runs locally
 /hello responds with JSON
 Front-end fetch displays JSON
 README includes run steps + Reflection
 Pushed to GitHub with 3–5 meaningful commits
🔒 Accessibility & Academic Integrity
Cite any code references (links or comments) you used for help.

-->