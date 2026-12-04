# Vibraciones torsionales

Programa de cálculo de vibraciones torsionales de líneas propulsoras, grupos generadores y accionamientos: modelo de masas concentradas, frecuencias naturales y formas modales, diagrama de Campbell, respuesta forzada (par, tensión, calor en acoplamientos, gear hammer, ángulo eléctrico) con sus límites, e informe.

Es una única página HTML que funciona en el navegador, sin instalación ni servidor. Los proyectos se guardan como archivos `.json`.

## Cómo usarlo

**En línea:** abre la dirección de GitHub Pages del repositorio (Settings → Pages).

**Como aplicación de escritorio (con icono y sin conexión):** abre esa dirección en Chrome o Edge y pulsa el icono «Instalar» de la barra de direcciones (o menú ⋮ → «Instalar Vibraciones torsionales»). Queda como una aplicación más, con su icono, en su propia ventana, y funciona sin conexión. Cada vez que se abre con conexión se actualiza sola a la última versión publicada.

**Sin internet ni GitHub:** descarga `index.html` y ábrelo con doble clic. Funciona igual; solo los tipos de letra necesitan conexión (sin ella se usan los del sistema).

En Chrome y Edge, los botones «Carpeta…», «Guardar» y «Guardar como…» permiten trabajar directamente en una carpeta del ordenador. En otros navegadores los archivos se guardan en Descargas.

## Ayuda

La pestaña **Ayuda** del programa explica la metodología de cálculo, los métodos de amortiguamiento (y cuáles son los de por defecto), las excitaciones, los límites (IACS M68, Vulkan) y preguntas frecuentes.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | El programa completo |
| `manifest.webmanifest`, `sw.js`, `icons/` | Lo necesario para instalarlo como aplicación y usarlo sin conexión |
| `CHANGELOG.md` | Cambios de cada versión |

## Publicar una versión nueva

1. Sustituye `index.html` por el archivo nuevo (renómbralo a `index.html`).
2. Añade una línea en `CHANGELOG.md`.
3. «Commit changes». En unos minutos GitHub Pages publica la versión nueva y las aplicaciones instaladas se actualizan al abrirlas con conexión.

## Nota sobre los datos de catálogo

El programa incluye datos de acoplamientos extraídos de catálogos de Vulkan Couplings para facilitar la entrada de datos. Antes de hacer público el repositorio, confirma que su difusión es aceptable; si no, mantén el repositorio privado.

## Informe con la plantilla Vulkan

En la pestaña **Informe** elige «Plantilla Vulkan (TVC, en inglés)». El Word sale con el formato de la plantilla aunque no la cargues; si cargas `plantilla/Plantilla_Informe_Vulkan_TVC.docx` (una vez, el navegador la recuerda) salen también los logotipos y la foto de portada.
