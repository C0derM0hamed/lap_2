<template>
  <div class="students-table">
    <table class="table table-striped">
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>City</th>
        <th>Actions</th>
      </tr>

      <tr v-for="student in students" :key="student.id">
        <td>{{ student.id }}</td>
        <td>{{ student.name }}</td>
        <td>{{ student.city }}</td>

        <td class="actions">
          <button class="icon-btn edit" @click="editStudent(student)">
            ✏️
          </button>
          <button class="icon-btn delete" @click="deleteStudent(student.id)">
            🗑
          </button>
        </td>
      </tr>
    </table>

    <div class="d-flex justify-content-between align-items-center">
      <p># of students {{ students.length }}</p>

      <button class="add-btn btn btn-primary" @click="openAddModal">
        Add Student
      </button>
    </div>

    <AddStudentModal
      v-if="showModal"
      :student="selectedStudent"
      @close="closeModal"
      @add="addStudent"
      @update="updateStudent"
    />
  </div>
</template>

<script>
import AddStudentModal from "./AddStudentModal.vue";

export default {
  components: {
    AddStudentModal,
  },

  data() {
    return {
      showModal: false,
      students: [],
      selectedStudent: null,
    };
  },

  async created() {
    await this.fetchStudents();
  },

  methods: {
    async fetchStudents() {
      const response = await fetch("http://localhost:3000/students");
      this.students = await response.json();
    },

    openAddModal() {
      this.selectedStudent = null;
      this.showModal = true;
    },

    closeModal() {
      this.showModal = false;
    },

    async addStudent(student) {
      await fetch("http://localhost:3000/students", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(student),
      });

      await this.fetchStudents();
    },

    async deleteStudent(id) {
      await fetch(`http://localhost:3000/students/${id}`, {
        method: "DELETE",
      });

      await this.fetchStudents();
    },

    editStudent(student) {
      this.selectedStudent = student;
      this.showModal = true;
    },

    async updateStudent(student) {
      await fetch(`http://localhost:3000/students/${student.id}`, {
        method: "PUT",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(student),
      });

      await this.fetchStudents();
    },
  },
};
</script>

<style>
.icon-btn {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 6px;
  font-size: 18px;
  cursor: pointer;
}

.icon-btn:hover {
  background: rgba(255, 255, 255, 0.08);
  border-radius: 6px;
}

.edit {
  color: #60a5fa;
}

.delete {
  color: #ef4444;
}
</style>
