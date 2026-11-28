# Node.js

Supplements `.claude/lang-typescript.md`.

## Runtime

- Minimum Node.js LTS. Check `.nvmrc` at the project root and run `nvm use` before anything.
- Use ESM (`"type": "module"` in `package.json`, `.mjs` or `import`/`export`). Avoid CommonJS for new projects.

## Express 5

Current framework in use. Express 5 fully supports `async` route handlers — errors thrown or rejected promises propagate to the error handler automatically.

```ts
// ✓ — Express 5: errors propagate without try/catch
app.get('/users/:id', async (req, res) => {
  const { id } = req.params;
  const user = await db.users.findById(id);
  res.json(user);
});

// Error handler receives async errors automatically
app.use((err: Error, req, res, next) => {
  res.status(500).json({ error: err.message });
});
```

## Project structure

```
src/
  routes/       # one file per resource (users.ts, posts.ts)
  middleware/   # auth, logging, validation
  services/     # business logic, isolated from HTTP layer
  db/           # data access, queries
  types/        # shared TypeScript types
index.ts        # app setup and server start
```

Keep route handlers thin — delegate to `services/`. Services must not import from `routes/` or know about `req`/`res`.

## Middleware

- Apply middleware in order: logging → auth → body parsing → routes → error handler.
- Write middleware as typed functions: `(req: Request, res: Response, next: NextFunction) => void`.
- Never swallow errors in middleware — always call `next(err)` or send a response.

## Validation

- Validate all incoming request data (body, params, query) with **Zod** before it reaches a service.
- Reject invalid requests at the route layer, not inside services.

## Environment variables

- Load via `process.env`. Never hardcode secrets or config values.
- Validate required env vars at startup — fail fast rather than crashing mid-request.

## Error handling

- Express 5 catches async errors automatically — no need for `try/catch` in route handlers.
- Use a single centralized error handler middleware registered last.
- Return consistent error shapes: `{ error: string, code?: string }`.

## Testing

- Framework: **Vitest**.
- Use `supertest` to test routes end-to-end against the Express app.
- Test the HTTP contract (status codes, response shapes) — not internal service implementation.
- Use in-memory or test databases; do not hit production data sources in tests.
