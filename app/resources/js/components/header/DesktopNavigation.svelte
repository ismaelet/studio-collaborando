<script lang="ts">
  import DesktopLink from "./DesktopLink.svelte";
  import type { NavigationLink } from "./HeaderContext";

  let { links }: { links: NavigationLink[] } = $props();
</script>

<nav class="desktop-navigation">
  <ul class="flex items-center gap-8">
    {#each links as link, index (link.route)}
      <DesktopLink {link} />
    {/each}
  </ul>
</nav>
