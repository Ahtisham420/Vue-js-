<template>
  <div id="app" class="min-h-screen bg-gray-50">
    <Dashboard v-if="currentPage === 'dashboard'" @navigate="handleNavigation" />
    <AddRecord v-else-if="currentPage === 'add-record'" @navigate="handleNavigation" />
  </div>
</template>

<script>
import Dashboard from './components/Dashboard.vue'
import AddRecord from './components/AddRecord.vue'

export default {
  name: 'App',
  components: {
    Dashboard,
    AddRecord
  },
  data() {
    return {
      currentPage: 'dashboard'
    }
  },
  methods: {
    handleNavigation(page) {
      this.currentPage = page
    }
  }
}
</script> 