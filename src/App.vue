<script setup>
//import HelloWorld from './components/HelloWorld.vue'
import { ref } from 'vue'

//const titulo = ref("Hola")
//const srcImagen = ref("/vite.svg")

//function switchimage (){
// srcImagen.value = srcImagen.value === "/vite.svg" ? "./assets/vue.svg" :  "/vite.svg"
//}

const esDeDia = ref(true)

const hora = ref(1)

function addHora() {
  hora.value++
  if(hora.value >= 8) {
    esDeDia.value = false
  }
}

function restarHora() {
  hora.value--
  if(hora.value >= 8) {
    esDeDia.value = true
  }
}
</script>

<template>
  <div>
    <button @click="addHora">Avanzar una hora</button>
    <button @click="restarHora">Retroceder una hora</button>
    <h3>Hora: {{  hora }}</h3>
    <h2 v-show="esDeDia">Es de día</h2>
    <h2 v-show="!esDeDia"></h2>
  </div>


  //<div>
    //<button @click="switchImage">Cambiar imagen</button>
    //<a href="https://vite.dev" target="_blank">
    //  <img :src="srcImagen" class="logo" alt="Vite logo" />
    //</a>

  //</div>
  //<HelloWorld v-bind:msg="titulo" /> //puedo sacar v-bind y funciona dejando los:
</template>



<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
