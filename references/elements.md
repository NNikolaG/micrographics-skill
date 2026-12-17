# Element recipes

All recipes draw with `currentColor`, so they follow the text colour and the theme. Set `color` on the element or its parent. Sizes are in `em` where the element sits in text, so it scales with the data voice.

## Rules

```css
.rule { height: 1px; background: currentColor; }

/* thick over thin */
.rule--double {
  height: 6px;
  background:
    linear-gradient(currentColor, currentColor) top / 100% 3px no-repeat,
    linear-gradient(currentColor, currentColor) bottom / 100% 1px no-repeat;
}

/* hairline ending in a dot (use ::after with border for a ring) */
.rule--terminal { position: relative; height: 1px; background: currentColor; }
.rule--terminal::after {
  content: ''; position: absolute; right: -3px; top: -3px;
  width: 7px; height: 7px; border-radius: 50%; background: currentColor;
}
.rule--terminal.is-ring::after { background: var(--surface, Canvas); border: 1px solid currentColor; }

/* short thick dash, gap, long thin rule */
.rule--lead {
  height: 3px;
  background:
    linear-gradient(currentColor, currentColor) left center / 2.5rem 3px no-repeat,
    linear-gradient(currentColor, currentColor) right center / calc(100% - 3rem) 1px no-repeat;
}

.divider { width: 1px; align-self: stretch; background: currentColor; }
```

## Scales

```css
/* ruler: tall tick every 5th, short ticks between, baseline */
.ruler {
  height: 0.9em;
  background:
    linear-gradient(currentColor, currentColor) bottom / 100% 1px no-repeat,
    repeating-linear-gradient(90deg, currentColor 0 1px, transparent 1px 30px) bottom left / 100% 100% no-repeat,
    repeating-linear-gradient(90deg, currentColor 0 1px, transparent 1px 6px) bottom left / 100% 40% no-repeat;
}

/* dimension: end caps + mid tick */
.dimension {
  height: 0.7em;
  background:
    linear-gradient(currentColor, currentColor) center / 100% 1px no-repeat,
    linear-gradient(currentColor, currentColor) left / 1px 100% no-repeat,
    linear-gradient(currentColor, currentColor) center / 1px 100% no-repeat,
    linear-gradient(currentColor, currentColor) right / 1px 100% no-repeat;
}
```

Background tiles at an exact pixel pitch can end on half a tick. Size the element to a multiple of the pitch plus 1px, or use `background-repeat: space` for dots and ticks.

## Dot sequences

Inline SVG is simplest. Elapsed/remaining state is a class on each dot.

```html
<!-- phase: sliver, oval, full, full, full, oval, sliver -->
<svg class="phase" viewBox="0 0 70 10" aria-hidden="true" fill="currentColor">
  <ellipse cx="3"  cy="5" rx="0.9" ry="4.5"/>
  <ellipse cx="13" cy="5" rx="2.6" ry="4.5"/>
  <circle  cx="25" cy="5" r="4.5"/>
  <circle  cx="35" cy="5" r="4.5"/>
  <circle  cx="45" cy="5" r="4.5"/>
  <ellipse cx="57" cy="5" rx="2.6" ry="4.5"/>
  <ellipse cx="67" cy="5" rx="0.9" ry="4.5"/>
</svg>
```

```css
/* ramp: n dots growing */
.ramp { display: inline-flex; align-items: center; gap: 0.6em; }
.ramp i { width: calc(var(--i) * 0.14em + 0.12em); aspect-ratio: 1; border-radius: 50%; background: currentColor; }

/* slants */
.slants i { display: inline-block; width: 0.9em; height: 0.45em; border-radius: 50%; background: currentColor; transform: rotate(-25deg); }

/* hatch */
.hatch { width: 1.6em; height: 1em; background: repeating-linear-gradient(115deg, currentColor 0 1px, transparent 1px 3px); }
```

## Tags

```css
.pill, .box {
  display: inline-flex; align-items: center;
  padding: 0.15em 0.75em;
  border: 1px solid currentColor;
  font-family: var(--font-mono); text-transform: uppercase; letter-spacing: 0.1em;
  font-variant-numeric: tabular-nums; line-height: 1.2;
}
.pill { border-radius: 999px; }
.box  { border-radius: 0; }
```

Separators in codes: `.` for a serial (`BER.488`), ` / ` with spaces for a pair (`AMS / 831`), `-` for an id (`LON-005`), `/` without spaces for a season (`A/W 26`).

## Glyph in a hero letter

Place an absolutely positioned glyph over the counter of one letter. Wrap the letter:

