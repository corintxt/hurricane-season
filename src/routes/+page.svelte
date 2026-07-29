
<script lang="ts">
  import Scrolly from '$lib/Scrolly.svelte';
  import { crossfade } from 'svelte/transition';

  // Active step index bound from <Scrolly>
  let currentStep = 0;

  // One frame per Atlantic season, 1950-2025. Built by scripts/optimize-maps.sh
  // from the source PNGs in static/map/ (1136x906) into two WebP widths.
  const YEARS = Array.from({ length: 2025 - 1950 + 1 }, (_, i) => 1950 + i);

  const slides = YEARS.map((year) => ({
    year,
    src: `/frames/majors_${year}-1136.webp`,
    srcset: `/frames/majors_${year}-640.webp 640w, /frames/majors_${year}-1136.webp 1136w`,
    alt: `Map of major Atlantic hurricane tracks in the ${year} season`
  }));

  // Rendered width of the panel in each layout regime. Declared explicitly so
  // the hidden prefetch images (below) resolve the same way the visible one
  // does. Above 1100px the scrolly breaks out of the reading column, so the
  // browser needs the larger figure or it keeps picking 640w and upscaling.
  const SIZES = '(max-width: 900px) 90vw, (max-width: 1100px) 62vw, 670px';

  // Only the active frame plus its immediate neighbours are ever in the DOM, so
  // the browser fetches a handful of images rather than all 76. The neighbours
  // are hidden but still requested, which warms the cache before the crossfade
  // reaches them.
  const PRELOAD_RADIUS = 3;
  $: neighbours = slides.filter(
    (_, i) => i !== currentStep && Math.abs(i - currentStep) <= PRELOAD_RADIUS
  );

  // Short crossfade: steps are now ~a third of a screen each, so a slow fade
  // would still be running when the next frame arrives.
  const [send, receive] = crossfade({ duration: 120 });
</script>

