# Headless verification of a built web app (DOM probes, no pixels)

Use this after a change when the user asked you to test it yourself. It reads facts from
the DOM and never captures pixels.

## Launch

```bash
rm -rf $TMPDIR/cdp-prof
chromium --headless=new --user-data-dir=$TMPDIR/cdp-prof --remote-debugging-port=9333 \
  --window-size=1600,900 about:blank >/dev/null 2>&1 &
sleep 3
# ... run the node script ...
pkill -f remote-debugging-port=9333; rm -rf $TMPDIR/cdp-prof
```

Use a fresh profile each run, so an old service worker or localStorage entry can't fake
a pass.

## Minimal CDP client (Node 22+, global WebSocket and fetch)

```js
const list = await (await fetch("http://127.0.0.1:9333/json")).json();
const ws = new WebSocket(list.find((t) => t.type === "page").webSocketDebuggerUrl);
let id = 0; const pending = new Map();
ws.onmessage = (m) => { const d = JSON.parse(m.data); pending.get(d.id)?.(d); pending.delete(d.id); };
await new Promise((r) => (ws.onopen = r));
const send = (method, params = {}) => new Promise((r) => { const i = ++id; pending.set(i, r); ws.send(JSON.stringify({ id: i, method, params })); });
const ev = async (expr) => (await send("Runtime.evaluate", { expression: expr, awaitPromise: true, returnByValue: true })).result?.result?.value;
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
await send("Page.enable");
await send("Page.navigate", { url: "http://127.0.0.1:4173/" });
await sleep(3500);
// ... checks ...
process.exit(0); // the open socket otherwise keeps node alive
```

## Checks that worked

- **PWA:**
  - `Page.getAppManifest` must return `errors: []`, and `Page.getInstallabilityErrors` must return an empty list.
  - Service worker: evaluate `navigator.serviceWorker.getRegistrations()` and expect the state `activated`.
  - After `Page.reload`, `!!navigator.serviceWorker.controller` must be true.
  - `caches.keys()` plus the entry count confirms that only the shell was cached.
- **Sizes:** read `getBoundingClientRect().width` against `innerWidth`. Re-measure after `Emulation.setDeviceMetricsOverride` at a few widths to prove min/max clamps.
- **Keys:** dispatch `KeyboardEvent('keydown', {key, bubbles: true})` on `document.body`, then check the resulting DOM or `location.search`.
- **Real drags:** send `Input.dispatchMouseEvent` mousePressed → ~10 mouseMoved (with `buttons: 1`) → mouseReleased. These arrive as real pointer events, so pointer capture works. Then check the widths, the persisted localStorage values after a reload, and `document.documentElement.scrollWidth <= innerWidth`.

Checking a build against an HTML mockup: `mockup-parity.md`.

## PWA checklist (Vite + a small static server)

- `public/manifest.webmanifest` needs: name, short_name, id, start_url, scope, `display: standalone`, background/theme colour, 192 and 512 PNG icons, a maskable 512 and an SVG. Generate the PNGs from the SVG with `rsvg-convert -w N -h N`.
- `public/sw.js`:
  - Only cache the app shell and hashed `/assets/*`, cache-first.
  - Never cache `/api/*`, so data is always live.
  - Page loads are network-first with the cached shell as the offline fallback, so a deploy shows on the next reload.
  - Use a versioned cache name, delete old caches on activate, and call `skipWaiting` + `clients.claim`.
- In `index.html`, link the manifest, theme-color, icon and apple-touch-icon. Register the SW in `main.tsx` behind `"serviceWorker" in navigator`.
- `import.meta.env` needs `vite/client` types in the tsconfig. If they're missing, `tsc -b` in the build fails, so register unconditionally rather than gating on `import.meta.env.PROD`.
- A custom static server must map `.webmanifest` to `application/manifest+json` and serve `sw.js` from the root, otherwise the SW scope is wrong.

## jsdom test gaps

- Some jsdom setups have no `localStorage`: stub it per test with `Object.defineProperty(globalThis, "localStorage", …)`.
- jsdom has no `PointerEvent`, so `fireEvent.pointerMove` drops `clientX`. Define a stub class extending `MouseEvent` that carries `pointerId`, and set `el.setPointerCapture = () => {}`.