```html
<div class="hero">WAREH<span class="hero-mark">O</span>USE</div>
```

```css
.hero-mark { position: relative; }
.hero-mark::after {
  content: '+'; position: absolute; left: 50%; top: 50%;
  transform: translate(-50%, -50%);
  font-size: 0.32em; /* inherits the ink colour */
}
```

The glyph sits in the counter, which is surface, so it must be **ink**. A surface-coloured glyph there is invisible. Check the position by eye in each font: counters differ.

## Emblems (SVG, viewBox 0 0 100 100, stroke 1.5, fill none)

```html
<!-- vesica -->
<svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="1.5">
  <circle cx="38" cy="50" r="28"/><circle cx="62" cy="50" r="28"/>
  <path d="M50 26.3 A28 28 0 0 1 50 73.7 A28 28 0 0 1 50 26.3Z" fill="currentColor" stroke="none"/>
</svg>

<!-- seal: rim text on a path, tick dial, centre -->
<svg viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="1">
  <circle cx="50" cy="50" r="48"/>
  <circle cx="50" cy="50" r="36"/>
  <path id="rim" d="M50 50 m-42 0 a42 42 0 1 1 84 0" />
  <text font-family="monospace" font-size="7" letter-spacing="2" fill="currentColor" stroke="none">
    <textPath href="#rim" startOffset="50%" text-anchor="middle">SITE NAME</textPath>
  </text>
  <!-- ticks: generate 60 lines in code, every 5th longer -->
</svg>
```

Generate repeated parts (ticks, rays, halftone dots) in code from angles and radii, never by hand. In Angular, compute them in a `readonly` array and render with `@for`.

```ts
const ticks = Array.from({ length: 60 }, (_, i) => {
  const a = (i / 60) * Math.PI * 2, r1 = 36, r2 = i % 5 ? 33 : 30;
  return { x1: 50 + r1 * Math.cos(a), y1: 50 + r1 * Math.sin(a), x2: 50 + r2 * Math.cos(a), y2: 50 + r2 * Math.sin(a) };
});
```

## Captions and counters

```html
<p class="data">FIG. 03 <span class="rule" style="flex:0 0 2.75rem"></span> Title</p>
<span class="data">01/04</span>
```

`.data` is the data voice: mono, uppercase, wide tracking, tabular numerals, flex with a small gap.

## Spread, pair, bracket

```html
<div class="spread"><span>UNITED</span><span>STATES</span><span>OF</span><span>AMERICA</span></div>
<div class="pair"><span>2026</span><span>STATUS</span></div>
<span class="data">[DELIVERY SYSTEMS]</span>
```

```css
.spread { display: flex; justify-content: space-between; gap: 0.5em; }
.pair { display: grid; line-height: 1.25; }
```

On a narrow container, lower the tracking of `.spread` with a container query before letting it wrap.

## Chevron and chain

```html
<!-- chevron: 5 dots on a > path -->
<svg viewBox="0 0 14 26" fill="currentColor" aria-hidden="true">
  <circle cx="2" cy="2" r="2"/><circle cx="7" cy="7.5" r="2"/><circle cx="12" cy="13" r="2"/>
  <circle cx="7" cy="18.5" r="2"/><circle cx="2" cy="24" r="2"/>
</svg>
```

```ts
// chain: n circles overlapping by a third, on one line; the current one filled
const r = 10, step = r * 1.4;
const links = Array.from({ length: n }, (_, i) => ({ cx: r + 4 + i * step, current: i === index }));
// viewBox width = (n - 1) * step + 2 * r + 8; draw the line from 0 to that width at cy
```

## Strip

```html
<button class="strip" type="submit">
  <span class="strip-label">SIGN IN</span>
  <span class="strip-go" aria-hidden="true">&gt;&gt;&gt;</span>
</button>
```

```css
.strip { display: flex; border: 1px solid currentColor; padding: 0; font: inherit; }
.strip-label { flex: 1; padding: 0.75em 1em; text-align: left; }
/* inverted cell: the parent's ink becomes the fill, the text takes the surface colour */
.strip-go { padding: 0.75em 1em; background: var(--ink, CanvasText); color: var(--surface, Canvas); }
```

## Monogram

```html
<svg viewBox="0 0 22 32" fill="none" stroke="currentColor" stroke-width="2.5" aria-hidden="true">
  <rect x="1.25" y="1.25" width="19.5" height="29.5" rx="6"/>
</svg>
```

Set the letter over it in the grotesk, or draw it as a path. Use the brand's initial only.
