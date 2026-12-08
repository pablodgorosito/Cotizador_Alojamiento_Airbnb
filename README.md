# 🏠 Cotizador de Alojamientos Airbnb en CABA (Buenos Aires)

Aplicación web interactiva desarrollada en **Streamlit** para estimar el precio de publicación por noche (en ARS) de alojamientos turísticos en la Ciudad Autónoma de Buenos Aires, basada en modelos de aprendizaje automático entrenados con datos públicos de **Inside Airbnb**[cite: 2, 3].

Este proyecto corresponde al **Trabajo Práctico Integrador** de la *Carrera de Especialización en Métodos Cuantitativos para la Gestión y Análisis de Datos en Organizaciones* (Facultad de Ciencias Económicas — Universidad de Buenos Aires)[cite: 2].

---

## 📋 Descripción del Proyecto

Fijar una tarifa competitiva es uno de los mayores desafíos en la administración de alquileres temporarios[cite: 2]. Esta herramienta permite a propietarios y equipos comerciales obtener una referencia objetiva y rápida del valor esperado por noche a partir de las características principales de una propiedad (barrio, capacidad, tipo de alojamiento, dormitorios, baños, reseñas, etc.), reemplazando estimaciones manuales[cite: 2].

### Flujo de Trabajo y Arquitectura
1. **Ingesta y Limpieza:** Procesamiento por lotes (`listings.csv.gz` de Inside Airbnb, corte septiembre 2026 — 29.753 registros iniciales)[cite: 2, 3]. Se filtraron registros sin precio o con valores extremos superiores a $1.000.000 ARS/noche[cite: 2, 3].
2. **Preprocesamiento:** Pipeline reproducido mediante `scikit-learn` (`prepare()`) que imputa medianas y estandariza 39 variables numéricas, y codifica 13 variables categóricas con One-Hot Encoding[cite: 2, 3].
3. **Modelado y Selección:** Comparación entre **Ridge Regression** (GridSearchCV) y **LightGBM Regressor** (BayesSearchCV) con validación cruzada de 5 folds[cite: 2, 3]. Se seleccionó **LightGBM** como modelo definitivo tras validar superioridad estadística mediante test *5×2 cross-validation* ($t = -12,494$; $p = 0,0001$)[cite: 2].
4. **Empaquetado y Despliegue:** Serialización del pipeline completo con **MLflow (`pyfunc`)** e interfaz gráfica en **Streamlit** lista para Streamlit Community Cloud[cite: 2].

---

## 📊 Rendimiento del Modelo Seleccionado (LightGBM)

La evaluación priorizó métricas de error relativo para medir el desvío porcentual frente al precio real de mercado[cite: 2]:

| Métrica | Valor en Evaluación | Interpretación |
| :--- | :---: | :--- |
| **MdAPE** | **16,8 %** | La mitad de las cotizaciones difieren menos del 16,8 % del precio publicado[cite: 2]. |
| **P90 APE** | **49,6 %** | El 90 % de las predicciones presentan un error inferior al 49,6 %[cite: 2]. |
| **MAE** | **31.910 ARS** | Error absoluto medio por noche[cite: 2]. |
| **RMSE** | **68.201 ARS** | Raíz del error cuadrático medio[cite: 2]. |
| **$R^2$** | **0,529** | Explica ~53 % de la variabilidad de los precios[cite: 2]. |

> **Nota sobre alcance:** El modelo presenta alta estabilidad en propiedades estándar de CABA[cite: 2]. En propiedades de lujo o muy alta capacidad (extremo superior de la distribución), la cotización tiende a ser conservadora y debe tomarse como referencia inicial[cite: 2].

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python 3[cite: 3]
* **Manipulación de Datos:** `pandas`, `numpy`[cite: 3]
* **Machine Learning & Optimización:** `scikit-learn`, `lightgbm`, `scikit-optimize`[cite: 3]
* **Equidad y Diagnóstico:** `fairlearn`, `matplotlib`[cite: 3]
* **Tracking & Empaquetado:** `mlflow`, `comet_ml`[cite: 3]
* **Aplicación Web:** `streamlit`[cite: 2]

---

## 📁 Estructura del Repositorio

```text
├── app.py                     # Código principal de la aplicación Streamlit[cite: 2]
├── model/                     # Artefacto del modelo empaquetado con MLflow (pyfunc)[cite: 2]
├── notebooks/
│   └── Implementacion.ipynb   # Notebook con EDA, entrenamiento, evaluación y empaquetado[cite: 3]
├── requirements.txt           # Dependencias del proyecto[cite: 2]
└── README.md                  # Documentación del repositorio[cite: 2]
