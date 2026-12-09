<script lang="ts">
  let {
    number,
    className,
  }: {
    number: number;
    className?: string;
  } = $props();
</script>

<p class={`counter text-trim ${className}`}>0{number}</p>

<style>
  .counter {
    position: absolute;
    font-size: 15rem;
    font-family: var(--font-serif);
    pointer-events: none;
  }
</style>
