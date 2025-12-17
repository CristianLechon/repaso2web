<template>
  <div>
    <p id="id_mensaje1" class="salto">{{ mensaje1 }}</p>
    <p id="id_mensaje2" class="salto">{{ mensaje2 }}</p>
  </div>
</template>

<script>
export default {
  props: {
    mensaje1: {
      type: String,
      required: true,
    },
    mensaje2: {
      type: String,
      required: true,
    },
  },
};
</script>

<style>
#id_mensaje1 {
  font-size: 30px;
  color: blue;
}
#id_mensaje2 {
  font-size: 30px;
  color: red;
}
.salto{
    display: flex;
    white-space: pre-line;
    justify-content: center;
}
</style>