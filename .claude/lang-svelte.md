# Svelte

Svelte 5 with runes. Supplements `.claude/lang-typescript.md`.

## Runes (Svelte 5)

Always use runes — never the legacy `$:` reactive declarations or `writable`/`readable` stores for new code.

| Need | Rune |
|---|---|
| Local reactive state | `$state()` |
| Derived value | `$derived()` |
| Side effect | `$effect()` |
| Component prop | `$props()` |
| Bindable prop | `$bindable()` |

```svelte
<script lang="ts">
  let count = $state(0);
  const doubled = $derived(count * 2);

  $effect(() => {
    console.log(count);
  });
</script>
```

## Props

Always destructure props via `$props()` at the top of `<script>`:

```svelte
<script lang="ts">
  const { label, onClick }: { label: string; onClick: () => void } = $props();
</script>
```

## Components

- One component per `.svelte` file. File name in `kebab-case`; the component is referenced by its import alias in `PascalCase`.
- Keep the `<script lang="ts">` block at the top, then template, then `<style>` last.
- Prefer Tailwind utility classes over `<style>` blocks. Use `<style>` only for styles that cannot be expressed in Tailwind.
- Use `flowbite-svelte` components as the base. Never reimplement what Flowbite already provides.

## Events

Svelte 5 uses plain callback props — not `createEventDispatcher`. Pass handlers as typed props:

```svelte
<script lang="ts">
  const { onSelect }: { onSelect: (id: string) => void } = $props();
</script>

<button onclick={() => onSelect(id)}>Select</button>
```

## Stores (legacy interop only)

Use Svelte stores only when integrating with third-party libraries that require them. For all new state, use `$state` / `$derived`.

## TypeScript

- Always use `lang="ts"` on `<script>`.
- Prop types must be explicit — do not rely on inference for public component APIs.

## Testing

- Framework: **Vitest** + `@testing-library/svelte`.
- Mount components with `render`; query with accessible roles and labels.
- Test behaviour from the outside — do not inspect internal `$state` values directly.
