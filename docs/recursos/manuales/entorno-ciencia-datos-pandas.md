# Entorno de análisis de datos en Python con uv, pandas, SQLite y scikit-learn

## Instalación rápida con `uv`

```bash
uv init lab-datos-5101 --python 3.13
cd lab-datos-5101
uv add numpy pandas openpyxl pyarrow matplotlib seaborn scikit-learn
```

## Flujo de verificación intermedia en pandas

```python
import pandas as pd

def validar_df(df: pd.DataFrame, cols_req: list[str]) -> None:
    assert not df.empty, "DataFrame vacío"
    faltan = set(cols_req) - set(df.columns)
    assert not faltan, f"Faltan columnas: {faltan}"
    print(f"OK: {len(df)} filas, nulos totales={int(df.isna().sum().sum())}")
```

[&larr; Volver a Manuales prácticos](index.md)
