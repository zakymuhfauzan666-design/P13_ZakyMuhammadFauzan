<template>
  <div>
    <h1>Daftar Pengguna</h1>
    <ul>
      <li v-for="user in users" :key="user.id">
        {{ user.first_name }} {{ user.last_name }}
        <router-link :to="`/user/${user.id}`">Lihat Detail</router-link>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const users = ref([]);

onMounted(async () => {
  const response = await axios.get('https://reqres.in/api/users');
  users.value = response.data.data;
});
</script>