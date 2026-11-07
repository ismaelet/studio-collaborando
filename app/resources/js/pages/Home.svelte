<script lang="ts">
  import Main from "@/layouts/Main.svelte";
  import ContactSection from "@/components/home/ContactSection.svelte";
  import FormationSection from "@/components/home/FormationSection.svelte";
  import HeroSection from "@/components/home/HeroSection.svelte";
  import MethodSection from "@/components/home/MethodSection.svelte";
  import ServicesSection from "@/components/home/ServicesSection.svelte";
  import StudioSection from "@/components/home/StudioSection.svelte";
</script>

<Main floating>
  <HeroSection />
  <MethodSection />
  <FormationSection />
  <ServicesSection />
  <StudioSection />
  <ContactSection />
</Main>

<style>
  :global(html) {
    scroll-behavior: smooth;
  }
</style>
