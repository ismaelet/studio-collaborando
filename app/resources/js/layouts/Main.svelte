<script lang="ts">
  import type { Snippet } from "svelte";

  import Header from "@/components/header/Header.svelte";
  import Footer from "@/components/footer/Footer.svelte";

  let {
    location,
    floating = false,
    children,
  }: {
    location?: string;
    floating?: boolean;
    children: Snippet;
  } = $props();
</script>

<div class="view-wrapper" data-floating={floating}>
  <Header currentLocation={location} {floating} />

  <main>
    <div class="content-grid">
      {@render children()}
    </div>
  </main>
</div>

<Footer />

<style>
  .view-wrapper {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: max-content minmax(0, 1fr);
    min-height: 100svh;
  }

  .view-wrapper[data-floating="true"] {
    display: block;
  }

  main {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
  }
</style>
