# zbud

> A React budget app backed by an append-only JSONL ledger, with a compile step that folds all entries into current state.

## Synopsis

```
zbud [OPTIONS] [COMMAND]
```

## Description

`zbud` manages a personal budget stored as an append-only JSONL ledger. Each
entry is a JSON object on its own line. The `compile` command folds the entire
log into a snapshot (`dist/state.json`) that the React UI renders. Because
nothing is ever mutated, the full history is always auditable.

## Subcommands

| Command | Description |
|---|---|
| `compile <file>` | Fold `<file>` into a compiled snapshot at `$ZBUD_OUTPUT`. |
| `add <type>` | Append a new entry to `$ZBUD_LEDGER`. |
| `history <file>` | Print all entries in `<file>` in chronological order. |
| `help` | Show help text. |

## Flags

| Flag | Type | Default | Description |
|---|---|---|---|
| `--version` | bool | false | Print version and exit. |
| `--help`    | bool | false | Print help and exit. |

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `ZBUD_LEDGER` | `ledger.jsonl` | Default ledger file used by `add` and `history`. |
| `ZBUD_OUTPUT` | `dist/state.json` | Path written by `compile`. |
| `ZBUD_PORT`   | `3000` | Dev-server port for `npm start`. |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Generic error |
| 2 | Usage error |

## Examples

```sh
zbud --help
```

## See also

- `zbud commands`
- `zbud docs`