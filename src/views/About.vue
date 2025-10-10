<script setup lang="ts">
import { ref } from "vue";

interface Technology {
  name: string;
  icon: string;
  description: string;
}

const technologies = ref<Technology[]>([
  {
    name: "Vue 3",
    icon: "💚",
    description: "The Progressive JavaScript Framework",
  },
  {
    name: "TypeScript",
    icon: "🔷",
    description: "JavaScript with syntax for types",
  },
  {
    name: "Vue Router",
    icon: "🧭",
    description: "Official router for Vue.js",
  },
  {
    name: "Vite",
    icon: "⚡",
    description: "Next Generation Frontend Tooling",
  },
]);
</script>

<template>
  <div class="about-page">
    <div class="hero">
      <h1 class="title">📖 About Page</h1>
      <p class="subtitle">Learn more about this project</p>
    </div>

    <div class="content-card">
      <h2>🎯 Project Overview</h2>
      <p class="description">
        This is a <strong>github-actions-test</strong> project built with Vue 3
        and TypeScript. It's a Single Page Application (SPA) that demonstrates
        client-side routing with Vue Router.
      </p>
      <p class="description">
        Navigate between pages and notice how the page doesn't reload - that's
        the magic of SPA! ✨
      </p>
    </div>

    <div class="tech-section">
      <h2 class="section-title">🛠️ Technologies Used</h2>
      <div class="tech-grid">
        <div v-for="tech in technologies" :key="tech.name" class="tech-card">
          <div class="tech-icon">{{ tech.icon }}</div>
          <h3 class="tech-name">{{ tech.name }}</h3>
          <p class="tech-description">{{ tech.description }}</p>
        </div>
      </div>
    </div>

    <div class="info-box">
      <h3>🚀 Getting Started</h3>
      <div class="code-block">
        <code>npm install</code>
      </div>
      <div class="code-block">
        <code>npm run dev</code>
      </div>
      <p class="info-text">
        Then open your browser and navigate to
        <strong>http://localhost:5173</strong>
      </p>
    </div>
  </div>
</template>

<style scoped>
.about-page {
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

.content-card {
  background: white;
  border-radius: 1rem;
  padding: 2rem;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  margin-bottom: 3rem;
}

.content-card h2 {
  color: #333;
  margin-bottom: 1rem;
}

.description {
  color: #555;
  line-height: 1.8;
  margin-bottom: 1rem;
  font-size: 1.1rem;
}

.tech-section {
  margin-bottom: 3rem;
}

.section-title {
  text-align: center;
  color: #333;
  margin-bottom: 2rem;
  font-size: 2rem;
}

.tech-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.tech-card {
  background: white;
  border-radius: 1rem;
  padding: 2rem;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.tech-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
}

.tech-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.tech-name {
  color: #333;
  margin-bottom: 0.5rem;
  font-size: 1.3rem;
}

.tech-description {
  color: #666;
  line-height: 1.6;
}

.info-box {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 1rem;
  padding: 2rem;
  text-align: center;
}

.info-box h3 {
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
}

.code-block {
  background: rgba(0, 0, 0, 0.3);
  border-radius: 0.5rem;
  padding: 1rem;
  margin: 1rem auto;
  max-width: 400px;
}

.code-block code {
  color: #ffd700;
  font-size: 1.1rem;
  font-family: "Courier New", monospace;
}

.info-text {
  margin-top: 1.5rem;
  font-size: 1.1rem;
}
</style>
