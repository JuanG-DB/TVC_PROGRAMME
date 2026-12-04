# Cambios

## 3.42 — 2026-12-04
- Informe Vulkan: marcadores (círculo, cuadrado, triángulos, rombo, aspa, cruz) en las curvas de cada armónico y en la leyenda, para distinguir colores parecidos.

## 3.41 — 2026-12-04
- Figuras: números de los ejes y leyenda un punto más pequeños; si los números no caben se rotula uno de cada dos.
- Rótulos de velocidades marcadas y de límites sin solaparse (se desplazan y llevan fondo blanco).
- Informe Vulkan: los límites (T_KW, P_KV, τC/τT IACS M68, gear hammer) se rotulan en la propia gráfica y no en la leyenda.

## 3.40 — 2026-12-04
- Informe Vulkan: respuesta forzada con todos los armónicos en orden, «Overall» y límites, leyenda a la derecha, gráficas más grandes y más divisiones en los ejes.
- Formas modales sin títulos de ejes; Campbell con etiquetas sin solapes (se desplazan o se omiten las menos importantes).
- Números sin separador de miles en todas las figuras y tablas.

## 3.39 — 2026-12-04
- Figuras del informe generadas a su tamaño de impresión: textos y números de unos 9 pt, en mayor resolución.
- Esquema torsional del informe Vulkan con los nombres de las masas.
- Respuesta forzada: cada componente se mantiene entero en una página, sin huecos innecesarios.

## 3.38 — 2026-12-04
- Campbell del informe sin órdenes destacados en color (todas las del motor iguales; las excitaciones adicionales, con su etiqueta).
- Corregido el ajuste de ejes con doble clic en el Campbell.

## 3.37 — 2026-12-04
- Informe Vulkan con la foto de portada y los logotipos de encabezado y pie, sin necesidad de cargar la plantilla.
- Sin tabla de velocidades críticas ni marcas de críticas en los Campbell del informe.
- Campbell: las excitaciones adicionales se rotulan con su etiqueta (p. ej. «Hélice 1xBPF»); ejes editables con doble clic, «Restablecer ejes» y líneas verticales en velocidades elegidas.

## 3.36 — 2026-12-04
- Informe **según la plantilla Vulkan** (TVC, en inglés), además del informe propio: portada, índice, distribución y revisiones, metodología, datos principales, modelo, análisis modal por rigidez del acoplamiento, respuesta forzada en encendido normal y fallo, conclusiones automáticas.
- El Word del informe Vulkan copia el formato exacto de la plantilla (estilos, listas, tablas de datos, tablas de figuras con a) b) c), pies de tabla y figura). Sin cargar la plantilla se usa una copia interna sin logotipos.
- Plantilla Vulkan genérica (sin productos ni clientes) en `plantilla/`; el programa lleva una copia interna sin logotipos.
- La plantilla Word cargada se recuerda en el navegador. Nuevos campos {{SUBTITULO}}, {{MES}}, {{EQUIPO1}}…{{EQUIPO4}}, {{APROBADO}}, {{FECHA_APROB}}, {{DOCUMENTO}}.

## 3.35 — 2026-12-04
- Pestaña **Ayuda** con la metodología de cálculo, los métodos de amortiguamiento y preguntas frecuentes.
- Métodos por defecto destacados (ψ histerético en la respuesta forzada; viscoso equivalente en cada modo en los modos amortiguados) y aviso en la barra de estado con «Restablecer» si alguno está cambiado.
- Instalable como aplicación de escritorio (PWA) cuando se publica en GitHub Pages; abre proyectos `.json` con doble clic.

## 3.34 — 2026-12-03
- Carpeta de trabajo, «Guardar» sobre el mismo archivo, «Guardar como…» y Ctrl+S (Chrome y Edge).

## 3.33 — 2026-12-03
- Ejes de los gráficos editables con doble clic, eje vertical ajustado a cada gráfico, líneas de velocidad, límites siempre visibles, órdenes hasta la 6 en las curvas, τ admisible constante.

## 3.26 – 3.32
- Validación frente a cálculos en Octave (motor eléctrico, motores en línea y en V, reductoras, dos ramas, silicona) y opciones para reproducir sus criterios.
