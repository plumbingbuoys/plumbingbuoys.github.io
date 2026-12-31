# Features

This is a list of features for the website.

This is a mobile-first site.

## Changes log

### 2026-12-31 (3)

- Phone numbers (Boet Lourens 082 899 9764, Zhan du Preez 072 485 9956) in the business card / header are now real `tel:` links (`tel:+27828999764`, `tel:+27724859956`) — tapping them opens the phone dialer on mobile instead of showing the "Call hook" toast. The toast and its JS were removed. The invisible full-row tap areas were converted to `tel:` links too (same pattern as the email row). They work both in the card and once docked in the header (same elements animate into place).
- Scroll animations now always animate smoothly: the `prefers-reduced-motion` code path used to binary-snap the card-into-header docking, the FAB collapse and the email fade at the halfway scroll point, which looked jarring on devices that report reduced motion (e.g. some Samsung/Android setups). Reduced motion now only disables the carousel auto-advance and the large "rise" offset; the scroll-linked docking/fade always eases.

### 2026-12-31 (2)

- Fixed: site would not scroll (especially noticeable on mobile). The previous `index.html` upload had been whitespace-minified, which stripped the newlines inside the inline `<script>`; the script's `//` line comments then swallowed the rest of the code, so the script never ran and the scroll spacer never got a height. Restored the original un-minified `index.html` (keeping the new title and favicon links) — the page scrolls again on all devices.

### 2026-12-31

- Browser tab title changed to just "Plumbing Buoys" (was "Plumbing Buoys — To The Rescue | Expert Plumbing Services").

### 2026-12-30

- Added real favicon files: `favicon-16x16.png`, `favicon-32x32.png` and `apple-touch-icon.png` (180×180), all resized from `unnamed.webp` (the 240×240 icon the site previously used directly as its tab icon).
- `index.html` head now references the three favicon files instead of `unnamed.webp`; the old `favicon-16x16.png` was a fully transparent placeholder.
- Changes committed to GitHub (repo `plumbingbuoys/plumbingbuoys.github.io`, commit `fc80744`) and verified live on https://plumbingbuoys.co.za.

## Planned

- (none yet)