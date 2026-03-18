<template>
  <div>
    <h3 class="mb-3">Students List</h3>

    <StudentsTable />
  </div>
</template>

<script>
import StudentsTable from "../components/StudentsTable.vue";

export default {
  components: {
    StudentsTable,
  },
};
</script>
