# Architecture of zbud

## Module layout

```
src/
  index.js        # CLI entry point — parses commands, dispatches to handlers
  compiler.js     # compile command: reads ledger, folds entries, writes snapshot
  types.js        # shared entry-type definitions and compiled-state schema
  output.js       # snapshot serialisation helpers
  ui/             # React application — components, hooks, styles
    App.jsx
    ...
dist/
  state.json      # compiled snapshot (git-ignored; generated at build/runtime)
tests/
  compiler_test.js
  types_test.js
```

## Data flow

```
ledger.jsonl  →  compiler (src/compiler.js)  →  dist/state.json  →  React UI
```

The ledger is the sole source of truth. The compiler is a pure fold: it reads
every line in order, applies the entry to an accumulator, and serialises the
final value. The React app imports `dist/state.json` at startup and renders it
— it has no knowledge of the raw ledger and performs no computation.

## Dependency direction

```
tests/  →  src/compiler.js, src/types.js   (import for assertions)
src/ui/ →  src/types.js                    (shared entry shapes)
src/compiler.js  →  src/types.js, src/output.js
```

The React UI must not import from the CLI layer (`index.js`, `compiler.js`).
The CLI must not import from `src/ui/`. Violations of this boundary are caught
by the linter.

## Key data types

| Type | Where defined | Description |
|---|---|---|
| `Entry` | `src/types.js` | Union of all ledger entry shapes |
| `CompiledState` | `src/types.js` | Top-level snapshot object written by the compiler |
| `Balance` | `src/types.js` | Currency-keyed running total |

## Cross-cutting concerns

- **No mutation** — the compiler never modifies the ledger; it only appends
  to `dist/state.json` on each run.
- **Idempotency** — compiling the same ledger twice produces identical output.
- **Forward compatibility** — unknown entry fields are passed through unchanged,
  so older compiled snapshots remain valid after new field types are added.
