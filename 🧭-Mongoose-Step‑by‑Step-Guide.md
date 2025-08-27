> A walkthrough for using **Mongoose** with **Node.js** and **MongoDB Atlas** (or local MongoDB).  
> Includes install, connect, schema design, CRUD, validation, middleware, population, transactions, and common gotchas.


---

## 0) What is Mongoose?

**Mongoose** is an **ODM** (Object Data Modeling) library for MongoDB in Node.js. It sits on top of the official `mongodb` driver and adds:

- **Schemas**: define the structure & constraints of documents.
- **Models**: compiled constructors based on schemas.
- **Validation**: built‑in and custom validators.
- **Middleware (hooks)**: run logic before/after operations.
- **Population**: reference documents across collections.
- **Plugins**: reusable schema logic.
- **Quality‑of‑life** helpers: timestamps, defaults, getters/setters.

When to use:
- You want **structure + validation** in a MongoDB app.
- You like a model‑centric workflow (e.g., `User.create(...)`).

When not to use:
- You prefer full control with the **raw `mongodb` driver**.
- You’re building a write‑heavy or hyper‑optimized path where ODM abstraction cost matters.


---

## 1) Install & Project Setup

```bash
npm init -y
npm install mongoose dotenv express
# (optional) npm i -D nodemon
```

**Directory layout (suggested):**
```
project/
├─ .env
├─ app.js
├─ db.js
├─ models/
│  └─ user.model.js
└─ routes/
   └─ users.routes.js
```

**`.env`**
```bash
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/mydb
PORT=3000
```


---

## 2) Connect to MongoDB (ESM)

```js
// db.js (ESM)
import mongoose from "mongoose";

export async function connectDB(uri) {
  try {
    // Mongoose 7+ uses a stable connect API; no need for extra options
    await mongoose.connect(uri);
    console.log("✅ Mongoose connected");
  } catch (err) {
    console.error("❌ Mongoose connection error:", err.message);
    process.exit(1);
  }
}
```

**CommonJS flavor** (if not using ESM):
```js
// db.cjs (CommonJS)
const mongoose = require("mongoose");

async function connectDB(uri) {
  try {
    await mongoose.connect(uri);
    console.log("✅ Mongoose connected");
  } catch (err) {
    console.error("❌ Mongoose connection error:", err.message);
    process.exit(1);
  }
}

module.exports = { connectDB };
```


---

## 3) Boot an Express App

```js
// app.js (ESM)
import "dotenv/config";
import express from "express";
import { connectDB } from "./db.js";
import usersRouter from "./routes/users.routes.js";

const app = express();
app.use(express.json());

app.use("/users", usersRouter);

const PORT = process.env.PORT || 3000;

connectDB(process.env.MONGO_URI).then(() => {
  app.listen(PORT, () => console.log(`🚀 http://localhost:${PORT}`));
});
```


---

## 4) Define a Schema & Model

```js
// models/user.model.js (ESM)
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: [true, "Name is required"],
      trim: true,
      minlength: [2, "Name must be at least 2 chars"],
      maxlength: [60, "Name must be under 60 chars"]
    },
    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      match: [/^\S+@\S+\.\S+$/, "Invalid email format"]
    },
    role: {
      type: String,
      enum: ["user", "admin"],
      default: "user"
    },
    age: {
      type: Number,
      min: [0, "Age cannot be negative"],
      max: [150, "Age seems unrealistic"]
    },
    // Relational reference (population demo later):
    teamId: { type: mongoose.Schema.Types.ObjectId, ref: "Team" }
  },
  {
    timestamps: true, // adds createdAt, updatedAt
    versionKey: false // hides __v
  }
);

// Indexes (fast lookup on email):
userSchema.index({ email: 1 }, { unique: true });

// Virtual property (not saved to DB):
userSchema.virtual("isAdult").get(function () {
  return (this.age ?? 0) >= 18;
});

// Middleware (hook) example:
userSchema.pre("save", function (next) {
  // `this` is the document being saved
  // e.g., normalize name:
  if (this.name) this.name = this.name.trim();
  next();
});

const User = mongoose.model("User", userSchema);
export default User;
```


---

## 5) CRUD Routes (Controller‑ish)

```js
// routes/users.routes.js (ESM)
import { Router } from "express";
import User from "../models/user.model.js";

const router = Router();

