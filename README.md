# Zano PayLink

Generate **shareable payment links** and **QR codes** for Zano ($ZANO).

Enter a wallet address or `@alias`, optional amount and comment — get a `zano:` deep link that opens directly in the Zano wallet.

## Features

- Address or `@alias` support
- Optional amount & comment
- Instant QR code generation
- One-click copy link
- Fully client-side (no server, no data collection)
- Dark Zano-themed UI

## How to Use

1. Open the page (GitHub Pages or local `index.html`)
2. Enter recipient address or alias
3. Optionally set amount and comment
4. Click **Generate Payment Link**
5. Share the link or QR code

The generated link follows the official Zano URI scheme:

```
zano:action=send&address=...&amount=1.5&comment=Coffee
```

## GitHub Pages

Enable Pages in repository settings (main branch / root) to get a live URL:

`https://onuryrtc.github.io/zano-paylink/`

## Ecosystem Contribution

Created as a practical payment tool for the Zano community and Zano Quest.

---

**Zano** — Privacy by default | [zano.org](https://zano.org)
