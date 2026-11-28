# Contexto técnico del proyecto

## Resumen

Este repositorio implementa un portafolio personal de una sola aplicación web, construido con Astro y publicado como sitio estático. El contenido combina páginas Astro, componentes reutilizables, datos locales de perfil en JSON, estilos Tailwind CSS y un fondo animado dibujado en un `<canvas>` mediante la API 2D del navegador.

No se encontró código de servidor, API propia, persistencia, autenticación ni conexión de base de datos. Las referencias a Django, MySQL, ML, IoT y otras tecnologías corresponden a contenido del portafolio sobre habilidades/proyectos, no a dependencias o subsistemas implementados por este repositorio.

## Tecnologías y versiones

Versiones resueltas en `package-lock.json` (y verificadas en la instalación local):

| Tecnología / paquete | Versión | Uso observado |
|---|---:|---|
| Node.js | 22.19.0 en el entorno inspeccionado | Runtime local; el proyecto no fija un rango en `package.json`. |
| npm | 10.9.3 en el entorno inspeccionado | Instalación y scripts. |
| Astro | 5.13.9 | Framework de páginas/componentes y salida estática. |
| Tailwind CSS | 4.1.13 | Clases de estilo; importado desde `src/global.css`. |
| `@tailwindcss/vite` | 4.1.13 | Plugin de Tailwind configurado en Vite. |
| TypeScript | No fijado directamente como dependencia superior | Tipado en scripts y modo estricto mediante `astro/tsconfigs/strict`. |
| `three` | 0.180.0 | Dependencia declarada, sin importaciones detectadas en `src/`. |
| `canvas` | 3.2.0 | Dependencia declarada, sin importaciones detectadas en `src/`; no es el canvas del navegador usado por el fondo. |
| `@types/three` | 0.180.0 | Tipos de desarrollo para Three.js. |

Las versiones anteriores son las resueltas por el lockfile. En `package.json`, los rangos de Astro, Tailwind, Vite plugin, `three`, `canvas` y `@types/three` se expresan con `^`.

## Estructura y responsabilidad de archivos

```text
.
├── .vscode/
│   ├── extensions.json       Recomendación de la extensión Astro para VS Code.
│   └── launch.json           Configuración para lanzar `astro dev` desde VS Code.
├── astro.config.mjs          Salida `static` y plugin Tailwind para Vite.
├── package.json              Scripts y dependencias del proyecto.
├── package-lock.json         Versiones exactas resueltas por npm.
├── tsconfig.json             Extiende la configuración estricta de Astro.
├── .gitignore                Excluye dependencias, salida generada y archivos locales.
├── .env                      Presente localmente e ignorado; contenido no revisado.
├── public/
│   ├── CV_Fran.pdf           PDF enlazado desde distintas páginas.
│   ├── favicon.svg           Favicon servido desde la raíz.
│   └── img/
│       ├── Fotoibiografia.jpeg  Imagen de perfil en Sobre mí.
│       └── baner.svg            Recurso gráfico público.
└── src/
    ├── cv.json               Datos locales: perfil, experiencia, educación,
    │                         habilidades, idiomas y proyectos.
    ├── global.css            Importa Tailwind CSS globalmente.
    ├── assets/
    │   ├── astro.svg        Recurso SVG del starter; sin uso encontrado.
    │   └── background.svg    Recurso SVG; sin uso encontrado.
    ├── components/
    │   ├── Content.astro    Contenido principal de la portada.
    │   ├── Footer.astro     Pie de página; consume datos de cv.json.
    │   ├── Header.astro     Marca, navegación y menú móvil.
    │   ├── OtraSection.astro Componente vacío reservado para futuro.
    │   └── WaterDrops.astro Fondo espacial animado y su inicialización JS.
    ├── icons/
    │   ├── Logo.svg         SVG usado en el pie.
    │   ├── baner.svg        SVG importado como logo del encabezado.
    │   └── space.svg        SVG importado en la portada.
    ├── layouts/
    │   └── Layout.astro     Documento HTML común, metadatos y slot.
    ├── pages/
    │   ├── index.astro      Ruta `/`.
    │   ├── about.astro      Ruta `/about`.
    │   ├── projects.astro   Ruta `/projects`.
    │   └── contact.astro    Ruta `/contact`.
    └── styles/
        └── galaxy.css       Posición y apariencia del fondo canvas.
```

