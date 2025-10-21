<template>
  <v-container class="py-10">
    <v-card elevation="4" color="#d1ecf1">
      <v-data-table
        :headers="headers"
        :items="items"
        class="mb-6"
        hide-default-footer
      ></v-data-table>

      <div class="text-center">
        <v-btn color="success" class="px-8 py-3" @click="handleEnviar">
          Enviar
        </v-btn>
      </div>
    </v-card>
  </v-container>
</template>

<script>
export default {
  name: 'TablaDeDatos',
  data() {
    return {
      headers: [
        { title: 'Columna 1', key: 'col1' },
        { title: 'Columna 2', key: 'col2' },
        { title: 'Columna 3', key: 'col3' },
      ],
      items: [
        { col1: 'Valor 1', col2: 'Valor 2', col3: 'Valor 3' },
        { col1: 'Valor 4', col2: 'Valor 5', col3: 'Valor 6' },
      ],
    }
  },
  methods: {
    handleEnviar() {
      alert('Botón Enviar clickeado')
    },
  },
}
</script>
