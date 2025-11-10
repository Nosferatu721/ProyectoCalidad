<script setup>
import { computed, ref } from 'vue'
import Alerta from './Alerta.vue'

const emit = defineEmits(['update:nombre', 'update:propietario', 'update:email', 'update:alta', 'update:sintomas', 'guardar-paciente'])

const props = defineProps({
  id: { type: [String, null], default: null },
  nombre: { type: String, required: true },
  propietario: { type: String, required: true },
  email: { type: String, required: true },
  alta: { type: String, required: true },
  sintomas: { type: String, required: true },
})

const alerta = ref({
  msg: '',
  type: '',
})

const limpiarAlerta = () => {
  alerta.value = {
    msg: '',
    type: '',
  }
}

const validar = () => {
  if (Object.values(props).some((value) => value === '')) {
    alerta.value = {
      msg: 'Todos los campos son obligatorios',
      type: 'error',
    }
    return
  }

  // Emitir el evento para agregar el paciente
  emit('guardar-paciente')

  alerta.value = {
    msg: 'Paciente agregado correctamente',
    type: 'success',
  }

  // Limpiar la alerta cuando todo está correcto
  setTimeout(() => {
    limpiarAlerta()
  }, 3000)
}

const editando = computed(() => {
  return props.id !== null && props.id !== undefined
})
</script>

<template>
  <div class="md:w-1/2">
    <h2 class="font-black text-3xl text-center">Seguimiento Pacientes</h2>
    <p class="text-lg mt-5 text-center mb-10">Añade Pacientes y <span class="text-indigo-600 font-bold">Administralos</span></p>

    <Alerta v-if="alerta.msg" :alerta="alerta" />

    <form class="bg-white shadow-md rounded-lg p-10 mb-10" @submit.prevent="validar">
      <div class="mb-5">
        <label for="nombre" class="block text-gray-700 text-sm uppercase font-bold mb-2">Nombre Mascota</label>
        <input
          id="nombre"
          type="text"
          placeholder="Nombre de la mascota"
          class="border-2 border-gray-300 placeholder-gray-200 rounded-lg p-2 mt-2 w-full"
          :value="nombre"
          @input="emit('update:nombre', $event.target.value)"
        />
      </div>
      <div class="mb-5">
        <label for="propietario" class="block text-gray-700 text-sm uppercase font-bold mb-2">Nombre Propietario</label>
        <input
          id="propietario"
          type="text"
          placeholder="Nombre del propietario"
          class="border-2 border-gray-300 placeholder-gray-200 rounded-lg p-2 mt-2 w-full"
          :value="propietario"
          @input="emit('update:propietario', $event.target.value)"
        />
      </div>
      <div class="mb-5">
        <label for="email" class="block text-gray-700 text-sm uppercase font-bold mb-2">Email Propietario</label>
        <input
          id="email"
          type="email"
          placeholder="Email del propietario"
          class="border-2 border-gray-300 placeholder-gray-200 rounded-lg p-2 mt-2 w-full"
          :value="email"
          @input="emit('update:email', $event.target.value)"
        />
      </div>
      <div class="mb-5">
        <label for="alta" class="block text-gray-700 text-sm uppercase font-bold mb-2">Fecha Alta</label>
        <input
          id="alta"
          type="date"
          class="border-2 border-gray-300 placeholder-gray-200 rounded-lg p-2 mt-2 w-full"
          :value="alta"
          @input="emit('update:alta', $event.target.value)"
        />
      </div>
      <div class="mb-5">
        <label for="sintomas" class="block text-gray-700 text-sm uppercase font-bold mb-2">Síntomas</label>
        <textarea
          id="sintomas"
          placeholder="Describe los síntomas"
          class="border-2 border-gray-300 placeholder-gray-200 rounded-lg p-2 mt-2 w-full"
          :value="sintomas"
          @input="emit('update:sintomas', $event.target.value)"
        ></textarea>
      </div>
      <input
        type="submit"
        :value="editando ? 'Actualizar Paciente' : 'Agregar Paciente'"
        class="bg-indigo-600 w-full p-3 text-white uppercase font-bold hover:bg-indigo-700 cursor-pointer transition-colors rounded-lg"
      />
    </form>
  </div>
</template>
