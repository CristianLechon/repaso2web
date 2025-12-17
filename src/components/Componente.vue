<template>
  <div class="textos" v-if="!mensaje1 && !mensaje2">
    <h2>Puntaje: {{ puntaje }}</h2>
    <h2 id="id_intentos">Intentos: {{ intentos }}</h2>
  </div>
  <div class="container-int-1" v-if="!mensaje1 && !mensaje2">
    <div v-for="(item, index) in arreglo" :key="index">
      <Componente1 :imagen="item.imagen" :texto="item.texto" />
    </div>
  </div>
  <div>
    <Componente2 :mensaje1="mensaje1" :mensaje2="mensaje2" />
  </div>
  <div v-if="mensaje1 || mensaje2">
    <button @click="nuevoJuego()">NUEVO JUEGO</button>
  </div>
  <div>
    <button @click="consumir()" v-if="!mensaje1 && !mensaje2">JUGAR</button>
  </div>
</template>

<script>
import Componente1 from "./Componente1.vue";
import Componente2 from "./Componente2.vue";
import { consumirAPIFacade } from "../client/YesNoClient.js";
export default {
  components: {
    Componente1,
    Componente2,
  },
  data() {
    return {
      arreglo: [
        {
          imagen:
            "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/3.svg",
          texto: "XXXXXXXXX",
        },
        {
          imagen:
            "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/2.svg",
          texto: "XXXXXXXXX",
        },
        {
          imagen:
            "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/1.svg",
          texto: "XXXXXXXXX",
        },
      ],
      puntaje: 0,
      intentos: 0,
      mensaje1: null,
      mensaje2: null,
      colorTexto: null,
    };
  },
  methods: {
    async consumir() {
      this.intentos++;
      let contador = 0;
      for (let i = 0; i < this.arreglo.length; i++) {
        const res = await consumirAPIFacade();
        this.arreglo[i].imagen = res.image;
        this.arreglo[i].texto = res.answer;
        if (res.answer === "yes") {
          contador++;
        }
      }
      this.obtenerPuntaje(contador);
      this.verificarFinJuego();
    },

    obtenerPuntaje(contador) {
      let tmp = 0;
      if (contador === 3) {
        tmp = 5;
      } else if (contador === 2) {
        tmp = 2;
      } else if (contador === 1) {
        tmp = 1;
      }

      this.puntaje += tmp;
    },

    verificarFinJuego() {
      if (this.puntaje >= 10) {
        this.mensaje1 =
          "Puntaje: " +
          this.puntaje +
          "\nFelicitaciones has ganado un premio de $10.000,00";
        this.colorTexto = "blue";
        console.log("Ganaste");
      } else if (this.intentos >= 5) {
        this.mensaje2 =
          "Has utilizado tus 5 intentos \nEl juego ha termindo, intentalo nuevamente";
        this.colorTexto = "red";
        console.log("Perdiste");
      }
    },

    nuevoJuego(){
        window.location.reload();
    }
  },
};
</script>

<style>
.container-int-1,
.textos {
  display: flex;
  justify-content: center;
}
#id_intentos {
  margin-left: 300px;
}
button{
    padding: 15px 45px;
    border: 3px solid black;
    background: none;
    font-weight: bold;
}
</style>