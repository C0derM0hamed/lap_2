<template>
  <div class="modal-backdrop">
    <div class="modal-box">
      <h4 class="mb-3">
        {{ student ? "Update Student" : "Add Student" }}
      </h4>

      <input
        v-model="name"
        class="form-control mb-2"
        placeholder="Student Name"
      />

      <input v-model="city" class="form-control mb-3" placeholder="City" />

      <div class="d-flex justify-content-between">
        <button class="btn btn-success" @click="saveStudent">
          {{ student ? "Update" : "Add" }}
        </button>

        <button class="btn btn-secondary" @click="$emit('close')">
          Cancel
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    student: Object,
  },

  data() {
    return {
      name: "",
      city: "",
    };
  },

  mounted() {
    if (this.student) {
      this.name = this.student.name;
      this.city = this.student.city;
    }
  },

  methods: {
    saveStudent() {
      const student = {
        id: this.student ? this.student.id : null,
        name: this.name,
        city: this.city,
      };

      if (this.student) {
        this.$emit("update", student);
      } else {
        this.$emit("add", student);
      }

      this.$emit("close");
    },
  },
};
</script>
