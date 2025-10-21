<template>
  <v-parallax
    height="400"
    src="https://images.unsplash.com/photo-1449824913935-59a10b8d2000?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80"
  >
    <div class="d-flex flex-column align-center justify-center h-100 text-center text-white">
      <h1 class="text-h3 text-shadow">Bienvenido a Mi Sitio Web</h1>
    </div>
  </v-parallax>
</template>

<script>
export default { name: 'AppHeader' }
</script>

<style scoped>
.text-shadow {
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7);
}
</style>
