<script>
  import { portfolioItems } from '$lib/data/portfolio';
  import PortfolioCard from './PortfolioCard.svelte';
  import { fade } from 'svelte/transition';

  let activeCategory = $state('pidana');

  const categories = [
    { key: 'pidana', label: 'Pidana' },
    { key: 'perdata', label: 'Perdata' },
    { key: 'tun', label: 'TUN' },
    { key: 'pajak', label: 'Pajak' },
    { key: 'akta', label: 'Akta' }
  ];

  let filteredItems = $derived(portfolioItems.filter(item => item.category === activeCategory));
</script>

<section id="portfolio" class="py-24 bg-gray-50">
  <div class="container mx-auto px-4">
    <div class="text-center mb-16">
      <h2 class="text-accent font-bold tracking-widest uppercase mb-2">Rekam Jejak Kami</h2>
      <h3 class="font-heading text-3xl md:text-5xl font-bold text-primary">Portofolio Kasus</h3>
      <div class="w-24 h-1 bg-accent mx-auto mt-6"></div>
    </div>

    <!-- Filter Tabs -->
    <div class="flex flex-wrap justify-center gap-3 mb-12">
      {#each categories as cat}
        <button
          class="px-6 py-2 rounded-full font-bold transition-all duration-300 border-2 
          {activeCategory === cat.key 
            ? 'bg-accent border-accent text-white shadow-lg shadow-accent/20' 
            : 'border-primary text-primary hover:bg-primary hover:text-white'}"
          onclick={() => activeCategory = cat.key}
          data-category={cat.key}
        >
          {cat.label}
        </button>
      {/each}
    </div>

    <!-- Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      {#each filteredItems as item (item.id)}
        <div in:fade={{ duration: 300 }}>
          <PortfolioCard {item} />
        </div>
      {/each}
    </div>
    
    <div class="mt-16 text-center">
      <p class="text-gray-500 italic">Menampilkan {filteredItems.length} kasus hukum di kategori ini.</p>
    </div>
  </div>
</section>
