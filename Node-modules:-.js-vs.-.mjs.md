# Why Do I Have to Use `.mjs` for Node Apps Now?

## Background
Node.js historically used **CommonJS (CJS)** for modules, which rely on:

```js
const express = require('express');
module.exports = myThing;
```

But modern JavaScript introduced ESM (ECMAScript Modules), which use:
import express from 'express';
export default myThing;
Node now supports both systems, so it needs a way to tell them apart.

### File Extensions and Module Types
*.mj* s → Always treated as an ES module.
* .cjs → Always treated as a CommonJS module.
* .js → Ambiguous. The meaning depends on your package.json.


### The Role of package.json
If your package.json has `"type": "module"`, then .js files are ESM by default.
If your package.json has `"type": "commonjs"` (or no type field), then .js files are CJS by default.

### Why You’re Seeing This Now
* Recent Node versions (v18+) are stricter.
* If you use import/export in a .js file without "type": "module", Node will error out and suggest .mjs.
* Many modern libraries (React, Vite, Next.js, etc.) are ESM-only, so your project must support ESM.

### Options for You
* Use .mjs
* Rename files that use import/export to .mjs.
* Go all-in on ESM
  * Add "type": "module" in your package.json and keep .js extensions.

#### 💾 package.json
```json 
{
  "type": "module"
}
```

#### 💾 index.js
```
import express from 'express';
```

* Mix and Match
  * Keep "type": "commonjs".
  * Use .cjs for CommonJS files.
  * Use .mjs for ES module files.

### Quick Example
With .mjs
#### 💾 index.mjs
```js
import express from 'express';
```

With "type": "module"
#### 💾 package.json
```json
{
  "type": "module"
}
```

#### 💾 index.js
```js
import express from 'express';
```
---