<style>
  :root {
    color-scheme: light dark;
    /* Body type for everything; headings inherit so H1 matches rest */
    font-family: system-ui, -apple-system, BlinkMacSystemFont,
                 "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  }

  main {
    display: grid;
    grid-template-columns: 1fr min(70ch, 90vw) 1fr;
  }

  .content {
    grid-column: 2;
    padding-block: 12vh;
  }

  /* Page heading matches body font per your preference */
  h1 {
    font-family: inherit;
    font-weight: 700;
    font-size: clamp(2rem, 5vw, 3rem);
    line-height: 1.1;
    margin-bottom: 0.5rem;
  }

  /* Two-column scrollytelling layout (sticky left, steps right) */
  .layout {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: clamp(1rem, 2vw, 2rem);
    align-items: start;
    margin-top: 2rem;
  }

  /* Once the two-column layout kicks in, let the scrolly break out of the 70ch
     reading column so the maps render larger. The article text stays at its
     measure.

     calc(150% - 1rem) is the width that makes the image column exactly 1.5x the
     un-broken size. Narrow desktops can't fit that, so it's clamped to 94vw and
     they get whatever the viewport allows rather than reverting to the small
     column. Percentages resolve against .content either way, so the margins
     re-centre the block at any resulting width. */
  @media (min-width: 901px) {
    .layout {
      --layout-width: min(calc(150% - 1rem), 94vw);
      gap: 2rem;
      width: var(--layout-width);
      margin-inline: calc((100% - var(--layout-width)) / 2);
    }
  }

  /* Sticky graphic panel */
  .sticky {
    position: sticky;
    top: 12vh;
    align-self: start;
    padding: 1rem;
    border: 1px solid rgba(128, 128, 128, 0.3);
    border-radius: 8px;
    background: #fffdf5;
  }

  .image-container {
    position: relative;
    aspect-ratio: 1136/906;   /* matches the source map frames */
  }

  .hero {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border-radius: 6px;
    object-fit: contain;
  }

  /* Neighbouring frames: same box as .hero so srcset resolves identically,
     but invisible and inert. Present only to trigger the fetch. */
  .preload {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: contain;
    opacity: 0;
    pointer-events: none;
  }

  .meta {
    margin-top: .5rem;
    font-size: .9rem;
    color: #666;
  }

  /* Steps column */
  .steps {
    padding-top: 40vh;             /* push first step below the fold */
  }

  .steps .step {
    min-height: 35vh;              /* short: 76 frames, so one per third of a screen */
    display: grid;
    align-content: center;
    background: transparent;       /* keep transparent so sticky panel is visible */
  }

  .steps .step p {
    font: 600 1.1rem/1.45 system-ui, sans-serif;
    font-variant-numeric: tabular-nums;
    text-align: center;
    background: #f5f5f5;
    padding: .6rem 1rem;
    border-radius: .75rem;
    box-shadow: 0 1px 0 rgba(0, 0, 0, 0.08);
    opacity: .45;
    transition: opacity .2s ease;
  }


  .steps .step.active p {
    outline: 1px solid #ccc;
    opacity: 1;
  }

  /* Small screens: overlay layout */
  @media (max-width: 900px) {
    .layout {
      display: block;
      position: relative;
    }
    .sticky {
      position: sticky;
      top: 10vh;
      z-index: 0;
      height: 80vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }
    .image-container {
      aspect-ratio: auto;
      height: 100%;
    }
    .steps {
      position: relative;
      z-index: 1;
      margin-top: -70vh;
      padding-top: 60vh;           /* push first step below the fold on mobile */
    }
    .steps .step {
      min-height: 30vh;
      padding: .5rem 1rem;
    }
    .steps .step p {
      background: rgba(255, 255, 255, 0.85);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    }
  }

  /* Post-scrolly article section */
  .post-scrolly {
    margin-top: 4rem;
    padding-top: 3rem;
    border-top: 1px solid rgba(128, 128, 128, 0.3);
  }

  .post-scrolly h2 {
    font-weight: 700;
    font-size: clamp(1.5rem, 3vw, 2rem);
    margin-bottom: 1.5rem;
  }

  .post-scrolly p {
    font-size: 1.1rem;
    line-height: 1.7;
    margin-bottom: 1.5rem;
    color: #333;
  }

  @media (prefers-color-scheme: dark) {
    .post-scrolly p {
      color: #ccc;
    }
  }

  /* Reduce animation if user prefers */
  @media (prefers-reduced-motion: reduce) {
    * { scroll-behavior: auto; }
  }
</style>

<main>
  <div class="content">
    <h1>Hurricane Season</h1>
    <h2>The strongest storms in the Atlantic are happening more often</h2>
    <p>
      The maps below show every hurricane of Category 3 or higher in the Atlantic from 1950 through 2025. Each frame represents a single season, with the strongest storms highlighted in red. Use the scroll to explore how the frequency and intensity of these storms have changed over time.
    </p>

    <div class="layout">
      <!-- Sticky side (swap images per active step) -->
      <aside class="sticky">
        <div class="image-container">
          {#each slides as s, i (i)}
            {#if i === currentStep}
              <img
                class="hero"
                src={s.src}
                srcset={s.srcset}
                sizes={SIZES}
                alt={s.alt}
                width="1136"
                height="906"
                fetchpriority="high"
                decoding="async"
                in:receive={{key: 'hero'}}
                out:send={{key: 'hero'}}
              />
            {/if}
          {/each}

          {#each neighbours as s (s.year)}
            <img
              class="preload"
              src={s.src}
              srcset={s.srcset}
              sizes={SIZES}
              alt=""
              aria-hidden="true"
              fetchpriority="low"
              decoding="async"
            />
          {/each}
        </div>
        <div class="meta">
          {slides[currentStep ?? 0]?.year} &middot; {(currentStep ?? 0) + 1} of {slides.length}
        </div>
      </aside>

      <!-- Steps drive the sticky image via bind:value: one short step per frame -->
      <div class="steps">
        <Scrolly bind:value={currentStep}>
          {#each slides as s, i (s.year)}
            <div class="step" class:active={currentStep === i}>
              <p>{s.year}</p>
            </div>
          {/each}
        </Scrolly>
      </div>
    </div>

    <!-- Normal scrolling text section after scrollytelling -->
    <article class="post-scrolly">
      <h2>Increasing intensity</h2>
      <p>
        As the conflict continues into its fourth year, the humanitarian toll remains staggering.
        Millions of Ukrainians have been displaced, with many seeking refuge in neighboring
        European countries. The United Nations estimates that over 14 million people require
        humanitarian assistance.
      </p>
      <p>
        The economic impact extends far beyond Ukraine's borders. Global food prices have
        fluctuated dramatically, as Ukraine—once known as the "breadbasket of Europe"—struggles
        to maintain agricultural exports. Energy markets have been equally volatile, with European
        nations scrambling to reduce dependence on Russian gas.
      </p>
      <p>
        The coming months will be critical. Both sides face logistical
        challenges that could influence the trajectory of negotiations. Whether the current
        diplomatic momentum can translate into lasting peace remains an open question—one that
        will shape the future of European security for generations to come.
      </p>
    </article>
  </div>
</main>
