### Imports básicos:

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

### Mostrar plots en el notebook:
`%matplotlib inline`

### Pandas Data Structures:
**DataFrame** -> collection of Series
**Series** -> collection of scalars (básicamente, un array)

### Leer csv en un DataFrame:
`df = pd.read_csv('dataset.csv')`

### Renombrar columnas para un mejor uso:
```
BETTER_COLUMN_NAMES = {
    'NombreUno': 'nombre_uno',
    'Nombre_2': 'nombre_dos',
    'Nombre-Tres': 'nombre_tres',
}

df.rename(columns=BETTER_COLUMN_NAMES, inplace=True)
```

### Elegir la columna/serie que será el id:
`df.set_index('column_name', inplace=True)` 

### Ver los tipos de dato de cada columna
`df.dtypes`

### Rellenar los nulos de una columna con el promedio de dicha columna
`df['column_name'].fillna(df.column_name.mean(), inplace=True)`

### Rellenar los nulos de una columna con un valor específico
`df['column_name'].fillna('valor', inplace=True)`

### Descartar las filas donde haya algun nulo
`df.dropna(how='any')`

# Descripcion general de los datos

### Cantidad de filas y columnas
`df.shape`

### Primeras y ultimas filas
```
df.head(n)
df.tail(n)
```

### Indices:
`df.index`

### Columnas:
`df.columns`

### Pequeña estadistica de los datos:
`df.describe()`

### Cantidad de nulos en cada columna:
`df.isnull().sum()`

// ordenar los datos según una columna:
df.sort_values(by= 'column_name')

// copiar df
df2 = df.copy()

// seleccionar una unica columna (es decir, obtener una serie)
df.column_name
o
df['column_name']

// seleccionar filtrando por una condicion sobre una columna
df[df.column_name == 'algo']
df[df.column_name > numero]

df[df.column_name.isin(['value1', 'value2'])]

// setear valor en donde se cumpla condicion
df[df > 0] = 'valor'

// setear valor en una columna segun se cumpla una condicion en otra columna
df.loc[df.column1 == 'valor, 'column2'] = 'valor2'

-Estadisticas
// media de cada columna/serie
df.mean()
