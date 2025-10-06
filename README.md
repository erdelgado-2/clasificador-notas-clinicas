# Clasificador de notas clínicas con analísis de sesgos

Este proyecto desarrolla dos modelos de Procesamiento de Lenguaje Natural (NLP) para clasificar **notas clínicas simuladas** según su gravedad (leve/moderado/severo), integrando prácticas éticas y analísis de sesgos lingüísticos y sociales.

## Como usar

Ejecuta el archivo clasificador-notas.ipynb.

## Características principales

- Analisis EDA extensivo, incluyendo la identificación de las palabras con  mayor poder de discriminación para cada clase.

- Entrenamiento de 2 pipelines de Procesamiento de Lenguaje Natural para la clasificación de gravedad.

- Analísis de sesgos de género, tanto en los datos de entrenamiento como en los modelos entrenados.

## Resumen del proyecto

### 1. Preprocesamiento de Texto

- Normalización: Minúsculas, eliminación de números y puntuación.

- Tokenización y Lematización usando spaCy

- Eliminación de stopwords en español

- Vectorización con TF-IDF

### 2. Análisis Exploratorio de Datos

- Distribución de edades, géneros y gravedades

- Análisis de palabras más frecuentes por clase

- Identificación de palabras discriminadoras usando chi-cuadrado

### 3. Implementación de modelos

- Modelo Clásico (TF-IDF + Naive Bayes)

   - Pipeline con preprocesamiento de texto
 
   - Entrenamiento para clasificación de gravedades

  - Modelo interpretable y eficiente

2. Modelo Transformer (BERT Multilingual)

    - Fine-tuning para clasificación de gravedades

    - 5 épocas de entrenamiento
  
    - Mayor complejidad, pero toma en cuenta el contexto

## 4. Resultados

- EDA revelo la existencia de palabras capaces de distinguir perfectamente entre clases

- Las palabras discriminadoras relacionadas a la gravedad, no con género

- EDA no detectó sesgos de género en el conjunto de datos

- Ambos modelos lograron 100% de accuracy en conjunto de pruebas
    

## 5. Conclusiones

- El conjunto de datos esta bien anonimizado

- TF-IDF + Naive Bayes es el mejor modelo en este caso por su eficiencia e interpretabilidad.

- Debido a las predicciones perfectas no existen sesgos en las predicciones entre grupos demográficos

  

