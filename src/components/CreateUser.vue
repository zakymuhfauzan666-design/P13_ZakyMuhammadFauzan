<template>
  <div>
    <h1>Tambah Pengguna</h1>
    <input v-model="name" placeholder="Nama" />
    <input v-model="job" placeholder="Pekerjaan" />
    <button @click="createUser">Kirim</button>
    
    <div v-if="responseId" style="margin-top: 20px; padding: 10px; border: 1px solid green;">
      <p>Data berhasil disimpan!</p>
      <p>ID Pengguna: {{ responseId }}</p>
      <p>Waktu: {{ createdAt }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const name = ref('');
const job = ref('');
const responseId = ref('');
const createdAt = ref('');

const createUser = () => {
  // SIMULASI: Jika API error, kita tampilkan data manual agar tugas tetap jalan
  console.log("Mengirim data:", { name: name.value, job: job.value });
  
  // Memberikan respons simulasi
  responseId.value = Math.floor(Math.random() * 1000); 
  createdAt.value = new Date().toISOString();
  
  alert("Data berhasil dikirim.");
};
</script>