<script lang="ts">
  import activeUnderline from "@images/landing/nav-underline.svg";
  import HeaderLogo from "./Logo.svelte";

  type NavigationLink = {
    label: string;
    href: string;
    locationTag: string;
  };

  let {
    currentLocation,
    floating = false,
  }: {
    currentLocation?: string;
    floating?: boolean;
  } = $props();

  let navigationIsOpen = $state(false);
  const links: NavigationLink[] = [
    { label: "Home", href: "#home", locationTag: "home" },
    { label: "Servizi", href: "#servizi", locationTag: "services" },
    { label: "Pet Therapy", href: "#servizi", locationTag: "pet-therapy" },
    { label: "Videocorsi", href: "#servizi", locationTag: "courses" },
    { label: "Contatti", href: "#contatti", locationTag: "contacts" },
  ];
</script>

<header class="site-header" data-floating={floating} data-navigation-open={navigationIsOpen}>
  <div class="header-content bg-background-500/80 shadow-2xl/10 backdrop-blur-md">
    <a class="brand" href="/" aria-label="Studio Collaborando - Homepage">
      <HeaderLogo />
    </a>

    <nav class="desktop-navigation" aria-label="Navigazione principale">
      {#each links as link (link.locationTag)}
        <a
          href={link.href}
          class:active={currentLocation === link.locationTag ||
            (!currentLocation && link.locationTag === "home")}
          style={`--active-underline: url("${activeUnderline}")`}
        >
          {link.label}
        </a>
      {/each}
      <a class="login-link" href="/login">Login</a>
    </nav>

    <button
      class="menu-toggle"
      type="button"
      aria-label={navigationIsOpen ? "Chiudi il menu" : "Apri il menu"}
      aria-expanded={navigationIsOpen}
      onclick={() => (navigationIsOpen = !navigationIsOpen)}
    >
      <span></span>
      <span></span>
    </button>
  </div>

  {#if navigationIsOpen}
    <nav class="mobile-navigation" aria-label="Navigazione principale">
      {#each links as link (link.locationTag)}
        <a href={link.href} onclick={() => (navigationIsOpen = false)}>{link.label}</a>
      {/each}
      <a href="/login" onclick={() => (navigationIsOpen = false)}>Login</a>
    </nav>
  {/if}
</header>

<style>
  .site-header {
    position: fixed;
    inset: 0 0 auto 0;
    z-index: 20;
    width: 100%;
  }

  .header-content {
    display: flex;
    width: 100%;
    min-height: 92px;
    align-items: center;
    justify-content: space-between;
    gap: 2rem;
    padding: 0.5rem 2rem;
  }

  .brand {
    display: inline-flex;
    flex-shrink: 0;
  }

  .desktop-navigation {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: clamp(1rem, 2.2vw, 2rem);
  }

  .desktop-navigation a,
  .mobile-navigation a {
    color: var(--color-heading-400);
    font-family: var(--font-heading);
    font-size: 1rem;
    text-decoration: none;
    transition: color 160ms ease;
  }

  .desktop-navigation a:not(.login-link) {
    padding: 20px 4px;
  }

  .desktop-navigation a:hover,
  .desktop-navigation a.active,
  .mobile-navigation a:hover {
    color: var(--color-secondary-300);
  }

  .desktop-navigation a.active {
    position: relative;
    text-decoration: none;
  }

  .desktop-navigation a.active::after {
    position: absolute;
    bottom: 19px;
    left: 4px;
    width: 28px;
    height: 2px;
    background-image: var(--active-underline);
    content: "";
  }

  .desktop-navigation .login-link {
    min-width: 88px;
    border: 1px solid var(--color-heading-400);
    border-radius: 999px;
    padding: 0.55rem 1.4rem;
    text-align: center;
  }

  .menu-toggle {
    display: none;
    width: 42px;
    height: 42px;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 6px;
    border: 1px solid var(--color-heading-400);
    border-radius: 50%;
    background: transparent;
    cursor: pointer;
  }

  .menu-toggle span {
    width: 16px;
    height: 1px;
    background: currentColor;
  }

  .mobile-navigation {
    display: none;
  }

  @media (max-width: 850px) {
    .header-content {
      min-height: 76px;
      padding-inline: 1.25rem;
    }

    .desktop-navigation {
      display: none;
    }

    .menu-toggle {
      display: flex;
    }

    .mobile-navigation {
      display: grid;
      gap: 1.25rem;
      padding: 0 1.5rem 1.5rem;
    }
  }
</style>
