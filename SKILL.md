---
name: micrographics
description: Designs interfaces, lockups, logos, and editorial blocks in the micrographic style — single-ink type-and-rule compositions built from a bold grotesk hero word, mono uppercase metadata (codes, coordinates, seasons, counters), hairline rules with terminals, ruler and dimension scales, dot sequences, and one geometric emblem. Covers composition grids, type scale, the element catalog with CSS and SVG recipes, honest metadata, motion, dark mode, and small screens. Use when asked for micrographics, a "technical label", "spec sheet", "tag", or "Swiss data" look, to restyle a page, login, header, footer, card, or logo in that style, or to make a lockup or badge from a brand name.
---

# Micrographics

Micrographics are small, dense compositions of type, rules, scales, and marks. They read like a label on a precision instrument: one loud word, a few quiet facts set in mono, and fine lines that measure and connect them. The look comes from restraint and alignment, not from ornament.

This skill brings a grammar, not a palette or a brand. The project supplies the colours, fonts, and words.

## Hard rules

1. **One ink.** Everything is one colour on one surface. Hierarchy comes from size, weight, and spacing. A second colour, if the project has an accent, marks only one live element, such as the current step.
2. **Three voices of type, no more.**
   - *Hero:* a bold grotesk in caps, the largest thing by far, tracked tight (−0.02 to −0.04em), line-height about 0.9.
   - *Statement:* the same grotesk at semibold or bold, sentence case, ending with a full stop. Used for the brand name and one tagline.
   - *Data:* mono, uppercase, tracked wide (0.08 to 0.2em), tabular numerals. Used for every fact.
3. **Every fact is mono; every sentence is grotesk.** Never set a code or a number in the grotesk, never set a sentence in mono. Exception: an **all-mono plate** has no hero at all; there short caps slogans (`MORE OUTPUT`) are mono too, and the hierarchy comes only from layout and one emblem.
4. **Metadata must be true.** A code, a year, a counter, or coordinates show real data from the product: a version, a build, a step, a count, a language, a location that exists. Never invent coordinates or serial numbers for decoration. When a slot has no real value, drop the slot.
5. **Lines are hairlines.** One stroke weight (1px, or 1.5px at large sizes) for every rule, tick, and outline. A heavier line appears only as a deliberate pair: a thick rule over a thin one, or a short thick dash before a long thin rule.
6. **One emblem per composition.** A single geometric mark (see the catalog). Never two emblems competing.
7. **Align to edges, not centres.** Blocks share left and right edges and baselines. Vertical hairlines divide the composition into cells; text sits flush against the cell edges.
8. **Leave air.** The composition is dense inside and empty around. Do not fill the surface with micrographic noise.

## Compose

A micrographic is built in cells. Pick one skeleton, then place elements into it.

| Skeleton | Shape | Good for |
| --- | --- | --- |
| **Stack** | Brand line, hero, rule, meta, tagline, scale, all flush left | Headers, cards, narrow columns, mobile |
| **Columns** | 2 or 3 cells split by full-height vertical hairlines | Wide banners, footers, login side panels |
| **Axis** | A horizontal and a vertical hairline cross at a ringed node; four quadrants | Hero areas, splash screens |
| **Seal + text** | A circular emblem on the left, joined by a rule with a dot terminal to a text block | Logos, badges, about blocks |
| **Rotated** | One cell holds the hero word rotated 90°, with a mono kicker beside it | Tall narrow strips, spines |
| **Badge** | A `spread` row on top; below, a left-flush text column, a centred emblem, a right-flush text column; an ID line at the bottom | ID cards, about blocks, empty states |
| **Spec grid** | 2–3 columns of two-line mono pairs (label over value), aligned by column edges only, no dividers; one pictogram cell | Footers, spec sheets, status panels |
| **Strip** | One framed bar split into cells: text cell, an inverted (solid ink) cell, a glyph cell | Calls to action, status bars, the bottom of a lockup |

Inside any skeleton, the reading order is fixed:

1. **Brand line** — `© Name` in the statement voice.
2. **Kicker** — mono caps category, e.g. `MARINE RESEARCH`, `WAREHOUSE MANAGEMENT`.
3. **Hero** — one word.
4. **Meta block** — two or three mono lines: `CITY / NN`, coordinates, a code like `BER.488` or `LON-005`.
5. **Tagline** — one short sentence with a full stop.
6. **Instruments** — a scale, a dot sequence, a tag or pill with a period like `A/W 26` or `2026–27`.

