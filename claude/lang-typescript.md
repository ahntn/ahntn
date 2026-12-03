# TypeScript / JavaScript

## Runtime and module system

- Target ES2022+ unless a project's `tsconfig.json` says otherwise.
- Prefer ESM (`"type": "module"` in `package.json`, `import`/`export`) over CommonJS. Use CJS only when a framework or tool requires it.
- Never mix `require()` and `import` in the same file.

## tsconfig

- `strict: true` is required. Never turn off individual strict flags to paper over type errors.
- `noUncheckedIndexedAccess: true` where possible — forces you to handle the case where an index returns `undefined`.
- `moduleResolution` should match the runtime: `"bundler"` for Vite/webpack projects, `"nodenext"` for Node.js with ESM.

## Types

- Do not use `any`. Use `unknown` and narrow, or model the type properly.
- Do not cast with `as T` to silence errors — fix the type instead. If a cast is unavoidable, leave a comment explaining why.
- Use `satisfies` to validate a value matches a type without widening it.
- Keep type definitions close to where they're used. Only promote to a shared types file when two or more modules need them.

## Async

- Always use `async`/`await` over raw `.then()` / `.catch()` chains.
- Never `await` inside a loop — use `Promise.all` for parallel work.
- Handle errors with `try`/`catch`; do not silently swallow them.

## Error handling

- Always throw `Error` objects (or subclasses), never strings or plain objects.
- In async functions, let errors propagate to the caller unless this layer is the right place to handle them.

## Exports

- Always use `export const X = (...) =>` for exported functions — never `export function X(...)`.
- Never use default exports. Every export must be named.

## Imports

- Group imports: external packages first, then internal modules, separated by a blank line.
- Use path aliases (e.g. `@/`) defined in `tsconfig.json` over long relative paths (`../../../`).

## React / component conventions

- One component per file. File name in `kebab-case`; the exported component name in `PascalCase`.
- Prefer function components. Never use class components.
- Keep components small — extract logic into custom hooks, not helpers inside the component file.
- Do not put side effects directly in render — use `useEffect`, or better, lift them out of components entirely.

## Testing

- Test file: `<name>.test.ts` / `<name>.spec.ts` co-located with the source file.
- Test behaviour, not implementation. Avoid testing private internals.
- Prefer real dependencies over mocks where fast and practical. Mock only at I/O boundaries.
