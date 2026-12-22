---
hide:
  - navigation
---

# UD1 · Ingesta, exportación y gestión de datos heterogéneos y bases de datos

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Manejo, limpieza y normalización de distintos tipos de datos en función del problema a resolver.*, **25 %** del módulo) cubriendo `CE1a`–`CE1f`.

---

## 1. Librerías de ciencia de datos, lectura y exportación multi-origen

El ecosistema de análisis de datos en Python gira en torno a **`pandas`**, **`NumPy`** (y `Polars` para grandes volúmenes), **`openpyxl`** para Excel y **`pyarrow`** para Parquet. Un buen flujo de ingesta lee fuentes heterogéneas (CSV con distintos separadores/codificaciones, hojas XLSX, JSON), ejecuta **pruebas intermedias de verificación** (esquema, tipos, duplicados y nulos) y exporta a formatos limpios y eficientes.

<iframe class="anatomy-embed" src="../../assets/ud01/ingesta-exportacion-pandas.html" loading="lazy"></iframe>

## 2. Acceso y operaciones CRUD sobre bases de datos desde Python

Combinar **`sqlite3`/SQLAlchemy** con `pandas` (`read_sql_query`, `to_sql`) permite seleccionar, añadir, actualizar y eliminar registros de forma transaccional, aprovechando los índices del motor SQL y verificando siempre los conteos afectados.

<iframe class="anatomy-embed" src="../../assets/ud01/pipeline-verificacion-datos.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Ingesta CSV/XLSX, gestión CRUD en SQLite y pruebas intermedias](../../ejercicios/ud01.md#ex1-ingesta-multi-formato-bd) (`CE1a`, `CE1b`, `CE1c`, `CE1d`, `CE1e`, `CE1f`)
- **Manual complementario:** [Entorno de análisis de datos en Python con uv, pandas, SQLite y scikit-learn](../../recursos/manuales/entorno-ciencia-datos-pandas.md)
- **Vídeo recomendado:** [UD1 · Ingesta, exportación y gestión de datos heterogéneos y bases de datos](../../recursos/videos.md#ud01-video)
