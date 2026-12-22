---
hide:
  - navigation
---

# UD4 · Modelado predictivo lineal y no lineal y validación estadística

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Desarrolla modelos en lenguaje Python dando solución al problema planteado.*, **25 %** del módulo) cubriendo `CE4a`–`CE4d`.

---

## 1. Regresión lineal y modelado no lineal en Python

Modelar relaciones entre una variable continua $y$ y una o más variables independientes $X$ comienza siempre por una **regresión lineal** ($\hat{y} = \beta_0 + \sum \beta_i x_i$) como *baseline* interpretable. Cuando el análisis de residuos o el conocimiento del dominio muestran curvatura o interacciones complejas, se aplican **modelos no lineales**: regresión polinómica regularizada (`PolynomialFeatures` + `Ridge`), árboles de decisión, `RandomForestRegressor` o `HistGradientBoostingRegressor`.

<iframe class="anatomy-embed" src="../../assets/ud04/modelos-lineales-no-lineales.html" loading="lazy"></iframe>

## 2. Diseño de la muestra de evaluación y validez de las predicciones

Para verificar de forma honesta la precisión y validez de una predicción es imprescindible definir una **muestra de evaluación válida** (partición `train/test` reproducible, cronológica en series temporales o agrupada por entidad), comparar alternativas mediante **validación cruzada** y reportar `MAE`, `RMSE` y $R^2$ junto al análisis de los mayores errores.

<iframe class="anatomy-embed" src="../../assets/ud04/diseno-muestra-validacion.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Comparativa de modelo lineal y no lineal sobre muestra de validación](../../ejercicios/ud04.md#ex1-modelo-lineal-vs-no-lineal) (`CE4a`, `CE4b`, `CE4c`, `CE4d`)
- **Manual complementario:** [Entorno de análisis de datos en Python con uv, pandas, SQLite y scikit-learn](../../recursos/manuales/entorno-ciencia-datos-pandas.md)
- **Vídeo recomendado:** [UD4 · Modelado predictivo lineal y no lineal y validación estadística](../../recursos/videos.md#ud04-video)
