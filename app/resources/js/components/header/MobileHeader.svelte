<script lang="ts">
  import HamburgerIcon from "./HamburgerIcon.svelte";
  import HeaderLogo from "./Logo.svelte";
  import MobileNavigation from "./MobileNavigation.svelte";
  import type { NavigationLink } from "./HeaderContext";

  let { links, className = "" }: { links: NavigationLink[]; className?: string } = $props();
</script>

<section
  class={`mobile-header grid grid-cols-[minmax(0,1fr)_0fr_auto] items-center gap-2 px-content-padding py-2 ${className}`}
>
  <div class="flex items-center gap-4">
    <HeaderLogo />
  </div>

  <div class="flex items-center justify-center gap-4"></div>

  <div class="flex items-center justify-end gap-4">
    <HamburgerIcon className="relative z-10" />
  </div>

  <MobileNavigation {links} />
</section>
