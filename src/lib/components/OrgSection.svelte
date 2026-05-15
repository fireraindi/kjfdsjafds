<script>
  import { teamMembers } from '$lib/data/team';
  import TeamCard from './TeamCard.svelte';

  let founding = teamMembers.filter(m => m.level === 'founding');
  let senior = teamMembers.filter(m => m.level === 'senior');
  let associate = teamMembers.filter(m => m.level === 'associate');
</script>

<section id="tim" class="py-24 bg-gray-50 overflow-hidden">
  <div class="container mx-auto px-4">
    <div class="text-center mb-16">
      <h2 class="text-accent font-bold tracking-widest uppercase mb-2">Pilar Kami</h2>
      <h3 class="font-heading text-3xl md:text-5xl font-bold text-primary">Struktur Organisasi</h3>
      <div class="w-24 h-1 bg-accent mx-auto mt-6"></div>
    </div>

    <!-- Hierarchy Layout -->
    <div class="flex flex-col gap-20 items-center">
      
      <!-- Founding Partners -->
      <div class="w-full">
        <h4 class="text-center text-xs font-bold uppercase tracking-[0.3em] text-gray-400 mb-10">Founding Partners</h4>
        <div class="flex justify-center">
          {#each founding as member}
            <TeamCard {member} />
          {/each}
        </div>
      </div>

      <!-- Connector Line -->
      <div class="hidden md:block w-px h-12 bg-gradient-to-b from-accent to-transparent"></div>

      <!-- Senior Partners -->
      <div class="w-full max-w-4xl">
        <h4 class="text-center text-xs font-bold uppercase tracking-[0.3em] text-gray-400 mb-10">Senior Partners</h4>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-12 md:gap-24">
          {#each senior as member}
            <TeamCard {member} />
          {/each}
        </div>
      </div>

      <!-- Connector Line -->
      <div class="hidden md:block w-px h-12 bg-gradient-to-b from-accent to-transparent"></div>

      <!-- Associate Lawyers -->
      <div class="w-full max-w-6xl">
        <h4 class="text-center text-xs font-bold uppercase tracking-[0.3em] text-gray-400 mb-10">Associate Lawyers</h4>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-12 lg:gap-16">
          {#each associate as member}
            <TeamCard {member} />
          {/each}
        </div>
      </div>

      <!-- Support Staff Summary -->
      <div class="mt-12 p-8 bg-primary rounded-2xl text-center text-white shadow-xl w-full max-w-4xl">
        <h5 class="font-heading text-xl font-bold mb-4">Tim Pendukung (Support Staff)</h5>
        <div class="flex flex-wrap justify-center gap-4 md:gap-8 text-sm font-medium text-gray-300">
          <span class="bg-white/5 px-4 py-2 rounded-lg border border-white/10">Admin & Keuangan</span>
          <span class="bg-white/5 px-4 py-2 rounded-lg border border-white/10">Legal Research</span>
          <span class="bg-white/5 px-4 py-2 rounded-lg border border-white/10">Client Relations</span>
          <span class="bg-white/5 px-4 py-2 rounded-lg border border-white/10">Public Relations</span>
        </div>
      </div>

    </div>
  </div>
</section>
