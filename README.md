# Portafolio — Leandro Rubio

Sitio personal para presentar mis proyectos de desarrollo y mi CV.

[Ver portafolio](https://leandrorubio-73456.github.io/portafolio/)

<p align="center">
  <img src="docs/screenshots/inicio.png" alt="Página principal del portafolio en escritorio" width="72%">
  <img src="docs/screenshots/movil.png" alt="Portafolio en una pantalla móvil" width="22%">
</p>

## Qué encontrarás

- Proyectos con una descripción breve, tecnologías y enlaces a sus demos o repositorios.
- Una página con más contexto para cada proyecto.
- Mi CV descargable.

## Tecnologías

HTML semántico · Tailwind CSS 4 · GitHub Pages. El sitio no necesita JavaScript.

## Desarrollo local

Requiere Node.js 20 o superior y npm.

```bash
npm install
npm run build:css
npx serve .
```

Abre la dirección local que indica `serve`. Después de cambiar clases de Tailwind, ejecuta `npm run build:css` para actualizar `src/output.css` antes de publicar.
