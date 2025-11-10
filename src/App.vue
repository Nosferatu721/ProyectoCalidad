<script setup>
import { onMounted, ref, watch } from 'vue'
import { uid } from 'uid'
import Header from './components/Header.vue'
import Formulario from './components/Formulario.vue'
import Paciente from './components/Paciente.vue'

const pacientes = ref([])

const paciente = ref({
  id: null,
  nombre: '',
  propietario: '',
  email: '',
  alta: '',
  sintomas: '',
})

watch(
  pacientes,
  () => {
    // Guardar los pacientes en localStorage cada vez que cambie
    localStorage.setItem('pacientes', JSON.stringify(pacientes.value))
  },
  { deep: true }
)

onMounted(() => {
  // Cargar los pacientes desde localStorage al iniciar la aplicación
  const pacientesGuardados = localStorage.getItem('pacientes')
  if (pacientesGuardados) {
    pacientes.value = JSON.parse(pacientesGuardados)
  }
})

const guardarPaciente = () => {
  // Validar si el id ya existe
  const index = pacientes.value.findIndex((p) => p.id === paciente.value.id)
  if (index !== -1) {
    pacientes.value[index] = { ...paciente.value }
  } else {
    pacientes.value.push({ ...paciente.value, id: uid() })
  }
  // Limpiar el formulario después de guardar
  paciente.value = {
    id: null,
    nombre: '',
    propietario: '',
    email: '',
    alta: '',
    sintomas: '',
  }
}

const actualizarPaciente = (id) => {
  const pacienteEditar = pacientes.value.find((p) => p.id === id)
  if (pacienteEditar) {
    paciente.value = { ...pacienteEditar }
  }
}

const eliminarPaciente = (id) => {
  pacientes.value = pacientes.value.filter((p) => p.id !== id)
}
</script>

<template>
  <div class="container mx-auto mt-20">
    <Header />
    <div class="mt-12 md:flex">
      <Formulario
        v-model:nombre="paciente.nombre"
        v-model:propietario="paciente.propietario"
        v-model:email="paciente.email"
        v-model:alta="paciente.alta"
        v-model:sintomas="paciente.sintomas"
        @guardar-paciente="guardarPaciente"
        :id="paciente.id"
      />

      <div class="md:w-1/2 md:h-screen overflow-y-scroll">
        <h2 class="font-black text-3xl text-center">Administra tus Pacientes</h2>

        <div v-if="pacientes.length !== 0">
          <Paciente
            v-for="(paciente, index) in pacientes"
            :key="index"
            :paciente="paciente"
            @actualizar-paciente="actualizarPaciente"
            @eliminar-paciente="eliminarPaciente"
          />
        </div>
        <div v-else>
          <p class="text-lg text-center mt-20">No hay pacientes registrados</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
