# CUTUP CLUB® · Creative Club

**Make a mess. Make something.**
An experimental creative club whose website behaves like an interactive printed magazine: the page assembles itself like paper being arranged on a desk.

### [→ View the live page](https://afrinhaque19-beep.github.io/brand-pages/cutup/)

Best on a desktop browser with a mouse. Phones get a stacked layout with simpler motion.

<p align="center">
  <img src="portrait-profile.svg" alt="Halftone profile portrait cutout" height="190">
  &nbsp;&nbsp;
  <img src="butterfly.svg" alt="Cut-paper butterfly" height="120">
  &nbsp;&nbsp;
  <img src="favicon.svg" alt="Scissors mark" height="90">
  &nbsp;&nbsp;
  <img src="portrait-front.svg" alt="Halftone front portrait cutout" height="190">
</p>

---

## The idea

CUTUP borrows from cut-and-paste editorial design, photocopy culture and physical collage. CLUB makes it a creative community rather than an agency. The identity is meant to be recognisable even without its logo: halftone portrait cutouts, ripped paper, tape, stickers, oversized type and playful motion.

**Brand principles**

1. Imperfection is part of the design.
2. Contrast creates personality.
3. Everything should feel collected, not manufactured.
4. Motion should surprise, never overwhelm.
5. Every visual should have a reason to exist.

The brand speaks like a creative friend, not a marketing department: "Things we make", not "Our services"; "Got a weird idea?", not "Contact us"; "Get on the list", not "Subscribe".

## Section by section

| # | Section | What happens |
| --- | --- | --- |
| 01 | **Home** | The collage assembles itself. Paper sheets settle, two halftone portraits slide in from the sides, tape sticks down, and the five CUTUP letters drop in one at a time like ransom-note cutouts. Stickers pop on, a butterfly flaps and a swallow drifts. Move the mouse and the layers shift against each other; scroll and they part at different speeds. |
| 02 | **Why we do this** | "MAKE A MESS. MAKE SOMETHING." rises out of a mask with a slight overshoot. A strip of cutouts slides sideways as you scroll, and the five brand principles land as torn paper strips. |
| 03 | **The Playground** | An asymmetric grid of five projects (Paper Faces, Ransom Type, Night Butterflies, Photocopy Hearts, Tape Club). A paper cover peels off each one as it arrives. On hover the tile tilts and its cutouts drift at different depths, then it springs back. |
| 04 | **The Tool Shed** | Ten resources for collage people, taped to a shelf. On desktop the section pins and the shelf slides sideways as you scroll; on phones you swipe it. |
| 05 | **The Club** | A cutting-mat desk covered in cutouts. Drag anything around (it lifts, then drops with a wobble), or press "Shuffle the desk". Next to it: "Get on the list". |
| 06 | **Contact** | "Got a weird idea?" Type it and it rebuilds itself live as a ransom note, every letter cut from a different "magazine". |
| — | **Footer** | A slow-looping marquee of the signature phrases, then "CUT. PASTE. CREATE." and the three pillars: Collage, Culture, Motion. |

## Interactions

- **Collage-assembly entrance**, the signature moment.
- **Custom sticker cursor.** A pair of scissors follows the mouse and snips over anything clickable.
- **Layered parallax** in the hero, driven by both the cursor and the scroll.
- **Paper wipes.** Each section arrives with a torn sheet sweeping across.
- **Headline mask reveals** with a slight overshoot.
- **Tilt, drift and elastic return** on the playground tiles.
- **Pinned sideways shelf** for the Tool Shed.
- **Draggable collage desk** with lift-and-drop and shuffle.
- **Live ransom-note contact.**
- **Buttons that press down** and compress their shadow.
- **Photocopy grain** over everything.

## Responsive behaviour

- **Desktop.** Full-screen collage hero, a 12-column asymmetric playground grid, a pinned horizontal shelf and the scissors cursor.
- **Phones.** The collage scales down and some pieces tuck behind the lockup. The playground becomes a single column, and the shelf becomes a swipeable row. The cursor, parallax and tilt switch off for touch.

## Built with

| Part | How |
| --- | --- |
| Choreography | GSAP 3.12.5: one timeline for the collage assembly, ScrollTrigger for masks, wipes, the strip and the pinned shelf, `quickTo` for cursor-driven motion |
| Dragging | GSAP Draggable 3.12.5 |
| Smooth scroll | Lenis 1.1.13 on desktop; native scrolling on touch |
| Artwork | Inline SVG: halftone portrait cutouts, butterfly, swallow, stickers, doodles and scissors, each defined once and reused |
| Paper | Torn edges are generated `clip-path` shapes; tape, halftone and grain are CSS |
| Type | Bowlby One SC (display), Space Grotesk (text), Playfair Display Italic (editorial accents) |

## Files

```
cutup/
├── index.html              The whole page: markup, styles and motion
├── favicon.svg             Scissors mark (also the cursor)
├── portrait-profile.svg    Halftone profile cutout (README preview)
├── portrait-front.svg      Halftone front cutout (README preview)
└── butterfly.svg           Cut-paper butterfly (README preview)
```

## Run it

Live: https://afrinhaque19-beep.github.io/brand-pages/cutup/

Locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Make it yours

Everything lives in `index.html`:

- **Colours, type, spacing and motion tokens:** the `:root` block at the top of the stylesheet, as specified in the brief
- **Motion timings and eases:** `T` and `EASE` at the top of the script
- **Newsletter:** set `SIGNUP_ENDPOINT` to any URL that accepts a JSON `POST` of `{ "email": "..." }`
- **Contact:** set `CONTACT_ENDPOINT` (a JSON `POST` of `{ "email", "idea" }`) or `CONTACT_EMAIL` (opens a pre-filled email)
- **Desk pieces, playground tiles and tools:** plain markup in their sections; any element with `data-depth` inside a tile drifts on hover

## Accessibility and fallbacks

- `prefers-reduced-motion` switches off every animation, the scissors cursor and smooth scrolling. The grain holds still, and dragging still works because it's direct manipulation.
- The page works without its animation library: every section is visible, the shelf scrolls natively, the desk can still be shuffled, and both forms work.
- The scissors cursor only replaces the arrow on mouse and trackpad, and text fields keep a normal text cursor.
- Headlines built from cut-out pieces keep a readable label, and decorative cutouts are hidden from screen readers.

## Credits and notes

- **Name.** CUTUP CLUB is a creative proposal, not a trademark-cleared name. Check availability before any commercial launch.
- **Concept content.** The projects and copy are illustrative, and the tool descriptions are short personal notes, not endorsements.
- **Forms.** Until the endpoints above are set, both forms say on screen that nothing was sent or stored.
- **Artwork.** The portraits, animals, stickers and doodles are original vector drawings made for this page, not cut from real photographs.
