# ChallengeAluraStore
Este es el primer challenge de ONE en la especialización de ciencia de datos.

# 📊 Análisis de Ventas 

Este proyecto realiza un análisis exploratorio de los datos de ventas de cuatro tiendas pertenecientes a una misma cadena. El propósito de este análisis es comparar el rendimiento de cada tienda a partir de diversas variables como los ingresos totales, las categorías de productos más vendidos, la calificación de los clientes, el costo promedio de envío y la ubicación geográfica de las compras. Con base en esta información, se busca generar recomendaciones estratégicas que permitan mejorar las decisiones comerciales y operativas.

La estructura del proyecto está organizada en una carpeta. El archivo principal contiene el análisis completo (analisis_tiendas.ipynb), mientras que en el archivo mapa_ventas.html se guarda el mapa interactivo generado con Plotly.

Durante el análisis se generaron diversos gráficos y visualizaciones. Por ejemplo, se construyó un gráfico de barras que muestra que la tienda 1 es la que más ingresos generó, superando los 1.150 millones, mientras que la tienda 4 obtuvo el ingreso más bajo. Se realizaron gráficos de torta por tienda para visualizar qué categorías dominan las ventas, donde se evidenció que los muebles lideran en todas ellas. 

También se construyeron gráficos de barras horizontales para identificar los cinco productos más y menos vendidos por tienda, lo cual permite evaluar el rendimiento de los artículos y tomar decisiones sobre el inventario. Además, se calculó la calificación promedio por tienda, destacándose la tienda 3 como la mejor valorada, y se compararon los costos de envío, siendo la tienda 4 la más económica. 

<img width="1322" height="1687" alt="output" src="https://github.com/user-attachments/assets/055a4f36-78bf-4bec-8da7-7f642a1141de" />

Finalmente, se generó un mapa interactivo con Plotly donde se muestran las ubicaciones de las ventas, permitiendo identificar zonas con alta concentración de compras y variaciones de precios.


Para ejecutar el proyecto, se necesita tener Python 3.7 o superior y las siguientes bibliotecas instaladas: pandas, matplotlib, seaborn y plotly. Se puede instalar los paquetes necesarios usando el comando "pip install pandas matplotlib seaborn plotly". Luego, abrir el archivo "analisis_tiendas.ipynb" en Jupyter Notebook, JupyterLab o Google Colab y ejecuta las celdas en orden. El análisis se carga automáticamente desde las fuentes públicas y al final se genera un archivo HTML con el mapa interactivo (mapa_ventas.html), el cual puedes abrir desde cualquier navegador.


