<script>
  import HeroSection from '$lib/components/HeroSection.svelte';
  import PortfolioSection from '$lib/components/PortfolioSection.svelte';
  import AboutSection from '$lib/components/AboutSection.svelte';
  import OrgSection from '$lib/components/OrgSection.svelte';
  import ContactSection from '$lib/components/ContactSection.svelte';
</script>

<svelte:head>
  <title>Pratama & Associates Law Firm | Konsultan Hukum Terpercaya</title>
  <meta name="description" content="Pratama & Associates Law Firm — Konsultan Hukum Terpercaya di Indonesia. Keadilan Adalah Komitmen Kami." />
</svelte:head>

<div class="flex flex-col">
  <HeroSection />
  <PortfolioSection />
  <AboutSection />
  <OrgSection />
  <ContactSection />
</div>
