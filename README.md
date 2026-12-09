# ⚡ Predicción del precio horario de la electricidad en España

Proyecto de Machine Learning que estima el **precio final de la electricidad en España para cada hora (€/MWh)** a partir de la demanda, la mezcla de generación, el tiempo meteorológico y el calendario.

**Autora:** Ester Castellano Ríos
🎥 **Vídeo explicativo:** [YouTube](https://www.youtube.com/watch?v=xHgNUeUVIus)

---

## 📌 El problema

En España el precio de la luz cambia cada hora. Depende de cuánta energía se demanda, de qué centrales están produciendo (gas, carbón, eólica, solar, nuclear…) y del tiempo: el frío y el calor disparan la demanda, y el viento y el sol abaratan la producción.

Un modelo que estime ese precio ayuda tanto a un hogar como a un gran consumidor (por ejemplo, una fábrica) a decidir **en qué horas le conviene consumir**.

- **Tipo de problema:** regresión supervisada
- **Variable objetivo:** `price actual` (precio final, €/MWh)
- **Métricas:** RMSE, MAE y R²

## 📊 Datos

Dataset de Kaggle [*Hourly energy demand generation and weather*](https://www.kaggle.com/datasets/nicholasjhana/energy-consumption-generation-prices-and-weather) (autor: Nicholas Jhana), con datos **horarios de 2015 a 2018**:

| Fichero | Contenido | Fuente original |
|---|---|---|
| `energy_dataset.csv` | Demanda, generación por tecnología y precios (35.064 horas) | ENTSO-E y Red Eléctrica de España |
| `weather_features.csv` | Tiempo en Madrid, Barcelona, Valencia, Sevilla y Bilbao | OpenWeather API |

> Los datos se cargan directamente desde una copia pública en GitHub, así que **no hace falta descargar nada** para ejecutar el notebook.

## 🔍 Metodología

1. **Exploración y limpieza**
   - Eliminación de columnas vacías o siempre a cero (en España no hay eólica marina, geotérmica, etc.).
   - Interpolación temporal de los nulos sueltos (mejor que borrar filas en una serie temporal).
   - En clima: corrección del nombre ` Barcelona`, eliminación de 3.076 horas duplicadas, paso de Kelvin a °C y tratamiento de valores imposibles de presión y viento.
2. **Análisis visual**: patrones por hora, día de la semana y mes; relación entre eólica, gas, carbón y precio; relación en "U" entre temperatura y demanda.
3. **Ingeniería de atributos**
   - Calendario: hora, día de la semana, mes y fin de semana.
   - Memoria del precio: `precio_hace_24h` y `precio_hace_1sem`.
   - Unión de ambos ficheros: temperatura por ciudad y media de las cinco ciudades para el resto de variables meteorológicas.
4. **Validación temporal** (sin barajar filas)
   - Entrenamiento: 2015–2017 · Prueba: 2018 completo.
   - Validación cruzada con `TimeSeriesSplit`.
5. **Modelos comparados**: Regresión lineal, Árbol de decisión, Random Forest y Gradient Boosting (`HistGradientBoostingRegressor`), con y sin memoria del precio.
6. **Ajuste de hiperparámetros** del mejor modelo con `GridSearchCV` e interpretación con importancia por permutación.

## 🏆 Resultados (test: año 2018)

| Modelo | RMSE (€/MWh) | MAE (€/MWh) | R² |
|---|---:|---:|---:|
| Referencia: precio del mercado diario | 11,89 | 8,86 | 0,05 |
| Referencia: precio de ayer a la misma hora | 7,70 | 5,21 | 0,60 |
| **Gradient Boosting ajustado** | **5,96** | **4,40** | **0,76** |

**Conclusiones principales:**

- El precio **sube** con la demanda y con la generación de gas y carbón, y **baja** con la eólica y con el consumo de bombeo.
- **El mix de generación por sí solo no basta**: sin la memoria del precio, el R² en validación es bajo o negativo, porque el nivel general del precio depende de factores que no están en los datos (precio del gas, del CO₂, embalses…).
- Añadir `precio_hace_24h` y `precio_hace_1sem` **reduce el error aproximadamente a la mitad**: es la mejora más importante del proyecto.
- El modelo final **supera a las dos referencias** en un año que nunca había visto, y además más caro que los de entrenamiento.

## 🚧 Limitaciones y posibles mejoras

- El modelo usa la generación **real** de cada hora, que no se conoce de antemano. Para predecir el precio de mañana habría que usar solo previsiones (demanda, eólica, solar y tiempo previsto).
- Incorporar el precio del **gas natural** y de los **derechos de CO₂**.
- Probar ventanas de memoria más largas o modelos específicos de series temporales.

## 🛠️ Cómo ejecutarlo

### Opción 1: Google Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/escastel/ml_project_electricity_price_prediction/blob/main/ml_project_electricity_price_prediction.ipynb)

### Opción 2: en local
```bash
git clone https://github.com/escastel/ml_project_electricity_price_prediction.git
cd ml_project_electricity_price_prediction
pip install -r requirements.txt
jupyter notebook ml_project_electricity_price_prediction.ipynb
```

**Requisitos:** Python 3.10+ y las librerías de `requirements.txt`. Se necesita `scikit-learn` 1.4 o superior (por `root_mean_squared_error`).

## 📁 Estructura del repositorio

```
├── ml_project_electricity_price_prediction.ipynb   # Notebook con todo el proyecto
├── requirements.txt               # Dependencias
└── README.md
```

## 📚 Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
