<script>
  import { onMount } from 'svelte';
  import { company } from '$lib/data/company';

  let isScrolled = false;
  let isMobileMenuOpen = false;

  const navLinks = [
    { name: 'Home', href: '#hero' },
    { name: 'Portofolio', href: '#portfolio' },
    { name: 'Tentang', href: '#about' },
    { name: 'Tim', href: '#tim' },
    { name: 'Kontak', href: '#contact' }
  ];

  onMount(() => {
    const handleScroll = () => {
      isScrolled = window.scrollY > 20;
    };
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  });

  function toggleMobileMenu() {
    isMobileMenuOpen = !isMobileMenuOpen;
  }

  function closeMobileMenu() {
    isMobileMenuOpen = false;
  }
</script>

<nav class="fixed top-0 left-0 w-full z-50 transition-all duration-300 {isScrolled ? 'bg-white shadow-md py-2' : 'bg-transparent py-4 text-white'}">
  <div class="container mx-auto px-4 flex justify-between items-center">
    <!-- Logo -->
    <a href="#hero" class="flex items-center gap-2">
      <img src="/logo.png" alt="Logo" class="h-10 md:h-12" />
      <span class="font-heading font-bold text-lg md:text-xl hidden lg:block {isScrolled ? 'text-primary' : 'text-white'}">
        Pratama & Associates
      </span>
    </a>

    <!-- Desktop Nav -->
    <div class="hidden md:flex items-center gap-8">
      {#each navLinks as link}
        <a 
          href={link.href} 
          class="font-medium hover:text-accent transition-colors {isScrolled ? 'text-primary' : 'text-white'}"
        >
          {link.name}
        </a>
      {/each}
    </div>

    <!-- CTA -->
    <div class="hidden md:block">
      <a 
        href="#contact" 
        class="bg-accent hover:bg-accent-light text-white px-6 py-2 rounded-full font-semibold transition-all shadow-lg hover:shadow-accent/30"
      >
        Konsultasi Gratis
      </a>
    </div>

    <!-- Mobile Menu Toggle -->
    <button 
      class="md:hidden p-2 {isScrolled ? 'text-primary' : 'text-white'}"
      on:click={toggleMobileMenu}
      aria-label="Toggle Menu"
    >
      {#if isMobileMenuOpen}
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      {:else}
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
      {/if}
    </button>

  </div>

  <!-- Mobile Menu -->
  {#if isMobileMenuOpen}
    <div class="md:hidden bg-white text-primary absolute top-full left-0 w-full shadow-xl border-t animate-slide-down">
      <div class="flex flex-col p-6 gap-4">
        {#each navLinks as link}
          <a 
            href={link.href} 
            class="text-lg font-medium border-b border-gray-100 pb-2"
            on:click={closeMobileMenu}
          >
            {link.name}
          </a>
        {/each}
        <a 
          href="#contact" 
          class="bg-accent text-white text-center py-3 rounded-lg font-bold mt-2"
          on:click={closeMobileMenu}
        >
          Konsultasi Gratis
        </a>
      </div>
    </div>
  {/if}
</nav>

<style>
  .animate-slide-down {
    animation: slideDown 0.3s ease-out;
  }

  @keyframes slideDown {
    from { transform: translateY(-10px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
  }
</style>
