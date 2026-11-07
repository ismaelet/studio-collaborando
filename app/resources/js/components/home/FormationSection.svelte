<script lang="ts">
  import background from "@images/landing/formation-background.jpg";
  import portrait from "@images/landing/formation-portrait.jpg";
  import divider from "@images/landing/formation-divider.svg";
  import sectionDivider from "@images/landing/section-divider-green.svg";
  import SectionHeading from "./SectionHeading.svelte";
</script>

<section class="formation full-width" id="formazione" aria-labelledby="formation-title">
  <img class="formation-background" src={background} alt="" />
  <div class="formation-overlay" aria-hidden="true"></div>
  <div class="formation-content">
    <SectionHeading eyebrow="" title={"La mia\nformazione"} align="right" id="formation-title" />
    <img class="formation-divider" src={divider} alt="" />

    <div class="formation-grid">
      <div class="formation-copy">
        <article>
          <h3>All’università:</h3>
          <p>
            Ho conseguito la laurea in Psicologia cognitiva applicata all'università degli studi di
            Padova. Mi sono concentrata sullo studio dei
            <strong>processi mentali che sottendono l'attenzione, la memoria, il pensiero</strong> e
            il linguaggio. Questa disciplina si interessa al modo in cui le nostre cognizioni
            influenzano il <strong>comportamento e le emozioni</strong>, nonché al modo in cui le
            esperienze passate modellano le nostre percezioni e la nostra comprensione del mondo.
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
  <div class="formation-transition" aria-hidden="true">
    <img src={sectionDivider} alt="" />
  </div>
</section>

<style>
  .formation {
    position: relative;
    overflow: hidden;
    background: #f0f0f0;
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

  .formation-divider {
    display: block;
    width: 219px;
    height: 2px;
    margin-block: 3rem;
  }

  .formation-transition {
    position: relative;
    height: 120px;
    overflow: hidden;
  }

  .formation-transition img {
    position: absolute;
    top: 0;
    left: 50%;
    width: 1920px;
    max-width: none;
    height: 120px;
    transform: translateX(-50%);
  }

  .formation-grid {
    display: grid;
    grid-template-columns: minmax(0, 1.3fr) minmax(280px, 0.9fr);
    align-items: center;
    gap: clamp(2rem, 5vw, 5rem);
    padding-bottom: clamp(5rem, 8vw, 10rem);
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

  @media (max-width: 760px) {
    .formation-content {
      width: min(100% - 2.5rem, 1200px);
    }

    .formation-divider {
      margin-block: 2rem;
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
