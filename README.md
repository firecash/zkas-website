# zkas-website

The **ZKas** website (zkas.info) and the services directory (services.zkas.info). Static HTML, no build step.

- `index.html` is the home page; `i18n/*.json` holds its 23 translations (English is inline).
- `services/` is services.zkas.info, with its logos in `services/img/`.
- `img/`, `flags/` and the logos are the images the pages use.
- Live data comes from public endpoints only: the explorer API (explorer.zkas.info/api), the
  vote service (zkas.info/vote), zkas.info/zcash-pools.json and the pool's public price.

Fonts: the site loads `/fonts/`. General Sans and Clash Display come from fontshare.com and are not
redistributed here; JetBrains Mono is under the SIL Open Font License. Without them the pages fall
back to system fonts.
