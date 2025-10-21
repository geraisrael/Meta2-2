<template>
  <v-card class="h-100" elevation="6" hover>
    <v-img :src="imagen" :alt="alt" height="250px" cover></v-img>
    <v-card-title>{{ titulo }}</v-card-title>
    <v-card-text>{{ descripcion }}</v-card-text>
  </v-card>
</template>

<script>
export default {
  name: 'TarjetaConImagen',
  props: {
    imagen: String,
    titulo: String,
    descripcion: String,
    alt: { type: String, default: 'Imagen de tarjeta' },
  },
}
</script>
