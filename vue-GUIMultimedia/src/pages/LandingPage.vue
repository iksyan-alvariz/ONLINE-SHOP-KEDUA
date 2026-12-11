<template>
  <main class="max-w-5xl mx-auto px-5 py-6">
    <!-- 1. Bagian Hero -->
    <section class="bg-[url(/img/images.jpg)] bg-cover bg-center text-black py-14 px-8 text-center rounded-xl mb-10 shadow-md">
      <h1 class="text-2xl md:text-3xl font-bold mb-3">
        𝘽𝙚𝙡𝙖𝙣𝙟𝙖 𝙋𝙚𝙧𝙡𝙚𝙣𝙜𝙠𝙖𝙥𝙖𝙣 𝙤𝙪𝙩𝙛𝙞𝙩 𝙣𝙤𝙣𝙩𝙤𝙣 𝙋𝙚𝙧𝙨𝙞𝙗 𝙠𝙚 𝙨𝙩𝙖𝙙𝙞𝙤𝙣 𝙙𝙞𝙨𝙞𝙣𝙞🕊
      </h1>
      <p class="text-sm text-white-100 mb-6 bold">
        𝘿𝙖𝙧𝙞 𝙠𝙖𝙤𝙨, 𝙩𝙤𝙥𝙞, 𝙨𝙖𝙢𝙥𝙖𝙞 𝙨𝙚𝙥𝙖𝙩𝙪 -- 𝙨𝙚𝙢𝙪𝙖 𝙖𝙙𝙖 di 𝙨𝙖𝙩𝙪 𝙩𝙚𝙢𝙥𝙖𝙩 🕊
      </p>
      <RouterLink
        to="/product"
        class="inline-block bg-white text-blue-700 font-bold text-sm px-7 py-2.5 rounded-full shadow hover:scale-105 transition"
      >
        Lihat Produk
      </RouterLink>
    </section>

    <!-- 2. Video Promosi di Tengah -->
    <section class="my-8 text-center">
      <h2 class="text-xl font-bold mb-4 text-white">
        Lihat Video Inspirasi Outfit Kami
      </h2>
      <div class="mx-auto max-w-2xl overflow-hidden rounded-xl border border-gray-200 shadow-lg">
        <video controls muted loop class="aspect-video w-full object-cover">
          <source src="/video/mov_bbb.mp4" type="video/mp4" />
          Browser kamu tidak mendukung pemutaran video.
        </video>
      </div>
    </section>

    <!-- 3. Bagian 3 Kartu Fitur -->
    <section class="flex flex-wrap justify-center gap-5">
      <div class="flex-1 min-w-[240px] bg-blue-300 p-6 rounded-2xl text-center shadow-md">
        <div class="text-2xl mb-2.5">✅</div>
        <h3 class="text-base font-bold mb-2 text-gray-800">Kualitas Terjamin</h3>
        <p class="text-xs text-white-500">Bahan dipilih langsung oleh tim sekolah.</p>
      </div>

      <div class="flex-1 min-w-[240px] bg-blue-300 p-6 rounded-2xl text-center shadow-md">
        <div class="text-2xl mb-2.5">💰</div>
        <h3 class="text-base font-bold mb-2 text-gray-800">Harga Bersahabat</h3>
        <p class="text-xs text-white-500">Harga ramah di kantong siswa.</p>
      </div>

      <div class="flex-1 min-w-[240px] bg-blue-300 p-6 rounded-2xl text-center shadow-md">
        <div class="text-2xl mb-2.5">🏫</div>
        <h3 class="text-base font-bold mb-2 text-gray-800">Ambil di Sekolah</h3>
        <p class="text-xs text-white-500">Tanpa perlu ongkir, ambil di sekolah.</p>
      </div>
    </section>
  </main>
</template>