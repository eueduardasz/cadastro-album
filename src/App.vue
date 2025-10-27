<script setup>
import HelloWorld from './components/HelloWorld.vue';
import CadastroSimples from './components/CadastroSimples.vue';
import CadastroAlbum from './components/CadastroAlbum.vue';
</script>

<template>
  <header>
    <div class="wrapper">
      <HelloWorld mensagem="Maria Eduarda Lindaaaaaaaaaa!"/>
    </div>
  </header>

<main>
  <CadastroSimples titulo="Módulo 2: Gerenciamento de Estado"/>
</main>

<main>
  <CadastroAlbum nomeArtista="Cadastro de Album"/>
</main>
</template>

<style scoped></style>
