
<script lang="ts">
    // From: Connor Rothschild's Svelte Scrollytelling Starter - More Complete Version
  import { onMount, onDestroy, createEventDispatcher } from 'svelte';

  export let value: number | undefined;
  export let stepSelector = '.step'; // from Connor's usage
  export let rootMargin = '0px 0px -50% 0px'; // "threshold" feel; tweak as needed

  const dispatch = createEventDispatcher();
  let container: HTMLElement;

  let io: IntersectionObserver;
  let steps: Element[] = [];

  function updateActive(entry: IntersectionObserverEntry) {
    const el = entry.target as HTMLElement;
    const i = steps.indexOf(el);
    if (i !== -1 && entry.isIntersecting) {
      value = i;
      dispatch('change', { index: i, entry });
    }
  }

  onMount(() => {
    steps = Array.from(container.querySelectorAll(stepSelector));
    io = new IntersectionObserver((entries) => {
      entries.forEach(updateActive);
    }, { root: null, rootMargin, threshold: 0.5 });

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
  /* Keep styles minimal; layout is up to the page */
  .scrolly :global(.step) {
    min-height: 80vh;
    display: grid;
    place-items: center;
  }
</style>
