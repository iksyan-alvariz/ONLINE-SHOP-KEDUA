<script setup>
import ProductCard from '../components/ProductCard.vue'

const daftarProduk = [
  { id: 1, nama: 'shoes Puma Speedcat', harga: 75000, gambar: 'https://images.tokopedia.net/img/cache/700/VqbcmM/2025/2/3/7977906b-16b8-4833-9565-d9a38ed0803d.jpg.webp' },
  { id: 2, nama: 'Buckethats BBTU', harga: 35000, gambar: 'https://p16-oec-va.ibyteimg.com/tos-maliva-i-o3syd03w52-us/6fa53ac085ac4fc180940ac6234359de~tplv-o3syd03w52-crop-webp:1024:1024.webp?dr=15592&t=555f072d&ps=933b5bde&shp=8dbd94bf&shcp=e1be8f53&idc=my3&from=2378011839' },
  { id: 3, nama: 'casual shirt bandung', harga: 120000, gambar: 'https://id-live-01.slatic.net/p/7ce07aee56fc75bafc070fe17d2850a3.jpg' },
  { id: 4, nama: 'MUFC Retro 1991 LS Shirt', harga: 75000, gambar: 'https://image.makewebeasy.net/makeweb/m_480x480/HaKuhI5dQ/DefaultData/MUFC_Retro_1991_LS_Shirt_1000x1000.jpg?v=202405291424' },
  { id: 5, nama: 'Jersey Persib Bandung', harga: 120000, gambar: 'https://img.lazcdn.com/g/p/3fb76b071f74964293d00da11502cf81.jpg_720x720q80.jpg' },
  { id: 6, nama: 'Jaket Tracktop Bandung', harga: 120000, gambar: 'https://down-id.img.susercontent.com/file/id-11134207-7ras9-m4oaib90wdqufe' },
  { id: 7, nama: 'Jersey Casual Bandung', harga: 120000, gambar: 'https://down-id.img.susercontent.com/file/id-11134207-7ras9-m4oaib90wdqufe' },
  { id: 8, nama: 'Kaos Bandung Boys Club', harga: 120000, gambar: 'https://cf.shopee.co.id/file/id-11134207-7r992-lvhrmgyjysvj0e' },
  { id: 9, nama: 'Celana Trackpants Bandung', harga: 120000, gambar: 'https://down-id.img.susercontent.com/file/id-11134207-7rasg-m4h1f8lt9z1fdd' },
  { id: 10, nama: 'Tas Duffel Bandung', harga: 120000, gambar: 'https://down-id.img.susercontent.com/file/id-11134201-23030-o3mjrgfcgsovb7' },
]
</script>
<template>
  <main class="w-full px-8 py-8">
    <h1 class="text-2xl font-bold mb-6">Produk Kami</h1>
    <div class="grid grid-cols-4 gap-6">
      <ProductCard
        v-for="produk in daftarProduk"
        :key="produk.id"
        :nama="produk.nama"
        :harga="produk.harga"
        :gambar="produk.gambar"
      />
    </div>
  </main>
</template>