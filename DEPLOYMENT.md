# Zaira Franco - Astro Website

Sitio web oficial de Zaira Franco, construido con Astro y desplegado en Cloudflare Pages.

## 🚀 Estructura del Proyecto

```
kika-astro/
├── src/
│   ├── components/       # Componentes reutilizables
│   │   ├── Navigation.astro
│   │   ├── HeroSection.astro
│   │   ├── AboutSection.astro
│   │   ├── DiscographySection.astro
│   │   ├── ConcertsSection.astro
│   │   ├── CollageSection.astro
│   │   ├── ContactSection.astro
│   │   ├── ParallaxSection.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── public/
│   └── images/          # Imágenes locales
├── astro.config.mjs
├── cloudflare.config.ts
└── package.json
```

## ✨ Características

- **Parallax Scrolling**: Efecto parallax en múltiples secciones inspirado en el sitio original de WordPress/Divi
- **Animaciones de entrada**: Fade-in animations con Intersection Observer
- **Diseño responsive**: Adaptado para móvil, tablet y desktop
- **Carousels**: Discografía y conciertos con scroll horizontal
- **Formulario de contacto**: Con validación y diseño moderno
- **Integración con redes sociales**: YouTube, Spotify, Facebook, Instagram
- **Plataformas de música**: Amazon Music, Apple Music, Deezer

## 🛠️ Comandos

| Comando | Acción |
| :--- | :--- |
| `npm run dev` | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build` | Construye el sitio para producción |
| `npm run preview` | Previsualiza la build localmente |

## 📦 Despliegue en Cloudflare Pages

### Opción 1: Despliegue automático desde Git

1. Sube este repositorio a GitHub, GitLab o Bitbucket
2. Ve a [Cloudflare Dashboard](https://dash.cloudflare.com/) → Pages
3. Crea un nuevo proyecto:
   - **Build command**: `npm run build`
   - **Output directory**: `.cloudflare/output/v1/workers/default/assets`
   - **Environment variables**: (ninguna requerida)
4. Cloudflare desplegará automáticamente en cada push

### Opción 2: Despliegue manual con Wrangler

```bash
# Instalar Wrangler CLI
npm install -g wrangler

# Login en Cloudflare
wrangler login

# Desplegar
wrangler pages deploy .cloudflare/output/v1/workers/default/assets --project-name=kika-edgar
```

### Opción 3: Despliegue directo (alternativa estática)

Si prefieres un despliegue más simple, puedes modificar `astro.config.mjs`:

```javascript
export default defineConfig({
  output: 'static',
  outDir: './dist',
  // ... resto de la configuración
});
```

Luego configura Cloudflare Pages con:
- **Build command**: `npm run build`
- **Output directory**: `dist`

## 🎨 Personalización

### Cambiar imágenes de fondo parallax

Edita los componentes en `src/components/`:
- `HeroSection.astro` - Imagen de fondo del hero
- `AboutSection.astro` - Imagen de fondo de "Acerca de"
- `DiscographySection.astro` - Imagen de fondo de discografía
- `ConcertsSection.astro` - Imagen de fondo de conciertos
- `CollageSection.astro` - Imagen de fondo del collage

### Ajustar velocidad del parallax

Cada `ParallaxSection` acepta un prop `speed`:
- `0.3` - Movimiento lento (hero)
- `0.4` - Movimiento medio (acerca de)
- `0.5` - Movimiento estándar (discografía, conciertos)
- `0.6` - Movimiento rápido (collage)

### Actualizar contenido

- **Álbumes**: Edita el array `albums` en `DiscographySection.astro`
- **Conciertos**: Edita el array `concerts` en `ConcertsSection.astro`
- **Redes sociales**: Edita el array `socialLinks` en los componentes
- **Texto "Acerca de"**: Edita `AboutSection.astro`

## 🔧 Tecnologías

- [Astro](https://astro.build/) - Framework web
- [Tailwind CSS](https://tailwindcss.com/) - Estilos
- [Cloudflare Pages](https://pages.cloudflare.com/) - Hosting
- [@astrojs/cloudflare](https://www.npmjs.com/package/@astrojs/cloudflare) - Adapter

## 📝 Notas

- Las imágenes de fondo parallax se cargan desde `kikaedgar.com` (URLs originales)
- Las imágenes locales están en `public/images/`
- El sitio usa fuentes de Google Fonts: Cormorant Garamond e Inter
- El efecto parallax usa `requestAnimationFrame` para rendimiento óptimo

## 📄 Licencia

Este proyecto fue creado para Zaira Franco. Todos los derechos reservados.
