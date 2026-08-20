# 📊 ConnectaTel — Análisis de uso de clientes

## Descripción del proyecto

Este proyecto analiza el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia.

El objetivo es identificar **patrones de uso de llamadas y mensajes, valores atípicos y segmentos de clientes con diferentes niveles de consumo**, con el fin de generar insights que puedan apoyar la optimización de los planes comerciales y mejorar la experiencia de los usuarios.

Este proyecto fue desarrollado como parte del **Sprint 7 — Análisis estadístico** del Bootcamp de Data Analytics de TripleTen.

---

## 🎯 Objetivos

El análisis busca responder principalmente las siguientes preguntas:

- ¿Qué segmentos de clientes presentan mayor o menor uso de llamadas y mensajes?
- ¿Cómo varía el comportamiento de uso según la edad?
- ¿Existen diferencias de consumo entre los planes Básico y Premium?
- ¿Qué usuarios presentan comportamientos atípicos?
- ¿Qué oportunidades existen para mejorar o diseñar planes de acuerdo con el comportamiento real de los clientes?

---

## 📁 Datasets utilizados

El proyecto utiliza tres fuentes de datos:

### `users_latam.csv`
Información de los clientes, incluyendo:

- identificador del usuario,
- edad,
- ciudad,
- fecha de registro,
- plan contratado,
- fecha de churn.

### `usage.csv`
Información sobre la actividad de los usuarios:

- identificador del usuario,
- tipo de actividad (`call` o `text`),
- fecha,
- duración de llamadas,
- longitud de mensajes.

### `plans.csv`
Información sobre los planes disponibles, incluyendo precios, beneficios y costos adicionales.

---

## 🔎 Etapas del análisis

El proyecto se desarrolló siguiendo las siguientes etapas:

1. **Carga y exploración de datos**
   - Revisión de dimensiones, columnas y tipos de datos.
   - Exploración inicial de los tres datasets.

2. **Identificación y limpieza de problemas de calidad**
   - Detección y tratamiento de valores faltantes.
   - Identificación de valores sentinel como `?` y `-999`.
   - Validación y corrección de fechas inconsistentes.
   - Análisis de valores faltantes en las variables de uso.

3. **Análisis estadístico descriptivo**
   - Cálculo de media, mediana, desviación estándar y percentiles.
   - Análisis de las distribuciones de edad, mensajes, llamadas y minutos de llamada.

4. **Detección de outliers**
   - Visualización mediante boxplots.
   - Cálculo de límites utilizando el método IQR.
   - Evaluación de los valores atípicos para determinar si debían conservarse.

5. **Segmentación de clientes**
   - Creación de segmentos por nivel de uso:
     - Bajo uso
     - Uso medio
     - Alto uso
   - Creación de segmentos por grupo de edad.
   - Comparación entre edad y comportamiento de uso.

6. **Visualización de resultados**
   - Histogramas.
   - Boxplots.
   - Countplots.
   - Tablas cruzadas para analizar la relación entre edad y nivel de uso.

7. **Análisis ejecutivo**
   - Interpretación de los principales hallazgos.
   - Identificación de oportunidades comerciales.
   - Recomendaciones para la oferta de planes de ConnectaTel.

---

## ▶️ Cómo ejecutar el proyecto

### Google Colab

1. Descarga o clona este repositorio.
2. Abre [Google Colab](https://colab.research.google.com/).
3. Selecciona **Archivo → Subir notebook**.
4. Abre el archivo `.ipynb` del proyecto.
5. Sube los archivos CSV utilizados en el análisis.
6. Ejecuta las celdas del notebook en orden.

---

## 🔄 Guía de reproducción

Para reproducir correctamente el análisis:

1. Asegúrate de contar con los archivos `users_latam.csv`, `usage.csv` y `plans.csv`.
2. Verifica que las rutas utilizadas para cargar los datasets coincidan con la ubicación de los archivos.
3. Ejecuta primero las celdas de importación de librerías y carga de datos.
4. Continúa con las etapas de limpieza antes de ejecutar las agregaciones y segmentaciones.
5. Ejecuta posteriormente las celdas de análisis estadístico y visualización.
6. Finalmente, revisa las conclusiones y recomendaciones del análisis ejecutivo.

Es importante ejecutar el notebook **en orden**, ya que algunas variables y tablas utilizadas en las etapas posteriores se generan durante la limpieza y transformación de los datos.
