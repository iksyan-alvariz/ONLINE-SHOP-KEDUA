<!-- <template>
 <main>
 <h1>Selamat Datang di Onlineshop Sekolah</h1>
 <p>Belanja gampang, sekolah senang.</p>
 </main>
</template> -->
<template>
  <div class="landing-page">
    <!-- 1. Bagian Hero -->
    <section class="hero-section">
      <div class="hero-content">
        <h1 class="hero-title">Inovasi Style Berpakaian anda</h1>
        <p class="hero-subtitle">
          Temukan solusi Outfit terbaik yang dirancang khusus untuk memperbagus outfit anda 
        </p>
        <!-- Tombol RouterLink menuju halaman Product -->
        <RouterLink to="/product" class="hero-button">
          Lihat Produk
        </RouterLink>
      </div>
    </section>

    <!-- 2. Bagian Fitur -->
    <section class="features-section">
      <div class="features-container">
        
     <video controls>
 <source 
 src="https://www.facebook.com/Creative.Design012/videos/product-promo-short-video-adhaving-a-short-video-presentation-of-your-product-is/1183918752392419/?locale=ms_MY.mp4 " type="video/mp4" />
 Browser kamu tidak mendukung pemutaran video.
 </video>   
            

        

      </div>
    </section>
  </div>
</template>

<script setup>
// Jika Anda perlu mengimpor komponen atau logika lainnya, tulis di sini.
</script>

<style scoped>
/* Reset & Base Styling untuk halaman */
.landing-page {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* 1. CSS Bagian Hero */
.hero-section {
  /* Kombinasi warna gradasi khas kelompok (Violet ke Teal) */
  background-image: url('https://elshinta.com/asset/upload/article/2023/september/8628_ELSHINTADOTCOM_20230925_gesat-2.jpg');
  padding: 100px 20px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  text-align: center;
  color: #ffffff;
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.hero-title {
  font-size: 3rem;
  margin-bottom: 20px;
  font-weight: 800;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1.25rem;
  margin-bottom: 40px;
  opacity: 0.9;
  line-height: 1.6;
}

/* Tombol berbentuk pil/kapsul dengan efek hover */
.hero-button {
  display: inline-block;
  padding: 14px 32px;
  background-color: #ffffff;
  color: #414144;
  font-weight: 600;
  text-decoration: none;
  border-radius: 999px; /* Membuat bentuk pil/kapsul */
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease; /* Transisi halus untuk efek hover */
}

/* 4. Efek Hover Tombol (Sedikit Terangkat) */
.hero-button:hover {
  transform: translateY(-4px); /* Tombol terangkat ke atas */
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15); /* Bayangan menajam saat terangkat */
  background-color: #f8fafc;
}

/* 2. CSS Bagian Fitur */
.features-section {
  padding: 80px 20px;
  background-color: #f8fafc;
}

/* Properti utama untuk menjajarkan 3 kartu ke samping */
.features-container {
  display: flex;
  gap: 30px; /* Jarak antar kartu */
  flex-wrap: wrap; /* Agar responsif jika layar mengecil */
  justify-content: center;
  max-width: 1200px;
  margin: 0 auto;
}

/* Desain Kartu Fitur dengan efek bayangan */
.feature-card {
  flex: 1;
  min-width: 280px; /* Batas minimum lebar kartu */
  max-width: 360px;
  background-color: #ffffff;
  padding: 40px 30px;
  border-radius: 16px; /* Sudut melengkung halus pada kartu */
  text-align: center;
  /* 3. Efek bayangan tipis agar kartu terlihat terangkat */
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.05);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

/* Tambahan efek hover pada kartu fitur agar lebih interaktif */
.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 20px;
}

.feature-card-title {
  font-size: 1.5rem;
  margin-bottom: 12px;
  color: #2e3136;
  font-weight: 700;
}

.feature-card-text {
  font-size: 1rem;
  color: #64748b;
  line-height: 1.6;
}

/* Responsive breakpoint untuk layar hp/kecil */
@media (max-width: 768px) {
  .hero-title {
    font-size: 2.2rem;
  }
  .hero-subtitle {
    font-size: 1.1rem;
  }
  .features-container {
    flex-direction: column;
    align-items: center;
  }
  .feature-card {
    width: 100%;
  }
}
video {
 margin-top: 10px;
 border-radius: 10px;
 display: block;
 width: auto;
 height: auto;
 
}

</style>
