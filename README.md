# Dataknow – Análisis de Demandas Judiciales con GenAI

## Descripción general

Este repositorio contiene la solución desarrollada como parte del reto técnico de Dataknow, cuyo objetivo es analizar un conjunto de demandas judiciales y habilitar un mecanismo de consulta inteligente utilizando técnicas de Procesamiento de Lenguaje Natural (NLP), búsqueda semántica y Generative AI (GenAI).

La solución fue implementada en Azure Databricks, siguiendo buenas prácticas de ingeniería de datos y ciencia de datos, y está organizada en notebooks que separan claramente las etapas del proceso.

## Arquitectura de la solución

La solución se divide en dos notebooks principales:

### 1. Ingesta y limpieza de datos

**Notebook:** 01_ingesta_limpieza_sentencias.ipynb

En este notebook se realiza:
- Ingesta de los datos originales (Excel).
- Normalización de columnas.
- Conversión de tipos de datos (fechas, numéricos).
- Limpieza de columnas sin información relevante.
- Construcción de un campo unificado de texto (texto_gen_ai) que contiene:
  - Contexto del caso (hechos).
  - Decisión judicial (resuelve).

El resultado es una tabla limpia y estructurada, lista para ser utilizada en procesos de análisis semántico y generación de respuestas.

### 2. Consulta inteligente con GenAI

**Notebook:** 02_consulta_sentencias.ipynb

En este notebook se implementa un flujo completo de Retrieval-Augmented Generation (RAG):
- Generación de embeddings semánticos usando SentenceTransformers.
- Indexación de los textos mediante FAISS (base vectorial open source).
- Recuperación de los casos más relevantes según la pregunta del usuario.
- Construcción dinámica de un prompt controlado.
- Generación de respuestas en lenguaje claro y no técnico, usando un modelo LLM vía API.

Las respuestas:
- Se basan únicamente en el contexto recuperado.
- No utilizan conocimiento externo.
- Indican explícitamente cuando no hay información suficiente en los datos.

## Preguntas respondidas por el sistema

El sistema fue utilizado para responder, entre otras, las siguientes preguntas del reto:
- ¿Cuáles son las sentencias de 3 demandas?
- ¿De qué se trataron esas 3 demandas?
- ¿Cuál fue la sentencia del caso que habla de acoso escolar?
- ¿Cuál es el detalle de la demanda relacionada con acoso escolar?
- ¿Existen casos que hablan sobre el PIAR? ¿De qué trataron y cuáles fueron sus sentencias?

Todas las respuestas fueron generadas utilizando la función de GenAI implementada en el segundo notebook.

## Nota sobre credenciales y seguridad

Durante el desarrollo se utilizó un token de acceso de Hugging Face para consumir modelos vía API.

**Importante:**
- El token fue eliminado del código antes de publicar el repositorio en GitHub, ya que GitHub cuenta con mecanismos de protección que bloquean automáticamente los commits que contienen credenciales sensibles.
- Para ejecutar el notebook de consulta, el token debe ser configurado nuevamente como variable de entorno o agregado de forma segura en el entorno de ejecución.
- En ningún caso se recomienda versionar credenciales directamente en el código.

## Tecnologías utilizadas

- Azure Databricks
- PySpark
- Pandas
- SentenceTransformers
- FAISS
- Hugging Face (API)
- Python

## Autor

Juan Pablo Guerra Osorio  
Data Scientist
