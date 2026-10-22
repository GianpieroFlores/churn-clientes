# Predicción de abandono de clientes (Churn)

Proyecto universitario de análisis de datos y aprendizaje automático orientado a predecir el abandono de clientes de una empresa de telecomunicaciones.

Se utiliza el dataset Telco Customer Churn para analizar las características de los clientes e identificar patrones relacionados con la cancelación de servicios.

## Funcionalidades

- Limpieza y preparación de datos para su análisis.
- Análisis exploratorio mediante gráficos y visualizaciones.
- Entrenamiento de modelos de Árbol de Decisión y Random Forest.
- Evaluación de modelos utilizando Accuracy, Precision, Recall, F1-Score y ROC-AUC.
- Selección de características y optimización de hiperparámetros.

## Tecnologías utilizadas

- **Python:** procesamiento y análisis de datos.
- **Pandas y NumPy:** manipulación de datos.
- **Matplotlib y Seaborn:** visualización de información.
- **Scikit-learn:** entrenamiento y evaluación de modelos.
- **Google Colab:** desarrollo y ejecución del notebook.

## Resultados

En las ejecuciones registradas en el notebook se obtuvieron los siguientes resultados:

| Modelo | Accuracy |
|---|---|
| Árbol de Decisión | 78.75 % |
| Random Forest | 79.96 % |

El modelo Random Forest también obtuvo un ROC-AUC aproximado de 0.83.

## Ejecución del proyecto

1. Descargar o abrir el archivo `prediccion-churn-clientes.ipynb` en Google Colab.
2. Obtener el dataset `WA_Fn-UseC_-Telco-Customer-Churn.csv`.
3. Subir el dataset a Google Drive y actualizar la ruta de lectura del archivo en el notebook.
4. Ejecutar las celdas en orden para realizar el análisis y entrenar los modelos.
