# 🚕 Zuber Chicago Taxi Analysis

Proyecto de análisis de datos realizado como parte del programa de formación en análisis de datos.  
El objetivo es identificar patrones en los viajes de taxi en la ciudad de Chicago y analizar cómo factores externos, como el clima, pueden influir en la duración de los viajes.

---

# 🎯 Objetivo del proyecto

Analizar los datos de viajes en taxi para:

- Identificar las empresas con mayor número de viajes
- Detectar los barrios con mayor actividad de transporte
- Analizar la relación entre las condiciones climáticas y la duración de los viajes
- Probar una hipótesis estadística sobre el impacto de la lluvia en los viajes hacia el aeropuerto

---

# 📊 Datos utilizados

El proyecto utiliza datos relacionados con el sistema de transporte de taxis en Chicago:

**Tablas principales**

- neighborhoods → barrios de la ciudad
- cabs → empresas de taxis
- trips → información de los viajes
- weather_records → registros meteorológicos

Los datos incluyen variables como:

- empresa de taxi
- duración del viaje
- distancia recorrida
- barrio de origen y destino
- condiciones climáticas

---

# ⚙️ Tecnologías utilizadas

- Python
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook
- SQL

---

# 🔎 Proceso del análisis

## 1. Extracción de datos

Se analizaron datos de clima y viajes utilizando consultas SQL para obtener información relevante sobre los viajes en Chicago.

---

## 2. Análisis exploratorio de datos (EDA)

Se analizaron:

- número de viajes por empresa de taxi
- barrios con mayor número de finalizaciones de viajes
- distribución de viajes

También se generaron visualizaciones para facilitar la interpretación de los resultados.

---

## 3. Prueba de hipótesis

Se evaluó la hipótesis:

> *La duración promedio de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare cambia durante los sábados lluviosos.*

Para ello se aplicó una prueba estadística utilizando SciPy.

---

# 📈 Resultados

El análisis permitió identificar:

- las empresas de taxis con mayor volumen de viajes
- los barrios con mayor actividad de transporte
- evidencia estadística sobre la relación entre clima y duración de viajes

---

# 📂 Estructura del proyecto
