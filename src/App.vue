<template>
  <div id="app">
    <div class="container">
      <div class="columns is-multiline is-mobile">
        <div
          class="column is-4-desktop is-6-tablet is-12-mobile"
          v-for="(poke, index) in pokemon"
          :key="poke.name"
        >
          <Pokemon :name="poke.name" :url="poke.url" :id="index + 1" />
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";
import Pokemon from "./components/Pokemon.vue";
export default {
  name: "App",
  data() {
    return {
      pokemon: [],
    };
  },
  created() {
    axios
      .get("https://pokeapi.co/api/v2/pokemon?limit=151&offset=0")
      .then((res) => {
        this.pokemon = res.data.results;
        console.log(this.pokemon);
      })
      .catch((err) => {
        console.log(err);
      });
  },
  components: {
    Pokemon,
  },
};
</script>

<style scoped>
.pokemon-grid {
  display: grid;
  grid-template-columns: repeat(3, 220px);
  gap: 20px;
  justify-content: center;
  padding: 20px;
  align-items: center;
}
</style>
