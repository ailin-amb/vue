<script setup>

import {ref, onMounted, computed} from 'vue'

//const personas =ref ([
//    { nombre: 'Juan', edad: 30},
//    { nombre:'Maria', edad: 25},
 //   {nombre: 'Pedro', edad: 35}
//])

const personas = ref([])
const searchQuery = ref("")

onMounted(()=> {
    console.log("paso por onMounted")
    getPersonas()
}) //cuando el componente este montado, voya a buscar esos datos

const total = computed(()=> personas.value.length)

const filteredPersonas = computed(() => {
    return personas.value.filter(persona => {
        return persona.firstName.toLowerCase().includes(searchQuery.value.toLowerCase())
    })
})

const eliminarPersona = () => personas.value.pop()

console.log("paso por aca")

async function getPersonas(){
    const URL = 'http://dummyjson.com/users'
    const response = await fetch(URL)
    const data = await response.json()
    personas.value = data.users
}
</script>

<template>
    <input type="text" v-model="searchQuery">
  <h1>{{ total }}</h1>
  <button @click="eliminarPersona">Eliminar</button>
  <h1>Listado de personas</h1>
    <div v-for="persona in filteredPersonas">
        <span>{{  persona.firstName }}</span>
    <span style="color:brown"> tiene {{  persona.age }} anios.</span>
    <span v-if="persona.age >= 30">Es mayor de edad.</span>
    </div>
</template>