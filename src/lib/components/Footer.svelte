<script>
  import { company } from '$lib/data/company';
</script>

<footer class="bg-primary text-white py-16">
  <div class="container mx-auto px-4">
    <div class="grid grid-cols-1 md:grid-cols-3 gap-12">
      <!-- Brand -->
      <div class="flex flex-col gap-4">
        <div class="flex items-center gap-3">
          <img src="/logo.png" alt="Logo" class="h-12 brightness-0 invert" />
          <span class="font-heading font-bold text-xl">{company.name}</span>
        </div>
        <p class="text-gray-300 italic">"{company.motto}"</p>
        <p class="text-sm text-gray-400 mt-4 leading-relaxed">
          Dedikasi kami adalah memberikan layanan hukum profesional dengan integritas tinggi untuk keadilan Anda.
        </p>
      </div>

      <!-- Quick Links -->
      <div>
        <h4 class="font-heading font-bold text-lg mb-6 border-b border-accent pb-2 w-fit">Navigasi Cepat</h4>
        <ul class="flex flex-col gap-3">
          <li><a href="#hero" class="text-gray-300 hover:text-accent transition-colors">Home</a></li>
          <li><a href="#portfolio" class="text-gray-300 hover:text-accent transition-colors">Portofolio Kasus</a></li>
          <li><a href="#about" class="text-gray-300 hover:text-accent transition-colors">Tentang Kami</a></li>
          <li><a href="#tim" class="text-gray-300 hover:text-accent transition-colors">Tim Pengacara</a></li>
          <li><a href="#contact" class="text-gray-300 hover:text-accent transition-colors">Kontak Kami</a></li>
        </ul>
      </div>

      <!-- Contact Info -->
      <div>
        <h4 class="font-heading font-bold text-lg mb-6 border-b border-accent pb-2 w-fit">Info Kontak</h4>
        <ul class="flex flex-col gap-4">
          <li class="flex gap-3 text-gray-300">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-accent shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>{company.address}</span>
          </li>
          <li class="flex gap-3 text-gray-300">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-accent shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
            <span>{company.phone}</span>
          </li>
          <li class="flex gap-3 text-gray-300">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-accent shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
            <span>{company.email}</span>
          </li>
        </ul>
      </div>
    </div>

    <div class="mt-16 pt-8 border-t border-white/10 text-center text-gray-400 text-sm">
      <p>&copy; 2025 {company.name}. All Rights Reserved.</p>
    </div>
  </div>
</footer>
