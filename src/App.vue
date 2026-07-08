<template>
  <nav>
    <router-link to="/users">Daftar User</router-link> |
    <router-link to="/create">Tambah User</router-link>
  </nav>
  <router-view /> <!-- Ini adalah tempat komponen halaman akan muncul -->
</template>

<style>
nav { padding: 20px; }
nav a { margin-right: 10px; text-decoration: none; color: blue; }
</style>