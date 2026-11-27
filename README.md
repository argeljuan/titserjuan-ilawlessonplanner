# GuroTech ILAW AI Lesson Planner — Titser Juan Educational Innovation Series

Deploy-ready PWA (isang page lang + manifest + service worker + icons).

## Ano ang laman
| File | Gamit |
|---|---|
| `index.html` | Buong app (AI engine, PWA, exports, auto-save) |
| `manifest.webmanifest` | Web App Manifest (relative URLs — gumagana sa root o subfolder) |
| `sw.js` | Offline shell at mabilis na launch ng naka-install na app |
| `icons/` | PNG icons: 180, 192, 512, 512-maskable |
| `vercel.json` | Tamang headers sa Vercel (manifest MIME + service worker) |
| `_headers` | Parehong headers para sa Netlify |
| `.nojekyll` | Para hindi iproseso ng Jekyll ang files sa GitHub Pages |

## Deploy sa Vercel
1. I-extract ang ZIP, i-upload ang folder sa GitHub (o `vercel` CLI sa folder).
2. Vercel → *Add New Project* → import ang repo → Framework Preset: **Other**, walang build command, Output Directory: `.` (root).
3. Buksan ang `https://<project>.vercel.app` → lalabas ang **Install App** (HTTPS na, kaya installable).

## Deploy sa GitHub Pages
1. Gumawa ng repo → i-upload ang lahat ng files sa **root** (hindi sa subfolder, o kung subfolder, gumagana pa rin — relative ang manifest).
2. Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, Folder: `/ (root)`.
3. Buksan ang `https://<user>.github.io/<repo>/` → installable din (HTTPS).

## Gemini API key (hindi kailangang i-type muli)
- Awtomatikong naka-save sa device: **localStorage + IndexedDB + backup slot**, may save pa kapag `blur`, `pagehide`, `beforeunload`, `visibilitychange`.
- Pagka-open muli (kahit isara ang app/PWA/browser): awtomatikong nire-restore ang key at ang huling lesson plan.
- Nasa device lang ang key — hindi ito ipinapadala kahit saan maliban sa Google Gemini API.

## Install per device
- **Android (Chrome/Edge/Samsung):** Install App button o ⋮ → *Install app*.
- **iPhone/iPad (Safari):** Share (□↑) → *Add to Home Screen* → i-ON ang *Open as Web App* (iOS 26+).
- **Windows/macOS (Chrome/Edge):** install icon (⊕) sa address bar.

## Note sa Google Sites
Kung i-e-embed ang app sa Google Sites iframe, hindi lumalabas ang native install prompt (browser limitation) — gamitin ang Install App button (may guide + "Open Standalone to Auto-Install").
