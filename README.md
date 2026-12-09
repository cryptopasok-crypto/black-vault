# Black Vault

Private, local-first wealth tracker. Wealth in freedom. Hidden in black.

Everything you enter stays encrypted in your own browser. No account, no email, no server that knows you.

## Files

- `index.html` – the whole app
- `manifest.webmanifest`, `icon-*.png` – so it installs like an app
- `sw.js` – keeps the app working offline (caches only the app's own files)

## Put it online (free)

Any static host works. Two easy options:

**GitHub Pages**
1. Create a new repository, e.g. `black-vault`, and upload these files.
2. Settings → Pages → Deploy from a branch → `main` / root → Save.
3. After a minute the app is at `https://<your-username>.github.io/black-vault/`.

**Cloudflare Pages**
1. Workers & Pages → Create → Pages → Upload assets.
2. Drag this folder in and deploy.

## Install on iPhone

1. Open the app's address in **Safari**.
2. Share button → **Add to Home Screen** → Add.
3. Open it from the home screen: it runs full-screen, like a native app.

## Prices and privacy

Prices come from the public CoinGecko API by default. To route them through your own proxy instead, run this once in the browser console on the app's page:

    localStorage.setItem('vault.api', 'https://your-proxy.example/api/v3')

## Your data

Your vault lives only on the device. Use the app's encrypted backup regularly: if the device is lost or the browser data is cleared, the backup is the only copy.

## License

AGPL-3.0
