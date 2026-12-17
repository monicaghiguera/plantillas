# Chuleta de sintaxis — Python / pandas (por proceso)

Sigue el mismo orden que `proceso_eda.md`. Busca con Ctrl+F el paso que necesites.

**Lenguaje:** Python 3 + pandas. Todo el código es pandas. No aplica a SQL/R.

## Índice
0. Imports y ajustes
1. Carga de datos
2. Primer vistazo
3. Entender tablas
4. Calidad de datos
5. Relaciones entre tablas
6. Limpieza
7. Merges
8. Análisis
9. Guardar
10. Errores típicos
11. Patrones comunes

---

## 0. Imports y ajustes
```python
import pandas as pd
import numpy as np

pd.set_option("display.max_columns", None)
pd.set_option("display.max_rows", 100)
pd.set_option("display.float_format", lambda x: f"{x:,.2f}")
```

## 1. Carga de datos
```python
df = pd.read_csv("ruta/archivo.csv")
df = pd.read_csv("ruta/archivo.csv", sep=";")
df = pd.read_csv("ruta/archivo.csv", encoding="latin-1")
df = pd.read_csv("ruta/archivo.csv", parse_dates=["fecha"])
df = pd.read_excel("ruta/archivo.xlsx")
df = pd.read_parquet("ruta/archivo.parquet")

# Varias tablas en un diccionario
tablas = {
    "nombre1": pd.read_csv("ruta1.csv"),
    "nombre2": pd.read_csv("ruta2.csv"),
}
```

## 2. Primer vistazo
```python
df.shape
df.head()
df.sample(5, random_state=42)
df.columns.tolist()
df.dtypes
df.info(verbose=True)
df.describe(include="all")
df.nunique()
df.memory_usage(deep=True).sum() / 1e6

# De todas las tablas de golpe
for nombre, df in tablas.items():
    print(nombre, df.shape)
```

## 3. Entender tablas

### 3.1 Clasificar columnas
```python
# Ver nombre, tipo y únicos de cada columna
for col in df.columns:
    print(f"{col}: dtype={df[col].dtype}, únicos={df[col].nunique()}, nulos={df[col].isnull().sum()}")

# Solo numéricas / solo texto
df.select_dtypes("number")
df.select_dtypes("object")
```

### 3.2 Detectar claves (is_unique)
```python
df[col].is_unique

# Todas las columnas *_id de todas las tablas
for nombre, df in tablas.items():
    print(nombre)
    for col in df.columns:
        if col.endswith("_id"):
            print(f"  {col}: is_unique={df[col].is_unique}, únicos={df[col].nunique()}, filas={len(df)}")
    print()

# Clave compuesta
df.duplicated(subset=["col1", "col2"]).sum() == 0
```

### 3.3 Constantes (nunique == 1)
```python
for nombre, df in tablas.items():
    constantes = [col for col in df.columns if df[col].nunique() == 1]
    if constantes:
        print(f"{nombre}: {constantes}")
```

### 3.4 Casi vacías (>80% nulos)
```python
for nombre, df in tablas.items():
    casi_vacias = df.columns[df.isnull().mean() > 0.8].tolist()
    if casi_vacias:
        print(f"{nombre}:")
        for col in casi_vacias:
            print(f"  {col}: {df[col].isnull().mean()*100:.1f}% nulos")
```

## 4. Calidad de datos

### 4.1 Nulos
```python
df["col"] = df["col"].fillna(0)
df["col"] = df["col"].fillna(df["col"].median())
df["col"] = df["col"].fillna(df["col"].mode()[0])
df["col"] = df["col"].fillna("unknown")
```

### 4.2 Duplicados
```python
df.duplicated().sum()
df[df.duplicated()]
df[df.duplicated(keep=False)]
df.duplicated(subset=["col1", "col2"]).sum()
```

### 4.3 Valores imposibles
```python
(df["col"] < 0).sum()                                    # negativos
(df["col"] == 0).sum()                                   # ceros
(df["col"] > 1000).sum()                                 # fuera de rango
(pd.to_datetime(df["fecha"], errors="coerce") > pd.Timestamp.today()).sum()  # futuras

# Ver las filas
df[df["col"] < 0]
df[df["col"] > 1000]

# Varias a la vez, solo numéricas
num = df.select_dtypes("number")
pd.DataFrame({
    "min": num.min(),
    "max": num.max(),
    "negativos": (num < 0).sum(),
    "ceros": (num == 0).sum(),
})
```

