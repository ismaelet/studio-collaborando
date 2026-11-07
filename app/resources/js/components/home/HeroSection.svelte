<script lang="ts">
  import Button from "@/components/Button.svelte";
  import background from "@images/landing/hero-background.webp";
  import Facebook from "@icons/Facebook.svelte";
  import Email from "@icons/Email.svelte";
  import WhatsApp from "@icons/WhatsApp.svelte";
  import Phone from "@icons/Phone.svelte";

  const socialLinks = [
    { name: "Facebook", href: "#contatti", icon: Facebook },
    { name: "E-mail", href: "#contatti", icon: Email },
    { name: "WhatsApp", href: "#contatti", icon: WhatsApp },
    { name: "Telefono", href: "#contatti", icon: Phone },
  ];
</script>

<section
  class="hero fill-width"
  id="home"
  aria-labelledby="hero-title"
  style={`--hero-image: url("${background}")`}
>
  <div class="hero-content">
    <!-- Contacts -->
    <aside class="hero-socials dark justify-self-start" aria-label="Contatti social">
      <span class="hero-line" aria-hidden="true"></span>
      {#each socialLinks as social (social.name)}
        <a
          class="text-heading-400 transition-colors hover:text-secondary-300"
          href={social.href}
          aria-label={social.name}
        >
          <svelte:component this={social.icon} class="h-6 max-w-6 drop-shadow-md/30 " />
        </a>
      {/each}
    </aside>

    <!-- Hero Card -->
    <div class="hero-card">
      <div class="hero-title">
        <p>Psicologia · Laboratori · Pet Therapy</p>
        <h1 id="hero-title">Studio Collaborando</h1>
      </div>
      <span class="title-rule" aria-hidden="true"></span>
      <p class="hero-name">Dott.ssa Sara Sperandio</p>
      <p class="hero-description">
        Psicologa cognitiva e psicogeriatra con specializzazioni in difficoltà scolastiche,
        comportamentali, stimolazione cognitiva e pet therapy.
      </p>
      <Button href="#metodo" class="mx-auto">Esplora</Button>
    </div>

    <!-- Scroll button -->
    <a class="hero-scroll justify-self-end group" href="#metodo">
      <span class="hero-scroll-text text-white transition-colors group-hover:text-secondary-300"
        >Esplora</span
      >
      <span class="hero-line transition-transform group-hover:translate-y-4" aria-hidden="true"
      ></span>
    </a>
  </div>
</section>

<style>
  .hero {
    position: relative;
    display: grid;
    min-height: 650px;
    height: min(1080px, 100svh);
    place-items: center;
    overflow: hidden;
    background: #eee;
    background-image:
      linear-gradient(hsla(35, 20%, 80%, 0.3), hsla(35, 20%, 80%, 0.3)), var(--hero-image);
    background-position: 100% 45%;
    background-repeat: no-repeat;
    background-size: cover;
  }

  .hero-content {
    position: relative;
    display: grid;
    width: 100%;
    height: 100%;
    grid-template-columns: minmax(0, 1fr) minmax(0, max-content) minmax(0, 1fr);
    align-items: center;
    justify-items: center;
    padding: 6rem var(--spacing-content-padding) var(--spacing-content-padding);
  }

  .hero-card {
    display: grid;
    max-width: min(840px, 100%);
    justify-items: center;
    gap: 1.5rem;
    padding: clamp(2rem, 5vw, 4rem);
    background: rgb(255 250 243 / 60%);
    box-shadow: 0 35px 80px rgb(83 50 33 / 35%);
    backdrop-filter: blur(12px);
    text-align: center;
  }

  .hero-title {
    display: grid;
    justify-items: center;
    gap: 1rem;
  }

  .hero-title p,
  .hero-name {
    margin: 0;
    color: #b96f71;
    font-family: var(--font-heading);
    font-size: 0.75rem;
    letter-spacing: 0.22em;
    text-transform: uppercase;
  }

  h1 {
    margin: 0;
    color: var(--color-heading-400);
    font-family: var(--font-serif);
    font-size: clamp(2.4rem, 5vw, 4rem);
    font-weight: 400;
    letter-spacing: 0.15em;
    line-height: 1.12;
    white-space: nowrap;
  }

  .title-rule {
    width: 80px;
    height: 1px;
    background: var(--color-secondary-300);
  }

  .hero-name {
    color: #8b6655;
    font-size: clamp(0.9rem, 1.4vw, 1.125rem);
    letter-spacing: 0.22em;
  }

  .hero-description {
    max-width: 560px;
    margin: 0;
    color: var(--color-text-400);
    font-size: clamp(0.95rem, 1.3vw, 1.125rem);
    line-height: 1.8;
  }

  .hero-socials,
  .hero-scroll {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
  }

  .hero-line {
    background: hsl(0, 0%, 100%, 0.8);
    width: 1px;
    height: 80px;
  }

  .hero-socials a {
    display: grid;
    width: 24px;
    height: 24px;
    place-items: center;
  }

  .hero-scroll-text {
    text-transform: uppercase;
    writing-mode: vertical-rl;
    font-size: var(--text-base);
    letter-spacing: 0.2em;
  }

  @media (max-width: 850px) {
    .hero {
      min-height: 720px;
      height: 100svh;
    }

    .hero-content {
      grid-template-columns: minmax(0, 1fr);
      padding: 96px 1.25rem 2rem;
    }

    .hero-card {
      width: min(640px, 100%);
    }

    h1 {
      white-space: normal;
    }

    .hero-socials,
    .hero-scroll {
      display: none;
    }
  }
</style>
