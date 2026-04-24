# Getting started with zbud

> A React budget app backed by an append-only JSONL ledger, with a compile step that folds all entries into current state.

## Install

```sh
git clone https://github.com/niclaslindstedt/zbud.git
cd zbud
npm install
make build
```

Requires Node.js 24 LTS (use `nvm use` if you have nvm installed).

## First run

### 1. Create a ledger file

The ledger is a plain text file where every line is a JSON entry. Start with a
couple of income and expense records:

```sh
cat > ledger.jsonl <<'EOF'
{"type":"income","amount":4500,"currency":"USD","date":"2024-01-01","note":"salary"}
{"type":"expense","amount":1200,"currency":"USD","date":"2024-01-05","note":"rent"}
{"type":"expense","amount":85,"currency":"USD","date":"2024-01-08","note":"groceries"}
EOF
```

The schema is intentionally open: any extra fields you include are preserved in
the ledger and passed through to the compiled state, so you can start simple
and add richness (categories, accounts, tags) without migrating old data.

### 2. Compile the ledger

```sh
node src/index.js compile ledger.jsonl
```

This folds every entry from top to bottom into a current-state snapshot and
writes it to `dist/state.json`. Run it again whenever you add entries — it is
fully idempotent.

### 3. Open the UI

```sh
npm start
```

Open `http://localhost:3000`. The React app loads `dist/state.json` and renders
your income, expenses, and running balance. No server, no database — the UI is
a pure projection of the compiled snapshot.

### 4. Add a new entry

Entries are always appended, never edited:

```sh
echo '{"type":"expense","amount":12.50,"currency":"USD","date":"2024-01-10","note":"coffee"}' >> ledger.jsonl
node src/index.js compile ledger.jsonl
```

Reload the browser to see the updated balance.

## Next steps

- [Configuration reference](configuration.md) — ledger path, output path, port
- [Architecture overview](architecture.md) — how the compiler and UI relate
- [Troubleshooting](troubleshooting.md) — common problems and fixes