### 4.4 Outliers (mirar, no borrar)
```python
df["col"].describe()
df["col"].quantile([0.01, 0.99])
df[df["col"] > df["col"].quantile(0.99)]

# Resumen de todas las numéricas
num = df.select_dtypes("number")
pd.DataFrame({
    "min": num.min(),
    "p01": num.quantile(0.01),
    "p99": num.quantile(0.99),
    "max": num.max(),
})
```

## 5. Relaciones entre tablas

### 5.1 issubset (¿hay huérfanos?)
```python
set(hija[col]).issubset(set(padre[col]))                 # True/False

huerfanos = set(hija[col]) - set(padre[col])
len(huerfanos)
list(huerfanos)[:5]
```

### 5.2 Merge + indicator (detalle de huérfanos)
```python
tmp = hija.merge(padre[[col]], on=col, how="left", indicator=True)
tmp["_merge"].value_counts()                             # both / left_only
tmp[tmp["_merge"] == "left_only"]                        # ver huérfanos
```

### 5.3 Cardinalidad (1:1 o 1:N)
```python
df.groupby(col).size().describe()
df.groupby(col).size().value_counts().head()
```

### 5.4 Bucle completo (todas las relaciones)
```python
for hija, col_hija, padre, col_padre in [
    # ("tabla_hija", "col_hija", "tabla_padre", "col_padre"),
]:
    a = set(tablas[hija][col_hija])
    b = set(tablas[padre][col_padre])
    print(f"{hija}.{col_hija} → {padre}.{col_padre}: {a.issubset(b)}")
```

## 6. Limpieza

### 6.1 Convertir tipos y fechas
```python
df["col"].astype(int)
df["col"].astype(float)
df["col"].astype("category")

pd.to_datetime(df["col"])
pd.to_datetime(df["col"], errors="coerce")
pd.to_numeric(df["col"], errors="coerce")

df = df.astype({"col1": "int", "col2": "float"})
```

### 6.2 Tratar nulos
```python
df.dropna(subset=["col"])
df.dropna(axis=1, thresh=len(df)*0.8)
df["col"].fillna(0)
df["col"].fillna(df["col"].median())
df["col"].fillna(df["col"].mode()[0])
df["col"].fillna("unknown")
df["col"].ffill()
df["col"].interpolate()
```

### 6.3 Duplicados
```python
df.drop_duplicates()
df.drop_duplicates(subset=["col1", "col2"])
```

### 6.4 Descartar columnas
```python
df.drop(columns=["col1", "col2"])
df = df.drop(columns=["col1", "col2"])
```

### 6.5 Recortar outliers (si decides)
```python
df["col"].clip(0, 1000)
df["col"].clip(lower=df["col"].quantile(0.01), upper=df["col"].quantile(0.99))
```

### 6.6 Verificar resultado
```python
print("antes:", df.shape)
print("después:", df.shape)
df.info()
df.isnull().sum()
```

### 6.7 Guardar el limpio
```python
df.to_parquet("limpio.parquet", index=False)
```

## 7. Merges

### 7.1 Básico
```python
a.merge(b, on="id", how="left")
a.merge(b, on="id", how="inner")
a.merge(b, on="id", how="right")
a.merge(b, on="id", how="outer")
a.merge(b, left_on="id_a", right_on="id_b")
a.merge(b, on="id", suffixes=("_a", "_b"))
```

### 7.2 Con control
```python
a.merge(b, on="id", how="left", indicator=True)["_merge"].value_counts()
a.merge(b, on="id", validate="one_to_many")

print("antes:", a.shape)
r = a.merge(b, on="id", how="left")
print("después:", r.shape)
```

### 7.3 Concatenar
```python
pd.concat([df1, df2], ignore_index=True)
pd.concat([df1, df2], axis=1)
```

## 8. Análisis

### 8.1 Groupby / agg
```python
df.groupby("col").size()
df.groupby("col", as_index=False)["num"].sum()
df.groupby("col")["num"].mean()
df.groupby("col").agg({"num": "mean", "otro": "sum"})
df.groupby("col").agg(
    total=("num", "sum"),
    media=("num", "mean"),
    n=("num", "count")
)
df.groupby(["col1", "col2"])["num"].sum()
df.groupby("col")["num"].describe()
df.groupby("col")["num"].transform("mean")
df.groupby("col").head(3)
df.groupby("col").size().reset_index(name="n")
```

