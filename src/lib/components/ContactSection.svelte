<script>
  import { company } from '$lib/data/company';

  let formData = $state({
    nama: '',
    email: '',
    telepon: '',
    pesan: ''
  });

  function handleSubmit(e) {
    e.preventDefault();
    alert(`Terima kasih ${formData.nama}, pesan Anda telah terkirim! Kami akan menghubungi Anda segera melalui email atau telepon.`);
    formData = {
      nama: '',
      email: '',
      telepon: '',
      pesan: ''
    };
  }
</script>

<section id="contact" class="py-24 bg-white">
  <div class="container mx-auto px-4">
    <div class="text-center mb-16">
      <h2 class="text-accent font-bold tracking-widest uppercase mb-2">Hubungi Kami</h2>
      <h3 class="font-heading text-3xl md:text-5xl font-bold text-primary">Konsultasi Hukum</h3>
      <div class="w-24 h-1 bg-accent mx-auto mt-6"></div>
    </div>

    <div class="flex flex-col lg:flex-row gap-16">
      <!-- Info & Map -->
      <div class="w-full lg:w-1/2">
        <h4 class="font-heading text-2xl font-bold text-primary mb-8">Informasi Kontak</h4>
        
        <div class="space-y-6 mb-12">
          <div class="flex gap-4 items-start">
            <div class="bg-accent/10 p-3 rounded-xl text-accent">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
            </div>
            <div>
              <p class="font-bold text-primary uppercase text-xs tracking-widest mb-1">Alamat Kantor</p>
              <p class="text-gray-600">{company.address}</p>
            </div>
          </div>

          <div class="flex gap-4 items-start">
            <div class="bg-accent/10 p-3 rounded-xl text-accent">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
            </div>
            <div>
              <p class="font-bold text-primary uppercase text-xs tracking-widest mb-1">Telepon & WhatsApp</p>
              <p class="text-gray-600">{company.phone}</p>
              <a 
                href="https://wa.me/{company.whatsapp}" 
                target="_blank" 
                class="inline-flex items-center gap-2 mt-2 bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded-lg text-sm font-bold transition-colors"
              >
                Chat via WhatsApp
              </a>
            </div>
          </div>

          <div class="flex gap-4 items-start">
            <div class="bg-accent/10 p-3 rounded-xl text-accent">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <div>
              <p class="font-bold text-primary uppercase text-xs tracking-widest mb-1">Jam Operasional</p>
              <p class="text-gray-600">{company.hours}</p>
            </div>
          </div>
        </div>

        <!-- Placeholder Map -->
        <div class="w-full h-64 bg-gray-200 rounded-2xl relative overflow-hidden group border border-gray-100 shadow-inner">
          <div class="absolute inset-0 flex items-center justify-center text-gray-400 flex-col gap-2">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 opacity-50" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
            </svg>
            <span class="font-bold uppercase tracking-widest text-xs">Peta Lokasi Kantor</span>
          </div>
          <!-- Real map would be an iframe here -->
          <div class="absolute inset-0 bg-primary/5 group-hover:bg-transparent transition-colors pointer-events-none"></div>
        </div>
      </div>

      <!-- Form -->
      <div class="w-full lg:w-1/2">
        <div class="bg-gray-50 p-8 md:p-12 rounded-3xl shadow-xl border border-gray-100">
          <h4 class="font-heading text-2xl font-bold text-primary mb-6">Kirim Pesan</h4>
          <form onsubmit={handleSubmit} class="space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div class="space-y-2">
                <label for="nama" class="text-xs font-bold text-gray-400 uppercase tracking-widest">Nama Lengkap</label>
                <input 
                  type="text" 
                  id="nama" 
                  required 
                  bind:value={formData.nama}
                  placeholder="Masukkan nama Anda"
                  class="w-full px-5 py-3 rounded-xl border border-gray-200 focus:border-accent focus:ring-2 focus:ring-accent/20 outline-none transition-all bg-white"
                />
              </div>
              <div class="space-y-2">
                <label for="email" class="text-xs font-bold text-gray-400 uppercase tracking-widest">Alamat Email</label>
                <input 
                  type="email" 
                  id="email" 
                  required 
                  bind:value={formData.email}
                  placeholder="email@example.com"
                  class="w-full px-5 py-3 rounded-xl border border-gray-200 focus:border-accent focus:ring-2 focus:ring-accent/20 outline-none transition-all bg-white"
                />
              </div>
            </div>
            
            <div class="space-y-2">
              <label for="telepon" class="text-xs font-bold text-gray-400 uppercase tracking-widest">Nomor Telepon</label>
              <input 
                type="tel" 
                id="telepon" 
                required 
                bind:value={formData.telepon}
                placeholder="0812..."
                class="w-full px-5 py-3 rounded-xl border border-gray-200 focus:border-accent focus:ring-2 focus:ring-accent/20 outline-none transition-all bg-white"
              />
            </div>

            <div class="space-y-2">
              <label for="pesan" class="text-xs font-bold text-gray-400 uppercase tracking-widest">Pesan atau Konsultasi</label>
              <textarea 
                id="pesan" 
                rows="5" 
                required 
                bind:value={formData.pesan}
                placeholder="Tuliskan kebutuhan hukum Anda di sini..."
                class="w-full px-5 py-3 rounded-xl border border-gray-200 focus:border-accent focus:ring-2 focus:ring-accent/20 outline-none transition-all bg-white resize-none"
              ></textarea>
            </div>

            <button 
              type="submit" 
              class="w-full bg-accent hover:bg-accent-light text-white font-bold py-4 rounded-xl shadow-lg shadow-accent/20 transition-all transform hover:-translate-y-1"
            >
              Kirim Pesan Sekarang
            </button>
          </form>
        </div>
      </div>
    </div>
  </div>
</section>
