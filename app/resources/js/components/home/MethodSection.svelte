<script lang="ts">
  import SectionHeading from "./SectionHeading.svelte";
  import heart from "@images/landing/feature-heart.svg";
  import users from "@images/landing/feature-users.svg";
  import play from "@images/landing/feature-play.svg";
  import Counter from "./Counter.svelte";

  const features = [
    {
      title: "Ascolto attivo",
      icon: heart,
      color: "pink",
    },
    {
      title: "Obiettivi condivisi",
      icon: users,
      color: "blue",
    },
    {
      title: "Percorso su misura",
      icon: play,
      color: "green",
    },
  ];

  const featureDescription =
    "Lorem ipsum dolor sit amet consectetur adipiscing elit Ut. Dolor sit amet consectetur adipiscing elit Ut Lorem ipsum.";
</script>

<section
  class="method full-width relative overflow-hidden"
  id="metodo"
  aria-labelledby="method-title"
>
  <Counter className="text-[#F0F0F0] -bottom-8 -right-2 fill-width" number={1} />

  <div class="section-content relative">
    <SectionHeading eyebrow="Il metodo" title={"Qual è il\nmio metodo"} id="method-title" />
    <p class="method-copy">
      Un ambiente e un <strong>rapporto sereno e stimolante</strong> che eviti la medicalizzazione
      delle difficoltà. Nel mio lavoro propongo ascolto attivo e senza giudizio. Durante il
      <strong>primo incontro</strong> vi ascolterò, capiremo insieme le vostre necessità e imposteremo
      gli eventuali obiettivi da raggiungere. Dopo aver fatto una programmazione, se lo vorrete, inizieremo
      il nostro percorso insieme.
    </p>

    <div class="features">
      {#each features as feature (feature.title)}
        <article class="feature">
          <div class={`feature-icon ${feature.color}`}>
            <img src={feature.icon} alt="" />
          </div>
          <h3 class={feature.color}>{feature.title}</h3>
          <p>{featureDescription}</p>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .method {
    padding-block: clamp(5rem, 8vw, 7.5rem);
    background: white;
  }

  .section-content {
    width: min(100%, 1152px);
    margin-inline: auto;
  }

  .method-copy {
    margin: 3.5rem 0 3rem;
    color: var(--color-text-400);
    font-size: 1rem;
    line-height: 1.9;
  }

  .method-copy strong {
    color: var(--color-heading-400);
    font-weight: 700;
  }

  .features {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .feature {
    display: grid;
    align-content: start;
    justify-items: start;
    gap: 1.25rem;
    padding: 1.5rem 3rem;
    border-right: 1px solid #ccc;
  }

  .feature:first-child {
    padding-left: 0;
  }

  .feature:last-child {
    border-right: 0;
    padding-right: 0;
  }

  .feature-icon {
    display: grid;
    width: 36px;
    height: 36px;
    place-items: center;
    border-radius: 18px;
  }

  .feature-icon img {
    width: 18px;
    height: 18px;
  }

  .feature-icon.pink {
    background: #f7eeee;
  }

  .feature-icon.blue {
    background: #f0f3f5;
  }

  .feature-icon.green {
    background: #ddece9;
  }

  .feature h3 {
    margin: 0;
    font-family: var(--font-heading);
    font-size: 1rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }

  .feature h3.pink {
    color: var(--color-secondary-300);
  }

  .feature h3.blue {
    color: var(--color-primary-400);
  }

  .feature h3.green {
    color: #6c938b;
  }

  .feature p {
    margin: 0;
    color: var(--color-text-400);
    font-size: 0.875rem;
    line-height: 2;
  }

  @media (max-width: 760px) {
    .method {
      padding-inline: 1.25rem;
    }

    .method-copy {
      margin-block: 2.5rem;
    }

    .features {
      grid-template-columns: 1fr;
    }

    .feature,
    .feature:first-child,
    .feature:last-child {
      padding: 1.5rem 0;
      border-right: 0;
      border-bottom: 1px solid #ccc;
    }

    .feature:last-child {
      border-bottom: 0;
    }
  }
</style>
