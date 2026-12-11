<template>
  <section class="max-w-4xl mx-auto px-5 py-12">
    <h1 class="text-3xl font-bold text-center mb-8 text-darkblue">𝙃𝙪𝙗𝙪𝙣𝙜𝙞 𝙆𝙖𝙢𝙞</h1>

    <div class="flex flex-col md:flex-row gap-8">
      <div class="flex-1 bg-black p-7 rounded-2xl shadow-md text-white">
        <h2 class="text-xl font-semibold mb-4">𝙄𝙣𝙛𝙤 𝙆𝙤𝙣𝙩𝙖𝙠</h2>
        <p class="my-3">📍 Jl. Bojong koneng.kab Bandung</p>
        <p class="my-3">📧 akunbarukareserkali@gmail.com</p>
        <p class="my-3">📞 0812-3456-7890</p>
      </div>

      <div class="flex-1 bg-black p-7 rounded-2xl shadow-md text-white">
        <h2 class="text-xl font-semibold mb-4">𝙆𝙞𝙧𝙞𝙢 𝙋𝙚𝙨𝙖𝙣</h2>
        <input type="text" placeholder="Nama"
          class="w-full px-3.5 py-3 mb-3.5 border border-gray-300 rounded-xl focus:outline-none focus:border-indigo-600" />
        <input type="email" placeholder="Email"
          class="w-full px-3.5 py-3 mb-3.5 border border-gray-300 rounded-xl focus:outline-none focus:border-indigo-600" />
        <textarea placeholder="Pesan" rows="4"
          class="w-full px-3.5 py-3 mb-3.5 border border-gray-300 rounded-xl resize-y focus:outline-none focus:border-indigo-600"></textarea>
        <button type="button"
          class="bg-indigo-600 hover:bg-indigo-700 text-white px-7 py-3 rounded-full">
          Kirim
        </button>
      </div>
    </div>
  </section>
</template>