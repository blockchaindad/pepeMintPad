# ordpep — HTTP API and CLI reference

This document lists the **HTTP routes** exposed by `ordpep server` and the **CLI commands** provided by the `ordpep` binary. It matches the codebase in this repository, which tracks upstream **[ord-pepecoin](https://github.com/mvdnbrk/ord-pepecoin)**.

For installation, configuration, and examples, see [README.md](./README.md).

---

## HTTP API (`ordpep server`)

Unless noted, routes are **GET**. Base URL is whatever you pass to `--http-port` / `--address` (for example `http://127.0.0.1:3080`).

### JSON vs HTML

Many routes return **HTML** in a browser and **JSON** when the client sends:

```http
Accept: application/json
```

Binary content (for example inscription media) is returned as-is from **`/content/...`** and related preview routes.

### Endpoints

| Method | Path | Notes |
|--------|------|--------|
| GET | `/` | Home / explorer |
| GET | `/status` | Index status (chain, height, inscriptions, etc.) |
| GET | `/blockcount` | Current block count |
| GET | `/update` | **Integration tests only** — returns `404` in normal builds |
| GET | `/address/{address}` | Inscriptions / outputs for an address |
| GET | `/block/{query}` | `query` is block height or 64-char block hash |
| GET | `/tx/{txid}` | Transaction |
| GET | `/input/{block}/{transaction}/{input}` | Input by block/tx index/input index |
| GET | `/output/{output}` | `output` is `txid:vout` |
| POST | `/outputs` | JSON body: array of outpoints; batch output lookup |
| GET | `/inscription/{inscription_id}` | Inscription |
| GET | `/inscriptions` | Inscriptions listing |
| POST | `/inscriptions` | JSON body: array of inscription IDs; batch inscription lookup |
| GET | `/inscriptions/{from}` | Inscriptions starting from id / pagination cursor |
| GET | `/inscriptions/block/{height}` | Inscriptions in block |
| GET | `/inscriptions/block/{height}/{page}` | Paginated |
| GET | `/content/{inscription_id}` | Raw inscription content |
| GET | `/preview/{inscription_id}` | Preview UI / payload for inscription |
| GET | `/children/{inscription_id}` | Child inscriptions |
| GET | `/children/{inscription_id}/{page}` | Paginated |
| GET | `/parents/{inscription_id}` | Parent inscriptions |
| GET | `/parents/{inscription_id}/{page}` | Paginated |
| GET | `/sat/{sat}` | Sat by number / notation |
| GET | `/ordinal/{sat}` | Ordinal view for sat |
| GET | `/range/{start}/{end}` | Sat range |
| GET | `/search` | Search (query param `query`) |
| GET | `/search/{query}` | Search by path segment |
| GET | `/feed.xml` | RSS feed |
| GET | `/rare.txt` | Rare sats text export |
| GET | `/favicon.ico` | Favicon |
| GET | `/static/{*path}` | Static assets |
| GET | `/install.sh` | Served install script |

---

## CLI (`ordpep`)

Global options apply before the subcommand (see `ordpep --help`). Common flags:

| Long flag | Purpose |
|-----------|---------|
| `--config` | Path to `ordpep.yaml` |
| `--config-dir` | Directory containing `ordpep.yaml` |
| `--data-dir` | ordpep data directory |
| `--index` | Path to `index.redb` |
| `--rpc-url` | Pepecoin Core RPC `host:port` |
| `--cookie-file` | RPC cookie file |
| `--pepecoin-data-dir` | Pepecoin Core datadir |
| `--chain` | `mainnet` (default), `testnet`, `signet`, `regtest` |
| `-t` / `--testnet`, `-s` / `--signet`, `--regtest` | Chain shortcuts |
| `--index-sats` | Track all sat locations (heavy) |
| `--first-inscription-height` | Skip scanning below height |
| `--height-limit` | Stop indexing at height |

Environment variables use the **`ORDPEP_`** prefix (see `src/settings.rs`), for example `ORDPEP_RPC_URL`, `ORDPEP_PEPECOIN_RPC_USERNAME`, `ORDPEP_PEPECOIN_RPC_PASSWORD`, `ORDPEP_COOKIE_FILE`, `ORDPEP_DATA_DIR`.

### Subcommands

| Command | Description |
|---------|-------------|
| `ordpep epochs` | List the first sat of each reward epoch (JSON) |
| `ordpep find <SAT>` | Find current satpoint for a sat |
| `ordpep index update` | Update the index to chain tip |
| `ordpep index compact` | Compact the index database |
| `ordpep index export` | Export index to TSV (`--tsv`, `--include-addresses`) |
| `ordpep info` | Index statistics (`--transactions` for extra detail) |
| `ordpep list <OUTPOINT>` | List sats in an output |
| `ordpep parse <OBJECT>` | Parse sat / inscription id / etc. from notation |
| `ordpep subsidy <HEIGHT>` | First sat and subsidy for block height |
| `ordpep traits <SAT>` | Sat traits (rarity, epoch, …) |
| `ordpep server` | Run explorer + API (see `ordpep server --help` for TLS/ACME/`--http-port`, `--address`, …) |
| `ordpep wallet …` | Wallet operations (below) |

### `ordpep wallet`

Global wallet flags: `--name`, `--no-sync`, `--server-url`.

| Command | Description |
|---------|-------------|
| `ordpep wallet create` | Create wallet |
| `ordpep wallet restore` | Restore from mnemonic |
| `ordpep wallet list` | List wallets |
| `ordpep wallet receive` | New receive address |
| `ordpep wallet addresses` | List addresses |
| `ordpep wallet balance` | Balance |
| `ordpep wallet inscriptions` | Inscriptions in wallet |
| `ordpep wallet outputs` | UTXOs (see `ordpep wallet outputs --help`) |
| `ordpep wallet sats` | Sats (see `ordpep wallet sats --help`) |
| `ordpep wallet send` | Send PEP / inscription / satpoint |
| `ordpep wallet inscribe` | Create inscription (incl. `--batch`) |
| `ordpep wallet transactions` | Transaction history |
| `ordpep wallet broadcast` | Broadcast reveal txs |

For flags and positional arguments, run `ordpep <subcommand> --help`.

---

## See also

- Upstream repository: [github.com/mvdnbrk/ord-pepecoin](https://github.com/mvdnbrk/ord-pepecoin)
- [README.md](./README.md) — requirements (`pepecoind` + `-txindex`), config file, authentication order
