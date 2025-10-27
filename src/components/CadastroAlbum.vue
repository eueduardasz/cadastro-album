<script setup>
import { reactive, ref } from 'vue';

const novoAlbum = reactive({
    titulo: '',
    anoLancamento: '',
})

const registroConcluido = ref(false)

defineProps({
    nomeArtista:{
        type: String,
        default: 'Artista Favorito'
    }
})

function registrarAlbum() {
  console.log("Álbum Registrado:", novoAlbum.titulo, novoAlbum.anoLancamento);
  registroConcluido.value = true;
}

</script>

<template>

    <div class="cadastro-album">
        <h2>{{ nomeArtista }}</h2>

        <div v-if="registroConcluido" class="sucesso">
            <p>O Álbum **{{ novoAlbum.titulo }}** **{{ novoAlbum.anoLancamento }}** foi realizadocom sucesso!</p>
            <button @click="registroConcluido = false">Registro Concluido</button>
        </div>

        <form v-else @submit.prevent="registrarAlbum">
            <div class="campo">
                <label for="titulo">Título do Album:</label>
                <input type="text" id="titulo" v-model="novoAlbum.titulo" required>
            </div>

            <div class="campo">
                <label for="ano">Ano do Lançamento:</label>
                <input type="text" id="ano" v-model="novoAlbum.anoLancamento" required>
            </div>

           <button type="submit" :disabled="!novoAlbum.titulo || !novoAlbum.anoLancamento"> Registrar </button>
        </form>
    </div>
</template>

<style scoped>
.container {
  max-width: 400px;
  margin: 20px auto;
  padding: 18px;
  background-color: #f4f4f4;
  border-radius: 8px;
  border: 1px solid #ccc;
}

h2 {
  text-align: center;
  color: #333;
}

.formulario .campo {
  margin-bottom: 12px;
}

label {
  display: block;
  font-weight: bold;
  margin-bottom: 4px;
}

input {
  width: 100%;
  padding: 6px;
  border-radius: 6px;
  border: 1px solid #888;
}

button {
  width: 100%;
  padding: 10px;
  margin-top: 12px;
  background-color: #ff00b3;
  color: white;
  font-weight: bold;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  background-color: #e060a0;
}
</style>
