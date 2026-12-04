# OFFGRID® · The Creative Afterhours Club

**Make good things. Break the boring rules.**
A motion-first landing page for a creative club, built like an underground design magazine that accidentally became a website.

### [→ View the live page](https://afrinhaque19-beep.github.io/brand-pages/offgrid/)

Best on a desktop browser with a mouse. Phones get a stacked layout with simpler motion.

<p align="center">
  <img src="sticker-star.svg" alt="Pink felt star sticker" height="110">
  &nbsp;&nbsp;
  <img src="apple.svg" alt="The OFFGRID apple" height="240">
  &nbsp;&nbsp;
  <img src="sticker-smile.svg" alt="Smiley badge sticker" height="100">
  &nbsp;&nbsp;
  <img src="sticker-flower.svg" alt="Gingham flower sticker" height="110">
</p>

---

## The idea

A designer's chaotic creative desk came alive. 90s and 2000s zine design meets the interactive web: oversized pink lettering with thick black outlines, retro pin badges and felt stickers, gingham and torn tape, and print grain over everything.

The apple is the brand character, the type does the shouting, the stickers tell the stories and motion carries the personality. The rule for motion is **playful but controlled**: only the apple and a few stickers move on their own, and everything else answers to your cursor or your scroll.

## Section by section

| # | Section | What happens |
| --- | --- | --- |
| 01 | **Make Good Things** | The headline rises in letter by letter, the apple lands with a bounce and starts to float, and stickers pop on one after another. Move the mouse and the apple and stickers drift at different depths. The blue button is magnetic: it leans toward the cursor, presses down when clicked and springs back. |
| — | **Marquee** | A tilted tomato-red band loops forever and slows right down when you hover it. |
| 02 | **Against Boring** | The manifesto. A red scribble draws itself under the heading, key words pop in like stickers, and three taped rule cards rise in one after another. |
| 03 | **Things We Make** | Three club projects (Zine Night, Sticker Lab, Type Club). Each card tilts toward the cursor in 3D, and its artwork zooms on hover. |
| 04 | **Creative Fuel** | The Tool Shed: ten real tools you can filter by Type, Color, Motion, Make or Inspo. Cards pop back in every time you change the filter. |
| 05 | **Not For Everyone** | A sticker board. Click anywhere to slap down a sticker with an elastic bounce, and "Peel them all" clears it. |
| 06 | **Come Play** | A big call to action, a signup form, a second marquee and a giant OFFGRID footer whose letters jump when you touch them. |

## Interactions

- **Cursor parallax.** The apple and every hero sticker sit at their own depth and drift against each other as the cursor moves.
- **Magnetic buttons** with a tactile press and an elastic spring-back.
- **3D card tilt** on the project cards.
- **Stickers that spin** when the cursor touches them.
- **Sticker board.** Click or press Enter on the board to add stickers; it keeps the last 30.
- **Filterable Tool Shed**, with a live count.
- **Animated print grain** over the whole page.

## Responsive behaviour

- **Desktop.** Collage hero with the headline over the apple, three-column project cards and a wide tool grid.
- **Phones.** Stacked hero with smaller stickers tucked behind the copy, single-column cards and full-width tools. Parallax, magnetic pull and tilt only run with a mouse or trackpad, so touch gets the simpler version.

## Built with

| Part | How |
| --- | --- |
| Choreography | GSAP 3.12.5: one entrance timeline for the hero, ScrollTrigger reveals for every section, `quickTo` for cursor-driven motion |
| Smooth scroll | Lenis 1.1.13 on desktop; native scrolling on touch |
| Graphics | Inline SVG: the apple, the stickers (defined once as `<symbol>`s and reused) and the scribble |
| Grain | An SVG turbulence texture, animated with CSS |
| Type | Bowlby One SC (display), Space Grotesk (text) |

## Files

```
offgrid/
├── index.html           The whole page: markup, styles and motion
├── favicon.svg          Pink star
├── apple.svg            The apple, standalone (README preview)
├── sticker-star.svg     Felt star sticker (README preview)
├── sticker-smile.svg    Smiley badge (README preview)
└── sticker-flower.svg   Gingham flower (README preview)
```

## Run it

Live: https://afrinhaque19-beep.github.io/brand-pages/offgrid/

Locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Make it yours

Everything lives in `index.html`:

- **Colours:** the `:root` custom properties at the top of the stylesheet (Mint `#A8C4BB`, Bubblegum `#F1A8D2`, Tomato `#D84D43`, Cobalt `#1557A5`, Lime `#A6CE68`, Butter `#F2D66A`, Ink `#171515`, Cream `#F5ECD6`)
- **Motion timings and eases:** `T` and `EASE` at the top of the script
- **Signup:** set `SIGNUP_ENDPOINT` to any URL that accepts a JSON `POST` of `{ "email": "..." }` (a Formspree form or your own function)
- **Stickers on the board:** the `BOARD_STICKERS` array
- **Tools:** the `.tool-card` links in the Tool Shed markup (`data-tag` sets both the filter and the card colour)
- **Scroll motion without writing GSAP:** add `data-reveal`, `data-reveal-stagger`, `data-pop`, `data-float` or `data-spin` to any element

## Accessibility and fallbacks

- `prefers-reduced-motion` switches off every animation (the grain holds still) and smooth scrolling; the whole page is shown as is.
- The page works without JavaScript animation: if GSAP doesn't load, every section is visible and the filter, sticker board and signup still work.
- All controls are real buttons and links with visible focus, and stickers are hidden from screen readers. The letter-by-letter headline keeps a readable label.

## Credits and notes

- **Concept content.** OFFGRID is a fictional club. Its projects and copy are illustrative, and the tool descriptions are short personal notes, not endorsements.
- **Signup.** Until `SIGNUP_ENDPOINT` is set, the form only shows its success message and does not send or store anything.
- **Artwork.** The apple and stickers are original vector drawings made for this page.
