# ¿Qué dura más en mi top 20: artistas o canciones?

Proyecto de EST-24129 Fundamentos de Visualización de Datos (ITAM, otoño 2026). Alfonso Miranda León.

**Pregunta.** Entre mis 20 artistas y mis 20 canciones más escuchados de cada año (2021 a 2025, por horas), ¿qué proporción sigue entre los 20 más escuchados al año siguiente, y es mayor para artistas que para canciones?

**Hallazgo.** Mis artistas permanecen más (41 % contra 18 %), pero buena parte de esa ventaja es efecto de cómo se mide: con el mismo porcentaje del universo baja a 8–13 puntos, y si reparto mis canciones al azar en grupos («artistas inventados») ya sale 37 %.

## Cómo reproducirlo

1. Descarga este repositorio (botón verde **Code → Download ZIP**) y descomprímelo.
2. Instala las librerías: `pip install -r requirements.txt` (Python 3.11 o superior).
3. Abre `hito3.ipynb` con Jupyter (`jupyter notebook`) y ejecuta todo de arriba abajo (**Run All**; unos 20 segundos). El archivo `spotify_historial.csv` debe estar en la misma carpeta.

El cuaderno imprime todos los números del documento y exporta las tres figuras del cartel (`grafica-principal.png`, `grafica-apoyo-1.png`, `grafica-apoyo-2.png`). El bootstrap y la simulación usan la semilla 2026.

## Archivos

- `hito3.ipynb`: el análisis completo (datos, figuras, simulación, límites).
- `spotify_historial.csv`: mi historial extendido de Spotify, recortado a 7 columnas.
- `requirements.txt`: librerías necesarias.

## Nota sobre los datos

El CSV es mi historial personal de escucha (fecha y hora de cada reproducción). Está público solo para que el análisis se pueda rehacer.

## Uso de IA

El código y la redacción se hicieron con Claude (Anthropic); la declaración completa está en el documento de la entrega.
