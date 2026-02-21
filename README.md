# Análisis de Ventas - Alura Store Latam

## Propósito del Análisis
El propósito de este proyecto es realizar un análisis exploratorio de los datos de ventas correspondientes a cuatro tiendas regionales en Latinoamérica. A través de este análisis, se busca evaluar el rendimiento financiero de cada tienda calculando los ingresos totales, comprender la distribución del volumen de ventas por categoría de producto y visualizar métricas de satisfacción del cliente, como la calificación promedio por región.

## Estructura del Proyecto y Organización
El proyecto está organizado de la siguiente manera:
* **`AluraStoreLatam.ipynb`**: Es el Jupyter Notebook principal que contiene el código en Python utilizado para la limpieza, exploración y visualización de los datos.

* **Carpeta de datos `base-de-datos-challenge1-latam/`**: Directorio que contiene los 4 conjuntos de datos en formato CSV que alimentan el análisis:
    * `tienda_1.csv`
    * `tienda_2.csv`
    * `tienda_3.csv`
    * `tienda_4.csv`

* **`README.md`**: Este documento que contiene la descripción del proyecto.

## Insights y Resultados Obtenidos
Durante el análisis de los datos se obtuvieron los siguientes hallazgos destacados:

* **Facturación por Tienda:** La **Tienda 1** se posiciona como la sucursal con mayor nivel de ingresos, alcanzando un total de $1,150,880,400.00. La tienda con menor recaudación es la Tienda 4, con $1,038,375,700.00.

* **Ventas por Categoría:** Al agrupar las transacciones, se descubrió que las categorías más populares en todas las sucursales son **Muebles** y **Electrónicos**. Tomando como ejemplo la Tienda 1, los "Muebles" lideran la demanda con 465 ventas, seguidos por "Electrónicos" con 448 ventas.

* **Calificaciones y Geografía:** El cruce de información geográfica indica que existen variaciones en la calificación media (escala del 1 al 5) dependiendo del lugar de compra. En la representación gráfica se compara el promedio específico de cada región contra la línea del promedio global para identificar áreas geográficas de mejora y éxito. 

## Instrucciones para Ejecutar el Notebook

Para reproducir este análisis en tu entorno local, sigue estos pasos en tu terminal o línea de comandos:

**1. Descargar el repositorio**
Clona este repositorio en tu máquina local o descarga el archivo `.zip` y extráelo.

```bash
git clone https://github.com/DiegoCastilloVasquez/Alura_Store_Latam.git
cd Alura_Store_Latam-main
```

**2. Crear un entorno virtual**
Es una buena práctica crear un entorno aislado para los proyectos de Python. Crea uno ejecutando:

```bash
python -m venv env
```

**3. Acceder al entorno virtual**
Activa el entorno virtual que acabas de crear. El comando depende de tu sistema operativo:

* **En Windows:**
```bash
.\env\Scripts\activate
```

* **En macOS y Linux:**
```bash
source env/bin/activate
```

**4. Instalar las dependencias**
Con el entorno virtual activado, instala las bibliotecas necesarias para ejecutar el análisis (incluyendo Jupyter):

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**5. Abrir Jupyter Notebook y ejecutar los resultados**
Inicia el servidor de Jupyter:

```bash
jupyter notebook
```

Esto abrirá una pestaña en tu navegador web. Desde allí:

* Haz clic en el archivo `AluraStoreLatam.ipynb` para abrirlo.
* Ve al menú superior y selecciona **Run > Run All Cells** (o "Cell > Run All" dependiendo de tu versión) para ejecutar todo el código.
* Desplázate por el documento para ver los datos limpios, los cálculos y los gráficos resultantes.