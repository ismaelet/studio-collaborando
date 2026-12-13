<script lang="ts">
  import { Link } from "@inertiajs/svelte";
  import type { Snippet } from "svelte";

  type ButtonColor = "primary" | "secondary" | "neutral";

  interface Props {
    href?: string | null;
    type?: "button" | "submit" | "reset";
    variant?: string;
    color?: ButtonColor;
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
    color = "secondary",
    size,
    disabled = false,
    children,
    ...rest
  }: Props = $props();
</script>

{#if href}
  {#if href.startsWith("#")}
    <a
      {href}
      class="button {className}"
      data-variant={variant}
      data-size={size}
      data-color={color}
      {...rest}
    >
      {@render children?.()}
    </a>
  {:else}
    <Link
      {href}
      class="button {className}"
      data-variant={variant}
      data-size={size}
      data-color={color}
      {...rest}>{@render children?.()}</Link
    >
  {/if}
{:else}
  <button
    {type}
    {disabled}
    class="button {className}"
    data-variant={variant}
    data-size={size}
    data-color={color}
    {...rest}>{@render children?.()}</button
  >
{/if}

<style>
  .button {
    min-width: 176px;
    border: 0;
    border-radius: 999px;
    padding: 1rem 2rem;
    background: var(--_background-color);
    box-shadow: 0 24px 48px alpha(from var(--_background-color) / 0.5);
    color: white;
    cursor: pointer;
    font: inherit;
    transition:
      background-color 160ms ease,
      transform 160ms ease;

    &[data-color="primary"] {
      --_background-color: var(--color-primary-400);
      --_background-color-hover: var(--color-primary-300);
    }

    &[data-color="secondary"] {
      --_background-color: var(--color-secondary-400);
      --_background-color-hover: var(--color-secondary-300);
    }

    &:hover {
      transform: translateY(-2px);
      background: var(--_background-color-hover);
    }
  }
</style>
