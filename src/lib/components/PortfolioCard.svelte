<script>
  export let item;
</script>

<div class="bg-white rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-300 overflow-hidden border border-gray-100 flex flex-col h-full group">
  <div class="p-6 flex-grow">
    <div class="flex justify-between items-start mb-4">
      <span class="text-xs font-bold uppercase tracking-wider bg-primary/5 text-primary px-3 py-1 rounded-full">
        {item.category}
      </span>
      <span class="text-sm font-semibold text-gray-400">{item.year}</span>
    </div>
    
    <h3 class="font-heading text-xl font-bold text-primary mb-3 group-hover:text-accent transition-colors">
      {item.title}
    </h3>
    
    <p class="text-gray-600 text-sm leading-relaxed mb-6">
      {item.description}
    </p>
  </div>
  
  <div class="px-6 py-4 bg-gray-50 border-t border-gray-100 flex justify-between items-center">
    <div class="flex items-center gap-2">
      <div class="w-2 h-2 rounded-full {item.status === 'Menang' ? 'bg-green-500' : 'bg-gray-400'}"></div>
      <span class="text-xs font-bold uppercase {item.status === 'Menang' ? 'text-green-600' : 'text-gray-500'}">
        {item.status}
      </span>
    </div>
    <button class="text-accent font-bold text-xs uppercase tracking-widest hover:translate-x-1 transition-transform flex items-center gap-1">
      Detail 
      <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
      </svg>
    </button>
  </div>
</div>
