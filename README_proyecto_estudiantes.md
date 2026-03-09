# Análisis del Rendimiento Académico de Estudiantes

## 1. Introducción

Este proyecto tiene como objetivo analizar un conjunto de datos de
estudiantes y aplicar técnicas de Machine Learning para:

-   Predecir la **nota final** de los estudiantes (modelo de regresión).
-   Clasificar si un estudiante **aprueba o suspende** (modelo de
    clasificación).

El flujo de trabajo seguido fue:

1.  Análisis Exploratorio de Datos (EDA)
2.  Preprocesamiento del dataset
3.  Entrenamiento de modelo de regresión
4.  Entrenamiento de modelo de clasificación
5.  Visualización de resultados

------------------------------------------------------------------------

# 2. Análisis Exploratorio de Datos (EDA)

El conjunto de datos contiene información académica y hábitos de estudio
de los estudiantes.

## Variables principales

### Variables numéricas

-   horas_estudio_semanal
-   nota_anterior
-   tasa_asistencia
-   horas_sueno
-   edad
-   nota_final

### Variables categóricas

-   nivel_dificultad
-   tiene_tutor
-   horario_estudio_preferido
-   estilo_aprendizaje

### Variable objetivo de clasificación

-   aprobado

## Observaciones principales

-   El **tiempo de estudio semanal** tiene relación con el rendimiento
    académico.
-   La **nota anterior** suele ser un buen predictor de la nota final.
-   La **asistencia a clase** también muestra influencia positiva en el
    desempeño.

------------------------------------------------------------------------

# 3. Preprocesamiento de Datos

Para preparar el dataset se realizaron los siguientes pasos:

## Eliminación de duplicados

Se eliminaron registros duplicados para evitar sesgos en el
entrenamiento.

## Eliminación de valores nulos

Las filas con valores faltantes fueron eliminadas para garantizar
consistencia en los datos.

## Codificación de variables categóricas

Las variables categóricas se transformaron a valores numéricos usando
**LabelEncoder**.

## Escalado de variables

Las variables numéricas fueron estandarizadas con **StandardScaler**
para mejorar el rendimiento de los modelos.

------------------------------------------------------------------------

# 4. Modelo de Regresión

Se utilizó **Regresión Lineal** para predecir la nota final.

El modelo intenta encontrar la relación entre variables mediante:

y = b0 + b1x1 + b2x2 + ... + bnxn

Donde:

-   y = nota final
-   x = variables predictoras
-   b = coeficientes del modelo

## Evaluación del modelo

Se utilizaron las métricas:

-   **MSE (Mean Squared Error)** para medir el error promedio.
-   **R² Score** para medir la capacidad explicativa del modelo.

Los resultados indican que variables como:

-   horas de estudio
-   nota anterior
-   asistencia

influyen significativamente en la predicción de la nota final.

------------------------------------------------------------------------

# 5. Modelo de Clasificación

Para predecir si un estudiante aprobará o suspenderá se utilizó
**Regresión Logística**.

Este modelo calcula la probabilidad de pertenecer a una clase mediante
una función logística.

## Métricas utilizadas

-   Accuracy
-   Matriz de confusión
-   Precision
-   Recall
-   F1 Score

El modelo muestra una buena capacidad para clasificar correctamente el
resultado académico de los estudiantes.

------------------------------------------------------------------------

# 6. Visualizaciones

Se generaron varias visualizaciones para interpretar los resultados:

-   Predicciones vs valores reales (regresión)
-   Distribución de errores
-   Matriz de confusión
-   Importancia de variables

Estas visualizaciones permiten entender el comportamiento del modelo y
detectar posibles mejoras.

------------------------------------------------------------------------

# 7. Conclusiones

Del análisis realizado se concluye que:

-   **Las horas de estudio influyen directamente en la nota final.**
-   **El rendimiento pasado es uno de los mejores predictores del
    rendimiento futuro.**
-   **La asistencia a clase mejora el desempeño académico.**

Los modelos desarrollados muestran una capacidad razonable para:

-   Predecir notas finales.
-   Clasificar aprobados y suspensos.

------------------------------------------------------------------------

# 8. Mejoras futuras

Posibles mejoras del proyecto:

-   Implementar modelos más avanzados (Random Forest, XGBoost).
-   Aplicar validación cruzada.
-   Optimizar hiperparámetros.
-   Crear nuevas variables mediante feature engineering.

------------------------------------------------------------------------

# Autor

Proyecto realizado como ejercicio de **Regresión y Clasificación en
Python para Data Analysis**.
