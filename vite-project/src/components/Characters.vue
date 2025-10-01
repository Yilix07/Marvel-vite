<template>
  <div class="container">
    <h1>Marvel</h1>

    <div class="characters">
      <div
        v-for="character in characters"
        :key="character.id"
        class="card"
        @click="selectCharacter(character)"
      >
        <img :src="character.image" :alt="character.name" />
        <h2>{{ character.name }}</h2>
      </div>
    </div>

    <!-- Modal estilo JSON -->
    <div v-if="selected" class="modal" @click="selected = null">
      <div class="modal-content" @click.stop>
        <h2>JSON del personaje</h2>
        <pre>{{ formattedJson }}</pre>
        <button @click="selected = null">Cerrar</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      characters: [],
      selected: null,
    };
  },
  mounted() {
    fetch('/characters.json')
      .then((res) => res.json())
      .then((data) => {
        this.characters = data;
      })
      .catch((err) => console.error(err));
  },
  computed: {
    formattedJson() {
      return this.selected
        ? JSON.stringify(this.selected, null, 2) // <- Formatea como JSON bonito
        : "";
    },
  },
  methods: {
    selectCharacter(character) {
      this.selected = character;
    },
  },
};
</script>

<style>
.container {
  text-align: center;
  padding: 20px;
}

.characters {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  width: 200px;
  background: #1e1e2f;
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
  transition: transform 0.2s;
}
.card:hover {
  transform: scale(1.05);
}
.card img {
  width: 100%;
  border-radius: 10px;
}

/* Modal */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.8);
  display: flex;
  justify-content: center;
  align-items: center;
}
.modal-content {
  background: #111;
  color: #0f0; /* estilo tipo consola */
  padding: 20px;
  border-radius: 10px;
  max-width: 600px;
  text-align: left;
  font-family: monospace;
  overflow-x: auto;
  white-space: pre-wrap;
}
.modal-content button {
  margin-top: 10px;
  padding: 8px 15px;
  border: none;
  border-radius: 6px;
  background: red;
  color: white;
  cursor: pointer;
}
</style>
