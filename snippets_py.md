# Chuleta de sintaxis — pandas

Busca por tarea con Ctrl+F. El "qué y por qué" está en `proceso_eda.md`.

## Índice
Imports · Cargar · Primer vistazo · Columnas · Filtros · Nulos · Duplicados ·
Tipos · Fechas · Texto · Crear columnas · Ordenar · Groupby · Merge · Concat ·
Pivot · Binning · Únicos · Correlaciones · Validar relaciones · Guardar ·
Diagnóstico · Errores · Patrones

---

## Imports y ajustes
```python
import pandas as pd
import numpy as np

pd.set_option("display.max_columns", None)
pd.set_option("display.max_rows", 100)
pd.set_option("display.float_format", lambda x: f"{x:,.2f}")
```

## Cargar datos
```python
df = pd.read_csv("ruta/archivo.csv")
df = pd.read_csv("ruta/archivo.csv", sep=";")              # separador ;
df = pd.read_csv("ruta/archivo.csv", encoding="latin-1")   # acentos raros
df = pd.read_csv("ruta/archivo.csv", parse_dates=["fecha"])# fechas de golpe
df = pd.read_excel("ruta/archivo.xlsx")
df = pd.read_parquet("ruta/archivo.parquet")               # más rápido
```

## Primer vistazo
```python
df.shape                       # (filas, columnas)
df.head()                      # 5 primeras
df.sample(5, random_state=42)  # 5 aleatorias
df.columns.tolist()            # nombres de columnas
df.dtypes                      # tipos
df.info(verbose=True)          # tipos + nulos + memoria (todas las cols)
df.describe(include="all")     # num + categóricas
df.describe(include="number")  # solo numéricas
df.describe(include="object")  # solo categóricas
df.nunique()                   # únicos por columna
df.memory_usage(deep=True).sum() / 1e6   # MB
```

## Columnas (selección, renombrar, borrar)
```python
df["col"]                       # una columna (Series)
df[["col1", "col2"]]            # varias (DataFrame)
df["col con espacio"]           # OJO: con espacios, siempre corchetes
df.select_dtypes("number")      # solo numéricas
df.select_dtypes("object")      # solo texto
df.filter(like="id")            # columnas que contienen "id"
df.filter(regex="^order")       # columnas que empiezan por "order"

df.rename(columns={"viejo": "nuevo"})
df.rename(columns=str.lower)    # todo a minúsculas
df.columns = df.columns.str.strip().str.lower()   # limpiar nombres
df.drop(columns=["col1", "col2"])
```

## Filtros y selección de filas
```python
df[df["col"] > 10]
df[(df["a"] > 1) & (df["b"] == "x")]        # AND
df[(df["a"] > 1) | (df["b"] == "x")]        # OR
df[df["col"].isin(["a", "b"])]              # dentro de lista
df[df["col"].between(1, 10)]                # entre valores
df[~df["col"].isin(["a"])]                  # negación
df.query("col > 10 and otra == 'x'")        # legible, en una línea

df.loc[0]                                    # fila por etiqueta
df.iloc[0]                                   # fila por posición
df.loc[df["col"] > 10, ["col1", "col2"]]    # filas + columnas
```

## Nulos
```python
df.isnull().sum()                              # nulos por columna
df.isnull().sum().sort_values(ascending=False)
df.isnull().mean() * 100                       # % de nulos
df[df["col"].isnull()]                         # filas con nulo en col
df.dropna(subset=["col"])                      # borrar filas con nulo en col
df.dropna(axis=1, thresh=len(df)*0.8)          # borrar cols con <20% datos
df["col"].fillna(0)                            # imputar con 0
df["col"].fillna(df["col"].median())           # con mediana
df["col"].fillna(df["col"].mode()[0])          # con moda
df["col"].fillna("unknown")                    # categoría
df["col"].ffill()                              # arrastrar último valor válido
df["col"].bfill()                              # arrastrar siguiente
df["col"].interpolate()                        # interpolar (series temporales)
```

## Duplicados
```python
df.duplicated().sum()
df[df.duplicated()]                            # ver duplicados (excepto el 1º)
df[df.duplicated(keep=False)]                  # ver todos
df.drop_duplicates()
df.duplicated(subset=["col1", "col2"]).sum()   # duplicados por columnas
```

## Valores imposibles
```python
(df["col"] < 0).sum()                                    # negativos
(df["col"] == 0).sum()                                   # ceros
(df["col"] > 100).sum()                                  # fuera de rango
(pd.to_datetime(df["fecha"]) > pd.Timestamp.today()).sum()  # futuras

df[df["col"] < 0]                                        # ver las filas
```

