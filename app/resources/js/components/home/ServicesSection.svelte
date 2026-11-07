<script lang="ts">
  import SectionHeading from "./SectionHeading.svelte";
  import children from "@images/landing/service-children.jpg";
  import elderly from "@images/landing/service-elderly.jpg";
  import adults from "@images/landing/service-adults.jpg";
  import petTherapy from "@images/landing/service-pet-therapy.jpg";
  import childrenIcon from "@images/landing/service-icon-children.png";
  import elderlyIcon from "@images/landing/service-icon-elderly.png";
  import petTherapyIcon from "@images/landing/service-icon-pet-therapy.png";

  type ServiceItem =
    | { type: "image"; src: string; alt: string }
    | {
        type: "card";
        title: string;
        color: string;
        textColor: string;
        icon?: string;
      };

  const items: ServiceItem[] = [
    { type: "image", src: children, alt: "Attività psicologica con una bambina" },
    {
      type: "card",
      title: "Bambini",
      color: "children",
      textColor: "dark",
      icon: childrenIcon,
    },
    { type: "image", src: elderly, alt: "Un momento di attività con una persona anziana" },
    {
      type: "card",
      title: "Anziani",
      color: "elderly",
      textColor: "dark",
      icon: elderlyIcon,
    },
    {
      type: "card",
      title: "Adulti",
      color: "adults",
      textColor: "light",
    },
    { type: "image", src: adults, alt: "Colloquio psicologico tra adulti" },
    {
      type: "card",
      title: "Pet Therapy",
      color: "pet-therapy",
      textColor: "dark",
      icon: petTherapyIcon,
    },
    { type: "image", src: petTherapy, alt: "Attività assistita con un cane" },
  ];

  const serviceDescription =
    "Lorem ipsum dolor sit amet consectetur adipiscing elit Ut. Sit amet consectetur adipiscing elit Ut. Consectetur adipiscing elit Ut. Sit amet consectetur adipiscing dolor sit amet consectetur";
</script>

<section class="services full-width" id="servizi" aria-labelledby="services-title">
  <div class="services-intro">
    <SectionHeading eyebrow="" title="I nostri servizi" id="services-title" />
    <p>
      Lorem ipsum dolor sit amet consectetur adipiscing elit Ut et massa mi. Aliquam in hendrerit.
    </p>
    <a class="contact-button" href="#contatti">Contattami</a>
  </div>

  <div class="services-grid">
    {#each items as item, index (`${item.type}-${index}`)}
      {#if item.type === "image"}
        <div class="service-image">
          <img src={item.src} alt={item.alt} loading="lazy" />
        </div>
      {:else}
        <article class={`service-card ${item.color} ${item.textColor}`}>
          <div class="service-card-inner">
            {#if item.icon}
              <img class="service-icon" src={item.icon} alt="" loading="lazy" />
            {/if}
            <h3>{item.title}</h3>
            <p>{serviceDescription}</p>
            <a href="#contatti">Leggi di più</a>
          </div>
        </article>
      {/if}
    {/each}
  </div>
</section>

<style>
  .services {
    overflow: hidden;
    padding-top: clamp(5rem, 8vw, 7.5rem);
    background: var(--color-surface-400);
  }

  .services-intro {
    display: grid;
    justify-items: center;
    gap: 2rem;
    padding: 0 2rem clamp(5rem, 8vw, 7.5rem);
    text-align: center;
  }

  .services-intro p {
    margin: 0;
    color: var(--color-text-400);
    font-size: 1rem;
  }

  .contact-button,
  .service-card a {
    display: inline-flex;
    min-width: 175px;
    align-items: center;
    justify-content: center;
    border-radius: 999px;
    padding: 0.8rem 2rem;
    background: var(--color-primary-400);
    box-shadow: 0 32px 64px -16px rgb(123 147 163 / 70%);
    color: white;
    font-family: var(--font-heading);
    font-size: 1rem;
    text-decoration: none;
    transition: transform 160ms ease;
  }

  .contact-button:hover,
  .service-card a:hover {
    transform: translateY(-2px);
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }

  .service-image {
    min-height: 390px;
    overflow: hidden;
  }

  .service-image img {
    display: block;
    width: 100%;
    height: 100%;
    min-height: 390px;
    object-fit: cover;
  }

  .service-card {
    display: grid;
    min-height: 390px;
    padding: 1rem;
  }

  .service-card.children {
    background: #ddece9;
  }

  .service-card.elderly {
    background: #f2d5d7;
  }

  .service-card.adults {
    background: var(--color-primary-400);
  }

  .service-card.pet-therapy {
    background: #f7e4aa;
  }

  .service-card-inner {
    display: grid;
    align-content: center;
    justify-items: center;
    gap: 1rem;
    border: 1px solid white;
    padding: clamp(1.25rem, 2.2vw, 2rem);
    text-align: center;
  }

  .service-icon {
    width: 96px;
    height: 96px;
    object-fit: contain;
  }

  .service-card h3 {
    margin: 0;
    color: rgb(32 32 32 / 80%);
    font-family: var(--font-serif);
    font-size: 2rem;
    font-weight: 400;
  }

  .service-card p {
    margin: 0;
    color: rgb(32 32 32 / 60%);
    font-size: 1rem;
    line-height: 1.9;
  }

  .service-card.adults h3,
  .service-card.adults p {
    color: white;
  }

  .service-card.adults p {
    color: rgb(255 255 255 / 75%);
  }

  .service-card.adults a {
    background: var(--color-secondary-200);
    color: var(--color-primary-400);
  }

  .service-card.elderly a {
    color: var(--color-secondary-300);
  }

  .service-card.pet-therapy a {
    background: white;
    color: #a69582;
  }

  @media (max-width: 1050px) {
    .services-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .service-image,
    .service-image img,
    .service-card {
      min-height: 360px;
    }
  }

  @media (max-width: 620px) {
    .services-intro {
      padding-inline: 1.25rem;
    }

    .services-grid {
      grid-template-columns: 1fr;
    }

    .service-image,
    .service-image img {
      min-height: 300px;
      max-height: 380px;
    }

    .service-card {
      min-height: 380px;
    }
  }
</style>
