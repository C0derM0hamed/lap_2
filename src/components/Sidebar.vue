<template>
  <ul class="sidebar list-group">
    <li class="list-group-item">
      <router-link to="/" class="nav-link">Home</router-link>
    </li>

    <li class="list-group-item">
      <router-link to="/contact" class="nav-link">Contact</router-link>
    </li>

    <li class="list-group-item">
      <router-link to="/about" class="nav-link">About</router-link>
    </li>

    <li class="list-group-item">
      <router-link to="/gallery" class="nav-link">Gallery</router-link>
    </li>
  </ul>
</template>

<script>
export default {
  name: "Sidebar",
};
</script>

<style scoped>
.nav-link {
  display: block;
  width: 100%;
  text-decoration: none;
  color: inherit;
}

/* active link */

.router-link-active {
  font-weight: bold;
  color: #0d6efd;
}
</style>
