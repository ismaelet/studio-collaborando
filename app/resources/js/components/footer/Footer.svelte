<script lang="ts">
  import logo from "@images/landing/full-logo.png";
  import instagram from "@images/landing/footer-instagram.svg";
  import whatsapp from "@images/landing/footer-whatsapp.svg";

  const columns = [
    {
      title: "Navigazione",
      links: [
        { label: "Homepage", href: "#home" },
        { label: "Servizi", href: "#servizi" },
        { label: "Pet Therapy", href: "#servizi" },
        { label: "Videocorsi", href: "#servizi" },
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
        { label: "tel. 0462 000000", href: "tel:+390462000000" },
      ],
    },
  ];

  const socials = [
    { label: "Instagram", href: "#contatti", icon: instagram },
    { label: "Whatsapp", href: "#contatti", icon: whatsapp },
  ];
</script>

<footer class="site-footer full-width">
  <div class="footer-content">
    <div class="footer-body">
      <div class="brand-column">
        <a href="/" aria-label="Studio Collaborando - Homepage">
          <img class="footer-logo" src={logo} alt="Studio Collaborando, laboratori e psicologia" />
        </a>
        <p>
          Lorem ipsum dolor sit amet consectetur adipiscing elit Ut et massa mi. Aliquam in
          hendrerit urna.
        </p>
      </div>

      <div class="footer-columns">
        {#each columns as column (column.title)}
          <div class="footer-column">
            <h2>{column.title}</h2>
            <ul>
              {#each column.links as link (link.label)}
                <li>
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
              <li>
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
  </div>

  <div class="copyright">
    <p>Copyright © 2023 Studio Collaborando</p>
  </div>
</footer>

<style>
  .site-footer {
    background: var(--color-primary-100);
    color: #505050;
  }

  .footer-content {
    width: min(100% - 3rem, 1500px);
    margin-inline: auto;
    padding-block: 6.25rem 5rem;
  }

  .footer-body {
    display: grid;
    grid-template-columns: minmax(260px, 520px) minmax(0, 1fr);
    gap: 3rem;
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

  .footer-columns {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 2rem;
    padding: 1rem 1.5rem;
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

  @media (max-width: 1000px) {
    .footer-body {
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .brand-column {
      border-right: 0;
      border-bottom: 1px solid #ddd;
      padding: 0 0 2rem;
    }

    .footer-columns {
      padding: 0;
    }
  }

  @media (max-width: 650px) {
    .footer-content {
      width: min(100% - 2.5rem, 1500px);
      padding-block: 4rem 3rem;
    }

    .footer-columns {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 2.5rem 1.5rem;
    }
  }
</style>
