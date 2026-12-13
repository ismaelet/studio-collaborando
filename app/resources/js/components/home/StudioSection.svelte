<script lang="ts">
  import background from "@images/landing/formation-background.webp";
  import SectionHeading from "./SectionHeading.svelte";
  import Counter from "./Counter.svelte";
</script>

<section class="studio full-width" aria-labelledby="studio-title">
  <Counter className="text-secondary-100 counter left-2 fill-width" number={4} />
  <div class="studio-copy">
    <SectionHeading
      eyebrow="Il setting"
      title={"Perchè il nostro\nstudio Collaborando"}
      id="studio-title"
    />
    <div class="studio-description text-center">
      <p>
        Ho deciso di creare uno studio accogliente, entusiasmante e armonioso. Lo "Studio
        Collaborando" è infatti un setting che fa parte degli interventi, un luogo che stimola il
        benessere e la relazione.
      </p>
      <p>
        Collaborando è la parola chiave per un buon lavoro in equipe e per un'alleanza strategica
        con le persone stesse che partecipano all’intervento psicologico o educativo.
      </p>
    </div>
  </div>

  <div class="studio-images fill-width">
    <img
      class="studio-image"
      src={background}
      alt="Uno spazio dello Studio Collaborando"
      loading="lazy"
    />
    <img
      class="studio-image second"
      src={background}
      alt="Un altro scorcio dello Studio Collaborando"
      loading="lazy"
    />
  </div>
</section>

<style>
  .studio {
    position: relative;
    overflow: hidden;
    padding-bottom: calc(clamp(5rem, 12vw, 10rem) + var(--slanted-height));
    background: var(--color-surface-400);
    clip-path: polygon(0 0, 100% 0, 100% 100%, 0 calc(100% - var(--slanted-height)));
    margin-bottom: calc(-1 * var(--slanted-height));
  }

  .studio-copy {
    width: min(100% - 2.5rem, 1152px);
    margin-inline: auto;
    padding-block: clamp(5rem, 8vw, 7.5rem);
  }

  .studio-description {
    display: grid;
    gap: 1.5rem;
    margin-top: 3.5rem;
    color: var(--color-text-400);
    font-size: 1rem;
    line-height: 1.9;
  }

  .studio-description p {
    margin: 0;
  }

  .studio-images {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    align-items: start;
    gap: 2rem;
  }

  .studio-image {
    display: block;
    width: 100%;
    height: clamp(300px, 42vw, 680px);
    object-fit: cover;
  }

  .studio-image.second {
    margin-top: 4rem;
  }

  .studio :global(.counter) {
    bottom: calc(-2rem + var(--slanted-height));
  }

  @media (max-width: 650px) {
    .studio-images {
      grid-template-columns: 1fr;
      gap: 1rem;
    }

    .studio-image,
    .studio-image.second {
      height: 280px;
      margin-top: 0;
    }
  }
</style>
