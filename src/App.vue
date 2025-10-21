<template>
  <v-app>
    <AppHeader />

    <v-container class="py-10">
      <v-row>
        <v-col cols="12" md="6">
          <TarjetaConImagen
            imagen="https://images.unsplash.com/photo-1544620347-c4fd4a3d5957?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80"
            titulo="Título de la Tarjeta 1"
            descripcion="Este es un texto descriptivo para la tarjeta 1."
            alt="Interior de tren"
          />
        </v-col>
        <v-col cols="12" md="6">
          <TarjetaConImagen
            imagen="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80"
            titulo="Título de la Tarjeta 2"
            descripcion="Este es un texto descriptivo para la tarjeta 2."
            alt="Bosque verde"
          />
        </v-col>
      </v-row>
    </v-container>

    <TablaDeDatos />

    <AppFooter />
  </v-app>
</template>

<script>
import AppHeader from './components/AppHeader.vue'
import TarjetaConImagen from './components/TarjetaConImagen.vue'
import TablaDeDatos from './components/TablaDeDatos.vue'
import AppFooter from './components/AppFooter.vue'

export default {
  name: 'App',
  components: { AppHeader, TarjetaConImagen, TablaDeDatos, AppFooter },
}
</script>
