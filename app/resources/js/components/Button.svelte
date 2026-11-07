<script lang="ts">
  import { Link } from "@inertiajs/svelte";
  import type { Snippet } from "svelte";

  interface Props {
    href?: string | null;
    type?: "button" | "submit" | "reset";
    variant?: string;
    size?: string;
    disabled?: boolean;
    children?: Snippet;
    [key: string]: unknown;
  }

  let {
    class: className = "",
    href,
    type = "button",
    variant,
    size,
    disabled = false,
    children,
    ...rest
  }: Props = $props();
</script>

{#if href}
  {#if href.startsWith("#")}
    <a {href} class="button {className}" data-variant={variant} data-size={size} {...rest}>
      {@render children?.()}
    </a>
  {:else}
    <Link {href} class="button {className}" data-variant={variant} data-size={size} {...rest}
      >{@render children?.()}</Link
    >
  {/if}
{:else}
  <button
    {type}
    {disabled}
    class="button {className}"
    data-variant={variant}
    data-size={size}
    {...rest}>{@render children?.()}</button
  >
{/if}

<style>
  .button {
    justify-self: end;
    min-width: 176px;
    border: 0;
    border-radius: 999px;
    padding: 1rem 2rem;
    background: var(--color-secondary-400);
    box-shadow: 0 24px 23px rgb(219 138 143 / 30%);
    color: white;
    cursor: pointer;
    font: inherit;
    transition:
      background-color 160ms ease,
      transform 160ms ease;
  }

  .button:hover {
    transform: translateY(-2px);
    background: var(--color-secondary-300);
  }
</style>
