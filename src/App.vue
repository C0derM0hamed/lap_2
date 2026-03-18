<template>
  <div class="container mt-4">
    <Header />

    <div class="row mt-4">
      <div class="col-md-3">
        <Sidebar />
      </div>

      <div class="col-md-9">
        <router-view />
      </div>
    </div>
  </div>
</template>

<script>
import Header from "./components/Header.vue";
import Sidebar from "./components/Sidebar.vue";

export default {
  components: {
    Header,
    Sidebar,
  },
};
</script>
<style>
/* GLOBAL */

body {
  background: linear-gradient(135deg, #1f2937, #111827);
  min-height: 100vh;
  font-family: "Segoe UI", sans-serif;
  color: #f1f5f9;
}

/* HEADER */

.header {
  background: linear-gradient(90deg, #6366f1, #8b5cf6);
  padding: 25px;
  text-align: center;
  font-size: 22px;
  font-weight: 600;
  border-radius: 12px;
  color: white;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  margin-bottom: 25px;
}

/* SIDEBAR */

.sidebar {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  overflow: hidden;
}

.sidebar li {
  background: transparent;
  color: #cbd5f5;
  padding: 14px;
  border: none;
  transition: 0.3s;
  cursor: pointer;
}

.sidebar li:hover {
  background: #6366f1;
  color: white;
  transform: translateX(5px);
}

/* TABLE CARD */

.students-table {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  border-radius: 14px;
  padding: 25px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

/* TABLE */

table {
  color: #e5e7eb;
}

table th {
  background: #374151;
  color: #f9fafb;
  border: none;
}

table td {
  border-color: #374151;
}

/* ADD BUTTON */

.add-btn {
  background: linear-gradient(90deg, #06b6d4, #3b82f6);
  border: none;
  padding: 10px 22px;
  border-radius: 8px;
  color: white;
  font-weight: 500;
  transition: 0.3s;
}

.add-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(59, 130, 246, 0.6);
}

/* MODAL */

.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal-box {
  background: #1f2937;
  padding: 25px;
  border-radius: 12px;
  width: 320px;
  border: 1px solid #374151;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.6);
}

.modal-box input {
  background: #111827;
  border: 1px solid #374151;
  color: white;
}

.modal-box input::placeholder {
  color: #9ca3af;
}
/* FOOTER */

.footer {
  margin-top: 40px;
  background: linear-gradient(90deg, #3b82f6, #06b6d4);
  text-align: center;
  padding: 18px;
  border-radius: 10px;
  font-weight: 500;
}
</style>