Not every slot is needed. A footer may be only brand line, one meta line, and one instrument.

## Type scale

Set the three voices from the hero down, by ratio:

| Voice | Size | Weight | Tracking | Case |
| --- | --- | --- | --- | --- |
| Hero | 1 (e.g. `clamp(3rem, 7vw, 6rem)`) | 700–800 | −0.03em | UPPER |
| Statement | ~0.3–0.4 × hero | 600–700 | −0.02em | Sentence |
| Data | ~0.18–0.22 × hero, never below 0.65rem | 400–500 | 0.1–0.2em | UPPER |

In a product UI the hero may be small (a 1.25rem title is fine) as long as the ratio between voices holds. Labels inside forms use the data voice at 0.65–0.72rem.

## Element catalog

Each element has a CSS or SVG recipe in [references/elements.md](references/elements.md). Name them in code by these names.

**Rules**
- `rule` — plain hairline.
- `rule--double` — thick rule over thin rule, 3–4px apart. Opens or closes a section.
- `rule--terminal` — hairline ending in a filled dot, a ring, or a crosshair. Connects a block to a mark.
- `rule--lead` — short thick dash, gap, long thin rule ending in a ring. Points at a value.
- `divider` — full-height vertical hairline between cells.

**Scales**
- `ruler` — baseline with a tall tick every 5th tick, short ticks between, tall ticks at both ends.
- `dimension` — hairline with end caps and one mid tick, used in pairs under content to "measure" it.
- `bracket-scale` — vertical `[` with ticks, beside a stacked figure.
- `barcode` — irregular vertical bars; only for things that are scanned.

