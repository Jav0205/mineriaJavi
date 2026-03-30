# Análisis Macroeconómico Comparativo

Este proyecto realiza un análisis exploratorio de datos (EDA) sobre los principales indicadores económicos de Chile, Argentina, Brasil, Perú, Colombia y Uruguay, utilizando la API del Banco Mundial.

## Dataset Seleccionado
Los datos fueron extraídos directamente desde el **World Bank** mediante la librería `wbgapi`. El dataset final contiene 75 registros y 8 variables, abarcando:
- **PIB per Cápita** (USD actuales)
- **Inflación** (Índice de precios al consumidor % anual)
- **Desempleo** (% de la fuerza laboral total)
- **Exportaciones** (% del PIB)

## Preguntas Analíticas
1. **Impacto de la Inflación en el Desempleo:** ¿Cómo afecta la inflación persistente de Argentina al desempleo en comparación con la estabilidad de Chile, y qué ocurrió en el año crítico de 2020?
2. **Resiliencia ante el COVID-19:** ¿Qué país mostró la caída menos pronunciada en su PIB per cápita durante el 2020 y cómo influyeron sus exportaciones en esta recuperación?

## Principales Hallazgos
- **Resiliencia de Chile:** Chile destacó como el país más resiliente frente a la pandemia, con una caída de solo ~9.5% en su PIB per cápita, recuperándose rápidamente hacia los 17,067 USD en 2023. Esto se correlaciona con un aumento en sus exportaciones durante 2020 (de 2.55 a 3.04), actuando como amortiguador.
- **Paradoja de Inflación:** Los datos del Banco Mundial muestran una inflación promedio mayor para Chile (31.9%) que para Argentina (15.2%) en este periodo. Esto se debe a valores atípicos en el inicio de la década (2010) y a un posible suavizado de datos en la serie de Argentina.
- **Efecto Pandemia:** A pesar de las diferencias macroeconómicas, todos los países convergieron en un pico de desempleo en 2020, evidenciando que los choques externos superan las políticas internas en crisis globales.

## Decisiones de Ingeniería de Datos
- **Transformación:** Se convirtió el dataset de formato *Wide* a *Long* para compatibilidad con `seaborn`.
- **Normalización:** Se aplicó *Min-Max Scaling* para comparar variables con diferentes magnitudes (PIB vs Inflación).
- **Tratamiento de Nulos:** Se mantuvieron los valores `NaN` en las exportaciones de Argentina (2010-2017) para no sesgar el análisis con promedios artificiales, reconociendo esto como una limitación del dataset.

## Recordar
El día viernes 27 de marzo asistí a clases, donde me dieron más plazo para hacer entrega de
mi solemne