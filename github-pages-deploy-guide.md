# 🚀 Guía de Despliegue en GitHub Pages

## 📋 Instrucciones para desplegar tu proyecto Node en GitHub Pages

### 1. Configurar GitHub Pages en el repositorio

1. Ve a tu repositorio en GitHub
2. Navega a **Settings** → **Pages**
3. En **Source**, selecciona **GitHub Actions**

### 2. Crear el Workflow de GitHub Actions

Crea el archivo `.github/workflows/node-deploy-pages.yml` con el mismo contenido que el archivo `node-deploy-pages.yml`

### 3. Configurar el base path en Vite

En `vite.config.ts`, añade la propiedad `base` con el nombre de tu repositorio:

```typescript
export default defineConfig({
  plugins: [vue()],
  base: "/nombre-de-tu-repositorio/", // ⚠️ Importante: usar el nombre exacto del repo
});
```

### 4. Configurar el router de Vue

En `src/router/index.ts`, usa `import.meta.env.BASE_URL` en el history:

```typescript
const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL), // ⚠️ Importante: usar BASE_URL
  routes: [],
});
```

### 5. Hacer push y desplegar 🎉

Al hacer un commit en la branch principal se disparará una Action que deployará en https://{githubUser}.github.io/{repoName}/
