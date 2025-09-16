**BLUF:**  *Stateless means the server doesn’t remember session state; it trusts the JWT itself as proof of authentication.*

In the context of **JWT (JSON Web Tokens)**, *stateless* means that the **server does not keep session data in memory or in a database** to remember which users are logged in. Instead, all the information needed to identify and authorize the user is encoded inside the token itself.

---

## 🔍 Breakdown

### Traditional *stateful* sessions
- Server issues a **session ID** when you log in.
- That ID is stored in memory or a session store (Redis, DB, etc.).
- Each request sends the session ID (via cookie).
- Server looks up the ID → retrieves user session data → processes request.
- **Downside:** Server must maintain a session store and scale it across multiple servers.

### *Stateless* with JWT
- Server issues a **signed token** after login.
- The token contains claims (e.g., `userId`, `role`, `exp`) and is cryptographically signed.
- Client sends this token with every request (usually in the `Authorization: Bearer <token>` header).
- Server verifies the signature and extracts claims — no need to query a session store.
- **Upside:** No session storage required → easier horizontal scaling.

---

## ✅ Key Implications
- **Scalability:** Multiple servers can handle requests without syncing session data.
- **Self-contained:** Token includes both identity and authorization info.
- **Expiry:** Tokens must have an `exp` claim, since the server can’t “log out” a user by deleting state.
- **Revocation:** Harder than stateful sessions; usually requires token blacklists or short lifetimes + refresh tokens.

---

<img width="700" alt="image" src="https://github.com/user-attachments/assets/35cbe71c-3d37-4b7d-bdc7-b6f76804be93" />
