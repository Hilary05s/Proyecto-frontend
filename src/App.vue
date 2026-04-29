<template>
  <div>
    <h1>Mi App con Laravel + Vue</h1>
    <button @click="obtenerSaludo">Saludar</button>
    <p>{{ mensaje }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import api from './plugins/axios'

const mensaje = ref('')

const obtenerSaludo = async () => {
  try {
    const response = await api.get('/api/saludo')
    mensaje.value = response.data.mensaje
  } catch (error) {
    console.error(error)
    mensaje.value = 'Error al conectar con el backend'
  }
}
</script>