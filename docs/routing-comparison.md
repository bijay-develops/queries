# Express Routing: `express.Router()` vs `app.route()` vs Normal `app.METHOD`

Note: The correct API is `express.Router()`, not `express.Routing()`.

## Quick Summary

| Approach | Purpose | Best For | Path Scope | Mounting/Prefix | Middleware Scope | Typical Location |
|---|---|---|---|---|---|---|
| `express.Router()` | Modular, mountable mini-apps | Feature modules, API versioning | Many paths under a common prefix | Yes, via `app.use('/prefix', router)` | Router-level (scoped to the module) | `routes/users.js` + mount in `server.js` |
| `app.route(path)` | Chain multiple methods for one path | When `GET/PUT/DELETE` share the same path | Exactly one path | No | Per-path via `.all()` or per-method | Inline in `server.js` or small module |
| Normal `app.METHOD` | Direct route registration | Small apps or standalone endpoints | Any paths | No | Global/prefix via `app.use()` | Inline in `server.js` |

---

## Visuals (Mermaid)

### Normal routing (app.METHOD)
```mermaid
sequenceDiagram
  participant C as Client
  participant A as Express App
  participant H as Route Handler
  C->>A: GET /users/42
  A->>H: app.get('/users/:id', ...)
  H-->>A: Response
  A-->>C: 200 OK
```

### Chained methods on one path (app.route)
```mermaid
sequenceDiagram
  participant C as Client
  participant A as Express App
  participant R as Route('/users/:id')
  participant H as Method Handler
  C->>A: PUT /users/42
  A->>R: Match path '/users/:id'
  R->>H: .put(...) handler
  H-->>A: Response
  A-->>C: 200 OK
```

### Modular router with prefix (express.Router)
```mermaid
sequenceDiagram
  participant C as Client
  participant A as Express App
  participant R as Router('/users')
  participant H as Route Handler
  C->>A: GET /users/42
  A->>R: Forward (mounted at '/users')
  R->>H: router.get('/:id', ...)
  H-->>R: Response
  R-->>A: Response
  A-->>C: 200 OK
```

### Choosing the right approach
```mermaid
flowchart TD
  A[Define routes] --> B{Single path with\nmultiple methods?}
  B -- Yes --> R1[Use app.route then chain methods]
  B -- No --> C{Need modular grouping,\nprefix, or middleware scope?}
  C -- Yes --> R2[Use express.Router + app.use prefix]
  C -- No --> R3[Use app.METHOD]
  R1 --> D[Keep handlers together]
  R2 --> E[Encapsulate feature routes]
  R3 --> F[Simple and quick]
```

---

## Normal Routing (app.METHOD)
- Use: Small apps or quick endpoints.
- Pros: Simple, explicit, minimal ceremony.
- Cons: Can get cluttered at scale; harder to modularize.

Example (`server.js`):
```js
const express = require('express');
const app = express();

app.get('/users', (req, res) => res.send('List users'));
app.post('/users', (req, res) => res.send('Create user'));
app.get('/users/:id', (req, res) => res.send(`Get user ${req.params.id}`));

app.listen(3000, () => console.log('Server running on 3000'));
```

Middleware: Use `app.use()` globally or by prefix.

---

## `app.route(path)`
- Use: Multiple methods for the same exact path; avoids repeating the path string.
- Pros: Chains methods cleanly; keeps related handlers together.
- Cons: Not modular by itself; no prefix grouping.

Example:
```js
app.route('/users/:id')
  .get((req, res) => res.send(`Get ${req.params.id}`))
  .put((req, res) => res.send(`Update ${req.params.id}`))
  .delete((req, res) => res.send(`Delete ${req.params.id}`));
```

Shared middleware for the path via `.all()`:
```js
app.route('/report')
  .all((req, res, next) => { /* auth */ next(); })
  .get((req, res) => res.send('Report'))
  .post((req, res) => res.send('Create report'));
```

---

## `express.Router()`
- Use: Modularizing features (users, posts), scoping middleware, and mounting under a prefix.
- Pros: Encapsulation, reusability, testability; attach middleware to a route group; mount at prefixes.
- Cons: Slightly more setup; need to remember `app.use()` mounting and order.

Example (feature module):

`routes/users.js`
```js
const express = require('express');
const router = express.Router();

// Router-level middleware (applies to all /users/* routes)
router.use((req, res, next) => { /* users module auth/logging */ next(); });

router.get('/', (req, res) => res.send('Users index'));
router.post('/', (req, res) => res.send('Create user'));
router.get('/:id', (req, res) => res.send(`User ${req.params.id}`));

module.exports = router;
```

`server.js`
```js
const express = require('express');
const app = express();
const usersRouter = require('./routes/users');

app.use('/users', usersRouter); // All routes mounted under /users

app.listen(3000, () => console.log('Server running on 3000'));
```

Advanced: Nested routers with shared params
```js
const posts = express.Router({ mergeParams: true });
posts.get('/:postId', (req, res) =>
  res.send(`User ${req.params.userId}, Post ${req.params.postId}`)
);

const users = express.Router();
users.use('/:userId/posts', posts);
app.use('/users', users);
```

---

## When To Use What
- Normal `app.METHOD`: Small apps, quick endpoints, prototypes.
- `app.route(path)`: Multiple HTTP methods for a single path; keep handlers colocated.
- `express.Router()`: Real-world apps: feature modules, API versioning, prefix-based grouping, router-level middleware, and testable route bundles.

## Middleware Scoping Cheatsheet
- Global/prefix: `app.use('/users', auth, usersRouter)`
- Router-level: `router.use(auth)` applies to everything inside that module.
- Route-level: `app.route('/path').all(auth).get(...).post(...)` for a single path.
