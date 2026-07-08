<template>
  <div v-if="user">
    <h1>Detail Pengguna</h1>
    <p>Nama: {{ user.first_name }} {{ user.last_name }}</p>
    <p>Email: {{ user.email }}</p>
    <router-link to="/users">Kembali ke Daftar</router-link>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { useRoute } from 'vue-router';

const route = useRoute();
const user = ref(null);

onMounted(async () => {
  const id = route.params.id;
  const response = await axios.get(`https://reqres.in/api/users/${id}`);
  user.value = response.data.data;
});
</script>