// CREATE
router.post("/", async (req, res) => {
  try {
    const user = await User.create(req.body);
    res.status(201).json(user);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// READ (all)
router.get("/", async (_req, res) => {
  const users = await User.find().lean();
  res.json(users);
});

// READ (one)
router.get("/:id", async (req, res) => {
  try {
    const user = await User.findById(req.params.id);
    if (!user) return res.status(404).json({ error: "Not found" });
    res.json(user);
  } catch (err) {
    res.status(400).json({ error: "Invalid id" });
  }
});

// UPDATE (partial)
router.patch("/:id", async (req, res) => {
  try {
    const user = await User.findByIdAndUpdate(req.params.id, req.body, {
      new: true,              // return updated doc
      runValidators: true     // enforce schema validators
    });
    if (!user) return res.status(404).json({ error: "Not found" });
    res.json(user);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// DELETE
router.delete("/:id", async (req, res) => {
  try {
    const user = await User.findByIdAndDelete(req.params.id);
    if (!user) return res.status(404).json({ error: "Not found" });
    res.json({ ok: true });
  } catch (err) {
    res.status(400).json({ error: "Invalid id" });
  }
});

export default router;
```


---

## 6) Validation (Built‑in & Custom)

Built‑in examples used above:
- `required`, `min`, `max`, `enum`, `match`, `unique` (index), `lowercase`, `trim`, etc.

**Custom validator example:**
```js
const userSchema = new mongoose.Schema({
  username: {
    type: String,
    validate: {
      validator: v => /^[a-z0-9_]+$/.test(v),
      message: "Username must be lowercase alphanumerics/underscores"
    }
  }
});
```

**Async validation example:**
```js
const userSchema = new mongoose.Schema({
  email: {
    type: String,
    validate: {
      validator: async function (v) {
        const count = await this.model("User").countDocuments({ email: v });
        return count === 0; // unique per custom logic
      },
      message: "Email already in use"
    }
  }
});
```


---

## 7) Middleware (Hooks)

Types:
- **Document**: `pre('save')`, `post('save')`, `pre('validate')`, …
- **Query**: `pre('find')`, `pre('findOne')`, `post('findOneAndUpdate')`, …
- **Aggregate**: `pre('aggregate')`, …

Example (soft‑delete filter):
```js
userSchema.add({ deletedAt: Date });
userSchema.pre(/^find/, function (next) {
  // hide soft‑deleted docs by default
  this.where({ deletedAt: null });
  next();
});
```


---

## 8) Relationships & Population

Define a reference:
```js
// models/team.model.js
import mongoose from "mongoose";

const teamSchema = new mongoose.Schema({
  name: { type: String, required: true }
});

const Team = mongoose.model("Team", teamSchema);
export default Team;
```

Use `ref` in User (already added as `teamId`):
```js
// Fetch users with their team populated
const users = await User.find().populate("teamId", "name").lean();
// Only include team name field
```

**Embedding vs Referencing**  
- **Embed** small, tightly‑coupled data inside parent docs.  
- **Reference** large or shared entities; resolve via `populate()` when needed.  


---

## 9) Query Helpers, Projections, & `.lean()`

```js
// Projections (select fields)
const onlyNames = await User.find({}, "name email").lean();

// Filters with comparison operators
const adults = await User.find({ age: { $gte: 18 } }).lean();

// Sort, paginate
const page = 1, limit = 10;
const paged = await User.find()
  .sort({ createdAt: -1 })
  .skip((page - 1) * limit)
  .limit(limit)
  .lean();

// Lean returns plain JS objects (faster, no Mongoose doc methods)
```


---

## 10) Indexes & Performance

```js
// Single field
userSchema.index({ email: 1 }, { unique: true });

// Compound index
userSchema.index({ role: 1, createdAt: -1 });

// Text index
userSchema.index({ name: "text", email: "text" });
```

Tips:
- Create indexes deliberately; they speed reads but cost writes.
- Use **compound indexes** to match your frequent queries.
- Analyze with MongoDB’s `explain()` (via Compass or shell).


---

## 11) Transactions (with MongoDB replica sets)

```js
import mongoose from "mongoose";

const session = await mongoose.startSession();
try {
  session.startTransaction();
  const opts = { session };

  // 1) create user
  const user = await User.create([{ name: "Alice", email: "a@a.com" }], opts);

  // 2) also create a team & link
  const team = await mongoose.model("Team").create([{ name: "Dev" }], opts);
  await User.findByIdAndUpdate(user[0]._id, { teamId: team[0]._id }, opts);

  await session.commitTransaction();
  console.log("✅ Transaction committed");
} catch (err) {
  await session.abortTransaction();
  console.error("❌ Transaction aborted:", err.message);
} finally {
  session.endSession();
}
```

> Requires MongoDB **replica set** (Atlas clusters are replica sets by default).


---

## 12) Aggregation (Quick Taste)

```js
const stats = await User.aggregate([
  { $match: { role: "user" } },
  { $group: { _id: "$role", avgAge: { $avg: "$age" }, count: { $sum: 1 } } },
  { $sort: { avgAge: -1 } }
]);
```


---

## 13) Error Handling Patterns

- **Validation errors** → 400 Bad Request (send `err.message` or `err.errors`).  
- **Cast errors** (bad ObjectId) → also 400.  
- **Duplicate key** (E11000) → 409 Conflict.  

```js
app.use((err, _req, res, _next) => {
  if (err.name === "ValidationError") return res.status(400).json({ error: err.message });
  if (err.name === "CastError")       return res.status(400).json({ error: "Invalid id" });
  if (err.code === 11000)             return res.status(409).json({ error: "Duplicate key" });
  console.error(err);
  res.status(500).json({ error: "Server error" });
});
```


---

## 14) Plugins & Reuse

```js
// plugins/timestamped.js
export default function timestamped(schema) {
  schema.add({ archivedAt: Date });
  schema.methods.archive = function () {
    this.archivedAt = new Date();
    return this.save();
  };
}

// Apply
import timestamped from "../plugins/timestamped.js";
userSchema.plugin(timestamped);
```


---

## 15) Testing Ideas

- Use **`mongodb-memory-server`** for fast, isolated tests:
```bash
npm i -D mongodb-memory-server jest supertest
```

```js
// test/db.setup.js
import { MongoMemoryServer } from "mongodb-memory-server";
import mongoose from "mongoose";

let mongod;
export async function setupTestDB() {
  mongod = await MongoMemoryServer.create();
  const uri = mongod.getUri();
  await mongoose.connect(uri);
}
export async function teardownTestDB() {
  await mongoose.disconnect();
  await mongod.stop();
}
```


---

## 16) Common Gotchas

- **ESM vs CJS**: align imports/exports; avoid mixing unless necessary.
- **Unique isn’t validation**: `unique: true` creates an **index**, not a validator—handle duplicate key errors.
- **`.lean()`** removes doc methods/virtuals unless `virtuals: true` in options for Mongoose 7’s lean virtuals.
- **Dates & timezones**: store UTC; format on read.
- **Population performance**: avoid deep/populate in hot paths; denormalize selectively.
- **Long‑running connections**: reuse one connection per process; don’t `connect` per request.


---

## 17) Quick Reference

### Create
```js
await User.create({ name: "Ada", email: "ada@ex.com" });
```

### Read
```js
await User.find({ role: "user" }).lean();
await User.findById(id);
await User.findOne({ email });
```

### Update
```js
await User.findByIdAndUpdate(id, { role: "admin" }, { new: true, runValidators: true });
```

### Delete
```js
await User.findByIdAndDelete(id);
```

### Populate
```js
await User.find().populate("teamId", "name").lean();
```

### Index (shell/Compass)
Create thoughtfully; verify with `explain()`.


---

## 18) Alternatives & When to Choose Raw Driver

- Prefer **raw `mongodb` driver** when you need:
  - Maximum control / performance on critical paths
  - Aggregation‑heavy analytics pipelines
  - Minimal abstraction or custom serialization
- Prefer **Mongoose** when you want:
  - Strong schemas & validation
  - Declarative data modeling & hooks
  - Population & plugin ecosystem


---

## 19) Appendix: Minimal One‑File Demo (ESM)

```js
// index.js
import "dotenv/config";
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGO_URI);
console.log("Connected");

const userSchema = new mongoose.Schema({ name: String }, { timestamps: true });
const User = mongoose.model("User", userSchema);

const u = await User.create({ name: "Grace" });
console.log("Created:", u.toJSON());

const list = await User.find().lean();
console.log("All:", list);

await mongoose.disconnect();
console.log("Disconnected");
```
Run with:
```bash
node index.js
```


---

**You’re set.** Start with schema + model, add validation, wire CRUD, then layer in population, indexes, and (if needed) transactions. Keep an eye on performance with `.lean()`, projections, and intentional indexes.
