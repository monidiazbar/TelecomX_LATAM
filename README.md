# TelecomX_LATAM
Análisis de datos en Telecom X para comprender los factores detrás de la alta tasa de cancelaciones del servicio.  Recopilar, procesar y analizar los datos. 
A partir de estos datos, se realizarán modelos predictivos y desarrollo de estrategias para reducir la evasión.
---
# Telecom X – Análisis de Evasión de Clientes (Churn Analysis)

## Descripción del proyecto

Este proyecto analiza la evasión de clientes (*churn*) en Telecom X, una empresa de telecomunicaciones que enfrenta una alta tasa de cancelación de servicios.

El objetivo del análisis es identificar patrones y factores asociados al abandono de clientes mediante técnicas de análisis exploratorio de datos (EDA). Los resultados obtenidos servirán como base para que el equipo de ciencia de datos desarrolle modelos predictivos que permitan anticipar la evasión y diseñar estrategias de retención.

---

## Objetivos del análisis

- Extraer datos desde una fuente externa (archivo JSON proporcionado mediante API).
- Realizar procesos de **ETL (Extracción, Transformación y Carga)**.
- Limpiar y preparar los datos para su análisis.
- Realizar un **Análisis Exploratorio de Datos (EDA)**.
- Identificar variables asociadas al abandono de clientes.
- Generar visualizaciones e insights que ayuden a comprender el fenómeno de churn.

---

## Dataset

Los datos fueron obtenidos desde el siguiente archivo JSON:

https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/refs/heads/main/TelecomX_Data.json

El dataset contiene información sobre clientes de Telecom X, incluyendo:

- información demográfica
- servicios contratados
- tipo de contrato
- método de pago
- cargos mensuales y totales
- variable de abandono (*churn*)

Después del proceso de limpieza, el dataset final contiene:

- **7043 clientes**
- **21 variables**

---

## Tecnologías utilizadas

El análisis fue realizado en **Python** utilizando las siguientes librerías:

- pandas
- numpy
- matplotlib
- seaborn
- requests

El proyecto fue desarrollado en **Google Colab**.

---

## Proceso de análisis

El proyecto siguió las siguientes etapas:

### 1. Extracción de datos
- Obtención del dataset desde la API en formato JSON.
- Normalización del JSON para convertirlo en un DataFrame.

### 2. Transformación de datos
- Limpieza de valores vacíos.
- Conversión de tipos de datos.
- Renombrado de columnas para mejorar la legibilidad.
- Conversión de variables binarias a formato numérico.
- Eliminación de registros sin información en la variable objetivo.

### 3. Análisis Exploratorio de Datos (EDA)

Se analizaron distintos factores que podrían estar relacionados con el abandono de clientes, incluyendo:

- tipo de contrato
- antigüedad del cliente
- cargo mensual
- tipo de servicio de internet
- método de pago

---

## Principales hallazgos

El análisis permitió identificar varios factores asociados al churn:

- Los clientes con **contratos mes a mes (Month-to-month)** presentan la mayor tasa de abandono.
- Los clientes con **menor antigüedad** tienen mayor probabilidad de cancelar el servicio.
- Los clientes que abandonan tienden a tener **cargos mensuales más altos**.
- El servicio de **fibra óptica** presenta una tasa de churn mayor que otros tipos de servicio.
- Los clientes que utilizan **Electronic check** como método de pago presentan la mayor tasa de abandono.

---

## Estructura del repositorio