`.astro/`, `dist/` y `node_modules/` son directorios generados/dependencias ignorados por Git. También existe `.env` local, ignorado por Git; su contenido no se inspeccionó. No se encontraron lecturas de variables de entorno en el código de `src/`.

## Flujo de la aplicación

1. Astro descubre cada archivo de `src/pages/` como una ruta y lo prerenderiza por la configuración `output: "static"` de `astro.config.mjs`.
2. Cada página importa `Layout.astro`, que carga `src/global.css`, declara idioma español, metadatos básicos, favicon y el `<slot />`.
3. Las páginas componen encabezado, contenido principal, pie y/o `WaterDrops.astro`.
4. Astro genera HTML estático y recursos en `dist/`. Las imágenes y el PDF dentro de `public/` se sirven como archivos estáticos.
5. Scripts de cliente agregan interacciones específicas: menú móvil, filtros de proyectos, acordeones FAQ y animación del canvas. No hay llamadas de datos a una API propia en `src/`.

## Rutas y responsabilidades

| Archivo | Ruta | Responsabilidad |
|---|---|---|
| `src/pages/index.astro` | `/` | Composición de la portada con `Header`, `Content`, `Footer` y fondo animado. |
| `src/pages/about.astro` | `/about` | Presenta biografía, experiencia, educación y habilidades; obtiene datos de `src/cv.json`. |
| `src/pages/projects.astro` | `/projects` | Presenta tarjetas de proyectos y filtra tarjetas por categoría en el cliente. |
| `src/pages/contact.astro` | `/contact` | Muestra datos de contacto, enlaces, formulario de composición de correo y FAQ con apertura/cierre. |

## Datos y persistencia

`src/cv.json` es un documento de datos estático inspirado en una estructura tipo CV/JSON Resume: contiene `basics`, `work`, `education`, `skills`, `languages`, `projects`, `volunteer` y `references`. Las páginas y componentes lo importan directamente; no hay modelos ORM, migraciones, relaciones persistidas ni esquema de base de datos.

La página de perfil mapea experiencia, educación y habilidades desde JSON. El pie usa información básica para generar enlaces. En cambio, la portada y gran parte de los proyectos contienen textos y elementos estáticos en sus archivos Astro. Aunque `projects.astro` importa y extrae `projects` de `cv.json`, las tarjetas visibles están declaradas directamente en el markup, no se generan desde esa variable. Al cambiar información, comprobar tanto el JSON como los bloques estáticos afectados.

## Módulos e interacciones

- **`Layout.astro`**: documento base, carga estilos globales, metadatos e icono.
- **`Header.astro`**: enlaces a las cuatro rutas, estado visual según `Astro.url.pathname`, descarga del CV y alternancia del menú pequeño mediante eventos DOM.
- **`Content.astro`**: presentación de portada, resumen, etiquetas, enlaces a secciones y contenido promocional; mezcla `basics` de JSON con textos estáticos.
- **`Footer.astro`**: navegación, redes y datos de contacto provenientes de `cv.json`; año calculado en ejecución/prerenderizado.
- **`WaterDrops.astro`**: canvas fijo con partículas (estrellas, polvo y planetas), animado con `requestAnimationFrame`, `resize` y posición del mouse. No utiliza Three.js.
- **`about.astro`**: agrupa y representa habilidades usando categorías definidas en el archivo; presenta experiencia y educación con datos JSON, y tiene otros elementos de presentación estáticos.
- **`projects.astro`**: catálogo HTML fijo y filtrado por los valores `todos`, `web`, `ml`, `datos` y `juegos`; usa `data-category` para decidir qué tarjetas mostrar.
- **`contact.astro`**: las FAQ se alternan localmente. El formulario evita el submit normal, comprueba que nombre, correo y mensaje no estén vacíos, codifica el texto y abre la interfaz web de Gmail en otra pestaña. No hay envío al servidor. La validación no comprueba formato de correo.
- **Estilos**: Tailwind CSS proporciona la mayoría del diseño; `galaxy.css` posiciona el canvas y fija fondos/capas. También hay estilos locales en componentes/páginas.

## Funcionalidades implementadas

- Navegación entre portada, perfil, proyectos y contacto; encabezado adaptable con menú móvil.
- Presentación de biografía, experiencia, estudios, habilidades e idiomas.
- Listado estático de proyectos, con filtros en el navegador.
- Enlaces de contacto por correo, WhatsApp y redes, además de enlaces de descarga/visualización del CV.
- Formulario que prepara un borrador de mensaje en Gmail tras comprobar campos vacíos.
- FAQ interactiva y fondo espacial animado con canvas.
- Construcción de un sitio estático para despliegue en un servidor de archivos estáticos.

