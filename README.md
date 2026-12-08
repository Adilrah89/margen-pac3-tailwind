# Margen · PAC 3

Jornadas de escritura en Barcelona. La portada y Ponentes reproducen dos páginas de la PAC 2 con Tailwind CSS 4. La galería «Objetos de escritura» es el ejercicio de generación con IA y se abre desde el pie de página.

## Arranque

Con Node 22, ejecuta `npm ci` y `npm run dev`. Parcel sirve las tres páginas en el puerto 8123. Para generar la versión estática en `dist/`, ejecuta `npm run build`.

## Estructura

- `src/index.html` y `src/ponentes.html` contienen los datos de las seis sesiones y las seis biografías.
- `src/views/` reúne el cartel, una sesión, la ficha de ponente, la cabecera y el pie. PostHTML expande los includes durante la compilación.
- `src/assets/styles/main.css` define el tema y las clases compartidas. Las consultas de contenedor ajustan cada ficha según el espacio disponible.
- `src/galeria.html` presenta dos fotografías con sus créditos.
- Cuaderno y Concurso enlazan a sus versiones de la [PAC 2](https://zesty-shortbread-073b41.netlify.app/).

## Créditos

Base [UOC Boilerplate 3.14.0](https://github.com/uoc-advanced-html-css/uoc-boilerplate), Jordi Tarrida y UOC. Fotografías de [Tom Nazaret](https://unsplash.com/photos/A55MvfQV164) y [atelierbyvineeth](https://unsplash.com/photos/bBV9kt-rC4c), con licencia Unsplash. El diseño de la galería adapta la idea de un portfolio de proyectos de la referencia [Website of architects](https://www.figma.com/community/file/891374608655348853/) de la selección de Figma del enunciado. Desarrollo y documentación con asistencia de IA.
