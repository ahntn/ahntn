# React

Supplements `.claude/lang-typescript.md`. React 18 with function components throughout.

## Components

- One component per file. File name in `kebab-case`; the exported component in `PascalCase`.
- Always use `export const MyComponent = (props: Props) =>` — never `export function` or default exports.
- Never use class components.
- Keep components focused — if a component needs more than ~3 hooks or its JSX exceeds a screen, extract.
- Co-locate related files: `user-card.tsx`, `user-card.test.tsx`, `user-card.module.css` (if any) in the same folder.

## State

- Prefer `useState` for local UI state.
- Lift state only as far as needed — do not reach for global state until local state genuinely cannot serve.
- For complex local state with multiple sub-values that change together, use `useReducer`.
- Server state (fetched data) lives in **TanStack Query** — do not duplicate it in `useState`.

## Data fetching — TanStack Query v5

- Wrap all server data in `useQuery` / `useMutation`. Do not `fetch` directly inside components.
- Define query keys as typed constants, not inline strings.
- Handle `isPending`, `isError` states explicitly — never assume data is always present.
- Use `useMutation` for writes; call `queryClient.invalidateQueries` on success to keep the cache fresh.

## Routing — React Router v5

- Define routes centrally, not scattered across components.
- Use `useHistory` / `useParams` / `useLocation` hooks — not `withRouter` HOCs.
- Lazy-load heavy route components with `React.lazy` + `Suspense`.

## State machines — XState v5

- Use XState for flows with explicit states and transitions (multi-step forms, async workflows, complex UI modes).
- Do not use XState for simple boolean toggles or single-value state.
- Keep machine definitions in separate `*.machine.ts` files, not inside component files.
- Use `useActor` from `@xstate/react` to connect a machine to a component.

## Forms and validation

- Use **Zod** for schema definition and validation.
- Pair Zod with Formik (`validationSchema`) or React Hook Form (`zodResolver`).
- Never write manual field-by-field validation logic.

## Hooks

- Extract any logic used in more than one component into a custom hook (`use*`).
- Custom hooks live in a `hooks/` directory next to the components that use them.
- Never call hooks conditionally or inside loops.

## Side effects

- Keep `useEffect` deps arrays accurate — do not suppress ESLint warnings.
- Prefer event handlers over effects for user-triggered side effects.
- Use `useEffect` only for synchronising with external systems (subscriptions, timers, DOM mutations).

## Testing

- Framework: **Vitest** + `@testing-library/react`.
- Render components with `render` from Testing Library; query with accessible roles and labels, not CSS selectors or test IDs.
- Use `userEvent` over `fireEvent` — it simulates realistic user interaction.
- Mock network calls with **MSW** (Mock Service Worker), not by mocking `fetch` or `axios` directly.
- Do not test implementation details (internal state, refs, private methods).
