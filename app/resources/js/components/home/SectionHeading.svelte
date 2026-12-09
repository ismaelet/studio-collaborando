<script lang="ts">
  let {
    eyebrow,
    title,
    align = "center",
    id,
    showRule = true,
  }: {
    eyebrow: string;
    title: string;
    align?: "left" | "center" | "right";
    id?: string;
    showRule?: boolean;
  } = $props();
</script>

<div
  class="section-heading"
  class:align-left={align === "left"}
  class:align-right={align === "right"}
  data-show-eyebrow={Boolean(eyebrow)}
>
  <p class="eyebrow">{eyebrow}</p>
  <h2 {id}>{title}</h2>
  {#if showRule}
    <span class="rule" aria-hidden="true"></span>
  {/if}
</div>

<style>
  .section-heading {
    display: grid;
    justify-items: center;
    gap: 1.25rem;
    text-align: center;
  }

  .section-heading.align-left {
    justify-items: start;
    text-align: left;
  }

  .section-heading.align-right {
    justify-items: end;
    text-align: right;
  }

  .section-heading[data-show-eyebrow="false"] .eyebrow {
    display: none;
  }

  .eyebrow {
    margin: 0;
    color: var(--color-primary-400);
    font-family: var(--font-heading);
    font-size: 0.75rem;
    letter-spacing: 0.21em;
    text-transform: uppercase;
  }

  h2 {
    margin: 0;
    color: var(--color-heading-400);
    font-family: var(--font-serif);
    font-size: clamp(2.1rem, 4vw, 3rem);
    font-weight: 400;
    letter-spacing: 0.1em;
    line-height: 1.15;
    text-transform: uppercase;
    white-space: pre-line;
  }

  .rule {
    width: 80px;
    height: 2px;
    background: var(--color-secondary-300);
  }
</style>
