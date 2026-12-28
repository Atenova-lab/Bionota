# BioNota · Bodygram a Historia Clínica

Aplicación web de apoyo documental para profesionales de Endocrinología y Nutrición Clínica.

Convierte informes PDF de Bodygram HBO en notas de parámetros por línea listas para revisar y copiar en la historia clínica. Incluye plantillas editables por profesional, detección automática de tablas históricas y notas evolutivas por fecha y hora, puntos de corte opcionales (sin cortes del IMC), Hydragram (TBW/FFM), OCR local y compatibilidad Android.

## Privacidad y seguridad

- El procesamiento del PDF ocurre en el navegador, sin enviar informes a servidores.
- Este repositorio no incluye informes reales ni datos identificativos de pacientes.
- Antes de incorporar la nota a la HC, un profesional debe contrastar valores y unidades con el PDF original.
- Los puntos de corte son referencias orientativas, no diagnósticos automáticos.

## Acceso

Aplicación en GitHub Pages: https://atenova-lab.github.io/Bionota/

El código fuente está en `main`. El sitio público se publica desde la raíz de `gh-pages`, que debe contener el mismo contenido de `dist/`, incluido `.nojekyll`. Actualizar solo `main` no publica la aplicación de GitHub Pages.

## Ejecución

El sitio es estático. Sirve el directorio `dist/` con un servidor HTTP local o un alojamiento web con soporte para archivos WASM.

La versión alojada en ChatGPT Sites se publica desde el mismo código estático.

## Pruebas

```bash
node tests/mobile-pdf-compat.cjs
node tests/parser-smoke.cjs
node tests/template-editor-smoke.cjs
node tests/pwa-smoke.cjs
node tests/evolution.cjs
node tests/history.cjs
```

**Versión del código:** BioNota v1.17.
## Nota evolutiva automática

Al cargar un informe Bodygram con la tabla «Análisis de composición corporal de la base de datos», se detectan sus filas y columnas y se leen sus mediciones automáticamente. La nota cambia a **Evolutivo**, incluye los parámetros históricos disponibles y los ordena por fecha y hora. Dos mediciones del mismo día se conservan si tienen horas diferentes.

Los valores se escriben por parámetro con flechas: `SMI: 6,9 --> 7 --> 8,1 kg/m²`. Los parámetros presentes únicamente en el resultado actual aparecen como valores únicos. Los datos ausentes o dudosos no se completan ni se desplazan a otra fecha. La lectura de celdas dudosas se repite conservando su posición; las relaciones impresas ayudan a comprobar decimales, sin inventar valores.

Se pueden editar y eliminar mediciones. La entrada manual queda como opción secundaria. Los registros viven solo en memoria; no se guardan al recargar o cerrar. Cargar un nuevo PDF sustituye el histórico anterior para no mezclar pacientes. El PDF de prueba y sus datos no forman parte del repositorio.

## Preparación de versiones

Ejecuta `node scripts/prepare-release.cjs` tras editar el código y antes de publicar. Genera nombres por contenido para JavaScript y CSS y los referencia desde el HTML y la caché offline. Así una instalación controlada por un service worker antiguo recibe los archivos de la nueva versión en su primera carga online, sin mezclar HTML nuevo con JavaScript anterior.


## Dinamometría y referencias

La dinamometría utiliza exclusivamente la tabla 3 de Tomkinson et al. (2025), DOI 10.1016/j.jshs.2024.101014: fuerza máxima en kg dividida por talla en metros al cuadrado, por sexo y quinquenio de edad (20–100+ años). Se muestra el percentil publicado o una estimación por interpolación lineal con su intervalo; no se extrapola fuera de P5–P95. La clasificación por quintiles es textual, no diagnóstica. Ante datos insuficientes o ambiguos se conserva el valor y se indica que no se ha calculado el percentil. BioNota selecciona el valor máximo de los intentos; la media escrita se conserva en la nota pero no se usa para calcular el percentil. Un único valor sin etiqueta se presupone que es el máximo registrado. Si solo se dispone de una media explícita, no se puede calcular el percentil. El protocolo de referencia usa dinamómetro hidráulico, posición sentada, codo flexionado, tres intentos por mano y el máximo global.

En el evolutivo, la talla es el último valor válido por fecha y hora (si no hay talla histórica, se usa la talla del informe actual). El resto conserva su evolución. SMM Janssen no se ofrece ni se copia; se conserva exclusivamente para verificar la coherencia de las celdas históricas del SMI. Las plantillas personalizadas y selecciones explícitas prevalecen al importar históricos.

Puntos de corte proporcionados por el equipo: AF <3,95°, SPA <-1,65, hidratación >73,5 %, FFMI <17/<15, SMI <7/<5,7, ASMMI <7/<5,5 kg/m² (hombres/mujeres), CP <31 cm.

La edad se obtiene de la fecha de nacimiento y la fecha de la prueba impresas en el informe Bodygram, incluidos los PDF escaneados. Se calcula en años cumplidos en cada medición histórica, no en la fecha de consulta. Si el encabezado carece de fecha de prueba, se usa la última fecha del histórico legible; si aún faltan datos, pueden corregirse las fechas o introducirse la edad manualmente.
