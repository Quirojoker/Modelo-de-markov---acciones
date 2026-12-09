Modelado Bursátil con Cadenas de Markov

Análisis estocástico mediante una Cadena de Markov en Tiempo Discreto sobre los precios históricos diarios de una acción (datos_G3.csv, 301 registros).

📌 Resumen del Desarrollo

1. Matriz de Transición (50%): Clasificación de los cambios diarios en tres estados (Disminución, Sin cambios y Aumento) para obtener las probabilidades de transición día a día.

2. Proyección a Dos Semanas (25%): Evaluación a 10 días desde cada estado inicial. En todos los casos el estado más probable es Disminución (~41.5%), evidenciando pérdida de memoria del estado inicial.

3. Simulación de Precio a 11 Días (25%): Partiendo de $18.50 USD en disminución (-3% por caída / +2% por subida), la trayectoria más probable desciende hasta $13.23 USD con una verosimilitud de 5.05%.

4. 📂 Archivos

datos_G3.csv: Datos históricos de precios.

taller_markov.ipynb: Código fuente del análisis.
