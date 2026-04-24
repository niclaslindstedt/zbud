# Configuration

zbud is configured through environment variables. You can set them in a `.env`
file at the repo root — the CLI loads it on startup.

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `ZBUD_LEDGER` | `ledger.jsonl` | Path to the JSONL ledger file read by `compile` |
| `ZBUD_OUTPUT` | `dist/state.json` | Path where the compiled snapshot is written |
| `ZBUD_PORT` | `3000` | Port for the development server (`npm start`) |

## Example `.env`

```dotenv
ZBUD_LEDGER=~/finances/2024.jsonl
ZBUD_OUTPUT=dist/state.json
ZBUD_PORT=3000
```

## Entry schema

Each line of the ledger is a JSON object. The `type` field is required; all
other fields depend on the entry type.

### `income`

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | `"income"` | yes | Entry discriminant |
| `amount` | number | yes | Positive amount in `currency` units |
| `currency` | string | yes | ISO 4217 currency code, e.g. `"USD"` |
| `date` | string | yes | ISO 8601 date, e.g. `"2024-01-01"` |
| `note` | string | no | Free-text description |

### `expense`

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | `"expense"` | yes | Entry discriminant |
| `amount` | number | yes | Positive amount (stored as negative in compiled state) |
| `currency` | string | yes | ISO 4217 currency code |
| `date` | string | yes | ISO 8601 date |
| `note` | string | no | Free-text description |

Additional entry types (loans, accounts, categories) can be appended using the
same open-schema approach — unknown `type` values are passed through unchanged.
