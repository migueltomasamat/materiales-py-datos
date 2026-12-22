---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El módulo profesional **Análisis de datos con Python (`5101`)** capacita para ejecutar el ciclo completo de ciencia de datos aplicada (75 horas · 9 ECTS): ingesta, exportación y gestión de múltiples fuentes (CSV, Excel, JSON, Parquet y bases de datos SQL) con librerías Python; limpieza, normalización, estandarización, discretización por intervalos y codificación de variables categóricas; análisis exploratorio (**EDA**), patrones y correlaciones para toma de decisiones; y desarrollo y validación de modelos predictivos **lineales y no lineales** sobre muestras válidas.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `5101` — Análisis de datos con Python |
| **Curso de especialización** | Curso de Especialización en Desarrollo de Aplicaciones en Lenguaje Python (Grado Superior · Nivel Máster de FP) |
| **Normativa de referencia** | RD 566/2024 (`BOE-A-2024-12503`) |
| **Duración básica estatal** | 75 horas (9 créditos ECTS) |
| **Atribución docente** | Cuerpo de Profesores de Enseñanza Secundaria · Especialidad Informática |

## Metodología y entregas

Trabajo práctico con datasets reales reproducibles en **Python 3.13** (`pandas`, `NumPy`, `Matplotlib`/`Seaborn`, `sqlite3`, `scikit-learn`), combinando cuadernos analíticos limpios y scripts verificables con pruebas intermedias de integridad.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    Las entregas evaluables, plazos concretos, pruebas y avisos específicos de cada grupo se gestionan a través de **Aules**.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Ingesta, exportación y gestión de datos heterogéneos y bases de datos](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 25 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Limpieza, normalización, discretización y codificación de variables](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 25 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Análisis exploratorio de datos (EDA), patrones y correlaciones](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 25 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Modelado predictivo lineal y no lineal y validación estadística](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 25 % | [Boletín UD4](../ejercicios/ud04.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(25 %)* | Librerías de ciencia de datos (`pandas`, `numpy`, `openpyxl`, `sqlalchemy`/`sqlite3`), lectura multi-origen (CSV, XLSX, JSON, Parquet), exportación a múltiples formatos, conexión y CRUD sobre bases de datos desde librerías de datos y pruebas intermedias de verificación. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(25 %)* | Diagnóstico de datos (nulos, atípicos, duplicados, formatos), normalización (Min-Max) vs estandarización (Z-score), limpieza eficiente, discretización por intervalos (`pd.cut`/`pd.qcut`), identificación y conversión de variables categóricas a numéricas (One-Hot, ordinal, mapeo). |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(25 %)* | Resumen de grandes volúmenes para toma de decisiones (`groupby`, `pivot_table`, cuantiles), formulación y respuesta a preguntas analíticas, detección de patrones/tendencias/estacionalidad y análisis de correlación (Pearson, Spearman, mapas de calor y falacia causal). |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(25 %)* | Regresión lineal simple y múltiple (ecuación, coeficientes, $R^2$, supuestos), modelado no lineal (polinómico, árboles de decisión, Random Forest, Gradient Boosting), diseño riguroso de la muestra de evaluación (train/test, CV) y verificación de precisión y validez de predicciones. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada Curso intensivo de Python (3.ª ed.)](../assets/bibliografia/matthes-2024.svg){ .book-cover-thumb }](../recursos/bibliografia/matthes-2024.md) | [**Curso intensivo de Python (3.ª ed.)**](../recursos/bibliografia/matthes-2024.md) | Eric Matthes | Anaya Multimedia | 2024 | `978-84-415-4924-1` |
| [![Portada Python a fondo](../assets/bibliografia/ramirez-2021.svg){ .book-cover-thumb }](../recursos/bibliografia/ramirez-2021.md) | [**Python a fondo**](../recursos/bibliografia/ramirez-2021.md) | Óscar Ramírez Jiménez | Marcombo | 2021 | `978-84-267-3227-9` |
| [![Portada Python para análisis de datos (3.ª ed.)](../assets/bibliografia/mckinney-2023.svg){ .book-cover-thumb }](../recursos/bibliografia/mckinney-2023.md) | [**Python para análisis de datos (3.ª ed.)**](../recursos/bibliografia/mckinney-2023.md) | Wes McKinney | Anaya Multimedia | 2023 | `978-84-415-4683-7` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Manejo, limpieza y normalización de distintos tipos de datos en función del problema a resolver.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **25 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Limpia y estandariza lotes de datos de forma lógica y eficiente para su tratamiento posterior de acuerdo al problema a resolver.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **25 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Realiza análisis exploratorios en datos teniendo en función del alcance del problema a resolver.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **25 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Desarrolla modelos en lenguaje Python dando solución al problema planteado.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **25 %** |
| **Total** | **4 resultados de aprendizaje** | **4 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **20 criterios de evaluación** oficiales (`RD 566/2024`).

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (20)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (25 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (25 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (25 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (25 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE1a) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>20</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se conocen y se importan las librerías usadas en ciencia de datos.</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se ha escrito código que permite leer datos de distintos orígenes (csv, xlsx, entre otros).</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se ha escrito código que permite exportar datos previamente leídos en ficheros de distinto formato (csv, xlsx, entre otros).</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se ha escrito código que permite acceder a bases de datos usando librerías de ciencia de datos.</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="16.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se manejan selecciones, actualizaciones, adiciones y eliminaciones de datos de una base de datos usando las librerías de Python aplicadas en ciencia de datos.</td><td class="num">16 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="16.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1f</td><td>Se han realizado pruebas intermedias de verificación.</td><td class="num">16 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se han analizado los datos leídos.</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se han deducido las operaciones para normalizar y estandarizar datos en Python.</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se ha escrito código que permite limpiar y estandarizar datos basándose en el problema que hay que resolver.</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="4.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se han aplicado intervalos en series de datos para realizar agrupaciones de forma coherente.</td><td class="num">17 %</td><td class="num">4,25 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="16.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2e</td><td>Se han identificado los datos a convertir de categóricos a numéricos.</td><td class="num">16 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="16.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2f</td><td>Se ha escrito código que modifica variables categóricas en variables cuantitativas en Python.</td><td class="num">16 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se ha resumido grandes cantidades de datos para toma decisiones.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se ha sido capaz de responder preguntas relevantes relativos a los datos.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se han reconocido patrones en los datos.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se ha escrito código en Python que permita conocer la correlación entre variables.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se ha analizado la relación entre una variable continua y una o más variables independientes mediante el ajuste de una ecuación lineal.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se ha modelado una relación no lineal entre variables independientes y dependientes.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se ha determinado correctamente la muestra en la que se ensayará el procedimiento a evaluar.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="25.00" data-peso-global="6.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se ha realizado una predicción y se ha comprobado su precisión y validez usando una muestra de datos válida.</td><td class="num">25 %</td><td class="num">6,25 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Pruebas prácticas individuales y supuestos técnicos evaluando los criterios oficiales del módulo | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, laboratorios reproducibles, informes técnicos y repositorios entregados en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento continuo en el aula de la metodología de trabajo, seguridad, depuración y rigor técnico | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Defensa técnica oral y demostración en vivo de los resultados, arquitecturas y evidencias generadas | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
