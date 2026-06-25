<template>
  <div>
    <p>{{ url }}</p>
  </div>
  <div class="card">
    <div class="card-image">
      <figure class="image is-4by3">
        <img :src="pokemon.frontSprite" alt="Placeholder image" />
      </figure>
    </div>
    <div class="card-content">
      <div class="media">
        <div class="media-content">
          <p class="title is-4">{{ id }} - {{ upper(name) }}</p>
          <p class="subtitle is-6">{{ pokemon.type }}</p>
        </div>
      </div>

      <div class="content">
        <time datetime="2016-1-1">11:09 PM - 1 Jan 2016</time>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";
export default {
  name: "PokemonCard",
  created: function () {
    axios
      .get(this.url)
      .then((res) => {
        this.pokemon.type = res.data.types[0].type.name;
        this.pokemon.frontSprite = res.data.sprites.front_default;
        this.pokemon.backSprite = res.data.sprites.back_default;
        console.log(this.pokemon);
      })
      .catch((err) => {
        console.log(err);
      });
  },
  data() {
    return {
      pokemon: {
        name: this.name,
        url: this.url,
        id: this.id,
        type: this.type,
        frontSprite: this.frontSprite,
        backSprite: this.backSprite,
      },
    };
  },
  props: {
    id: Number,
    name: String,
    url: String,
  },

  methods: {
    upper(value) {
      return value[0].toUpperCase() + value.slice(1);
    },
  },
};
</script>
