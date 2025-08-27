Express has built-in middleware for static files: `express.static`.  
You “mount” one or more directories at a URL path.

---

## 1. Basic Setup

### CommonJS (`require`)
```js
// app.cjs (or app.js with "type": "commonjs")
const express = require('express');
const path = require('path');

const app = express();

// Serve everything inside ./public at the site root (/)
app.use(express.static(path.join(__dirname, 'public')));

app.listen(3000, () => console.log('http://localhost:3000'));
```

### ES Modules (import)
```js
// app.mjs (or app.js with "type": "module")
import express from 'express';
import { fileURLToPath } from 'url';
import { dirname, join } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

const app = express();

app.use(express.static(join(__dirname, 'public')));

app.listen(3000, () => console.log('http://localhost:3000'));
```

➡️ Now public/style.css is available at GET /style.css.

### 2. Mount Under a Virtual Path

```js
// Files in ./assets will be served under /static/*
app.use('/static', express.static('assets'));
// Example: assets/img/logo.png → GET /static/img/logo.png
```

### 3. Serve Multiple Directories
Order matters — the first match wins.
```js
app.use(express.static('public'));   // primary
app.use(express.static('docs'));     // fallback if not found in public
```

### 4. Caching & Performance
Pass options to control caching headers:
```
app.use('/static', express.static('assets', {
  maxAge: '7d',        // Cache-Control: public, max-age=604800
  etag: true,          // Default: true (helps 304 responses)
  lastModified: true,  // Default: true
  immutable: true      // Good for hashed filenames
}));
```

For better compression:
```js
import compression from 'compression';
app.use(compression()); // Enables gzip/br compression if supported
```

### 5. Security Tips
import helmet from 'helmet';
app.use(helmet()); // sensible security headers
Keep secrets/server files outside your static folders.
Express does not list directories by default (404 if no file).
Be explicit about which folders are public.

### 6. Single-Page App (SPA) Fallback
If you’re serving a client-side router (React, Vue, Angular), send index.html for unknown paths after static middleware:
```
import { join } from 'path';

app.use(express.static('dist'));

app.get('*', (req, res) => {
  res.sendFile(join(process.cwd(), 'dist', 'index.html'));
});
```

## #7. Common Gotchas
* Wrong working dir: Use absolute paths `(path.join(__dirname, 'public'))`.
* ESM vs CJS: In ESM you don’t have `__dirname` — reconstruct it with fileURLToPath.
* Order matters: Place `app.use(express.static(...))` before routes that might catch the same paths.

## ✅ Minimal Checklist
* Put files in a folder (e.g., public/).
* Mount it: app.use(express.static('public')).
* (Optional) Mount at a prefix: app.use('/static', express.static('public')).
* (Optional) Add caching, compression, and security headers.