<template>
  <div class="texto">
    <img :src="imagen" alt="" />
    <p id="id_texto">{{ texto }}</p>
  </div>
</template>

<script>
export default {
  props: {
    imagen: {
      type: String,
      required: true,
    },
    texto: {
      type: String,
      required: true,
    },
  },
};
</script>

<style>
img {
  width: 250px;
  height: 250px;
  margin: 20px;
}
#id_texto {
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 20px;
  font-weight: bold;
  font-family: 'Times New Roman', Times, serif;
}
.texto {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
</style>