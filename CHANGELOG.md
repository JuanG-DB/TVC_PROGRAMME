# Cambios

## 5.1 — 2026-12-15
- Punto decimal por defecto en todo el programa. El separador de Editar → Preferencias se aplica también a las casillas (tabla de Holzer, excitación…), a las tablas y a los textos con números; al escribir se admite coma o punto.
- Cálculo en hielo: casilla «Habilitar el cálculo en hielo» (deshabilitado por defecto; en el árbol aparece atenuado). Si está habilitado, se incluye en el informe propio (sección «Cálculo en hielo», también en la lista de secciones) y en el de la plantilla Vulkan («ICE CLASS TORSIONAL ANALYSIS»): datos, tabla de pares máximos con límites y gráficas de los cuatro casos en el punto más desfavorable de cada conexión.

## 5.0 — 2026-12-15
- Nuevo: «Cálculo en hielo» (árbol de secciones y menú Herramientas). Respuesta transitoria en el dominio del tiempo al fresado de un bloque de hielo según BV NR467 Pt F Ch 8 Sec 3 [1.4.4] (FSICR, ICE CLASS IA Super, IA, IB, IC): Qmax de la regla, casos 1–4 de la Tab 8, NQ = 2·Hice vueltas con rampas, puntos MCR, tiro a punto fijo y resonancias del orden de pala, par medio + excitaciones armónicas del modelo con la fase motor–hielo más desfavorable, límites por conexión (par máximo o Geislinger Gesilco 2,5·T_KN) y estimación sin resonancia de [1.4.4] c). Integración de Newmark comprobada con un integrador independiente (SciPy). No cambia ningún otro cálculo.
- Menú Editar: Deshacer (Ctrl+Z) y Rehacer (Ctrl+Y), paso a paso, y Preferencias (aspecto claro u oscuro, tamaño de la interfaz, separador decimal de los resultados).
- Menú Herramientas: catálogo de acoplamientos VULKAN (consulta), ángulos de encendido, rigidez del damper, calculadora de ejes (k, J, tensión) y conversión de unidades (GD², kgf·m·s², kgf·m/rad, cpm…), cálculo en hielo.
- Ayuda: apartado 13, «Cálculo en hielo».

## 4.1 — 2026-12-15
- Iconos con nombres nuevos (icons/tva-*.png, tva.svg) e «id» en el manifiesto, para que Edge y Chrome no sigan usando los iconos antiguos guardados en caché. Caché del sw.js v4.

## 4.0 — 2026-12-15
- Numeración de versiones: versión.subversión. La versión principal sube con los cambios importantes (interfaz, formato de los proyectos, resultados) y la subversión con funciones nuevas y correcciones (4.1, 4.2…).
- Interfaz: las secciones pasan a un árbol en el panel izquierdo: Datos de entrada (Sistema, Excitación), Respuesta libre (Modos y frecuencias, Campbell), Respuesta forzada e Informe. Los grupos se pliegan pulsando su nombre.
- Menús superiores. Archivo: Nuevo, Abrir… (Ctrl+O), Guardar (Ctrl+S), Guardar como… (Ctrl+Mayús+S), Directorio de trabajo… (antes «Carpeta…») y Cargar ejemplo. Ayuda: contenido completo (F1), acceso directo a cada apartado y «Acerca de…».
- Icono nuevo de la aplicación: eje con tres discos y una forma modal (icons/ y favicon). sw.js pasa a la caché v3 para que se descarguen los iconos nuevos.

## 3.48 — 2026-12-14
- Modos: opción «Animación». Debajo de cada forma modal, las masas giran con la amplitud y la fase del modo (con variables de estado se ve el desfase entre masas). Pulsa la animación para pausarla.

## 3.47 — 2026-12-14
- Corregido: un modo de frecuencia muy baja (p. ej. un ventilador de gran inercia en una rama) podía tomarse por el de sólido rígido si en el modelo había una masa muy ligera unida con una rigidez muy alta; ahora solo es rígido el modo en el que todas las masas giran igual.

## 3.46 — 2026-12-14
- «Modos y frecuencias»: nuevo panel «Rigidez del damper a partir de una frecuencia natural», con tres métodos: frecuencia del damper del fabricante (k = J_anillo·ω²), sintonizado con el 1.er modo del cigüeñal sin damper, y frecuencia de un modo del sistema (iterativo, con aviso si cae en la zona en la que dos modos se separan). «Aplicar a la tabla» escribe la k.
- Catálogo VULKAN MEGIFLEX B (19 tamaños × 3 rigideces) en los acoplamientos.

## 3.45 — 2026-12-14
- Desacoplamiento modal: por defecto, cada modo toma el ζ calculado por variables de estado (marcado VE). Se puede sustituir escribiendo el ζ del modo, eligiendo el modo del acoplamiento (ψ/4π) o indicando un ζ por defecto común; «Volver a variables de estado» lo restablece. Los proyectos anteriores conservan su criterio.

## 3.44 — 2026-12-11
- Informe: eje de la excitación «Tangential Pressure (MPa)».
- Figuras del informe con márgenes ajustados al ancho real de los textos y la leyenda pegada al borde derecho: la zona de la gráfica es mayor con el mismo tamaño de figura.

## 3.43 — 2026-12-11
- sw.js: la aplicación instalada comprueba siempre si hay versión nueva (antes podía tardar hasta 10 minutos por la caché del navegador).
- Presión tangencial de los armónicos (T_gas) y pme mostradas en MPa en la pestaña Excitación y en los informes (el cálculo no cambia).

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
