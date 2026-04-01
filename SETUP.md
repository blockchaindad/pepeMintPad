# Sus Frogs Mint Pad — Setup & Configuration

This document covers everything you need to configure and run the Sus Frogs mint pad locally or on a server.

---

## Files Overview

| File | Purpose |
|------|---------|
| `index.html` | Splash page — wallet connect |
| `mint.html` | Mint portal — wallet details & minting |
| `app.css` | Shared stylesheet |

---

## 1. Running Locally

The mint pad is plain HTML/CSS/JS — no build step required.

**Option A — Open directly in browser**

Just open `index.html` in your browser. The Peppool wallet extension must be installed in that browser.

**Option B — Local HTTP server (recommended)**

Some browsers block certain APIs when opening files directly from disk. Serve the folder with any static server:

```bash
# Python (built-in)
cd /path/to/MintPad
python3 -m http.server 8080

# Node.js (if installed)
npx serve .
```

Then open `http://localhost:8080` in your browser.

---

## 2. Peppool Wallet

Users must have the **Peppool Wallet** browser extension installed. The mint pad uses the WBIP004 injected provider standard — no API key or configuration is needed on your end.

- The extension injects itself into `window.wbip_providers`
- The splash page detects it automatically
- If the extension is not found, users see an install prompt

---

## 3. Configuring the ordpep API (Balance Display)

Balance on the mint page is fetched from your running `ordpep server`. Open `mint.html` and find the `CONFIG` block near the bottom of the `<script>` tag:

```javascript
const CONFIG = {
  ORDPEP_API: 'http://127.0.0.1:3080',
  WHITELIST: [],
};
```

Change `ORDPEP_API` to match wherever your ordpep server is running:

```javascript
// Local development (default)
ORDPEP_API: 'http://127.0.0.1:3080',

// Remote server
ORDPEP_API: 'https://your-ordpep-server.example.com',
```

**Starting ordpep server:**

```bash
ordpep server --http-port 3080
```

If the ordpep server is unreachable, the balance display will fall back to `N/A (ordpep API unreachable)` — the rest of the page still works normally.

> **Note:** Never expose your Pepecoin Core RPC port to the public internet. Only the `ordpep server` port (default 3080) needs to be publicly accessible if you are hosting remotely.

---

## 4. Configuring the Whitelist

Open `mint.html`, find the `CONFIG` block, and add whitelisted Pepecoin addresses to the `WHITELIST` array:

```javascript
WHITELIST: [
  'PYourFirstWhitelistedAddress...',
  'PYourSecondWhitelistedAddress...',
],
```

The whitelist check runs client-side against this array. For a production drop with a large or private whitelist, replace the `checkWhitelist()` function in `mint.html` with a backend API call instead:

```javascript
// Example: replace checkWhitelist() with a fetch to your backend
async function checkWhitelist(address) {
  const res = await fetch(`https://your-api.example.com/whitelist/${address}`);
  const { listed } = await res.json();
  return {
    listed,
    label: listed ? '✓ Whitelisted' : '✗ Not Whitelisted',
  };
}
```

---

## 5. Deploying to a Server

The mint pad is fully static — upload the three files (`index.html`, `mint.html`, `app.css`) to any static host:

- **Nginx / Apache** — drop files into your web root
- **GitHub Pages** — push to a `gh-pages` branch
- **Netlify / Vercel / Cloudflare Pages** — drag-and-drop or connect your repo

If your ordpep server is on the same machine, make sure port 3080 (or whichever you configured) is open in your firewall and accessible from the browser.

**CORS:** If your ordpep server and mint pad are on different origins, you may need to enable CORS on the ordpep server so the browser can fetch balance data. Add the appropriate `Access-Control-Allow-Origin` header in your reverse proxy (nginx/Caddy).

---

## 6. My Sus Frogs Button

The **My Sus Frogs** button on the mint page is currently disabled and marked "COMING SOON". It is intended to show a user's minted inscriptions once minting is live.

To activate it, wire it up to the ordpep API:

```javascript
// Fetch inscriptions owned by the connected address
const res = await fetch(
  `${CONFIG.ORDPEP_API}/address/${address}`,
  { headers: { 'Accept': 'application/json' } }
);
const data = await res.json();
// data.inscriptions contains the list
```

See `MINT_PAD_GUIDE.md` and `API_AND_CLI.md` for full API reference.

---

## 7. Minting

There is no HTTP mint endpoint in ordpep — minting requires running `ordpep wallet inscribe` on a machine with:

- Pepecoin Core running with `-txindex`
- A synced ordpep index
- An `ordpep` wallet funded with PEP

See `MINT_PAD_GUIDE.md §4` and `§5` for the full minting workflow and how to integrate it into a backend service.

---

## Quick Checklist

- [ ] Peppool Wallet extension installed in browser
- [ ] `ordpep server` running and `ORDPEP_API` set correctly in `mint.html`
- [ ] Whitelist populated in `CONFIG.WHITELIST` (or backend API wired up)
- [ ] Files served over HTTP (not opened as `file://`)
- [ ] Pepecoin Core RPC **not** exposed to the public internet
