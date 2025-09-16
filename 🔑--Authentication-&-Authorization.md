## 🔑 Concepts 

- **AuthN vs. AuthZ**
  - Authentication = “who you are”
  - Authorization = “what you can do”
- Stateless auth with JSON Web Tokens (JWTs)
- Protecting routes in Express with middleware
- Role-based access control (e.g., admin vs. student)

**🌟 Stateless**
> In the context of JWT (JSON Web Tokens), stateless means that the server does not keep session data in memory or in a database to remember which users are logged in. Instead, all the information needed to identify and authorize the user is encoded inside the token itself. Read more: [wiki/stateless](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/Stateless-Authentication-with-JWT)


![](https://miro.medium.com/v2/resize:fit:2000/format:webp/1*6w4W047K69QiksqvkYIySg.png)

---

## Code Scaffold (Express + JWT)

```bash
npm install jsonwebtoken bcrypt
```

`src/models/User.js`
```js
const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  passwordHash: { type: String, required: true },
  role: { type: String, enum: ['student', 'admin'], default: 'student' }
});

// helper
userSchema.methods.validatePassword = function (pw, bcrypt) {
  return bcrypt.compare(pw, this.passwordHash);
};
```

`src/routes/auth.routes.js`
```js
import express from 'express';
import jwt from 'jsonwebtoken';
import bcrypt from 'bcrypt';
import User from '../models/User.js';

const router = express.Router();
const JWT_SECRET = process.env.JWT_SECRET || 'changeme';

// login
router.post('/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await User.findOne({ email });
  if (!user) return res.status(401).json({ error: 'Invalid credentials' });
  const valid = await user.validatePassword(password, bcrypt);
  if (!valid) return res.status(401).json({ error: 'Invalid credentials' });

  const token = jwt.sign({ id: user._id, role: user.role }, JWT_SECRET, { expiresIn: '1h' });
  res.json({ token });
});

export default router;
```

`middleware/auth.js`
```js
import jwt from 'jsonwebtoken';
const JWT_SECRET = process.env.JWT_SECRET || 'changeme';

export const requireAuth = (roles = []) => (req, res, next) => {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) return res.sendStatus(401);
  try {
    const token = authHeader.split(' ')[1];
    const decoded = jwt.verify(token, JWT_SECRET);
    if (roles.length && !roles.includes(decoded.role)) return res.sendStatus(403);
    req.user = decoded;
    next();
  } catch {
    return res.sendStatus(401);
  }
};
```

### Usage in Routes
```js
router.delete('/:id', requireAuth(['admin']), async (req, res) => {
  await User.findByIdAndDelete(req.params.id);
  res.sendStatus(204);
});
```

** next 👉🏼 ** [wiki/Validation](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/%F0%9F%94%91-JWT-Validation-(Front---Back-End))