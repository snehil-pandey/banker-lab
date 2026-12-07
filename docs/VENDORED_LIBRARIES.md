# Vendored Libraries

Everything the tool needs from outside its own code is stored in `vendor/`. This page lists what's there, why it's pinned, and how to update it on purpose.

## Why local copies

The original page loaded GSAP from cdnjs and the fonts from Google Fonts. That means the tool stops working offline, and if a CDN URL changes or a library ships a breaking release, the page breaks without me touching it. Local, pinned files fix both. Nothing in this project makes a network request.

"Never outdated" here means "never broken by someone else's update". The files do not update themselves. They stay exactly as tested until I choose to upgrade them.

## What's included

| Library | Version | Used for | File | Licence |
|---------|---------|----------|------|---------|
| GSAP | 3.12.5 | The small step animations (pulse, bounce, flash) | `vendor/gsap/gsap.min.js` | GreenSock Standard "no charge" licence (https://gsap.com/standard-license) |
| Inter | @fontsource/inter 5.3.0, latin subset, weights 400, 500, 600, 700 | Interface text | `vendor/fonts/inter-latin-*-normal.woff2` | SIL Open Font License 1.1 (`LICENSE-Inter.txt`) |
| IBM Plex Mono | @fontsource/ibm-plex-mono 5.3.0, latin subset, weights 400, 500, 600 | Numbers, vectors, code-like text | `vendor/fonts/ibm-plex-mono-latin-*-normal.woff2` | SIL Open Font License 1.1 (`LICENSE-IBM-Plex-Mono.txt`) |

I kept GSAP at 3.12.5 because that is the exact version the original page used and tested. The tool only uses `gsap.timeline()`, `fromTo`, `attr`, `scale`, `stagger` and the `power2`, `power1` and `back` eases, which are all core features.

Only the Latin character set of the fonts is included to keep the folder small (about 400 KB total). If you add text in another script (for example Devanagari or Kannada), the browser falls back to the system font for those characters.

## How the files are wired in

- `index.html` loads GSAP with `<script src="vendor/gsap/gsap.min.js">`.
- `css/fonts.css` declares each font file with `@font-face`; the paths start with `../vendor/fonts/` because the CSS file lives in `css/`.
- `css/styles.css` uses the family names `'Inter'` and `'IBM Plex Mono'` through the `--font-sans` and `--font-mono` variables.

If you move any folder, update those paths.

## Updating on purpose

You need Node.js and npm.

```
mkdir tmp && cd tmp
npm init -y
npm i gsap@<version> @fontsource/inter @fontsource/ibm-plex-mono
```

Then copy:

- `node_modules/gsap/dist/gsap.min.js` into `vendor/gsap/`
- the wanted `*-latin-<weight>-normal.woff2` files from `node_modules/@fontsource/<name>/files/` into `vendor/fonts/`

After updating, open the page, press **Tests** (expect 9 / 9), run each example in each mode, and note the new versions in this file and in `CHANGELOG.md`.

A note on GSAP's licence: the standard licence allows free use in most projects, including this one, but has conditions for some commercial uses. Read it at https://gsap.com/standard-license if you plan to sell something built on this.
