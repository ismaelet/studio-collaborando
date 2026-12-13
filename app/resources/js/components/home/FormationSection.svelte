<script lang="ts">
  import background from "@images/landing/formation-background.webp";
  import portrait from "@images/landing/formation-portrait.jpg";
  import SectionHeading from "./SectionHeading.svelte";
  import Counter from "./Counter.svelte";
</script>

<section class="formation full-width" id="formazione" aria-labelledby="formation-title">
  <img class="formation-background fill-width" src={background} alt="" />
  <div class="formation-overlay fill-width" aria-hidden="true"></div>
  <Counter className="text-background-500 counter left-2 fill-width" number={2} />

  <div class="formation-content">
    <SectionHeading
      eyebrow=""
      title={"La mia\nformazione"}
      align="left"
      id="formation-title"
      showRule={false}
    />

    <div class="formation-grid mt-12">
      <div class="formation-copy">
        <div class="w-20 h-0.5 bg-secondary-300"></div>
        <article>
          <h3>All’università:</h3>
          <p>
            Ho conseguito la laurea in Psicologia cognitiva applicata all'università degli studi di
            Padova. Mi sono concentrata sullo studio dei
            <strong>processi mentali che sottendono l'attenzione, la memoria, il pensiero</strong>
            e il linguaggio. Questa disciplina si interessa al modo in cui le nostre cognizioni influenzano
            il <strong>comportamento e le emozioni</strong>, nonché al modo in cui le esperienze
            passate modellano le nostre percezioni e la nostra comprensione del mondo.
          </p>
        </article>
        <article>
          <h3>Master e abilitazioni:</h3>
          <ul>
            <li>Master sulle difficoltà scolastiche e comportamentali - DSA e ADHD</li>
            <li>
              Abilitazione per gli Interventi Assistiti con gli Animali - Pet Therapy e Ippoterapia
            </li>
            <li>Master in psicogeriatria - fragilità nell’anziano e caregiving</li>
          </ul>
        </article>
      </div>

      <img
        class="formation-portrait"
        src={portrait}
        alt="La dottoressa Sara Sperandio"
        width="800"
        height="800"
      />
    </div>
  </div>
</section>

<style>
  .formation {
    position: relative;
    overflow: hidden;
    background: #f0f0f0;
    clip-path: polygon(0 0, 100% 0, 100% 100%, 0 calc(100% - var(--slanted-height)));
    margin-bottom: calc(-1 * var(--slanted-height));
  }

  .formation-background,
  .formation-overlay {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
  }

  .formation-background {
    object-fit: cover;
    opacity: 0.2;
  }

  .formation-overlay {
    background: linear-gradient(180deg, #f0f0f0 0%, rgb(240 240 240 / 0%) 100%);
  }

  .formation-content {
    position: relative;
    width: min(100% - 4rem, 1200px);
    margin-inline: auto;
    padding-block: clamp(5rem, 10vw, 10rem) 0;
  }

  .formation-grid {
    display: grid;
    grid-template-columns: minmax(0, 1.3fr) minmax(280px, 0.9fr);
    align-items: center;
    gap: clamp(2rem, 5vw, 5rem);
    padding-bottom: calc(clamp(5rem, 12vw, 10rem) + var(--slanted-height));
  }

  .formation-copy {
    display: grid;
    gap: 3rem;
    padding-left: clamp(0rem, 6vw, 7.5rem);
  }

  .formation-copy h3 {
    margin: 0 0 1rem;
    color: var(--color-heading-400);
    font-family: var(--font-heading);
    font-size: 1.5rem;
    font-weight: 400;
    letter-spacing: 0.08em;
  }

  .formation-copy p,
  .formation-copy ul {
    margin: 0;
    color: var(--color-text-400);
    font-size: 1rem;
    letter-spacing: 0.04em;
    line-height: 1.8;
  }

  .formation-copy ul {
    display: grid;
    gap: 0.65rem;
    padding-left: 1.5rem;
  }

  .formation-copy strong {
    color: var(--color-heading-400);
    font-weight: 700;
  }

  .formation-portrait {
    display: block;
    width: 100%;
    aspect-ratio: 1;
    object-fit: cover;
    box-shadow: 0 64px 64px -32px rgb(0 0 0 / 20%);
  }

  .formation :global(.counter) {
    bottom: calc(-2rem + var(--slanted-height));
  }

  @media (max-width: 760px) {
    .formation-content {
      width: min(100% - 2.5rem, 1200px);
    }

    .formation-grid {
      grid-template-columns: 1fr;
    }

    .formation-copy {
      padding-left: 0;
    }

    .formation-portrait {
      max-width: 480px;
      margin-inline: auto;
    }
  }
</style>
