# Learn Marathi — Trial 15

A free, spoken-Marathi learning PWA for English speakers.

## Project contents
- `index.html` — main app
- `manifest.webmanifest` — install and app metadata
- `sw.js` — service worker for offline app-shell caching
- `gateway-of-india.png` — app artwork
- `icons/` — app icons

## Android release preparation
This is the recovered PWA project source. It is not yet an Android App Bundle (AAB).
The next stage is to test the PWA on its hosted HTTPS domain, confirm the deployed
manifest and service worker, then create and verify an Android wrapper (for example,
a Trusted Web Activity if the hosting/domain setup qualifies).

## Important
Do not replace the current live Netlify deployment until the repaired copy has been
tested. Keep a backup of the existing published deployment.

## Service worker
The original `sw.js` had a malformed cache-name declaration. It has been corrected
and the cache name has been versioned as `learn-marathi-v15` so browsers can install
the corrected cache.