**Dot sequences** — each is also a progress or count indicator, see [Map data to marks](#map-data-to-marks).
- `phase` — symmetric lunar sequence: thin sliver, oval, full dots, oval, sliver.
- `ramp` — dots growing in size left to right.
- `slants` — 3 or 5 italic ovals.
- `cluster` — 2×2 dots.
- `hatch` — `//////`. Also as a row terminal: label flush left, `////` flush right.
- `chevron` — 5 dots on a `>` path. Means direction or "next"; never decoration.

**Tags**
- `pill` — mono text in a fully rounded outline: `A/W 26`, `LON-005`, `WMS`.
- `box` — mono text in a square outline: `2026–27`.
- `code` — bare mono code with a separator: `BER.488`, `AMS / 831`, `ZRH / 669`.
- `bracket` — mono label in square brackets: `[DELIVERY SYSTEMS]`. A section name, not a value.
- `id-line` — `LABEL: VALUE` in mono, e.g. `BUILD: V 1.0.35`. The value must be real.
- `spread` — one mono line whose words are pushed to both edges (flex `space-between`). Use spans, not `text-align: justify`, which splits multi-word items.
- `pair` — two stacked mono lines, label over value: `2026` / `STATUS`.

**Glyphs** — set in the type, at text size.
- `⌖` crosshair (circle + cross), `+`, `©`, `Ø`.
- **No `✦` stars by default.** In product work they read as decoration (user feedback, 2026-12-16). Use one only if the user asks for it.
- A crosshair or `+` may sit **inside the counter of one hero letter** (an O, a D, a Q). Only one letter per hero word, and only when the mark means something (a target, a location).

**Emblems** — one per composition, drawn as hairline SVG.
- `seal` — circle with rim text in mono on a circular path, an inner tick dial, and a centre mark.
- `vesica` — two overlapping circles with the lens between them filled.
- `starburst` — rays of mixed lengths from a small ring, some ending in dots.
- `sonar` — stack of rounded bars that widen to the middle and narrow again (a diamond).
- `halftone` — a circle filled with a grid of dots whose size or fill varies.
- `gauge` — arc with ticks and a needle.
- `orbit` — overlapping tilted ellipses.
- `chain` — n overlapping circles strung on one horizontal line. When n is a real count (slides, steps), it doubles as a step indicator: the current circle filled.
- `monogram` — one letter in a rounded-rectangle outline, like a keycap or a ® sign.
- `pictogram` — a solid shape built only from rectangles (flag bars, rack banks). Our product mark belongs here.

**For a product logo, keep the mark tiny and solid**: a few filled shapes at text height beside the brand line, like two rack banks with one open location. A dial or seal full of ticks and dots was rejected as too detailed (user feedback, 2026-12-16); save dials for editorial plates and illustrations.

Draw a subject-specific emblem when the product has one: for a warehouse, rack uprights as a sonar-like stack, a pallet as a vesica of two boxes, a seal with the site code. The emblem is a mark, not an illustration: under 12 shapes.

## Map data to marks

Micrographic instruments are honest when they show state:

- **Progress over time** — a `phase` or `ramp` whose filled dots are what has elapsed, and ticks or hollow dots what remains.
- **Steps** — `01/04` in the data voice, beside a row of dots.
- **Mode** — a pill whose text is the current mode (`MANUAL`, `BARCODE`).
- **Version or build** — a `code`: `V 1.0.35`.
- **Period** — a `box` or `pill` with the real year or season.
- **Figure numbers** — `FIG. 03 ——— Title` captions under drawings.

Write the mapping in one sentence before building, like "one filled dot is one slide shown".

## Product UI

When the style is applied to a working screen (a login, a form, a dashboard header):

- **Know the audience.** For operational software (a WMS, an ERP) used by warehouse and logistics staff, take only order, type, and real data from this style. Strips with `>>>`, circle chains, chevrons, brackets, and hatch were rejected there as "too designerly" (user feedback, 2026-12-16): those users read software like SAP. Propose a new instrument only when it carries a fact they need, such as the app version.

- **Controls stay plain.** Inputs are flat with a hairline border and square or near-square corners. The primary button is solid ink with surface-coloured text. Secondary buttons are outline with mono caps text.
- **A primary action may be a `strip`**: the label cell plus an inverted `>>>` cell at the right edge. The whole strip is one `<button>`; the arrows are `aria-hidden`.
- **Labels are data voice** with an index: `01 USERNAME`, `02 PASSWORD`.
- **Micrographics live at the edges:** top and bottom margins, side panels, footers, empty states. The task area stays calm.
- **Reuse tokens.** Map the ink to the text token, the surface to the surface token, rules to the text token at 100% or a muted mix. No new colours.
- **Accessibility.** Decorative elements get `aria-hidden="true"`. Rotated text and rim text are never the only copy of real information. Mono data text keeps at least 4.5:1 contrast; muted rules may be lower.

## Logos and lockups

A micrographic lockup keeps the brand's own mark and wordmark and frames them:

- Wordmark as the hero; keep the brand's letterforms if it has them, otherwise the bold grotesk.
- The mark becomes the emblem, redrawn in hairlines at the composition's stroke weight.
- Around them: the founding year in a `box`, the product name in a `pill`, a `rule--terminal` linking mark and wordmark, one tagline or kicker.
- Provide two sizes: the full lockup (with meta and instruments) and a compact one (mark + wordmark + one rule). Below about 240px wide, use the compact one.
- Inline SVG with `currentColor`, so it follows the theme.

## Dark mode

Swap ink and surface. Keep hairlines at full ink or a light mix; do not darken them into the surface. Filled dots and solid buttons stay full ink. Check that thin rules do not shimmer at 1px on dark: use 1px at device-pixel boundaries and avoid fractional transforms.

## Small screens

- Collapse every skeleton to **Stack**.
- Drop instruments before meta, and meta before the tagline. The hero and the brand line stay.
- Vertical dividers become horizontal rules.
- Do not load decorative SVG or emblem animations that are hidden at that width.
- Keep data text at 0.65rem or above; tracking at 0.1em or below so lines do not wrap.

## Motion

Micrographics are mostly still. Allowed motion is small and mechanical:

- Ticks or dots filling to show progress.
- A needle or a crosshair settling once on load.
- A rule drawing from its terminal once on load.

No looping decoration. Honour `prefers-reduced-motion` by showing the end state.

## Check before you report

Render the result in light and dark, at the widest and the narrowest supported width. Then check:

- Only three type voices appear; every number is mono.
- The computed `font-family` of the hero and the data lines is what you set. Global rules on `p` or headings (often `!important`) silently replace it; put micrographic text in `div`/`span`.
- Every metadata value is real.
- All rules have the same weight, except deliberate thick/thin pairs.
- Edges align: draw imaginary verticals through the left edges of each block.
- There is one emblem.
- On the narrow width nothing wraps mid-code and no decorative asset loads.
