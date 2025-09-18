_This guide will walk you through adding JWT authentication to your Node.js/Express app, just like the code in this repo._

---

## 1️⃣ Install Dependencies

```bash
npm install jsonwebtoken bcryptjs
```
- **jsonwebtoken**: For creating and verifying JWT tokens
- **bcryptjs**: For securely hashing passwords

---

## 2️⃣ Add Environment Variables

In your `.env` file, add:
```
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=your-super-secret-key
```
- `JWT_SECRET` is used to sign and verify tokens. **Keep it secret!**

### Generate a super secret key on your `Node.js bash prompt`:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```
---

## 3️⃣ Import Packages in Your App

```js
import jwt from 'jsonwebtoken';
import bcrypt from 'bcryptjs';
```

---

## 4️⃣ Create the JWT Middleware

Add this function to your code:
```js
function authenticateToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1]; // Bearer TOKEN

  if (!token) {
    return res.status(401).json({ error: 'Access token required' });
  }

  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) {
      return res.status(403).json({ error: 'Invalid or expired token' });
    }
    req.user = user; // Attach user info to request
    next();
  });
}
```
- This checks for a JWT in the `Authorization` header and verifies it.
- If valid, it adds the user info to `req.user` and calls `next()`.
- If not, it sends a 401 or 403 error.

---

## 5️⃣ Create User Registration Endpoint

```js
app.post('/api/auth/register', async (req, res) => {
  const { username, password } = req.body;
  if (!username || !password) return res.status(400).json({ error: 'Username and password are required' });
  if (password.length < 6) return res.status(400).json({ error: 'Password must be at least 6 characters' });

  const existingUser = await db.collection('users').findOne({ username });
  if (existingUser) return res.status(400).json({ error: 'Username already exists' });

  const hashedPassword = await bcrypt.hash(password, 10);
  const user = { username, password: hashedPassword, createdAt: new Date() };
  await db.collection('users').insertOne(user);
  res.status(201).json({ message: 'User registered successfully' });
});
```
- Hashes the password before saving.
- Checks for duplicate usernames.

---

## 6️⃣ Create Login Endpoint

```js
app.post('/api/auth/login', async (req, res) => {
  const { username, password } = req.body;
  const user = await db.collection('users').findOne({ username });
  if (!user) return res.status(400).json({ error: 'Invalid username or password' });
  const isValid = await bcrypt.compare(password, user.password);
  if (!isValid) return res.status(400).json({ error: 'Invalid username or password' });

  const token = jwt.sign({ userId: user._id, username: user.username }, process.env.JWT_SECRET, { expiresIn: '24h' });
  res.json({ message: 'Login successful', token });
});
```
- Verifies password, then creates and returns a JWT token.

---

## 7️⃣ Protect Routes with the Middleware

Add `authenticateToken` as middleware to any route you want to protect:
```js
app.get('/api/students', authenticateToken, async (req, res) => {
  // ...
});
```
- Now, only requests with a valid JWT can access this route.

---

## 8️⃣ How to Use from the Client

- **Login/Register** to get a JWT token.
- **Store the token** (e.g., in localStorage).
- **Send the token** in the `Authorization` header for protected requests:

```js
fetch('/api/students', {
  headers: {
    'Authorization': 'Bearer ' + token
  }
});
```

---

## 9️⃣ (Optional) Get Current User Info

Add a protected route to get info about the logged-in user:
```js
app.get('/api/auth/me', authenticateToken, async (req, res) => {
  const user = await db.collection('users').findOne({ _id: new ObjectId(req.user.userId) }, { projection: { password: 0 } });
  res.json({ user });
});
```

---

## 🔑 Summary Table

| Step | What You Do |
|------|-------------|
| 1    | Install `jsonwebtoken` and `bcryptjs` |
| 2    | Set `JWT_SECRET` in `.env` |
| 3    | Import packages |
| 4    | Add `authenticateToken` middleware |
| 5    | Create registration endpoint |
| 6    | Create login endpoint |
| 7    | Protect routes with middleware |
| 8    | Send JWT in `Authorization` header |
| 9    | (Optional) Add `/api/auth/me` route |

---

## 🎁 Wrap Up.
- Check out JWT in [jwt.io](https://jwt.io/) to see the payload.
- Never storing plain text passwords.
- Stateless authentication is scalable.
- What happens with an invalid/expired token?
- How to use the token in Postman or browser dev tools?

---