## Outliers (mirar, no borrar)
```python
df["col"].describe()                                     # min, cuartiles, max
df["col"].quantile([0.01, 0.99])                         # percentiles 1% y 99%
df[df["col"] > df["col"].quantile(0.99)]                 # ver el 1% superior
df["col"].clip(0, limite)                                # recortar (si decides)
```

## Tipos y conversiones
```python
df["col"].astype(int)
df["col"].astype(float)
df["col"].astype(str)
df["col"].astype("category")                   # ahorra memoria si hay pocos únicos
df.astype({"col1": "int", "col2": "float"})    # varias a la vez

pd.to_datetime(df["col"])
pd.to_datetime(df["col"], errors="coerce")     # NaT si falla
pd.to_numeric(df["col"], errors="coerce")      # NaN si falla

df["col"].replace({"viejo": "nuevo"})          # reemplazar valores
df["col"].clip(0, 100)                         # recortar outliers a [0, 100]
```

## Fechas
```python
df["fecha"] = pd.to_datetime(df["fecha"])
df["fecha"].dt.year
df["fecha"].dt.month
df["fecha"].dt.day
df["fecha"].dt.dayofweek        # 0=lunes, 6=domingo
df["fecha"].dt.hour
df["fecha"].dt.date             # solo la fecha (sin hora)
df["fecha"].dt.normalize()      # truncar hora a 00:00

(df["fecha2"] - df["fecha1"]).dt.days            # días entre fechas
(df["fecha2"] - df["fecha1"]).dt.total_seconds()/3600  # horas
df["fecha"].max() - df["fecha"].min()            # rango temporal
```

## Texto
```python
df["col"].str.len()
df["col"].str.upper()
df["col"].str.lower()
df["col"].str.strip()                          # quitar espacios
df["col"].str.replace("a", "b")
df["col"].str.contains("texto", na=False)      # True/False
df["col"].str.startswith("a")
df["col"].str.endswith("a")
df["col"].str.split(" ").str[0]                # primera palabra
df["col"].str.extract(r"(\d+)")                # extraer con regex
df["col"].str.zfill(5)                         # rellenar con ceros a la izq
```

## Crear y modificar columnas
```python
df["nueva"] = 0
df["nueva"] = df["a"] + df["b"]
df["nueva"] = df["a"] / df["b"]
df["nueva"] = df["a"].where(df["a"] > 0, 0)    # 0 si no cumple
df["nueva"] = np.where(df["a"] > 10, "alto", "bajo")   # if/else

df.assign(nueva=lambda d: d["a"] + d["b"])     # crear sin mutar

# apply / map (últimos recursos; si puedes, vectoriza)
df["col"].map({"a": 1, "b": 2})                # sustituir por diccionario
df["col"].apply(lambda x: x * 2)               # función a cada valor
df.apply(lambda row: row["a"] + row["b"], axis=1)  # fila a fila (lento)
```

## Ordenar
```python
df.sort_values("col")
df.sort_values("col", ascending=False)
df.sort_values(["col1", "col2"])
df.nlargest(10, "col")
df.nsmallest(10, "col")
df.sort_index()
```

## Groupby y agregaciones
```python
df.groupby("col").size()
df.groupby("col", as_index=False)["num"].sum()          # mantiene col como columna
df.groupby("col")["num"].mean()
df.groupby("col").agg({"num": "mean", "otro": "sum"})
df.groupby("col").agg(
    total=("num", "sum"),
    media=("num", "mean"),
    n=("num", "count")
)
df.groupby(["col1", "col2"])["num"].sum()
df.groupby("col")["num"].describe()
df.groupby("col")["num"].transform("mean")             # media "repetida" en cada fila
df.groupby("col")["num"].cumsum()                      # acumulado por grupo
df.groupby("col")["num"].shift(1)                      # valor anterior del grupo
df.groupby("col").head(3)                              # top 3 filas por grupo

# Reset index (casi siempre lo necesitas después de groupby)
df.groupby("col").size().reset_index(name="n")
```

## Merge (unir tablas)
```python
a.merge(b, on="id", how="left")                          # left join
a.merge(b, on="id", how="inner")                         # inner join
a.merge(b, on="id", how="right")
a.merge(b, on="id", how="outer")
a.merge(b, on="id", how="cross")                         # producto cartesiano
a.merge(b, left_on="id_a", right_on="id_b")              # columnas con distinto nombre
a.merge(b, on="id", suffixes=("_a", "_b"))               # columnas repetidas

# Con control
a.merge(b, on="id", how="left", indicator=True)["_merge"].value_counts()
a.merge(b, on="id", validate="one_to_many")              # falla si no es 1:N

# Ver shape antes y después
print("antes:", a.shape)
r = a.merge(b, on="id", how="left")
print("después:", r.shape)                               # ¿se duplicaron filas?
```

