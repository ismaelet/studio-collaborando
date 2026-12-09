<script lang="ts">
  import logo from "@images/landing/full-logo.png";
  import instagram from "@images/landing/footer-instagram.svg";
  import whatsapp from "@images/landing/footer-whatsapp.svg";

  const columns = [
    {
      title: "Navigazione",
      links: [
        { label: "Home", href: "#home" },
        { label: "Metodo", href: "#metodo" },
        { label: "Servizi", href: "#servizi" },
        { label: "Formazione", href: "#formazione" },
      ],
    },
    {
      title: "Legali",
      links: [
        { label: "Privacy policy", href: "/privacy" },
        { label: "P. IVA 00000000000", href: null },
      ],
    },
    {
      title: "Contatti",
      links: [
        { label: "Contattaci", href: "#contatti" },
        { label: "info@domain.com", href: "mailto:info@domain.com" },
        { label: "tel. 0000 000000", href: "tel:+39046000000" },
      ],
    },
  ];

  const socials = [
    { label: "Instagram", href: "#contatti", icon: instagram },
    { label: "Whatsapp", href: "#contatti", icon: whatsapp },
  ];

  const currentYear = new Date().getFullYear();
</script>

<footer class="site-footer full-width">
  <div class="breakout w-full items-center lg:py-20 py-12 lg:flex">
    <!-- Info -->
    <div
      class=" grid lg:h-full grid-cols-1 content-start gap-8 lg:border-r lg:py-4 lg:pr-12 border-border-400 border-b lg:border-b-0 pb-12"
    >
      <a href="/" aria-label="Studio Collaborando - Homepage">
        <img class="footer-logo" src={logo} alt="Studio Collaborando, laboratori e psicologia" />
      </a>
      <p>
        Psicologa cognitiva e psicogeriatra con specializzazioni in difficoltà scolastiche,
        comportamentali, stimolazione cognitiva e pet therapy.
      </p>
    </div>

    <div class="columns flex w-full grow flex-wrap justify-between gap-16 lg:pl-12 lg:pt-0 pt-12">
      {#each columns as column (column.title)}
        <div class="footer-column">
          <h2>{column.title}</h2>
          <ul>
            {#each column.links as link (link.label)}
              <li class="font-heading">
                {#if link.href}
                  <a href={link.href}>{link.label}</a>
                {:else}
                  <span>{link.label}</span>
                {/if}
              </li>
            {/each}
          </ul>
        </div>
      {/each}

      <div class="footer-column">
        <h2>Seguici</h2>
        <ul>
          {#each socials as social (social.label)}
            <li class="font-heading">
              <a class="social-link" href={social.href} aria-label={social.label}>
                <img src={social.icon} alt="" />
                <span>{social.label}</span>
              </a>
            </li>
          {/each}
        </ul>
      </div>
    </div>
  </div>

  <div class="copyright full-width">
    <p>Copyright © {currentYear} Studio Collaborando</p>
  </div>
</footer>

<style>
  .site-footer {
    background: var(--color-primary-100);
    color: #505050;
  }

  .brand-column {
    display: grid;
    align-content: start;
    justify-items: start;
    gap: 2rem;
    border-right: 1px solid #ddd;
    padding: 1rem 3rem 1rem 1.5rem;
  }

  .brand-column a {
    display: inline-flex;
  }

  .footer-logo {
    display: block;
    width: 160px;
    height: 121px;
    object-fit: contain;
  }

  .brand-column p {
    max-width: 430px;
    margin: 0;
    font-size: 0.875rem;
    line-height: 1.9;
  }

  .footer-column {
    display: grid;
    align-content: start;
    justify-items: start;
    gap: 1.5rem;
  }

  .footer-column h2 {
    margin: 0;
    border-left: 2px solid var(--color-secondary-300);
    padding-left: 0.625rem;
    color: #202020;
    font-family: var(--font-serif);
    font-size: 1.125rem;
    font-weight: 400;
    letter-spacing: 0.1em;
    line-height: 1.4;
    text-transform: uppercase;
  }

  .footer-column ul {
    display: grid;
    gap: 1rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .footer-column li,
  .footer-column a,
  .social-link {
    color: #505050;
    font-size: 0.875rem;
    text-decoration: none;
  }

  .footer-column a:hover {
    color: var(--color-primary-500);
  }

  .social-link {
    display: inline-flex;
    align-items: center;
    gap: 0.75rem;
    text-transform: lowercase;
  }

  .social-link img {
    width: 18px;
    height: 18px;
  }

  .copyright {
    display: grid;
    min-height: 68px;
    place-items: center;
    padding: 1rem;
    background: var(--color-primary-200);
    text-align: center;
  }

  .copyright p {
    margin: 0;
    font-size: 0.75rem;
  }
</style>
