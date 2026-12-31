<template>
  <div class="game-create">
    <h1>➕ Create New Game</h1>

    <div v-if="error" class="alert error">
      <p>{{ error }}</p>
    </div>

    <form @submit.prevent="createGame">
      <p>
        <label for="entryId">Platform:</label><br />
        <select id="entryId" v-model="game.entryId" required>
          <option disabled value="">Please select a platform</option>
          <option v-for="option in platformOptions" :key="option" :value="option">
            {{ option }}
          </option>
        </select>
      </p>
      <p>
        <label for="title">Title:</label><br />
        <input type="text" id="title" v-model="game.title" required />
      </p>
      <p>
        <label for="genre">Genre:</label><br />
        <select id="genre" v-model="game.genre" required>
          <option disabled value="">Please select a genre</option>
          <option v-for="option in genreOptions" :key="option" :value="option">
            {{ option }}
          </option>
        </select>
      </p>
      <p><button type="submit">Save New Game</button></p>
    </form>

    <p>
      <router-link to="/games/list">🔙 Back to Game List</router-link>
    </p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();
const API_BASE_URL = 'http://localhost:3000';

const game = ref({
  entryId: '',
  title: '',
  genre: '',
});
const error = ref('');

// Dynamically populated from backend endpoints
const platformOptions = ref([]);
const genreOptions = ref([]);

const fetchDropdownOptions = async () => {
  try {
    const [platformsRes, genresRes] = await Promise.all([
      fetch(`${API_BASE_URL}/games/platforms`),
      fetch(`${API_BASE_URL}/games/genres`),
    ]);
    if (!platformsRes.ok || !genresRes.ok) {
      throw new Error('Failed to load dropdown options.');
    }
    platformOptions.value = await platformsRes.json();
    genreOptions.value = await genresRes.json();
  } catch (e) {
    error.value = 'Error loading form options: ' + e.message;
  }
};

const createGame = async () => {
  try {
    const response = await fetch(`${API_BASE_URL}/games`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(game.value),
    });
    if (!response.ok) {
      const errorBody = await response.text();
      throw new Error(errorBody || 'Failed to create game.');
    }
    router.push({
      path: '/games/list',
      query: {
        message: `Game '${game.value.title}' created!`,
      },
    });
  } catch (e) {
    error.value = 'Error creating Game: ' + e.message;
  }
};

onMounted(() => {
  fetchDropdownOptions();
});
</script>