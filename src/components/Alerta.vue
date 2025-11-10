<script setup>
import { computed } from 'vue'

const props = defineProps({
  alerta: {
    type: Object,
    required: true,
  },
})

// Variable para el tipo de alerta
// 'error', 'warning', 'info', 'success'
const tipoAlerta = {
  error: 'bg-red-700 text-white',
  warning: 'bg-yellow-400 text-black',
  info: 'bg-cyan-600 text-white',
  success: 'bg-emerald-500 text-white',
}

// Computed para obtener las clases CSS de forma segura
const alertaClasses = computed(() => {
  const baseClasses = 'font-bold text-center uppercase p-2 rounded-lg'
  const typeClasses = tipoAlerta[props.alerta.type] || 'bg-gray-700 text-white'
  return `${baseClasses} ${typeClasses}`
})
</script>

<template>
  <div :class="alertaClasses">
    <p>{{ props.alerta.msg }}</p>
  </div>
</template>
