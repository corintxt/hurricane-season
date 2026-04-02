
<script lang="ts">
  import Scrolly from '$lib/Scrolly.svelte';
  import { crossfade } from 'svelte/transition';

  // Active step index bound from <Scrolly>
  let currentStep = 0;

  // PATTERN 1: local array for quick iteration/prototyping
  const slides = [
    { src: 'https://scrolly.corinfaife.co/img/Ukraine1.jpg', alt: 'Lead image' },
    { src: 'https://scrolly.corinfaife.co/img/Ukraine2.jpg', alt: 'First detail image' },
    { src: 'https://scrolly.corinfaife.co/img/Ukraine3.jpg', alt: 'Second detail image' },
    { src: 'https://scrolly.corinfaife.co/img/Ukraine4.jpg', alt: 'Closing image' }
  ];

  // Nice, simple crossfade as steps change
  const [send, receive] = crossfade({ duration: 250 });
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
    aspect-ratio: 3/4;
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
    min-height: 90vh;              /* generous while learning */
    display: grid;
    align-content: center;
    background: transparent;       /* keep transparent so sticky panel is visible */
  }

  .steps .step p {
    font: 600 1.1rem/1.45 system-ui, sans-serif;
    background: #f5f5f5;
    padding: 1.25rem 1rem;
    border-radius: .75rem;
    box-shadow: 0 1px 0 rgba(0, 0, 0, 0.08);
  }

  .steps .step.active p {
    outline: 1px solid #ccc;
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
      min-height: 70vh;
      padding: 1rem;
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
    <h1>War in Ukraine</h1>
    <h2>A scrolly demo featuring images, sections and body text</h2>
    <p>
      Scroll down: as each step enters the viewport, the image
      on the left updates. The intro uses “sticky graphic + steps” pattern,
      with paragraph text after.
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
                alt={s.alt}
                loading="eager"
                in:receive={{key: 'hero'}}
                out:send={{key: 'hero'}}
              />
            {/if}
          {/each}
        </div>
        <div class="meta">
          Image {(currentStep ?? 0) + 1} of {slides.length}
        </div>
      </aside>

      <!-- Steps drive the sticky image via bind:value -->
      <div class="steps">
        <Scrolly bind:value={currentStep}>
          <div class="step" class:active={currentStep === 0}>
            <p><strong>Donbas:</strong> The deadly frontline of the Russia-Ukraine war. A steel manufacturing powerhouse, the region is well connected to the Sea of Azov by rivers and man-made canals. It is also known for its fertile agricultural ground and rich mineral deposits.</p>
          </div>

          <div class="step" class:active={currentStep === 1}>
            <p><strong>Pokrovsk:</strong> An important logistics hub for transportation. It is located 56 kilometres (35 mi) northwest of Donetsk. As of December 2025, the city is under Russian occupation</p>
          </div>

          <div class="step" class:active={currentStep === 2}>
            <p><strong>US Plan:</strong> The U.S.-led push to end Russia’s nearly 4-year-old war in Ukraine gained momentum late last year and is moving ahead in 2026, with leaders, diplomats and envoys traveling to a flurry of meetings to discuss a potential deal.</p>
          </div>

          <div class="step" class:active={currentStep === 3}>
            <p><strong>Russian advances:</strong> Russian forces made many significant advances in 2025. While it struggles to hold territory, Kyiv eyes economic and political fronts to turn its fortunes around.</p>
          </div>
        </Scrolly>
      </div>
    </div>

    <!-- Normal scrolling text section after scrollytelling -->
    <article class="post-scrolly">
      <h2>The Road Ahead</h2>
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
        Diplomatic efforts have intensified in recent months. The proposed peace framework
        includes provisions for territorial negotiations, security guarantees, and a pathway
        for Ukraine's European integration. However, significant obstacles remain, including
        disagreements over the status of occupied territories and the terms of any potential
        ceasefire.
      </p>
      <p>
        On the ground, Ukrainian forces continue to adapt their strategies, leveraging drone
        technology and asymmetric warfare tactics to counter Russia's numerical superiority.
        Western military aid has been crucial, though debates over the pace and scope of
        assistance continue in capitals from Washington to Berlin.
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
