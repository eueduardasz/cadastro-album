<script setup>
import { ref } from 'vue'

defineProps ({
    mensagem:{
        type: String,
        required: true
    }
})

const saudacao = ref('Hello World!')
const contador = ref(0)

function mudarSaudacao(){
    saudacao.value = 'Olá, Vue.js é Incrível!'
}
function incrementarContador(){
    contador.value++
}
</script>

<template>
    <div class="greetings">
        <h1 class="green">{{ saudacao }}</h1>
        <h3>{{ mensagem }}</h3>

        <h1>{{ contador }}</h1>

        <button @click="mudarSaudacao">Mudar Saudação</button>
        <button @click="incrementarContador">Contar</button>
    </div>
</template>

<style>

</style>