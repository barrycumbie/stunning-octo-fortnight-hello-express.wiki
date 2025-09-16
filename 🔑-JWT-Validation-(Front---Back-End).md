# 🔑 Key Concepts 
* Always validate both client-side (for UX) and server-side (for security).
* Mongoose schema validation vs. Express middleware validation.
* Front-end HTML5 attributes (`required`, `pattern`) and custom messages.

# Back-End Validation (Express + Joi)
```bash
npm install joi
```

`middleware/validate.js`
```js
import Joi from 'joi';

export const validateBody = (schema) => (req, res, next) => {
  const { error } = schema.validate(req.body);
  if (error) return res.status(400).json({ error: error.details[0].message });
  next();
};
routes/user.routes.js
import Joi from 'joi';
import { validateBody } from '../middleware/validate.js';

const userSchema = Joi.object({
  name: Joi.string().min(2).required(),
  email: Joi.string().email().required(),
  role: Joi.string().valid('student', 'admin').default('student')
});

router.post('/', requireAuth(['admin']), validateBody(userSchema), async (req, res) => {
  const user = new User(req.body);
  await user.save();
  res.status(201).json(user);
});
```

# Front-End Validation (HTML + JS)
```html
<form id="userForm">
  <input type="text" name="name" required minlength="2" />
  <input type="email" name="email" required />
  <select name="role">
    <option value="student">Student</option>
    <option value="admin">Admin</option>
  </select>
  <button type="submit">Save</button>
</form>

<script>
document.getElementById('userForm').addEventListener('submit', (e) => {
  if (!e.target.checkValidity()) {
    e.preventDefault();
    alert('Please fix validation errors before submitting');
  }
});
</script>
```