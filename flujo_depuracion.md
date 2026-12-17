FLUJO DEPURACIÓN

input: conjunto de datos estructurados con registros que indican individuos de análisis y columnas que indican variables recogidas para cada registro

0. PRELIMINARES Y CARGA DE DATOS Y FUNCIONES
   Si se trabaja en colab primero montar el drive (añadir ",force_remount=True" después de la ruta)
   Instalar paquetes:
   ``` python
   !pip install missingno
   !pip install feature_engine
   !pip install seaborn

# Carga de datos 
   import pandas as pd
   import numpy as np
   # pd.set_option("display.max_rows", None, "display.max_columns", None) (cuidado con datasets grandes)

# Lectura de datos
vinos = pd.read_csv(r'C:\Users\Guille\Documents\Material Minería de Datos 2025_26 Gr2\Datos\DatosVino.csv')
vinos.head()

  # Información del dataset
  vinos.info()
  vinos.describe()
  vinos.apply(plot)
  
   # Valores únicos
   vinos.nunique()
   
# Coeficiente de asimetría (mirar outliers)



   
   
