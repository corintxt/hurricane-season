# hurricane-season

A SvelteKit scrollytelling piece on major Atlantic hurricanes.

Scrolling advances a sticky map panel through 76 frames — one per Atlantic season from 1950 to 2025 — each showing every Category 3+ storm track for that year. The steps alongside are bare year labels, so the sequence reads as a timeline being scrubbed rather than a series of captioned slides. A short article section follows.

## Structure

```
scripts/
└── optimize-maps.sh         # PNG source frames -> responsive WebP
src/
├── lib/
│   └── Scrolly.svelte       # IntersectionObserver-based scroll tracker
└── routes/
    └── +page.svelte         # The piece
static/
├── map/                     # Source frames, majors_YYYY.png (1136x906)
└── frames/                  # Generated WebP, majors_YYYY-{1136,640}.webp
```

## Images

The frames in `static/map/` are build inputs, not what the page serves. `scripts/optimize-maps.sh` re-encodes them to WebP at two widths:

| variant | avg / frame | series total |
|---|---|---|
| `majors_YYYY.png` (source) | 183 KB | 13.6 MB |
| `majors_YYYY-1136.webp` | 47 KB | 3.5 MB |
| `majors_YYYY-640.webp` | 22 KB | 1.6 MB |

Quality is set to 85. These are flat-colour graphics with fine text and thin coastlines, which lossy encoders can smear — q85 was checked against the source at 1:1 on the legend before being adopted.

```sh
./scripts/optimize-maps.sh    # requires cwebp (brew install webp) and sips
```

Re-run it after changing anything in `static/map/`. Widths and quality are constants at the top of the script.

> `static/map/` sits inside `static/`, so those 13.6 MB of unused PNGs are copied into the deploy. To keep them out, move the folder outside `static/` and update `SRC` in the script.

## Loading strategy

The page never loads the full series. `+page.svelte` keeps only the active frame plus `PRELOAD_RADIUS` (3) neighbours in the DOM; the neighbours are rendered at zero opacity purely to warm the cache before the crossfade reaches them. A first paint is therefore 4 images, not 76 — roughly 190 KB on desktop, less on mobile.

`loading="lazy"` would not work here: every frame is absolutely positioned in the same stack inside the viewport, so the browser would consider all 76 visible and fetch them at once. The windowing is what does the work.

`sizes` is declared explicitly rather than left to layout, because the hidden preload images would otherwise resolve against their own rendered box and pull the wrong variant.

## `Scrolly.svelte`

A reusable component that wraps `.step` elements and uses `IntersectionObserver` to report which one is active. Binds the active step index via `bind:value`.

**Props:**
- `value` — bound integer, updated to the index of the currently active step
- `stepSelector` — CSS selector for step elements (default: `'.step'`)
- `rootMargin` — root margin defining the trigger band (default: `'-40% 0px -40% 0px'`)

**Events:** `change`, with `{ index }`.

**Usage:**
```svelte
<Scrolly bind:value={currentStep}>
  <div class="step">Step one content</div>
  <div class="step">Step two content</div>
</Scrolly>
```

The observer uses a narrow band across the middle of the viewport with `threshold: 0`, and tracks the set of steps touching it. When more than one qualifies it picks the step whose centre is nearest the viewport midline. That matters at this step density: with steps well under a screen tall, several can intersect at once, and `IntersectionObserver` does not hand entries back in scroll order — taking whichever entry was processed last makes the frame jump around.

Step height is left to the page.

## `+page.svelte`

- A `slides` array derives filenames, `srcset` and alt text from the year range
- One step per frame, rendered from the same array so labels and images cannot drift
- Svelte's `crossfade` transition swaps images as `currentStep` changes
- Two-column grid layout on desktop (sticky map left, year labels right)
- Overlay layout on mobile (map sticky behind semi-transparent step cards)
- Post-scrolly `<article>` section for conventional long-form text

## Layout

**Desktop (>900px):** `2fr 1fr` grid — sticky map panel occupies the left two-thirds, scrolling steps the right third. The scrolly breaks out of the 70ch reading column so the maps render about 1.5× the width the text measure would allow, clamped to 94vw so narrow desktops get whatever fits rather than snapping back to the small column. Body text stays at 70ch.

**Mobile (≤900px):** Single column with the map panel sticky at the top and step cards overlaid on top with a semi-transparent background.

Steps are 35vh on desktop and 30vh on mobile — roughly three frames per screen of scrolling, or about 27 screens for the full series.

## Developing

```sh
npm install
npm run dev
# or open in browser automatically:
npm run dev -- --open
```

## Building

```sh
npm run build
npm run preview   # preview the production build
```

> To deploy, install a [SvelteKit adapter](https://svelte.dev/docs/kit/adapters) for your target environment.
