# How `ordpep wallet inscribe` uses your file path

This describes the path from the **file you pass on the command line** to **raw Pepecoin transactions** (P2SH / `scriptSig`, no SegWit), as implemented in this codebase.

## CLI

- Single file: `ordpep wallet inscribe <FILE>`  
  The positional argument is `Inscribe.file` (`src/subcommand/wallet/inscribe.rs`).

- Validation: `validate_files()` checks that `<FILE>` **exists** before building transactions.

## 1. Read the file and build an `Inscription`

`Inscription::from_file(chain, path)` (`src/inscriptions/inscription.rs`):

1. **`fs::read(path)`** — the entire file is read into memory as **`body`**.
2. **Size limit** — if the chain defines `inscription_content_size_limit()`, oversize content errors out.
3. **Content-Type** — `Media::content_type_for_path(path)` sets **`content_type`** from the path (e.g. extension).

The **path** determines **bytes** and **MIME type**; the payload is not streamed from disk later—all later steps use the in-memory `Inscription`.

## 2. Turn file bytes into inscription script data

`Inscription::get_inscription_script()` builds the **logical** inscription payload as a `Script`:

- Pushes **protocol id**, **chunk count**, **content-type**, then body in **`240`-byte chunks** with a **countdown** before each chunk (`inscription.rs`).

Optional **PRC-721 / parent tags** are appended from `tags` (e.g. `--parent`).

## 3. Split into batches that fit Pepecoin’s `scriptSig` limit

Pepecoin enforces a **~1650-byte `scriptSig`** standardness limit. The planner reserves overhead for **signature + redeem script** and caps **inscription payload per tx** at **`MAX_PAYLOAD_LEN` (1500)** (`src/subcommand/wallet/batch/plan.rs`).

`split_inscription_into_batches(&inscription)`:

- Starts from the full **`get_inscription_script()`** output.
- Splits it into **one `Script` per batch**, each batch staying under the payload budget so each **reveal** can fit in one `scriptSig`.

Large files therefore become **multiple reveal transactions**, chained on-chain.

## 4. P2SH lock scripts and transaction chain

`create_inscription_transactions` (`inscribe.rs`):

1. **`build_lock_scripts`** — one **P2SH lock** per batch (pubkey-based locking with redeem scripts).
2. **Commit transaction** — spends a **cardinal UTXO** (or `--satpoint`) and pays **postage + estimated reveal fees** to the **first** P2SH lock address (`TransactionBuilder::build_transaction_with_value`).
3. **Reveal chain** — for each batch, builds a **reveal tx** that spends the previous output (commit → first reveal → …). The **last** reveal pays to **`--destination`** (or default wallet address); intermediate outputs pay to the **next** lock script.

If `--parent` is set, the **first** reveal can add extra inputs/outputs for the parent UTXO (`parent_info` in `create_inscription_transactions`).

## 5. Signing and raw hex

- **Commit** is signed with **`LocalSigner::sign_transaction`**, serialized, and **`send_raw_transaction`** broadcasts it to Pepecoin Core.
- **Reveals** are signed in **`sign_reveal_chain`** using the built **redeem scripts** and partial scripts (P2SH unlock path).

For non–dry-run, metadata including **`commit_raw_hex`**, reveal chain, and file name / content type from **`self.file`** is stored in a **`RevealJob`** JSON under the wallet jobs directory for broadcast/tracking (`inscribe.rs`).

## Mental model

| Stage | Role of your file path |
|-------|-------------------------|
| Load | Path → bytes + content-type via `fs::read` + `Media::content_type_for_path` |
| Encode | Bytes → inscription script (240-byte chunks + tags) |
| Batch | Script → multiple P2SH batches under 1500-byte payload per reveal |
| Tx | Commit + chained reveals; raw hex broadcast / job file for reveals |

## References (this repo)

- `src/subcommand/wallet/inscribe.rs` — CLI, `from_file`, `create_inscription_transactions`, signing/broadcast/job
- `src/inscriptions/inscription.rs` — `from_file`, `get_inscription_script`
- `src/subcommand/wallet/batch/plan.rs` — `MAX_PAYLOAD_LEN`, `split_inscription_into_batches`, lock/reveal planning
