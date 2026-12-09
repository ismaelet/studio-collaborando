<script lang="ts">
  import DesktopNavigation from "./DesktopNavigation.svelte";
  import HeaderLogo from "./Logo.svelte";
  import type { NavigationLink } from "./HeaderContext";
  import LoginButton from "./LoginButton.svelte";

  let { links, className = "" }: { links: NavigationLink[]; className?: string } = $props();
</script>

<div
  class={`desktop-header grid-cols-[max-content_0fr_auto] gap-4 px-content-padding py-4 ${className}`}
>
  <div class="flex items-center justify-start gap-4">
    <HeaderLogo />
  </div>

  <div class="flex items-center justify-center gap-4"></div>

  <div class="flex items-center justify-end gap-4">
    <DesktopNavigation {links} />
    <LoginButton />
  </div>
</div>
