<script setup>
defineProps(['nama', 'jabatan', 'inisial'])
</script>

<template>
  <div class="team-card">
    <div class="avatar">{{ inisial }}</div>
    <h3 class="nama">{{ nama }}</h3>
    <p class="jabatan">{{ jabatan }}</p>
  </div>
</template>

<style scoped>
.team-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  text-color: white;
}

.avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background-color: hsl(0, 0%, 0%);
  color: rgb(236, 237, 239);
  font-size: 20px;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 10px;
}

.nama {
  font-weight: bold;
  font-size: 16px;
  margin: 0;
  text-color: white;
}

.jabatan {
  font-size: 14px;
  color: #e1e1e1;
  margin: 4px 0 0 0;
}
</style>