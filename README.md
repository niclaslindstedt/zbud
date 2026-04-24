# zbud

A React budget app backed by an append-only JSONL ledger, with a compile step that folds all entries into current state.

[![CI](https://github.com/niclaslindstedt/zbud/actions/workflows/ci.yml/badge.svg)](https://github.com/niclaslindstedt/zbud/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Why?

- Append-only JSONL ledger — every change is a new line, nothing is ever mutated or deleted
- Compile command folds the log into a snapshot, making full history auditable at any point in time
- Starts with income and expense entries; the open entry schema lets you add loans, accounts, and categories later without breaking old data
- Plain-file storage means you own your data with no cloud dependency or database to manage
- React UI renders compiled state instantly, keeping the UI a pure projection of the ledger


## Prerequisites

- [Node.js](https://nodejs.org/) 24 LTS (see `.nvmrc`)
- npm 10+

## Install

```sh
git clone https://github.com/niclaslindstedt/zbud.git
cd zbud
npm install
make build
```

## Quick start

```sh
# 1. Create your ledger file
echo '{"type":"income","amount":3000,"currency":"USD","date":"2024-01-01","note":"salary"}' >> ledger.jsonl

# 2. Compile the ledger into a snapshot
node src/index.js compile ledger.jsonl

# 3. Start the UI (served from compiled output)
npm start
```

Open `http://localhost:3000` to see your budget.

## Usage

```
node src/index.js compile <ledger.jsonl>   # fold the ledger into current state
node src/index.js add <type> [options]     # append a new entry to the ledger
node src/index.js history <ledger.jsonl>   # print the full entry log
```

Each entry in the ledger is a self-contained JSON object on a single line.
The compile step is idempotent — run it after every change to refresh the UI.

## Configuration

| Key | Default | Description |
|---|---|---|
| `ZBUD_LEDGER` | `ledger.jsonl` | Path to the JSONL ledger file |
| `ZBUD_OUTPUT` | `dist/state.json` | Where the compiled snapshot is written |
| `ZBUD_PORT` | `3000` | Port for the dev server |

Environment variables can be set in a `.env` file at the repo root.

## Examples

See [`examples/`](examples/) for runnable demos.

## Troubleshooting

_Common failure modes and fixes._

## Documentation

- [Getting started](docs/getting-started.md)
- [Configuration](docs/configuration.md)
- [Architecture](docs/architecture.md)
- [Troubleshooting](docs/troubleshooting.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Licensed under [MIT](LICENSE).