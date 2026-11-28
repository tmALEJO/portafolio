# Arquitectura

## Vista general

El proyecto es un front-end Astro prerenderizado a un sitio estático. La separación principal es por rutas (`src/pages`), estructura compartida (`src/layouts`), piezas reutilizables (`src/components`), datos locales (`src/cv.json`) y recursos (`public`, `src/icons`, `src/styles`).

```mermaid
flowchart TD
    Browser[ navegador ]
    Build[Astro + Vite]
    Config[astro.config.mjs<br/>output static + plugin Tailwind]
    Pages[src/pages]
    Layout[src/layouts/Layout.astro]
    Components[src/components]
    Data[src/cv.json]
    Static[public/]
    Styles[src/global.css<br/>src/styles/galaxy.css]
    Output[dist/ HTML + recursos estáticos]
    Client[Scripts del navegador]

    Config --> Build
    Pages --> Build
    Build --> Layout
    Pages --> Layout
    Pages --> Components
    Data --> Components
    Data --> Pages
    Styles --> Build
    Static --> Output
    Build --> Output
    Output --> Browser
    Browser --> Client
```

## Construcción y renderizado

1. Los scripts npm invocan Astro (`dev`, `build`, `preview`).
2. Vite usa el plugin `@tailwindcss/vite`, registrado en `astro.config.mjs`.
3. Astro trata cada `.astro` de `src/pages/` como una ruta y lo compone con componentes/layouts.
4. `Layout.astro` importa `src/global.css`, define el HTML común y coloca la página en su slot.
5. `astro.config.mjs` configura `output: "static"`: el build genera archivos estáticos en `dist/`.
6. Los archivos de `public/` se copian para ser servidos desde las rutas públicas; Astro transforma/agrupa imports de SVG desde `src/icons/`.

No hay servidor de aplicación descrito en la configuración ni capa de API propia. `npm run preview` es una herramienta para previsualizar la salida estática, no un backend de negocio.

## Árbol de composición por ruta

```text
Layout.astro
├── / (src/pages/index.astro)
│   ├── Header.astro
│   ├── Content.astro ── cv.json
│   ├── Footer.astro ─── cv.json
│   └── WaterDrops.astro ── galaxy.css
├── /about (src/pages/about.astro)
│   ├── Header.astro
│   ├── WaterDrops.astro
│   ├── contenido de perfil ── cv.json + markup estático
│   └── Footer.astro ─── cv.json
├── /projects (src/pages/projects.astro)
│   ├── Header.astro
│   ├── WaterDrops.astro
│   ├── tarjetas y filtros ── markup estático
│   └── Footer.astro ─── cv.json
└── /contact (src/pages/contact.astro)
    ├── Header.astro
    ├── WaterDrops.astro
    ├── contacto/FAQ/formulario ── datos básicos de cv.json
    └── Footer.astro ─── cv.json
```

## Comunicación entre partes

### Datos

`src/cv.json` actúa como almacenamiento de contenido en tiempo de build. Astro importa el JSON directamente en `about.astro`, `projects.astro`, `Content.astro` y `Footer.astro`. No hay capa de repositorio, cliente HTTP ni base de datos.

- `about.astro` toma `basics`, `work`, `education`, `skills` y `languages`; habilidades se agrupan y se renderizan desde esos datos.
- `Footer.astro` usa datos de `basics` para enlaces de contacto/redes.
- `Content.astro` usa `basics`, pero el resto de la página de inicio incluye contenido fijo.
- `projects.astro` extrae `projects` del JSON, pero el catálogo visible está escrito directamente en HTML Astro. El JSON y las tarjetas pueden divergir.
- `contact.astro` lee `basics`; la interacción de correo usa un destinatario fijado en el código de esa página.

No hay modelos/relaciones relacionales en esta aplicación. Las colecciones `work`, `education`, `skills`, `languages` y `projects` son arreglos de objetos en un archivo JSON, sin IDs ni relaciones persistentes.

### Navegación

`Header.astro` define los enlaces comunes a `/`, `/about`, `/projects` y `/contact`; el pie vuelve a declarar enlaces equivalentes. Las páginas son navegables por links HTML. El encabezado usa `Astro.url.pathname` para resaltar la ruta actual y un script del navegador para abrir/cerrar el menú móvil.

### Estilos y recursos

- `Layout.astro` importa `src/global.css`; este archivo hace `@import "tailwindcss"`.
- `astro.config.mjs` registra `@tailwindcss/vite`.
- `WaterDrops.astro` importa `src/styles/galaxy.css` para la capa de fondo.
- Imágenes/CV/favicons de `public/` se referencian mediante URL pública, como `/img/Fotoibiografia.jpeg` y `/CV_Fran.pdf`.
- Los SVG de `src/icons/` se importan en componentes y procesan desde el pipeline de Astro/Vite.

## Interacciones del navegador

Los scripts añadidos a componentes y páginas manejan interacciones puntuales sin framework de cliente:

- **Menú responsive**: eventos de click alternan clases CSS en `Header.astro`.
- **Filtros de proyectos**: `projects.astro` compara `data-filter` con `data-category` y oculta/muestra tarjetas.
- **FAQ**: `contact.astro` alterna la visibilidad de cada respuesta.
- **Formulario**: `contact.astro` evita el envío HTML, comprueba campos vacíos y abre una composición de correo en Gmail. No existe endpoint de envío ni almacenamiento del mensaje.
- **Fondo**: `WaterDrops.astro` dibuja fondo, estrellas, polvo y planetas en un canvas 2D; responde a `resize` y `mousemove`, y anima con `requestAnimationFrame`.

## Límites y puntos de acoplamiento

- El formato de `src/cv.json` está acoplado a los accesos directos desde Astro. Cambiar claves exige actualizar los módulos que las consumen.
- Contenido de presentación replicado/estático está acoplado a markup Astro y puede no actualizarse al cambiar el JSON.
- No hay tests, scripts de lint, servicio de correo propio, API o persistencia declarados en el manifiesto.
- `three` y `canvas` aparecen como dependencias npm, pero no hay imports de ambos en el código fuente revisado. La animación de fondo no usa el paquete Three.js ni el paquete nativo `canvas`.