## Concatenar
```python
pd.concat([df1, df2], ignore_index=True)                 # apilar filas
pd.concat([df1, df2], axis=1)                            # pegar columnas
pd.concat([df1, df2], keys=["a", "b"])                   # con etiqueta de origen
```

## Pivot y crosstab
```python
df.pivot_table(index="col1", columns="col2", values="num", aggfunc="sum")
df.pivot_table(index="col", values="num", aggfunc=["mean", "count"])

# Crosstab: tabla de contingencia de dos categóricas
pd.crosstab(df["col1"], df["col2"])
pd.crosstab(df["col1"], df["col2"], normalize="index")   # proporciones por fila
```

## Binning (agrupar en rangos)
```python
pd.cut(df["num"], bins=[0, 10, 50, 100])                 # rangos fijos
pd.cut(df["num"], bins=5)                                # 5 rangos iguales
pd.qcut(df["num"], q=4)                                  # cuartiles (mismo nº filas)
df["grupo"] = pd.cut(df["num"], bins=[0, 10, 50, 100], labels=["bajo", "medio", "alto"])
```

## Valores únicos y frecuencias
```python
df["col"].unique()
df["col"].nunique()
df["col"].value_counts()
df["col"].value_counts(normalize=True)                   # proporción
df["col"].value_counts().head(10)
df[["col1", "col2"]].value_counts()                      # combinaciones
```

## Correlaciones (bivariante numérico)
```python
df.corr(numeric_only=True)                               # matriz
df[["a", "b"]].corr()
df["a"].corr(df["b"])
```

## Validar relaciones entre tablas
```python
# ¿Todos los IDs de la hija están en la padre?
set(hija[col]).issubset(set(padre[col]))                 # True/False

# Huérfanos
huerfanos = set(hija[col]) - set(padre[col])
len(huerfanos)
list(huerfanos)[:5]

# Detalle con merge + indicator
tmp = hija.merge(padre[[col]], on=col, how="left", indicator=True)
tmp["_merge"].value_counts()                             # both / left_only
tmp[tmp["_merge"] == "left_only"]                        # ver huérfanos

# ¿Clave única?
df[col].is_unique
## Detectar claves (columnas únicas)

```python
# Una columna concreta
df[col].is_unique                    # True/False

# Comprobar todas las columnas *_id de todas las tablas
for nombre, df in tablas.items():
    print(nombre)
    for col in df.columns:
        if col.endswith("_id"):
            print(f"  {col}: is_unique={df[col].is_unique}, "
                  f"únicos={df[col].nunique()}, filas={len(df)}")
    print()

# Todas las columnas de una tabla (no solo las *_id)
for col in df.columns:
    print(f"{col}: is_unique={df[col].is_unique}, únicos={df[col].nunique()}")

# Clave compuesta (varias columnas juntas)
df.duplicated(subset=["order_id", "order_item_id"]).sum() == 0   # True si es única
df.groupby(["order_id", "order_item_id"]).size().max() == 1     # True si es única

## Qué hace cada cosa

- **`df[col].is_unique`** → ¿esta columna no tiene repetidos?
- **El bucle con `endswith("_id")`** → recorre todas las tablas y te dice qué IDs son clave.
- **`df.duplicated(subset=[...])`** → para claves compuestas (varias columnas juntas).

# Cardinalidad
df.groupby(col).size().describe()
```

## Guardar
```python
df.to_csv("salida.csv", index=False)
df.to_parquet("salida.parquet", index=False)             # más rápido y ligero
df.to_excel("salida.xlsx", index=False)
```

## Diagnóstico
```python
%who                                                    # variables definidas
%whos                                                   # con tipo y tamaño
%timeit df.groupby("col").size()                        # medir tiempo
```

## Errores típicos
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

# TypeError: comparison between incompatible types
# → mezcla str y float, convertir antes
df["col"].dtype

# AttributeError: Can only use .dt with datetime
# → primero to_datetime
df["col"] = pd.to_datetime(df["col"])

# SettingWithCopyWarning → usar .copy()
df2 = df[df["col"] > 0].copy()
```

## Patrones comunes (recetas)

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

### Renombrar todas las columnas a minúsculas y sin espacios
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

### Media móvil (series temporales)
```python
df.sort_values("fecha")["num"].rolling(window=7).mean()
```
