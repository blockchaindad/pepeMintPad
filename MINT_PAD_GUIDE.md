# Mint pad + HTTP API — integration guide

Use this document in another Cursor window (or any editor) while you build a **mint pad** or web UI around **ordpep**. It combines:

1. The **`ordpep server` HTTP API** — for reading chain/index state and inscription data from your frontend or backend.
2. **`ordpep wallet inscribe`** — how to create inscriptions (CLI only; there is no HTTP “mint” endpoint in ordpep).

Upstream project: [github.com/mvdnbrk/ord-pepecoin](https://github.com/mvdnbrk/ord-pepecoin).

**Related files in this repo**

| File | Contents |
|------|----------|
| [README.md](./README.md) | Install, `ordpep.yaml`, RPC auth, wallet overview |
| [API_AND_CLI.md](./API_AND_CLI.md) | Full HTTP + CLI reference |
| [inscribe.md](./inscribe.md) | How inscription txs are built internally (file → P2SH chain) |

---

## 1. Architecture: what is HTTP vs CLI

| Capability | Mechanism |
|------------|-----------|
| Explorer / JSON API (status, inscriptions, content, blocks, …) | **`ordpep server`** — `GET`/`POST` as below |
| Create inscriptions (“mint”) | **`ordpep wallet inscribe`** — **command line only** |

There is **no** `POST /mint` or similar on `ordpep server`. A mint pad therefore usually:

- **Reads** inscription status and media via **HTTP** (`ORD_API_BASE` → `http://127.0.0.1:3080` or your host).
- **Creates** inscriptions by running **`ordpep wallet inscribe`** on a machine that has the wallet + Pepecoin RPC (your **backend** worker, or the user’s **local** CLI).

See **§4** for integration patterns.

---

## 2. Run the HTTP API

```bash
ordpep server --http-port 3080
```

Point your app at the base URL you configured (example: `http://127.0.0.1:3080`). Keep **`ordpep index update`** caught up or rely on the server’s background indexer loop.

---

## 3. HTTP API reference (`ordpep server`)

Unless noted, routes are **GET**. Replace the host/port with yours.

### JSON responses

Send:

```http
Accept: application/json
```

Many routes return **HTML** without that header and **JSON** with it. Raw bytes for media come from `/content/...` regardless.

### Endpoints

| Method | Path | Notes |
|--------|------|--------|
| GET | `/` | Explorer home |
| GET | `/status` | Chain, index height, inscription count, etc. |
| GET | `/blockcount` | Block count |
| GET | `/update` | **Not for production** — `404` unless integration-test build |
| GET | `/address/{address}` | Inscriptions / outputs for an address |
| GET | `/block/{query}` | Height or 64-char block hash |
| GET | `/tx/{txid}` | Transaction |
| GET | `/input/{block}/{transaction}/{input}` | Input |
| GET | `/output/{output}` | `txid:vout` |
| POST | `/outputs` | Body: JSON array of outpoints — batch output lookup |
| GET | `/inscription/{inscription_id}` | Inscription metadata |
| GET | `/inscriptions` | Listing |
| POST | `/inscriptions` | Body: JSON array of inscription IDs — batch lookup |
| GET | `/inscriptions/{from}` | Pagination / cursor |
| GET | `/inscriptions/block/{height}` | Inscriptions in block |
| GET | `/inscriptions/block/{height}/{page}` | Paginated |
| GET | `/content/{inscription_id}` | **Raw inscription content** (image/file bytes) |
| GET | `/preview/{inscription_id}` | Preview |
| GET | `/children/{inscription_id}` | Children |
| GET | `/children/{inscription_id}/{page}` | Paginated |
| GET | `/parents/{inscription_id}` | Parents |
| GET | `/parents/{inscription_id}/{page}` | Paginated |
| GET | `/sat/{sat}` | Sat |
| GET | `/ordinal/{sat}` | Ordinal view |
| GET | `/range/{start}/{end}` | Sat range |
| GET | `/search` | Query param `query` |
| GET | `/search/{query}` | Path search |
| GET | `/feed.xml` | RSS |
| GET | `/rare.txt` | Rare sats export |
| GET | `/favicon.ico` | Favicon |
| GET | `/static/{*path}` | Static assets |
| GET | `/install.sh` | Install script |

### Example calls (mint pad / dashboard)

```bash
# Indexer health and tip
curl -s -H "Accept: application/json" http://127.0.0.1:3080/status

# Inscription JSON
curl -s -H "Accept: application/json" http://127.0.0.1:3080/inscription/<INSCRIPTION_ID>

# Raw file (save or stream in browser)
curl -s -o artifact.bin http://127.0.0.1:3080/content/<INSCRIPTION_ID>

# Block count (plain text body)
curl -s http://127.0.0.1:3080/blockcount
```

---

## 4. Building a mint pad: how HTTP + `wallet inscribe` fit together

### A. Read-only mint gallery (frontend only)

- Use **`fetch`** / axios to `GET /status`, `/inscriptions`, `/inscription/...`, `/content/...` with `Accept: application/json` where applicable.
- No `ordpep` binary in the browser.

### B. “Mint” from your website (typical production pattern)

1. User uploads a file in the browser → your **backend** receives it.
2. Backend writes a temp file and runs **`ordpep wallet inscribe /tmp/...`** (subprocess), **or** enqueues a job for a **worker** that runs the same command.
3. Requirements on that machine: **Pepecoin Core** (RPC), **synced index**, **`ordpep.yaml`**, and a **`ordpep` wallet** with PEP for fees and cardinal UTXOs. This is **custodial** if the wallet is yours.
4. After broadcast, your UI can poll **`GET /inscription/{id}`** or **`/status`** on your public `ordpep server` URL.

### C. Non-custodial / user runs ordpep locally

- The website **cannot** call `ordpep` inside the user’s browser.
- Options: show **copy-paste CLI** instructions, or a **desktop helper** that runs `ordpep` locally and talks to your site.

### D. Wallet commands and `ordpep server`

Some wallet subcommands use **`--server-url`** so the wallet talks to your running **`ordpep server`** for index data (must match your `server` / `http_port` config). Inscribe still executes locally and uses Pepecoin RPC for broadcast.

---

## 5. `ordpep wallet inscribe` — full usage

### Prerequisites

1. **Pepecoin Core** running with **`-txindex`**, RPC reachable (see [README.md](./README.md) / `ordpep.yaml`).
2. **Index** built: `ordpep index update` (or keep `ordpep server` running so it keeps updating).
3. **`ordpep wallet create`** (or `restore`) once; fund the wallet with **PEP** and **cardinal UTXOs** for fees and the sat you inscribe onto.

### Basic commands

```bash
# Single file (path to image or any supported content)
ordpep wallet inscribe /path/to/file.png

# Simulate without signing/broadcast
ordpep wallet inscribe --dry-run /path/to/file.png

# Optional: named wallet (default name is ordpep)
ordpep wallet --name mywallet inscribe /path/to/file.png
```

### Useful flags (single-file mode)

| Flag | Purpose |
|------|---------|
| `--satpoint <SATPOINT>` | Inscribe a specific sat (otherwise picks a cardinal UTXO). |
| `--fee-rate <FEE_RATE>` | Reveal fee rate (sat/vB). Chain default on mainnet is high — run `ordpep wallet inscribe --help`. |
| `--commit-fee-rate <RATE>` | Commit tx fee rate; defaults to `--fee-rate` if omitted. |
| `--destination <ADDRESS>` | Send inscription output to this address (default: wallet receive address). |
| `--postage <SATS>` | Postage in sats (default **100000** in chain defaults). |
| `--dry-run` / `--dryrun` | Build txs but do not sign or broadcast. |
| `--no-limit` | Allow very large txs (nonstandard on network — expert only). |
| `--no-backup` | Skip recovery key backup prompt where applicable. |
| `--parent <INSCRIPTION_ID>` | Child inscription; parent must sit in wallet. |

Global wallet flags (before `inscribe`):

| Flag | Purpose |
|------|---------|
| `--name <NAME>` | Wallet name. |
| `--no-sync` | Skip index sync before command (advanced). |
| `--server-url <URL>` | **`http://127.0.0.1:3080`** (or your ordpep server) for index-backed wallet operations. |

### Batch mint (multiple files)

```bash
ordpep wallet inscribe --batch /path/to/batch.yaml
```

Example `batch.yaml`:

```yaml
inscriptions:
  - file: first.png
  - file: second.txt
    destination: "Pxxxxxxxx..."   # optional Pepecoin address
```

Paths under `file:` are relative to the YAML file’s directory.

### After inscribe

- JSON on stdout includes commit/reveal txids and inscription id when successful.
- Large payloads may create **multiple chained reveal txs** (P2SH `script_sig`; see [inscribe.md](./inscribe.md)).
- If reveals are deferred, follow project docs / `ordpep wallet broadcast` as needed.

### Configuration

Use the same **`ordpep.yaml`** (or `ORDPEP_*` env vars) as for `index`/`server`: **RPC URL**, auth, **`data_dir`**, optional **`server_url`** for wallet.

---

## 6. Checklist for your mint pad project

- [ ] **`ordpep server`** URL for **read** API (`/status`, `/inscription`, `/content`, …).
- [ ] **Mint path**: who runs **`ordpep wallet inscribe`** (your server vs user CLI).
- [ ] **RPC + wallet + funds** on the machine that inscribes.
- [ ] **Security**: never expose Pepecoin RPC to the public internet; authenticate mint backend routes.

---

## 7. See also

- [README.md](./README.md) — installation, `ordpep.yaml`, JSON API examples
- [API_AND_CLI.md](./API_AND_CLI.md) — all global CLI flags and subcommands
- [inscribe.md](./inscribe.md) — transaction structure (commit + reveal chain)
- [docs/prc-721.md](./docs/prc-721.md) — PRC-721 envelope details