### 8.2 Pivot / crosstab
```python
df.pivot_table(index="col1", columns="col2", values="num", aggfunc="sum")
pd.crosstab(df["col1"], df["col2"])
pd.crosstab(df["col1"], df["col2"], normalize="index")
```

### 8.3 Correlaciones
```python
df.corr(numeric_only=True)
df[["a", "b"]].corr()
df["a"].corr(df["b"])
```

### 8.4 Únicos y frecuencias
```python
df["col"].unique()
df["col"].nunique()
df["col"].value_counts()
df["col"].value_counts(normalize=True)
df["col"].value_counts().head(10)
```

### 8.5 Filtros y query
```python
df[df["col"] > 10]
df[(df["a"] > 1) & (df["b"] == "x")]
df[df["col"].isin(["a", "b"])]
df[df["col"].between(1, 10)]
df.query("col > 10 and otra == 'x'")
```

### 8.6 Ordenar y top N
```python
df.sort_values("col", ascending=False)
df.nlargest(10, "col")
df.nsmallest(10, "col")
df.sort_values("num", ascending=False).groupby("col").head(3)
```

### 8.7 Fechas (análisis temporal)
```python
df["fecha"].dt.year
df["fecha"].dt.month
df["fecha"].dt.dayofweek
(df["fecha2"] - df["fecha1"]).dt.days
df.sort_values("fecha")["num"].rolling(window=7).mean()
```

### 8.8 Texto
```python
df["col"].str.len()
df["col"].str.upper()
df["col"].str.contains("texto", na=False)
df["col"].str.split(" ").str[0]
df["col"].str.extract(r"(\d+)")
```

### 8.9 Binning
```python
pd.cut(df["num"], bins=[0, 10, 50, 100])
pd.qcut(df["num"], q=4)
df["grupo"] = pd.cut(df["num"], bins=[0, 10, 50, 100], labels=["bajo", "medio", "alto"])
```

## 9. Guardar
```python
df.to_csv("salida.csv", index=False)
df.to_parquet("salida.parquet", index=False)
df.to_excel("salida.xlsx", index=False)
```

## 10. Errores típicos
```python
# FileNotFoundError → comprobar ruta
import os
print(os.getcwd())
print(os.listdir())

# NameError → variable no existe, ejecutar celda de carga
%who

# KeyError → columna no existe, comprobar nombre
df.columns.tolist()

# ValueError: could not convert → tipo incorrecto
df["col"].dtype
df["col"].head()

# TypeError: comparison between incompatible types → mezcla str y float
df["col"].dtype

# AttributeError: Can only use .dt with datetime → primero to_datetime
df["col"] = pd.to_datetime(df["col"])

# SettingWithCopyWarning → usar .copy()
df2 = df[df["col"] > 0].copy()
```

## 11. Patrones comunes (recetas)

### Top N por grupo
```python
df.sort_values("num", ascending=False).groupby("col").head(3)
```

### % de nulos por columna, solo las que tienen
```python
(df.isnull().mean() * 100).sort_values(ascending=False).loc[lambda s: s > 0]
```

### Días entre dos fechas
```python
df["dias"] = (df["fecha2"] - df["fecha1"]).dt.days
```

### Filtrar por múltiples condiciones
```python
df.query("estado == 'delivered' and precio > 100")
```

### Cambiar tipos de varias columnas a la vez
```python
df = df.astype({"col1": "int", "col2": "float"})
```

### Renombrar columnas a minúsculas sin espacios
```python
df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
```

### Proporción por grupo
```python
df["col"].value_counts(normalize=True)
df.groupby("grupo")["cat"].value_counts(normalize=True)
```

### Columna con valor del grupo (sin perder filas)
```python
df["media_grupo"] = df.groupby("col")["num"].transform("mean")
```

### Resumen de calidad de todas las numéricas
```python
num = df.select_dtypes("number")
pd.DataFrame({
    "min": num.min(),
    "p99": num.quantile(0.99),
    "max": num.max(),
    "negativos": (num < 0).sum(),
    "ceros": (num == 0).sum(),
})
```
