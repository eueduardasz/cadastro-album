<script setup>
import { reactive, ref } from 'vue';

defineProps({
    título:{
        type: String,
        default: 'Formulário de cadastro'
    }
})

const usuario = reactive({
    nome: '',
    email: '',
})

const cadastroConcluido = ref(false)

function cadastrar(){
    console.log(`Dados cadastrados: ${usuario}`)

    cadastroConcluido.value = true
}

</script>

<template>
    <div class="cadastro-simples">
        <h2>{{ título }}</h2>

        <div v-if="cadastroConcluido" class="sucesso">
            <p>Cadastro de **{{ usuario.nome }}** realizado com sucesso!</p>
            <p>Email: **{{ usuario.email }}**</p>
            <button @click="cadastroConcluido = false">Novo Cadastro</button>
        </div>

        <form v-else @submit.prevent="cadastrar">
            <div class="form-group">
                <label for="nome">Nome:</label>
                <input type="text" id="nome" v-model="usuario.nome" required>
            </div>

            <div class="forn-group">
                <label for="email">Email:</label>
                <input type="email" id="email" v-model="usuario.email" required>
            </div>

            <button type="submit" :disabled="!usuario.nome || !usuario.email"> Cadastrar </button>
        </form>
    </div>
</template>

<style scoped></style>