<script lang="ts">
  import { onMount, setContext } from "svelte";
  import DesktopHeader from "./DesktopHeader.svelte";
  import MobileHeader from "./MobileHeader.svelte";
  import { HEADER_CONTEXT, type HeaderContextValue, type NavigationLink } from "./HeaderContext";

  let { currentLocation, floating = false }: { currentLocation?: string; floating?: boolean } =
    $props();
  let headerElement: HTMLElement;
  let headerHeight = $state(0);
  let navigationIsOpen = $state(false);

  const links: NavigationLink[] = [
    { label: "Metodo", route: "#metodo" },
    { label: "Servizi", route: "#servizi" },
    { label: "Formazione", route: "#formazione" },
    { label: "Contatti", route: "#contatti" },
  ];

  setContext<HeaderContextValue>(HEADER_CONTEXT, {
    get currentLocation() {
      return currentLocation;
    },
    get navigationIsOpen() {
      return navigationIsOpen;
    },
    toggleNavigation(open) {
      navigationIsOpen = open ?? !navigationIsOpen;
    },
  });

  onMount(() => {
    const syncHeight = () => {
      headerHeight = headerElement.offsetHeight;
    };
    syncHeight();
    const observer = new ResizeObserver(syncHeight);
    observer.observe(headerElement);
    window.addEventListener("resize", syncHeight);
    return () => {
      observer.disconnect();
      window.removeEventListener("resize", syncHeight);
    };
  });
</script>

<div style:height={floating ? undefined : `${headerHeight}px`}>
  <header
    bind:this={headerElement}
    class="fixed top-0 left-0 z-10 w-full bg-background-400/80 shadow-2xl/5 backdrop-blur-md transition-colors"
    data-navigation-open={navigationIsOpen}
  >
    <DesktopHeader className="hidden lg:grid" {links} />
    <MobileHeader className="lg:hidden" {links} />
  </header>
</div>
