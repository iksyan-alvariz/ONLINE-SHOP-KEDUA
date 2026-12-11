<script setup>
import TeamCard from '../components/TeamCard.vue'

const daftarTim = [
  { id: 1, nama: 'Iksyan', jabatan: 'Founder', inisial: 'A' },
  { id: 2, nama: 'Zulfi', jabatan: 'Designer', inisial: 'S' },
  { id: 3, nama: 'Nasywa', jabatan: 'Admin', inisial: 'B' }
]
</script>

<template>
  <main class="about-container">
    <!-- Banner Biru Tentang Kami -->
    <div class="banner">
      <h1>𝙏𝙚𝙣𝙩𝙖𝙣𝙜 𝙆𝙖𝙢𝙞</h1>
    </div>

    <!-- Bagian 2 Kolom: Cerita Kami -->
    <section class="cerita-section">
      <div class="kolom-teks">
        <h2>𝑪𝑬𝑹𝑰𝑻𝑨 𝑲𝑨𝑴𝑰</h2>
        <p>
         𝙊𝙣𝙡𝙞𝙣𝙚𝙨𝙝𝙤𝙥 𝙞𝙣𝙞 𝙙𝙞𝙢𝙪𝙡𝙖𝙞 𝙙𝙖𝙧𝙞 𝙩𝙪𝙜𝙖𝙨 𝙥𝙧𝙖𝙠𝙩𝙞𝙠𝙪𝙢 𝙠𝙚𝙡𝙖𝙨 𝙓𝙄 — 𝙠𝙖𝙢𝙞 𝙢𝙚𝙢𝙗𝙖𝙣𝙜𝙪𝙣 𝙩𝙤𝙠𝙤 𝙠𝙚𝙘𝙞𝙡 𝙙𝙚𝙣𝙜𝙖𝙣 𝙥𝙧𝙤𝙙𝙪𝙠 𝙥𝙞𝙡𝙞𝙝𝙖𝙣 𝙙𝙖𝙣 𝙥𝙚𝙡𝙖𝙮𝙖𝙣𝙖𝙣 𝙧𝙖𝙢𝙖𝙝 𝙪𝙣𝙩𝙪𝙠 𝙢𝙚𝙢𝙚𝙣𝙪𝙝𝙞 𝙠𝙚𝙗𝙪𝙩𝙪𝙝𝙖𝙣 𝙨𝙚𝙝𝙖𝙧𝙞-𝙝𝙖𝙧𝙞 𝙙𝙚𝙣𝙜𝙖𝙣 𝙝𝙖𝙧𝙜𝙖 𝙩𝙚𝙧𝙟𝙖𝙣𝙜𝙠𝙖𝙪.
𝙑𝙞𝙨𝙞 𝙠𝙖𝙢𝙞 𝙖𝙙𝙖𝙡𝙖𝙝 𝙢𝙚𝙢𝙗𝙪𝙖𝙩 𝙗𝙚𝙡𝙖𝙣𝙟𝙖 𝙤𝙣𝙡𝙞𝙣𝙚 𝙩𝙚𝙧𝙖𝙨𝙖 𝙢𝙪𝙙𝙖𝙝, 𝙘𝙚𝙥𝙖𝙩, 𝙙𝙖𝙣 𝙢𝙚𝙣𝙮𝙚𝙣𝙖𝙣𝙜𝙠𝙖𝙣 𝙗𝙖𝙜𝙞 𝙨𝙚𝙢𝙪𝙖 𝙥𝙚𝙡𝙖𝙣𝙜𝙜𝙖𝙣.
        </p>
        <p>
          𝙑𝙞𝙨𝙞 𝙠𝙖𝙢𝙞 𝙖𝙙𝙖𝙡𝙖𝙝 𝙢𝙚𝙢𝙗𝙪𝙖𝙩 𝙗𝙚𝙡𝙖𝙣𝙟𝙖 𝙤𝙣𝙡𝙞𝙣𝙚 𝙩𝙚𝙧𝙖𝙨𝙖 𝙢𝙪𝙙𝙖𝙝, 𝙘𝙚𝙥𝙖𝙩, 𝙙𝙖𝙣 𝙢𝙚𝙣𝙮𝙚𝙣𝙖𝙣𝙜𝙠𝙖𝙣 𝙗𝙖𝙜𝙞 𝙨𝙚𝙢𝙪𝙖 𝙥𝙚𝙡𝙖𝙣𝙜𝙜𝙖𝙣.
        </p>
      </div>

      <div class="kolom-gambar">
        <img src="/img/bbtu.jpg" alt="Ilustrasi Cerita Kami" class="kotak-ilustrasi" />
      </div>
    </section>

    <!-- Bagian Tim Kami -->
    <section class="tim-section">
      <h2>Tim Kami</h2>
      <div class="tim-grid">
        <TeamCard
          v-for="anggota in daftarTim"
          :key="anggota.id"
          :nama="anggota.nama"
          :jabatan="anggota.jabatan"
          :inisial="anggota.inisial"
        />
      </div>
    </section>
  </main>
</template>

<style scoped>
.about-container {
  max-width: 960px;
  margin: 0 auto;
  padding: 24px 20px;
}

.banner {
  background-color: #010119;
  color: rgb(243, 242, 242);
  text-align: center;
  padding: 45px 20px;
  margin-bottom: 40px;
}

.banner h1 {
  font-size: 28px;
  font-weight: bold;
  margin: 0;
}

.cerita-section {
  display: flex;
  align-items: center;
  gap: 32px;
  margin-bottom: 50px;
}

.kolom-teks {
  flex: 1;
}

.kolom-teks h2 {
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 12px;
}

.kolom-teks p {
  color: #100000;
  line-height: 1.6;
  margin-bottom: 12px;
  font-size: 20px;
}

.kolom-gambar {
  flex: 1;
}

.kotak-ilustrasi {
  background-color: #e2e8f0;
  color: #64748b;
  height: 200px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
}

.tim-section {
  text-align: center;
  margin-bottom: 40px;
}

.tim-section h2 {
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 24px;
}

.tim-grid {
  display: flex;
  justify-content: center;
  gap: 60px;
}
</style>