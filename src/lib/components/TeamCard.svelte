<script>
  export let member;
</script>

<div class="flex flex-col items-center text-center group">
  <div class="relative mb-6">
    <div class="absolute inset-0 bg-accent rounded-full scale-0 group-hover:scale-105 transition-transform duration-500 opacity-20"></div>
    <div class="w-40 h-40 md:w-48 md:h-48 rounded-full overflow-hidden border-4 border-white shadow-xl relative z-10 transition-transform duration-500 group-hover:scale-[0.98]">
      <img src={member.photo} alt={member.name} class="w-full h-full object-cover" />
    </div>
    <div class="absolute -bottom-2 right-4 bg-primary text-white p-2 rounded-full shadow-lg z-20 group-hover:bg-accent transition-colors duration-300">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
      </svg>
    </div>
  </div>
  
  <h4 class="font-heading text-xl font-bold text-primary mb-1 group-hover:text-accent transition-colors">{member.name}</h4>
  <p class="text-accent font-bold text-sm uppercase tracking-widest mb-2">{member.role}</p>
  <p class="text-gray-500 text-sm max-w-[200px] leading-relaxed">Spesialisasi: <br/><strong>{member.specialization}</strong></p>
</div>
