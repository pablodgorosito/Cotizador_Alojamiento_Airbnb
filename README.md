# 🏠 Cotizador de Alojamientos Airbnb en CABA (Buenos Aires)

Aplicación web interactiva desarrollada en **Streamlit** para estimar el precio de publicación por noche (en ARS) de alojamientos turísticos en la Ciudad Autónoma de Buenos Aires, basada en modelos de aprendizaje automático entrenados con datos públicos de **Inside Airbnb**.

Este proyecto corresponde al **Trabajo Práctico Integrador** de la Materia Implementación de Modelos de aprendizaje automático.

---

## 📋 Descripción del Proyecto

Fijar una tarifa competitiva es uno de los mayores desafíos en la administración de alquileres temporarios. Esta herramienta permite a propietarios y equipos comerciales obtener una referencia objetiva y rápida del valor esperado por noche a partir de las características principales de una propiedad (barrio, capacidad, tipo de alojamiento, dormitorios, baños, reseñas, etc.), reemplazando estimaciones manuales.

### Flujo de Trabajo y Arquitectura
1. **Ingesta y Limpieza:** Procesamiento por lotes (`listings.csv.gz` de Inside Airbnb, corte septiembre 2026 — 29.753 registros iniciales). Se filtraron registros sin precio o con valores extremos superiores a $1.000.000 ARS/noche.
2. **Preprocesamiento:** Pipeline reproducido mediante `scikit-learn` (`prepare()`) que imputa medianas y estandariza 39 variables numéricas, y codifica 13 variables categóricas con One-Hot Encoding.
3. **Modelado y Selección:** Comparación entre **Ridge Regression** (GridSearchCV) y **LightGBM Regressor** (BayesSearchCV) con validación cruzada de 5 folds. Se seleccionó **LightGBM** como modelo definitivo tras validar superioridad estadística mediante test *5×2 cross-validation* ($t = -12,494$; $p = 0,0001$).
4. **Empaquetado y Despliegue:** Serialización del pipeline completo con **MLflow (`pyfunc`)** e interfaz gráfica en **Streamlit** lista para Streamlit Community Cloud.

---

## 📊 Rendimiento del Modelo Seleccionado (LightGBM)

La evaluación priorizó métricas de error relativo para medir el desvío porcentual frente al precio real de mercado:

| Métrica | Valor en Evaluación | Interpretación |
| :--- | :---: | :--- |
| **MdAPE** | **16,8 %** | La mitad de las cotizaciones difieren menos del 16,8 % del precio publicado. |
| **P90 APE** | **49,6 %** | El 90 % de las predicciones presentan un error inferior al 49,6 %. |
| **MAE** | **31.910 ARS** | Error absoluto medio por noche. |
| **RMSE** | **68.201 ARS** | Raíz del error cuadrático medio. |
| **$R^2$** | **0,529** | Explica ~53 % de la variabilidad de los precios. |

> **Nota sobre alcance:** El modelo presenta alta estabilidad en propiedades estándar de CABA. En propiedades de lujo o muy alta capacidad (extremo superior de la distribución), la cotización tiende a ser conservadora y debe tomarse como referencia inicial.

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python 3
* **Manipulación de Datos:** `pandas`, `numpy`
* **Machine Learning & Optimización:** `scikit-learn`, `lightgbm`, `scikit-optimize`
* **Equidad y Diagnóstico:** `fairlearn`, `matplotlib`
* **Tracking & Empaquetado:** `mlflow`, `comet_ml`
* **Aplicación Web:** `streamlit`[cite: 2]

---

## 📁 Estructura del Repositorio

```text
├── app.py                     # Código principal de la aplicación Streamlit
├── model/                     # Artefacto del modelo empaquetado con MLflow (pyfunc)
├── notebooks/
│   └── Implementacion.ipynb   # Notebook con EDA, entrenamiento, evaluación y empaquetado
├── requirements.txt           # Dependencias del proyecto
└── README.md                  # Documentación del repositorio

---

## 🔗 Enlaces del Proyecto

[![Streamlit App](https://img.shields.io/badge/Streamlit-Abrir_App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://airbnb-precios-app-hs4larci4fcoettitwampb.streamlit.app/)
[![Google Colab](https://img.shields.io/badge/Google_Colab-Ver_Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://drive.google.com/file/d/1_0tj1mpT8g7dRc8Z7_EIDG2Vo38GY83n/view?usp=sharing)
