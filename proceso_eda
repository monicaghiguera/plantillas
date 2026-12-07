# Proceso de EDA (Análisis Exploratorio de Datos)

Checklist de qué hacer y por qué. El código está en `snippets.md`.

# Proceso de EDA — Python / pandas

**Sirve para:**
- Datos tabulares (filas x columnas) en CSV, Excel o Parquet.
- Hay una o varias tablas relacionadas por IDs.
- Hacer un análisis descriptivo/exploratorio (responder preguntas con datos).
- Trabajo en Jupyter con Python + pandas.

**NO sirve (o solo en parte):**
- Datos no tabulares (imágenes, texto libre, audio, series temporales complejas).
- SQL / NoSQL / R / Excel puro → el concepto vale, la mecánica no.
- Modelado de ML (predicción, clasificación, clustering) → eso va después del EDA.
- Big data (Spark, BigQuery, millones de filas que no caben en memoria).
- Producción / pipelines automáticos.

---

## 0. Antes de tocar código
- [ ] ¿Cuál es el problema de negocio? Escribir 2-3 preguntas que quiero responder.
- [ ] Buscar el diccionario de datos (README, PDF, Kaggle "About"). Si no hay, lo construyo yo.
- [ ] ¿Qué tablas hay? ¿Qué representa cada una?

## 1. Carga de datos
- [ ] Leer cada tabla con `pd.read_csv`.
- [ ] Comprobar `shape` de cada una (filas x columnas).
- [ ] Comprobar que no están vacías ni tienen errores de lectura.
- [ ] Ver 5 primeras filas de cada tabla (`head`).
- [ ] Anotar en Markdown: tamaño y pinta general.

## 2. Entender las tablas (profiling)
Para cada tabla:
- [ ] ¿Qué es una fila? (grano) → ejemplo: "una fila = un pedido"
- [ ] ¿Qué columna es la clave? (`is_unique`)
- [ ] Clasificar cada columna:
  - IDs (`*_id`) → identificadores, no se analizan
  - Fechas → convertir a datetime si están como texto
  - Categorías → pocos valores únicos, repetidos
  - Métricas → números con sentido (precio, cantidad)
  - Texto libre → nombres, direcciones
- [ ] ¿Hay columnas con un solo valor? (constantes → descartar)
- [ ] ¿Hay columnas casi vacías (>80% nulos)? (candidatas a descartar)
- [ ] Anotar en Markdown el diccionario de datos.

## 3. Calidad de datos (solo mirar, sin limpiar aún)
- [ ] Nulos por columna. ¿Son esperables o problema?
- [ ] Duplicados. ¿Son reales o legítimos?
- [ ] Tipos incorrectos (fecha como object, número como object).
- [ ] Valores imposibles (precio negativo, edad 200, fechas futuras).
- [ ] Outliers: mirar `describe` y detectar mín/máx raros.
- [ ] Anotar en Markdown: qué limpiar y qué dejar.

## 4. Validar relaciones entre tablas
Para cada par que comparte un `*_id`:
- [ ] ¿Qué columna las une?
- [ ] ¿Todos los IDs de la hija están en la padre? (`issubset`)
  - Si False → huérfanos. Verlos con merge + `indicator`.
- [ ] ¿La clave es única en la padre? (`is_unique`)
  - Si False → el merge duplicará filas.
- [ ] ¿1:1 o 1:N? (`groupby().size()`)
- [ ] Anotar en Markdown: relación, huérfanos, cardinalidad.

## 5. Limpieza
- [ ] Convertir fechas a datetime.
- [ ] Decidir nulos: dejar / imputar / borrar (justificar en Markdown).
- [ ] Decidir duplicados: borrar / dejar (justificar).
- [ ] Corregir tipos.
- [ ] Descartar columnas inútiles (constantes, casi vacías sin valor).
- [ ] Verificar resultado: `shape` antes y después, `info` después.
- [ ] Guardar el dataframe limpio (`to_parquet` o `to_csv`) para no repetir.
- [ ] Anotar en Markdown: qué cambió y por qué.

## 6. Merges (construir la tabla de análisis)
- [ ] Unir solo las tablas que necesito para responder mis preguntas.
- [ ] Usar `how="left"` con cuidado (puede meter NaN).
- [ ] Verificar `shape` antes y después del merge (¿se duplicaron filas?).
- [ ] Usar `indicator` para saber cuántas filas no encontraron match.
- [ ] Anotar en Markdown: qué merges y qué resultado.

## 7. Análisis
- [ ] Univariante: distribución de cada variable importante.
- [ ] Bivariante: relaciones entre variables (groupby, correlaciones).
- [ ] Responder las preguntas de negocio del paso 0.
- [ ] Cada gráfico/tabla: ¿qué me dice? Anotar en Markdown.

## 8. Conclusiones
- [ ] Resumen de hallazgos principales.
- [ ] Limitaciones de los datos.
- [ ] Próximos pasos / qué haría con más tiempo.
- [ ] Actualizar el README del repo con: problema, datos, método, conclusiones.

## 9. (Opcional) Si el proyecto pide modelar
- Feature engineering: crear variables nuevas.
- Train/test split.
- Modelo + evaluación.
- Esto ya es ML, no EDA.
---

## Reglas transversales (siempre)
- Documentar en Markdown **al final de cada paso**, no al final del proyecto.
- Ejecutar de arriba a abajo (`Restart & Run All`) antes de entregar.
- Si un paso no aporta, quitarlo. Si falta uno, añadirlo.
- Este documento es **vivo**: se actualiza con cada proyecto.