## Dependencias importantes

- Las páginas importan `Layout.astro` y, según la ruta, `Header.astro`, `Footer.astro`, `Content.astro` y `WaterDrops.astro`.
- `about.astro`, `projects.astro`, `Content.astro` y `Footer.astro` importan `src/cv.json`, aunque no todos usan sus datos en igual medida.
- `Layout.astro` importa `src/global.css`; `WaterDrops.astro` importa `src/styles/galaxy.css`.
- `Header.astro` y `Footer.astro` importan SVG desde `src/icons/`.
- `astro.config.mjs` conecta Tailwind con Vite; `src/global.css` inicia el CSS de Tailwind.

## Convenciones y reglas para cambios

1. Mantener el sitio estático salvo que se incorpore explícitamente un backend; no asumir que existe persistencia o endpoint de contacto.
2. Mantener rutas mediante archivos en `src/pages/` y compartir estructura mediante componentes/layouts Astro.
3. Al modificar datos del perfil, respetar las claves/forma existentes de `src/cv.json`; actualizar también cualquier texto equivalente que permanezca codificado directamente en `Content.astro`, `about.astro` o `projects.astro`.
4. Mantener español como idioma de la interfaz (`lang="es"` en el layout).
5. Seguir los estilos existentes: utilidades Tailwind y CSS local/global donde corresponda. La integración usa Tailwind 4 con plugin Vite.
6. Para JavaScript del navegador, respetar el límite de ejecución cliente de los `<script>` de Astro y validar los elementos DOM antes de usarlos.
7. Actualizar conjuntamente `package.json` y `package-lock.json` al cambiar dependencias.
8. No añadir secretos al repositorio; `.env` está ignorado.

No hay scripts de test o lint definidos en `package.json`, ni se identificó un conjunto de pruebas en la estructura de `src/`.

## Dónde modificar cada funcionalidad

| Cambio deseado | Archivos que normalmente revisar/modificar |
|---|---|
| Agregar o cambiar una ruta | `src/pages/<ruta>.astro`; `src/layouts/Layout.astro` para metadatos comunes. |
| Navegación, logo o menú móvil | `src/components/Header.astro`; revisar enlaces repetidos en `src/components/Footer.astro`. |
| Portada | `src/components/Content.astro` y composición en `src/pages/index.astro`. |
| Datos de perfil, estudios, trabajo, habilidades o contacto | `src/cv.json`; revisar presentaciones estáticas duplicadas en `src/pages/about.astro`, `src/components/Content.astro` y `src/components/Footer.astro`. |
| Agregar/editar tarjeta o categoría de proyecto | `src/pages/projects.astro`; si se decide hacerla data-driven, usar de forma consistente `projects` en `src/cv.json`. |
| Contacto, formulario y FAQ | `src/pages/contact.astro`; actualmente no existe integración de envío de servidor. |
| Pie, enlaces sociales o contacto del pie | `src/components/Footer.astro` y datos en `src/cv.json`. |
| Fondo animado | `src/components/WaterDrops.astro` y `src/styles/galaxy.css`. |
| Apariencia global/Tailwind | `src/global.css`, `src/styles/galaxy.css`, estilos en el componente/página afectado y `astro.config.mjs` para integración Vite. |
| CV, favicon, fotografía u otros archivos servidos tal cual | `public/` y las referencias en los componentes/páginas. |
| Paquetes, scripts, salida o reglas TypeScript | `package.json`, `package-lock.json`, `astro.config.mjs`, `tsconfig.json`. |

## Observaciones para quien continúe el desarrollo

- El botón de descarga del menú móvil de `Header.astro` referencia `public/CV_Francisco.pdf`, ruta que no coincide con el archivo observado `public/CV_Fran.pdf`; revisar esa referencia si se trabaja en la descarga móvil.
- El filtro `ml` existe en `projects.astro`, pero las tarjetas observadas usan categorías `web`, `datos` y `juegos`; actualmente no hay tarjeta con `data-category="ml"`.
- Algunas etiquetas, textos de experiencia, tecnologías, enlaces y datos en la portada/perfil no coinciden necesariamente con el CV JSON porque se mantienen por separado. Verificar los dos lugares antes de corregir información.
- `three` y `canvas` están declarados en dependencias, pero no se encontraron importaciones de esos paquetes en `src/`. El fondo utiliza `canvas.getContext("2d")` del navegador.
