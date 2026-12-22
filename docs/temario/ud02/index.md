---
hide:
  - navigation
---

# UD2 · Limpieza, normalización, discretización y codificación de variables

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Limpia y estandariza lotes de datos de forma lógica y eficiente para su tratamiento posterior de acuerdo al problema a resolver.*, **25 %** del módulo) cubriendo `CE2a`–`CE2f`.

---

## 1. Limpieza, normalización y estandarización de lotes de datos

Antes de extraer conclusiones o entrenar modelos, todo lote requiere **diagnóstico y limpieza**: eliminar duplicados, homogeneizar texto y formatos numéricos, imputar valores ausentes con criterio estadístico y gestionar atípicos. A continuación se decide si conviene **normalizar** (reescalado Min-Max a $[0, 1]$) o **estandarizar** ($z = (x - \mu)/\sigma$, preferida en presencia de outliers y algoritmos basados en distancias o gradientes).

<iframe class="anatomy-embed" src="../../assets/ud02/limpieza-normalizacion-datos.html" loading="lazy"></iframe>

## 2. Discretización por intervalos y codificación de variables categóricas

Para segmentar variables continuas se aplican intervalos coherentes con `pd.cut` (bordes de negocio) o `pd.qcut` (cuantiles equilibrados). Las variables categóricas se transforman en cuantitativas respetando su naturaleza: **mapeo ordinal** cuando existe jerarquía real y **One-Hot Encoding** (`pd.get_dummies` / `OneHotEncoder`) cuando las categorías son nominales sin orden.

<iframe class="anatomy-embed" src="../../assets/ud02/intervalos-encoding-estrategias.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Pipeline completo de limpieza, escalado, intervalos y codificación](../../ejercicios/ud02.md#ex1-limpieza-escalado-intervalos-encoding) (`CE2a`, `CE2b`, `CE2c`, `CE2d`, `CE2e`, `CE2f`)
- **Manual complementario:** [Entorno de análisis de datos en Python con uv, pandas, SQLite y scikit-learn](../../recursos/manuales/entorno-ciencia-datos-pandas.md)
- **Vídeo recomendado:** [UD2 · Limpieza, normalización, discretización y codificación de variables](../../recursos/videos.md#ud02-video)
