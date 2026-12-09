<script lang="ts">
  import logo from "@images/landing/brand-mark.svg";
  let { className = "" }: { className?: string } = $props();
</script>

<div class={`grid grid-cols-[max-content_minmax(0,1fr)] items-center gap-4 ${className}`}>
  <a href="/">
    <img src={logo} alt="Logo" class="w-auto h-14 shrink-0" />
  </a>
</div>
