# Portafolio de Alejo Tello

Sitio web estático de portafolio personal. Presenta el perfil, la experiencia, la formación, las habilidades y una selección de proyectos, además de ofrecer vías de contacto y descarga del CV.

## Tecnologías

- [Astro](https://astro.build/) 5.13.9: páginas Astro y generación de sitio estático.
- [Tailwind CSS](https://tailwindcss.com/) 4.1.13, integrado en Vite mediante `@tailwindcss/vite` 4.1.13.
- TypeScript en scripts/componentes Astro, con la configuración estricta de Astro.
- Node.js y npm para instalar dependencias y ejecutar las tareas.

El proyecto no declara un rango de versiones de Node.js. El entorno en el que se inspeccionó tenía Node.js 22.19.0 y npm 10.9.3.

## Requisitos

- Node.js y npm.
- Acceso a la red para instalar las dependencias, si no están instaladas localmente.

## Instalación y desarrollo

Desde la raíz del repositorio:

```sh
npm install
npm run dev
```

Astro muestra en la terminal la dirección local del servidor de desarrollo.

## Compilar y previsualizar

```sh
npm run build
npm run preview
```

La compilación genera el sitio estático en `dist/`. `npm run preview` sirve localmente la compilación para revisarla. Los comandos definidos están en `package.json`.

## Rutas

- `/`: portada.
- `/about`: perfil, experiencia, educación y habilidades.
- `/projects`: catálogo de proyectos con filtros en el navegador.
- `/contact`: información de contacto, formulario que prepara un mensaje en Gmail y preguntas frecuentes.

## Estructura principal

```text
src/
  components/    Componentes compartidos y bloques de contenido
  layouts/       Estructura HTML compartida
  pages/         Rutas Astro
  styles/        Estilos del fondo animado
  icons/         SVG importados por componentes
  cv.json        Datos estáticos del perfil
  global.css     Importación global de Tailwind CSS
public/          Archivos servidos tal cual: CV, favicon e imágenes
```

Para una explicación de módulos, flujo, arquitectura, límites y puntos de extensión, consulta [PROJECT_CONTEXT.md](./PROJECT_CONTEXT.md) y [ARCHITECTURE.md](./ARCHITECTURE.md).

## Alcance actual

El repositorio contiene el front-end del portafolio. No se encontró un backend, una API propia ni una base de datos de la aplicación. La página de contacto no envía datos a un servidor: abre una ventana de composición de Gmail desde el navegador.
