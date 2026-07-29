
<script lang="ts">
    // From: Connor Rothschild's Svelte Scrollytelling Starter - More Complete Version
  import { onMount, onDestroy, createEventDispatcher } from 'svelte';

  export let value: number | undefined;
  export let stepSelector = '.step'; // from Connor's usage
  // Narrow band across the middle of the viewport. Steps shorter than the band
  // are fine: ties are broken below by distance to the centre line.
  export let rootMargin = '-40% 0px -40% 0px';

  const dispatch = createEventDispatcher();
  let container: HTMLElement;

  let io: IntersectionObserver;
  let steps: Element[] = [];

  // Steps currently touching the band. More than one can qualify at a time, and
  // IntersectionObserver does not hand them back in scroll order, so we keep the
  // set and decide ourselves rather than letting the last entry processed win.
  const inBand = new Set<Element>();

  function selectActive() {
    if (inBand.size === 0) return; // between bands: hold the last frame

    const line = window.innerHeight / 2;
    let best: Element | null = null;
    let bestDistance = Infinity;

    for (const el of inBand) {
      const rect = el.getBoundingClientRect();
      const distance = Math.abs((rect.top + rect.bottom) / 2 - line);
      if (distance < bestDistance) {
        bestDistance = distance;
        best = el;
      }
    }

    const i = best ? steps.indexOf(best) : -1;
    if (i !== -1 && i !== value) {
      value = i;
      dispatch('change', { index: i });
    }
  }

  onMount(() => {
    steps = Array.from(container.querySelectorAll(stepSelector));
    io = new IntersectionObserver((entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) inBand.add(entry.target);
        else inBand.delete(entry.target);
      }
      selectActive();
    }, { root: null, rootMargin, threshold: 0 });

    steps.forEach((el) => io.observe(el));
  });

  onDestroy(() => {
    if (io) {
      steps.forEach((el) => io.unobserve(el));
      io.disconnect();
    }
  });
</script>

<!-- Slot just wraps your step elements; we also allow a sticky area next to it if desired -->
<div bind:this={container} class="scrolly">
  <slot />
</div>

<style>
  /* Keep styles minimal; step height is up to the page */
  .scrolly :global(.step) {
    display: grid;
    place-items: center;
  }
</style>
