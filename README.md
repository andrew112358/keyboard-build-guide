# Build a keyboard without the homework

A one-page mechanical keyboard build guide. Pick a budget to get a 65% parts list with a photo of the board it uses, see the recommended boards, compare switches by sound, and follow the assembly steps.

Live site: https://andrew112358.github.io/keyboard-build-guide/

Deployed with GitHub Pages from the root of `main`; every push to `main` updates the site.

## What's in it

| Section | What it does |
| --- | --- |
| Plan your build | Size (60%, 65% or 75%) and budget presets, then dropdowns to pick any board, switch and keycap set from the page. Shows whether a board is barebones or comes built (and its switch options), and totals the build with live store prices |
| The boards up close | Twenty hot-swap boards in three sizes, grouped by budget with a size filter. 60%: Royal Kludge RK61, Keychron V4, Ducky One 3 Mini. 65%: Royal Kludge RK68, Epomaker TH65, Keychron V2, K6 Pro, Q2, Q2 Pro, Q2 Max, CannonKeys Bakeneko65, Meletrix Zoom65 V3, Mode Encore. 75%: Ducky OK-M 75, Keychron V1 Max, K2 Ultra 8K, Q1 Max, GravaStar Mercury K1, NuPhy Air75 V3 (low-profile), Mode Sonnet. Live prices, store and build-video links |
| Hero | Photo of the owner's two finished builds, and a note that a keyboard's sound comes from the whole build, not one part |
| How switches sound and feel | Gateron Milky Yellow, Gateron Oil King, Holy Panda (from the original list) plus Cherry MX Red, Brown and Blue. Each card plays one or two real builds from YouTube on the page, with the parts each builder listed (board, plate, keycaps, stabilizers, mods), plus built-in recordings where free ones exist |
| Keycaps | ABS, PBT, double-shot PBT and ceramic compared; eight sets in three price tiers with photos, prices and store links, including four the owner has tested |
| Put it together | Switch swap and full kit build steps, with a layer diagram |
| Extras | Stabilizers, lubing switches and filming: which are worth it |

## Files

```
index.html      the whole page (HTML, CSS and JS in one file)
img/            photos: Wikimedia Commons meetup and switch photos, maker product photos
audio/          switch recordings from Wikimedia Commons, trimmed to about 9 s mono
```

Open `index.html` through a local server so the images and audio load:

```
python -m http.server 8765
```

## Open items

- The Royal Kludge RK68 replaced the Epomaker x Aula F65 (listing gone) as the budget pick on 2026-12-17. At $52.99 it is just over $50, so that tier is now called "Around $50".
- 60% and 75% picks come from RTINGS best-of lists (checked 2026-12-17); magnetic (Hall effect) boards were left out because they do not take standard switches. No live price for the NuPhy Air75 V3 (NuPhy blocks it). The Aula F75 was dropped because Epomaker lists it at $0, sold out.
- Live prices: the page reads each store's public Shopify product data (`/products/<handle>.js`) in the visitor's browser. If a store blocks it, or on claude.ai where outside requests are blocked, the page falls back to prices saved on 2026-12-16. No live price for Holy Panda (not sold new), XVX Great Wave (Amazon) or GMK Honor (resale only).
- The XVX Great Wave keycap price on Amazon is not checked yet; its card says "See Amazon".
- No free tactile switch recording was found; tactile cards link to reviews and sound tests.

## Credits

- Meetup photos: Patrick Breen, CC BY 2.0, via Wikimedia Commons
- Holy Panda switch photo: KazlMatas, CC BY-SA 4.0; switch sample board: Adam Reece, CC BY-SA 4.0; keycaps: Mercury, CC0 (all via Wikimedia Commons)
- Cherry MX Red and Blue recordings: Xaqaii, CC BY-SA 4.0; Keychron V1 Ultra typing: C40115, CC BY 4.0 (via Wikimedia Commons)
- Switch photos for Milky Yellow and Oil King come from Divinikey, and for Cherry MX Red, Brown and Blue from Keychron, covered by the same note below.
- Keycap photos come from the HyperX, Keychron, Osume, KBDfans, Cerakey and Oblotzky Industries store pages and a Newegg listing (XVX set) and are covered by the same note below.
- Board product photos belong to Royal Kludge, Epomaker, Keychron, Ducky (via MechanicalKeyboards.com), GravaStar, NuPhy, CannonKeys, Mode Designs, Keychron and Meletrix and are used without explicit permission, credited and linked to each store page. They will be removed on request.
