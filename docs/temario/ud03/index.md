---
hide:
  - navigation
---

# UD3 · Análisis exploratorio de datos (EDA), patrones y correlaciones

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Realiza análisis exploratorios en datos teniendo en función del alcance del problema a resolver.*, **25 %** del módulo) cubriendo `CE3a`–`CE3d`.

---

## 1. Resumen de grandes volúmenes y respuesta a preguntas de negocio

El **Análisis Exploratorio de Datos (EDA)** transforma grandes tablas en conocimiento accionable mediante agregaciones (`groupby`, `pivot_table`, cuantiles, frecuencias) guiadas por preguntas concretas. Emplear medidas robustas (mediana, IQR) junto a la media y el recuento previene interpretaciones distorsionadas por atípicos o grupos pequeños.

<iframe class="anatomy-embed" src="../../assets/ud03/eda-patrones-correlacion.html" loading="lazy"></iframe>

## 2. Detección de patrones y análisis de correlaciones

La combinación de gráficos adecuados (histogramas, *boxplots*, series temporales, diagramas de dispersión) y matrices de **correlación** (`Pearson` para relación lineal y `Spearman` para relación monótona) descubre patrones, estacionalidad y variables influyentes, manteniendo siempre el rigor frente a la **paradoja de Simpson** y la distinción entre correlación y causalidad.

<iframe class="anatomy-embed" src="../../assets/ud03/visualizacion-decision-eda.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · EDA completo, patrones y matriz de correlaciones en Python](../../ejercicios/ud03.md#ex1-eda-correlaciones-informe) (`CE3a`, `CE3b`, `CE3c`, `CE3d`)
- **Manual complementario:** [Entorno de análisis de datos en Python con uv, pandas, SQLite y scikit-learn](../../recursos/manuales/entorno-ciencia-datos-pandas.md)
- **Vídeo recomendado:** [UD3 · Análisis exploratorio de datos (EDA), patrones y correlaciones](../../recursos/videos.md#ud03-video)
