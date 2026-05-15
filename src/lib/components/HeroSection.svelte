<script>
  import { company } from '$lib/data/company';
  import { fade, fly } from 'svelte/transition';
  import { onMount } from 'svelte';

  let visible = false;
  onMount(() => {
    visible = true;
  });
</script>

<section id="hero" class="relative min-h-screen flex items-center pt-20 overflow-hidden bg-gradient-to-br from-primary to-[#0a192f] text-white">
  <!-- Decorative Background Element -->
  <div class="absolute top-0 right-0 w-1/2 h-full bg-accent/5 -skew-x-12 transform translate-x-1/4 z-0"></div>

  <div class="container mx-auto px-4 z-10">
    <div class="flex flex-col md:flex-row items-center gap-12">
      <!-- Owner Photo -->
      {#if visible}
        <div 
          class="w-full md:w-1/2 flex justify-center"
          in:fly={{ x: -50, duration: 1000, delay: 200 }}
        >
          <div class="relative">
            <div class="absolute -inset-4 border-2 border-accent/30 rounded-2xl -rotate-3 z-0"></div>
            <div class="absolute -inset-4 border-2 border-white/10 rounded-2xl rotate-3 z-0"></div>
            <img 
              src={company.ownerPhoto} 
              alt={company.owner} 
              class="relative z-10 rounded-2xl shadow-2xl w-72 h-72 md:w-96 md:h-96 object-cover border-4 border-white/10"
            />
            <div class="absolute -bottom-6 -right-6 bg-accent p-4 rounded-lg shadow-xl z-20 hidden md:block">
              <p class="text-sm font-bold uppercase tracking-wider">Founding Partner</p>
            </div>
          </div>
        </div>
      {/if}

      <!-- Hero Text -->
      {#if visible}
        <div 
          class="w-full md:w-1/2 text-center md:text-left"
          in:fly={{ x: 50, duration: 1000, delay: 400 }}
        >
          <h2 class="text-accent font-bold tracking-widest uppercase mb-4">Selamat Datang di</h2>
          <h1 class="font-heading text-4xl md:text-6xl lg:text-7xl font-bold mb-6 leading-tight">
            {company.name}
          </h1>
          
          <div class="relative inline-block mb-8">
            <p class="font-heading text-2xl md:text-3xl italic text-gray-200">
              "{company.motto}"
            </p>
            <div class="absolute -bottom-2 left-0 w-full h-1 bg-accent"></div>
          </div>

          <p class="text-lg text-gray-300 mb-10 max-w-xl leading-relaxed">
            Kami hadir untuk memberikan solusi hukum yang tepat, berintegritas, dan terpercaya. Keadilan Anda adalah prioritas utama kami.
          </p>

          <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
            <a 
              href="#contact" 
              class="bg-accent hover:bg-accent-light text-white px-10 py-4 rounded-full font-bold text-lg transition-all shadow-xl hover:shadow-accent/40 transform hover:-translate-y-1"
            >
              Mulai Konsultasi
            </a>
            <a 
              href="#portfolio" 
              class="bg-white/10 hover:bg-white/20 backdrop-blur-sm text-white px-10 py-4 rounded-full font-bold text-lg transition-all border border-white/20"
            >
              Lihat Portofolio
            </a>
          </div>
        </div>
      {/if}
    </div>
  </div>

  <!-- Scroll Down Indicator -->
  <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce hidden md:block">
    <a href="#portfolio" class="text-white/50 hover:text-white transition-colors">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
      </svg>
    </a>
  </div>
</section>
