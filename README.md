# Build a keyboard without the homework

## Diligence statement

In creating this website, I utilized Claude Code to assist with the drafting, researching, and coding. I affirm that all AI-generated and co-created content went through review and evaluation after each step from personal expertise in the mechanical keyboard space. The final output reflects upon my understanding of the 4D framework when using AI efficiently, effectively, ethically, and safely. While AI assistance was essential in the process, I maintain full responsibility for the content and recommendations made along with the accuracy of the information given. This disclosure is made in light of showing transparency and to acknowledge the role of AI in the creation process.

## About

A one-page mechanical keyboard build guide. Pick a budget to get a 65% parts list with a photo of the board it uses, see the recommended boards, compare switches by sound, and follow the assembly steps.

Live site: https://andrew112358.github.io/keyboard-build-guide/

Deployed with GitHub Pages from the root of `main`; every push to `main` updates the site.

## What's in it

| Section | What it does |
| --- | --- |
| Plan your build | Size (60% to 100%) and budget presets, then dropdowns to pick any board, switch and keycap set from the page. Shows whether a board is barebones or comes built (and its switch options), and totals the build with live store prices |
| The boards up close | 42 hot-swap boards in five sizes (60%, 65%, 75%, 80%/TKL, 100%/96%/98%), grouped by budget. The size picked in the planner filters this section and vice versa. Includes Epomaker, Keychron, Meletrix, KBDfans, Wobkey Rainy75, Ducky, Mode and Wooting. Wooting boards use magnetic (Hall effect) switches and are marked; the planner locks their switch picks |
| Hero | Photo of the owner's two finished builds, and a note that a keyboard's sound comes from the whole build, not one part |
| How switches sound and feel | Gateron Milky Yellow, Gateron Oil King, Holy Panda (from the original list) plus Cherry MX Red, Brown and Blue. Each card plays one or two real builds from YouTube on the page, with the parts each builder listed (board, plate, keycaps, stabilizers, mods), plus built-in recordings where free ones exist |
| Keycaps | ABS, PBT, double-shot PBT and ceramic compared; eight sets in three price tiers with photos, prices and store links, including four the owner has tested |
| Put it together | Swap and full-kit build steps beside an exploded diagram of a keyboard's nine layers (keycaps to bottom case). Tap a layer to see what it does and how it affects sound; pointing at a step lights up the layers it touches |
| Mods | Tape mod, case foam, PE foam, Holee and band-aid stabilizer mods, stabilizer and switch lube, and tape or putty inside keycaps: what each does to the sound, cost, time and steps |

## Files

```
index.html      the whole page (HTML, CSS and JS in one file)
img/            photos: Wikimedia Commons switch photos, maker product photos (boards/, keycaps/, switches/)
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

- Holy Panda switch photo: KazlMatas, CC BY-SA 4.0; switch sample board: Adam Reece, CC BY-SA 4.0 (all via Wikimedia Commons)
- Cherry MX Red and Blue recordings: Xaqaii, CC BY-SA 4.0; Keychron V1 Ultra typing: C40115, CC BY 4.0 (via Wikimedia Commons)
- Switch photos for Milky Yellow and Oil King come from Divinikey, and for Cherry MX Red, Brown and Blue from Keychron, covered by the same note below.
- Keycap photos come from the HyperX, Keychron, Osume, KBDfans, Cerakey and Oblotzky Industries store pages and a Newegg listing (XVX set) and are covered by the same note below.
- Board product photos belong to Royal Kludge, Epomaker, Keychron, KBDfans, Wobkey, Wooting, Ducky (via MechanicalKeyboards.com), GravaStar, NuPhy, CannonKeys, Mode Designs, Keychron and Meletrix and are used without explicit permission, credited and linked to each store page. They will be removed on request.
