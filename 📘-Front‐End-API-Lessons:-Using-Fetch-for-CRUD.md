# Lesson 1: Intro to Fetch  

**Goal:** Understand how to make a GET request and handle JSON.  

```javascript
// GET all users
fetch("http://localhost:3000/api/users")
  .then(response => response.json())
  .then(data => {
    console.log("Users:", data);
    document.getElementById("output").innerText = JSON.stringify(data, null, 2);
  })
  .catch(error => console.error("Error:", error));
```

## 🔑 Key Points:
- `fetch(url)` returns a promise.
- Must call `.json()` to parse.
- Show how to display data dynamically in the DOM.

# Lesson 2: POST (Create)
**Goal:** Send JSON to create a new record.

```js
// POST new user
const newUser = { name: "Alice", email: "alice@example.com" };

fetch("http://localhost:3000/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(newUser)
})
  .then(res => res.json())
  .then(data => console.log("Created:", data))
  .catch(err => console.error("Error:", err));
```

## 🔑 Key Points:
- Always set `headers: { "Content-Type": "application/json" }`.
- Use body: `JSON.stringify(obj)`.
- Show how server responds with created record (and maybe _id).

# Lesson 3: PUT/PATCH (Update)
**Goal:** Update an existing record by ID.

```js
// PUT update user
const updatedUser = { name: "Alice Smith" };

fetch("http://localhost:3000/api/users/12345", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(updatedUser)
})
  .then(res => res.json())
  .then(data => console.log("Updated:", data))
  .catch(err => console.error("Error:", err));
```

### 🔑 Key Points:
- Route includes ID parameter.
- PUT = replace, PATCH = modify fields.
- Show a simple form → update.

## Lesson 4: DELETE
Goal: Remove an item from DB.

```js
// DELETE user
fetch("http://localhost:3000/api/users/12345", {
  method: "DELETE"
})
  .then(res => res.json())
  .then(data => console.log("Deleted:", data))
  .catch(err => console.error("Error:", err));
```

🔑 Key Points:
- Confirm before deleting in UI.
- Show success/failure message in DOM.

