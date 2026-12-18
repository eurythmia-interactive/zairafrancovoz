# Zaira Franco - Sitio Web Oficial

Sitio web oficial de la artista Zaira Franco, construido con Astro y desplegado en Cloudflare Pages.

## 🎨 Características

- **Diseño Responsive**: Adaptado para móvil, tablet y desktop
- **Parallax Scrolling**: Efecto parallax en múltiples secciones
- **Animaciones**: Fade-in animations con Intersection Observer
- **Carruseles**: Discografía y conciertos con scroll horizontal
- **Formulario de Contacto**: Con validación y diseño moderno
- **Integración Social**: YouTube, Spotify, Facebook, Instagram
- **Plataformas de Música**: Amazon Music, Apple Music, Deezer

## 🛠️ Stack Tecnológico

- **Framework**: [Astro](https://astro.build/) v7.5.1
- **Estilos**: [Tailwind CSS](https://tailwindcss.com/) v4.3.5
- **Despliegue**: [Cloudflare Pages](https://pages.cloudflare.com/)
- **Node**: >= 22.23.4

## 📦 Estructura del Proyecto

```
zaira-astro/
├── src/
│   ├── components/
│   │   ├── Navigation.astro          # Navegación principal
│   │   ├── HeroSection.astro         # Sección hero con redes sociales
│   │   ├── AboutSection.astro        # Biografía de la artista
│   │   ├── DiscographySection.astro  # Carrusel de álbumes
│   │   ├── ConcertsSection.astro     # Carrusel de conciertos
│   │   ├── CollageSection.astro      # Sección de collage visual
│   │   ├── ContactSection.astro      # Formulario de contacto y plataformas
│   │   ├── ParallaxSection.astro     # Componente reutilizable de parallax
│   │   └── Footer.astro              # Pie de página
│   ├── layouts/
│   │   └── Layout.astro              # Layout principal
│   ├── pages/
│   │   └── index.astro               # Página de inicio
│   └── styles/
│       └── global.css                # Estilos globales
├── public/
│   └── images/                       # Imágenes locales
├── astro.config.mjs
├── package.json
└── README.md
```

## 🚀 Comandos

| Comando | Acción |
| :--- | :--- |
| `npm install` | Instala las dependencias |
| `npm run dev` | Inicia el servidor de desarrollo en `localhost:4321` |
| `npm run build` | Construye el sitio para producción |
| `npm run preview` | Previsualiza la build localmente |
| `npm run astro` | Ejecuta comandos de Astro CLI |

## 💻 Desarrollo

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Abrir en el navegador
# http://localhost:4321
```

## 📦 Despliegue

### Opción 1: Despliegue Automático desde Git (Recomendado)

1. Sube el repositorio a GitHub, GitLab o Bitbucket
2. Ve a [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages**
3. Crea un nuevo proyecto:
   - **Build command**: `npm run build`
   - **Output directory**: `.cloudflare/output/v1/workers/default/assets`
4. Cloudflare desplegará automáticamente en cada push

### Opción 2: Despliegue Manual con Wrangler

```bash
# Instalar Wrangler CLI
npm install -g wrangler

# Login en Cloudflare
wrangler login

# Construir el proyecto
npm run build

# Desplegar a Cloudflare Pages
wrangler pages deploy .cloudflare/output/v1/workers/default/assets --project-name=zaira-franco
```

## 🎨 Personalización

### Secciones del Sitio

- **Hero**: `src/components/HeroSection.astro`
- **Acerca de**: `src/components/AboutSection.astro`
- **Discografía**: `src/components/DiscographySection.astro`
- **Conciertos**: `src/components/ConcertsSection.astro`
- **Collage**: `src/components/CollageSection.astro`
- **Contacto**: `src/components/ContactSection.astro`

### Imágenes de Fondo Parallax

Edita los componentes en `src/components/` para cambiar las imágenes de fondo:
- `HeroSection.astro` - Imagen del hero
- `AboutSection.astro` - Imagen de "Acerca de"
- `DiscographySection.astro` - Imagen de discografía
- `ConcertsSection.astro` - Imagen de conciertos
- `CollageSection.astro` - Imagen del collage

### Velocidad del Parallax

Cada `ParallaxSection` acepta un prop `speed`:
- `0.3` - Movimiento lento (hero)
- `0.4` - Movimiento medio (acerca de)
- `0.5` - Movimiento estándar (discografía, conciertos)
- `0.6` - Movimiento rápido (collage)

### Actualizar Contenido

- **Álbumes**: Edita el array `albums` en `DiscographySection.astro`
- **Conciertos**: Edita el array `concerts` en `ConcertsSection.astro`
- **Redes sociales**: Edita el array `socialLinks` en `HeroSection.astro` y `ContactSection.astro`
- **Biografía**: Edita `AboutSection.astro`

## 📝 Notas

- Las imágenes locales están en `public/images/`
- El sitio usa fuentes de Google Fonts: Cormorant Garamond e Inter
- El efecto parallax usa `requestAnimationFrame` para rendimiento óptimo
- Todas las imágenes de fondo son locales (no dependen de URLs externas)

## 🔗 Enlaces

- [Documentación de Astro](https://docs.astro.build)
- [Tailwind CSS](https://tailwindcss.com/)
- [Cloudflare Pages](https://pages.cloudflare.com/)
- [@astrojs/cloudflare](https://www.npmjs.com/package/@astrojs/cloudflare)

## 📄 Licencia

Este proyecto fue creado para Zaira Franco. Todos los derechos reservados.

---

**Desarrollado con ❤️ usando Astro**
