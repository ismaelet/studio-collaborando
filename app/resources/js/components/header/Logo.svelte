<script lang="ts">
  import brandMark from "@images/landing/brand-mark.svg";

  let { className = "" }: { className?: string } = $props();
</script>

<img class={`brand-mark ${className}`} src={brandMark} alt="" />

<style>
  .brand-mark {
    display: block;
  }
</style>
