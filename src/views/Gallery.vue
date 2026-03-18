<template>
  <div>
    <h2 class="mb-3">Gallery</h2>

    <div class="row">
      <div class="col-md-4 mb-3" v-for="i in 6" :key="i">
        <div class="card p-4 text-center">Image {{ i }}</div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Gallery",
};
</script>
