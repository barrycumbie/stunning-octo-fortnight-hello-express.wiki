In Node.js, **every file is a module**.  
- Variables, functions, and classes are private to that file.  
- To share code, you must **export** it.  
- To use code from another file, you **import** it.  

---

## 1. Two Module Systems

### A. CommonJS (CJS)
- Original Node system.  
- Uses `require()` and `module.exports`.  
- Default unless you switch to ESM.

```js
// math.cjs
function add(a, b) { return a + b; }
function subtract(a, b) { return a - b; }

module.exports = { add, subtract };
```

```js
// app.cjs
const math = require('./math.cjs');
console.log(math.add(2, 3)); // 5
```

### B. ES Modules (ESM)
* Modern, standard JavaScript.
* Uses import and export.
* Enabled if:
* File ends in .mjs, OR
* package.json has "type": "module".

```js
// math.mjs
export function add(a, b) { return a + b; }
export function subtract(a, b) { return a - b; }
```

```js
// app.mjs
import { add, subtract } from './math.mjs';
console.log(add(2, 3)); // 5
```

### 2. Export Styles

**Named Exports**

Export multiple things:

```js
// shapes.mjs
export const PI = 3.14;
export function circleArea(r) { return PI * r * r; }
```

Import with curly braces:
```js
import { PI, circleArea } from './shapes.mjs';

```

**Default Export**
Export one “main” thing:
```js
// greeter.mjs
export default function sayHello(name) {
  return `Hello, ${name}!`;
}
```

Import without curly braces:

```js
import greet from './greeter.mjs';
console.log(greet('Barry')); // Hello, Barry!
```

### 3. Built-in Node Modules
Node includes core modules like:

```js
// CommonJS
const fs = require('fs');
```

```js
// ESM
import fs from 'fs';
```

Other examples: path, http, url.

### 4. Interop (Mixing Systems)
* Importing a CommonJS module with import → you get module.exports as the default.
* Requiring an ESM module with require() is tricky — prefer sticking to one system.

## ✅ Key Takeaways
Ev* ery file = a module.
* CommonJS → require/module.exports.
* ES Modules → import/export.
* ESM is the modern standard.
* Use named exports for multiple utilities, default exports for one main function/class.