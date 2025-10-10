<script setup lang="ts">
import { ref } from "vue";

const counter = ref(0);

const increment = () => {
  counter.value++;
};
</script>

<template>
  <div class="home-page">
    <div class="hero">
      <h1 class="title">🏠 Home Page</h1>
      <p class="subtitle">Welcome to the Github Actions Test App!</p>
    </div>

    <div class="card">
      <h2>Interactive Counter</h2>
      <div class="counter-display">
        <span class="counter-value">{{ counter }}</span>
      </div>
      <button @click="increment" class="btn-primary">Click me! 🎯</button>
      <p class="hint">This is a dummy page to test SPA navigation</p>
    </div>

    <div class="features">
      <div class="feature-card">
        <div class="icon">⚡</div>
        <h3>Fast</h3>
        <p>Built with Vite and Vue 3</p>
      </div>
      <div class="feature-card">
        <div class="icon">🔒</div>
        <h3>Type Safe</h3>
        <p>Powered by TypeScript</p>
      </div>
      <div class="feature-card">
        <div class="icon">🧭</div>
        <h3>SPA Navigation</h3>
        <p>Vue Router included</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.home-page {
  animation: fadeIn 0.5s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero {
  text-align: center;
  margin-bottom: 3rem;
}

.title {
  font-size: 3rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 1rem;
}

.subtitle {
  font-size: 1.25rem;
  color: #666;
}

.card {
  background: white;
  border-radius: 1rem;
  padding: 2rem;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  text-align: center;
  margin-bottom: 3rem;
}

.counter-display {
  margin: 2rem 0;
}

.counter-value {
  font-size: 4rem;
  font-weight: bold;
  color: #667eea;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 1rem 2rem;
  font-size: 1.1rem;
  border-radius: 0.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 600;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
}

.hint {
  margin-top: 1rem;
  color: #999;
  font-style: italic;
}

.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.feature-card {
  background: white;
  border-radius: 1rem;
  padding: 2rem;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
}

.icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-card h3 {
  color: #333;
  margin-bottom: 0.5rem;
}

.feature-card p {
  color: #666;
}
</style>
