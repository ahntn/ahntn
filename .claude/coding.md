# Coding conventions

## Function parameters

Do not destructure objects or arrays directly in function parameters. Accept a named parameter, then destructure at the beginning of the function body. Applies to all functions — components, hooks, utilities, methods, callbacks.

```ts
// ✗
function greet({ name, age }: User) {}

// ✓
function greet(user: User) {
  const { name, age } = user;
}
```

## Control flow braces

Always use curly braces for `if`, `else`, `for`, `for...of`, `for...in`, `while`, `do...while`. Never omit braces, even for a single statement.

```ts
// ✗
if (ok) return;

// ✓
if (ok) {
  return;
}
```

## Naming

| Thing | Convention |
|---|---|
| Variables, functions | `camelCase` |
| Classes, components, types, interfaces | `PascalCase` |
| Constants (module-level, truly immutable) | `SCREAMING_SNAKE_CASE` |
| File names | `kebab-case` |
| Boolean variables / props | `is*`, `has*`, `can*`, `should*` prefix |

## TypeScript

- Enable `strict: true` in `tsconfig.json`. Never disable it per-file.
- Avoid `any`. Use `unknown` and narrow, or define a proper type.
- Prefer `type` for object shapes and union/intersection types. Use `interface` only when declaration merging is intentional.
- Do not use non-null assertion (`!`) without a comment explaining why it is safe.

## General

- No magic numbers or strings — extract to named constants.
- Prefer `const` over `let`. Never use `var`.
- Prefer early returns over nested conditionals.
- Functions should do one thing. Keep them under ~50 lines.
