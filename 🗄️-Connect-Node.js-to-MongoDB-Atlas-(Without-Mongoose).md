 This uses the official **MongoDB Node.js Driver** (`mongodb` package), not Mongoose.

---

## 1. Prerequisites
1. Create a free cluster on [MongoDB Atlas](https://www.mongodb.com/atlas).  
2. Whitelist your IP (or allow `0.0.0.0/0` during dev).  
3. Create a database user (username + password).  
4. Copy your **connection string** from Atlas:

`mongodb+srv://<username>:<password>@<cluster-name>.mongodb.net/<dbName>?retryWrites=true&w=majority`

---

### 2. Install Dependency
```bash
npm install mongodb
```

### 3. Basic Connection
```js
// db.js
import { MongoClient } from 'mongodb';
import dotenv from 'dotenv';

dotenv.config();

const uri = process.env.MONGO_URI; // stored in .env
const client = new MongoClient(uri);

export async function connectDB() {
  try {
    await client.connect();
    console.log('✅ Connected to MongoDB Atlas');

    return client.db(); // return the default db
  } catch (err) {
    console.error('❌ MongoDB connection error:', err.message);
    process.exit(1);
  }
}
```

### 4. Using It in Your App
```js
// app.js
import express from 'express';
import { connectDB } from './db.js';

const app = express();
app.use(express.json());

let db;

app.get('/', (req, res) => {
  res.send('API is running with raw MongoDB Atlas!');
});

app.get('/notes', async (req, res) => {
  const notes = await db.collection('notes').find().toArray();
  res.json(notes);
});

app.post('/notes', async (req, res) => {
  const note = req.body;
  await db.collection('notes').insertOne(note);
  res.json(note);
});

const PORT = 3000;

connectDB().then(database => {
  db = database;
  app.listen(PORT, () => console.log(`Server running at http://localhost:${PORT}`));
});
```

### 5. Environment Variables
Create a .env file:
`MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/mydb`

### 6. Quick Recap
* Use npm install mongodb.
* Create a MongoClient with your Atlas URI.
* Call client.db() to get your database.
* Use db.collection('name') for CRUD operations.

### 6. CRUD Cheatsheet (Raw Driver)
Assume:
`const notes = db.collection('notes');`

****Create
```js
await notes.insertOne({ title: "First Note", body: "Hello Atlas!" });
await notes.insertMany([
  { title: "Second", body: "More text" },
  { title: "Third", body: "Even more text" }
]);
```

**Read**
```js
const all = await notes.find().toArray(); // all docs
const one = await notes.findOne({ title: "First Note" }); // single doc
const filtered = await notes.find({ body: /text/ }).toArray(); // regex search
```

**Update**
```js
await notes.updateOne(
  { title: "First Note" },
  { $set: { body: "Updated body text" } }
);

await notes.updateMany(
  { body: /text/ },
  { $set: { tag: "updated" } }
);
```

**Delete**
```js
await notes.deleteOne({ title: "Third" });
await notes.deleteMany({ tag: "updated" });
```