# Build a keyboard without the homework

A one-page mechanical keyboard build guide. Pick a budget to get a 65% parts list with a photo of the board it uses, see the recommended boards, compare switches by sound, and follow the assembly steps.

Live site: https://andrew112358.github.io/keyboard-build-guide/

Deployed with GitHub Pages from the root of `main`; every push to `main` updates the site.

## What's in it

| Section | What it does |
| --- | --- |
| Plan your build | Budget presets, then dropdowns to pick any board, switch and keycap set from the page. Shows whether a board is barebones or comes built (and its switch options), and totals the build with live store prices |
| The boards up close | Ten hot-swap 65% boards grouped by budget: Royal Kludge RK68; Epomaker TH65, Keychron V2, Keychron K6 Pro; Keychron Q2, Q2 Pro, CannonKeys Bakeneko65; Meletrix Zoom65 V3, Keychron Q2 Max, Mode Encore. Live prices, store and build-video links |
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
- Live prices: the page reads each store's public Shopify product data (`/products/<handle>.js`) in the visitor's browser. If a store blocks it, or on claude.ai where outside requests are blocked, the page falls back to prices saved on 2026-12-16. No live price for Holy Panda (not sold new), XVX Great Wave (Amazon) or GMK Honor (resale only).
- The XVX Great Wave keycap price on Amazon is not checked yet; its card says "See Amazon".
- No free tactile switch recording was found; tactile cards link to reviews and sound tests.

## Credits

- Meetup photos: Patrick Breen, CC BY 2.0, via Wikimedia Commons
- Holy Panda switch photo: KazlMatas, CC BY-SA 4.0; switch sample board: Adam Reece, CC BY-SA 4.0; keycaps: Mercury, CC0 (all via Wikimedia Commons)
- Cherry MX Red and Blue recordings: Xaqaii, CC BY-SA 4.0; Keychron V1 Ultra typing: C40115, CC BY 4.0 (via Wikimedia Commons)
- Switch photos for Milky Yellow and Oil King come from Divinikey, and for Cherry MX Red, Brown and Blue from Keychron, covered by the same note below.
- Keycap photos come from the HyperX, Keychron, Osume, KBDfans, Cerakey and Oblotzky Industries store pages and a Newegg listing (XVX set) and are covered by the same note below.
- Board product photos belong to Royal Kludge, Epomaker, CannonKeys, Mode Designs, Keychron and Meletrix and are used without explicit permission, credited and linked to each store page. They will be removed on request.
