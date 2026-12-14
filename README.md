# Mapa 1.1. Narrativas dominantes y su efecto

Borrador de trabajo de la revisión bibliográfica base sobre nuevas narrativas en refugio y asilo, apartado 1.1, preparado por Intersaberes, en alianza con Sostaina. Elaborado con asistencia de inteligencia artificial: la declaración completa está en el Anexo E del libro.

**Léelo en línea:** https://sostaina.github.io/acnur-mapa-narrativas/

**Explora la red:** https://sostaina.github.io/acnur-mapa-narrativas/#/red

El documento tiene dos pestañas: **Libro** (el texto, con trazabilidad completa) y **Red** (el mapa como red navegable, con búsqueda, filtros y foco de vecindad). Los términos técnicos están explicados en el glosario del libro y se abren desde el texto subrayado.

## Qué es
Un mapa de dónde está la evidencia sobre cómo las narrativas dominantes (victimización, amenaza, caridad y humanitarismo, securitización, eurocentrismo y otredad) afectan a las personas. Cada cifra del libro se puede abrir para ver qué papers la sostienen, cómo se calculó y desde qué búsqueda llegó.

## Qué no es
No es todavía una síntesis del efecto de cada narrativa. Las etiquetas de tipo de evidencia salen de palabras clave en título y resumen: sirven para priorizar la lectura y se equivocan en las dos direcciones. Los papers aceptados son provisionales y falta leerlos.

## Archivos
- `index.html`: el libro y la red, en un solo archivo autónomo (fuentes, logos y d3 incrustados, sin recursos externos). El diseño sigue el manual de marca conjunto de Intersaberes y Sostaina: Intersaberes lidera, con azul noche como ancla, Charis SIL y Montserrat; el verde de Sostaina marca los datos.
- `datos/papers.json`: los 4.711 papers del mapa, con su etiqueta, narrativas y procedencia.
- `datos/afirmaciones.json`: las 301 afirmaciones del libro, con los papers que las sostienen.
- `datos/procedencia.json`: las cuatro búsquedas, con su ecuación exacta, conteos y hashes de los snapshots.

## Datos
Los metadatos bibliográficos vienen de [OpenAlex](https://openalex.org). Las búsquedas se hicieron el 10 de diciembre de 2026 con bib2graph 0.15.1. La vista Red usa [d3](https://d3js.org) 7.9.0 (licencia ISC).
