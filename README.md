#  Predicción Inteligente de Gasto en E-commerce

Este proyecto desarrolla un pipeline completo de Machine Learning para predecir el monto de compra (`Sales`) de los clientes en una plataforma de comercio electrónico. El objetivo principal es proporcionar al **Departamento de Analítica Comercial** una herramienta precisa para estimar ingresos y personalizar estrategias de marketing.

##  Estructura del Proyecto

El análisis se divide en 8 lecciones progresivas:

1. **Fundamentos:** Definición del problema y carga de datos.
2. **Validación:** Análisis de sobreajuste y validación cruzada (K-Folds).
3. **Preprocesamiento:** Escalamiento (StandardScaler) y codificación de variables.
4. **Regresiones:** Comparativa entre modelos Lineales y Polinomiales.
5. **Clasificación:** Análisis comparativo usando KNN sobre datos categorizados.
6. **Métricas:** Evaluación objetiva mediante MAE, RMSE y R².
7. **Optimización:** Ajuste de hiperparámetros con GridSearchCV y regularización (Ridge/Lasso).
8. **Boosting:** Implementación avanzada con Gradient Boosting Regressor.

##  Tecnologías Utilizadas

* **Lenguaje:** Python 3.x
* **Librerías Principales:** * `Pandas` & `NumPy`: Manipulación y limpieza de datos.
    * `Scikit-Learn`: Modelado, preprocesamiento y métricas.
    * `Matplotlib` & `Seaborn`: Visualización de datos y análisis de errores.

##  Resultados Destacados

El modelo final basado en **Gradient Boosting** logró un rendimiento excepcional:
* **R² Score:** 0.9999 (El modelo explica casi la totalidad de la varianza).
* **MAE:** $0.44 (Error promedio de solo 44 centavos por predicción).



##  Instalación y Uso

1. Clona el repositorio:
   ```bash
   git clone [https://github.com/CamilaGarrido/ecommerce-sales-prediction.git](https://github.com/CamilaGarrido/ecommerce-sales-prediction.git)
