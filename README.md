# Debates Generales de la ONU

Este reporte explica el proceso llevado a cabo en el notebook para el análisis de un conjunto de datos de los debates generales de las Naciones Unidas. El objetivo principal del notebook es realizar una exploración y limpieza inicial de los datos, estableciendo las bases para el análisis de texto, como la eliminación de palabras de alta frecuencia.

## Librerías Utilizadas
- Pandas: Es la librería principal empleada para cargar, manipular y analizar los datos. Su estructura de datos principal, el DataFrame, es ideal para manejar datos tabulares como los de este caso.

- NumPy: Aunque no se usa de forma explícita en las celdas mostradas, es una dependencia fundamental de Pandas. Proporciona soporte para arreglos y matrices multidimensionales, así como una gran colección de funciones matemáticas de alto nivel para operar con estos arreglos.
- Matplotlib: 
- ntlk:
- Seaborn:
- WordCloud:

## Proceso y Métodos Ocupados

- Carga y Exploración Inicial de Datos y importación de librerías.

- Carga de datos: Se utiliza el método pd.read_csv() para cargar el archivo un-general-debates-blueprint.csv en un DataFrame de Pandas llamado df. Se especifica que el separador es una coma (,) y que la primera fila corresponde a los encabezados (header=0).

- Visualización del DataFrame: Se muestra el contenido del DataFrame para una primera inspección. Se observa que contiene 7507 filas y 7 columnas: session, year, country, country_name, speaker, position y text.

## Análisis Exploratorio y Limpieza
- Se crea una nueva columna llamada Tamanio utilizando df['text'].str.len(). Esta columna almacena la longitud (número de caracteres) de cada discurso en la columna text. Esto es importante para entender la magnitud de los textos a analizar.

- Se emplea df.describe(include='O').T para obtener un resumen estadístico de las columnas de tipo objeto (texto). Este método muestra la cantidad de registros (count), valores únicos (unique), el valor más frecuente (top) y su frecuencia (freq). Esto permite identificar rápidamente la distribución y las características de los datos categóricos.

- Se utiliza df.isna() para generar un DataFrame de valores booleanos, donde True indica la presencia de un valor nulo. Posteriormente, con df.isna().sum(), se cuenta el total de valores nulos por columna. Se detecta que la columna speaker tiene 27 valores nulos y position tiene 3005.

- Se rellena los valores nulos para evitar problemas en análisis futuros. Se utiliza df['speaker'].fillna('unknown', inplace=True) para reemplazar los valores nulos en la columna speaker por la cadena de texto 'unknown'. El parámetro inplace=True asegura que la modificación se realice directamente sobre el DataFrame df.



