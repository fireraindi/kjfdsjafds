<script>
  import { company } from '$lib/data/company';
</script>

<section id="about" class="py-24 bg-white overflow-hidden">
  <div class="container mx-auto px-4">
    <div class="flex flex-col lg:flex-row gap-16 items-center">
      <!-- Left: Text Content -->
      <div class="w-full lg:w-3/5">
        <h2 class="text-accent font-bold tracking-widest uppercase mb-2">Mengenal Kami</h2>
        <h3 class="font-heading text-3xl md:text-5xl font-bold text-primary mb-8">Sejarah & Filosofi</h3>
        
        <div class="prose prose-lg text-gray-600 mb-10 leading-relaxed">
          <p>
            {company.history.split('500+')[0]} 
            <span class="text-accent font-bold">500+</span> 
            {company.history.split('500+')[1]}
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-12">
          <!-- Vision -->
          <div class="bg-primary p-8 rounded-2xl border-l-8 border-accent shadow-xl relative overflow-hidden group">
            <div class="absolute -right-4 -bottom-4 text-white/5 group-hover:scale-110 transition-transform duration-500">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-32 w-32" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
              </svg>
            </div>
            <h4 class="font-heading text-xl font-bold text-accent mb-4">Visi Kami</h4>
            <p class="text-white italic leading-relaxed z-10 relative">
              "{company.vision}"
            </p>
          </div>

          <!-- Mission -->
          <div>
            <h4 class="font-heading text-xl font-bold text-primary mb-6">Misi Kami</h4>
            <ul class="flex flex-col gap-4">
              {#each company.missions as mission}
                <li class="flex items-start gap-3 group">
                  <div class="mt-1 bg-accent/10 p-1 rounded-full group-hover:bg-accent transition-colors">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-accent group-hover:text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7" />
                    </svg>
                  </div>
                  <span class="text-gray-700 font-medium">{mission}</span>
                </li>
              {/each}
            </ul>
          </div>
        </div>
      </div>

      <!-- Right: Stats Grid -->
      <div class="w-full lg:w-2/5">
        <div class="grid grid-cols-2 gap-4">
          {#each company.stats as stat, i}
            <div class="bg-primary p-8 rounded-2xl text-center shadow-xl transform {i % 2 === 1 ? 'translate-y-6' : ''} hover:-translate-y-2 transition-transform duration-300">
              <p class="text-4xl md:text-5xl font-bold text-accent mb-2">{stat.value}</p>
              <p class="text-white text-sm font-bold uppercase tracking-widest">{stat.label}</p>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>
