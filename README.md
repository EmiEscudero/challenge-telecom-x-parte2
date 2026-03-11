# 🤖 Telecom X – Predicción de Evasión de Clientes (Machine Learning)

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-purple)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00)

---

# 📌 Descripción del proyecto

Este proyecto presenta la **segunda etapa del análisis de evasión de clientes (churn) en Telecom X**, enfocada en el desarrollo de **modelos de Machine Learning para predecir la cancelación del servicio**.

A partir del dataset analizado previamente en el **EDA**, se realizó un proceso de **selección de variables, preparación de datos y modelado predictivo** con el objetivo de identificar clientes con alto riesgo de abandono.

Se entrenaron y evaluaron dos modelos de clasificación:

* **Regresión Logística**
* **Random Forest**

Los resultados permiten **comparar el desempeño de ambos modelos y comprender qué variables influyen más en la predicción del churn**.

---

# 🎯 Objetivo del análisis

El objetivo del proyecto es **desarrollar modelos predictivos capaces de anticipar qué clientes tienen mayor probabilidad de abandonar el servicio**.

Para lograrlo se realizaron los siguientes análisis:

📊 Correlación entre variables
📈 Análisis dirigido de variables clave
🤖 Entrenamiento de modelos de clasificación
📉 Evaluación mediante métricas y matrices de confusión
🔎 Interpretación de variables relevantes en la predicción

Este enfoque permite transformar el análisis exploratorio en **herramientas predictivas que apoyen estrategias de retención de clientes**.

---

# 🧠 Metodología de análisis

El flujo de trabajo del proyecto siguió las siguientes etapas:

---

### 1️⃣ Análisis de correlación

Se evaluó la relación entre las variables del dataset y la variable objetivo **Churn** para identificar los factores más relevantes en la cancelación del servicio.

---

### 2️⃣ Análisis dirigido de variables

Se analizaron variables clave identificadas durante el EDA:

* **Tenure (tiempo de permanencia)**
* **Cargos mensuales**
* **Cargos totales**

Este análisis permitió confirmar patrones asociados al comportamiento de churn.

---

### 3️⃣ Preparación de datos para Machine Learning

Se realizaron los siguientes pasos:

* Separación de variables predictoras y variable objetivo
* División del dataset en **entrenamiento (70%) y prueba (30%)**
* Normalización de variables numéricas para modelos sensibles a escala

---

### 4️⃣ Entrenamiento de modelos

Se entrenaron dos modelos de clasificación:

**Regresión Logística**

Modelo estadístico interpretable que permite estimar la probabilidad de churn.

**Random Forest**

Modelo basado en múltiples árboles de decisión que captura relaciones más complejas entre variables.

---

### 5️⃣ Evaluación de modelos

Los modelos fueron evaluados mediante las siguientes métricas:

* Accuracy
* Precision
* Recall
* F1 Score
* Matriz de confusión

Esto permitió comparar su desempeño y seleccionar el modelo más adecuado.

---

# 📂 Estructura del proyecto

```
challenge-telecom-x-parte2-main/
│
├── data/
│   └── datos_tratados.csv
│
├── notebook/
│   └── TelecomX_Parte2_LATAM.ipynb
│
├── images/
│   ├── tenure_vs_churn.png
│   ├── monthly_charges_vs_churn.png
│   ├── total_charges_vs_churn.png
│   ├── confusion_matrix_logistic.png
│   └── confusion_matrix_random_forest.png
│
└── README.md
```

---

### 📁 Descripción

**data/**
Contiene el dataset limpio preparado para el modelado.

**notebook/**
Incluye el notebook donde se desarrolló todo el proceso de análisis y entrenamiento de modelos.

**images/**
Contiene las visualizaciones utilizadas para interpretar los resultados del análisis y la evaluación de modelos.

---

# 📊 Resultados de los modelos

## 📈 Regresión Logística

| Métrica   | Valor |
| --------- | ----- |
| Accuracy  | 0.803 |
| Precision | 0.644 |
| Recall    | 0.570 |
| F1 Score  | 0.605 |

Este modelo obtuvo el **mejor desempeño general**, logrando identificar una proporción considerable de clientes con riesgo de abandono.

![Matriz de confusión regresión logística](images/confusion_matrix_logistic.png)


---

## 🌲 Random Forest

| Métrica   | Valor |
| --------- | ----- |
| Accuracy  | 0.789 |
| Precision | 0.626 |
| Recall    | 0.496 |
| F1 Score  | 0.554 |

Aunque presenta un desempeño similar en exactitud, este modelo mostró **menor capacidad para detectar todos los casos de churn**.

![Matriz de confusión random forest](images/confusion_matrix_random_forest.png)

---

# 🔎 Variables más importantes

El modelo Random Forest identificó las siguientes variables como las más relevantes para predecir el churn:

📊 **Charges.Total**
⏳ **Tenure**
💰 **Charges.Monthly**
🌐 **InternetService_Fiber optic**
💳 **PaymentMethod_Electronic check**

Estas variables coinciden con los factores detectados durante el **análisis exploratorio de datos**.

---

# 💡 Insights principales

⏳ **Tiempo de permanencia**

Los clientes con menor tiempo en la empresa presentan mayor probabilidad de cancelar el servicio.

![Tiempo de permanencia](images/tenure_vs_churn.png)
---

💰 **Cargos mensuales**

Los clientes con cargos mensuales más altos presentan mayor riesgo de abandono.
![Cargos mensuales](images/monthly_charges_vs_churn.png)

---

# 🧾 Conclusión

Los modelos desarrollados demuestran que es posible **predecir la evasión de clientes con una precisión cercana al 80%** utilizando técnicas de Machine Learning.

El análisis confirma que variables como **tiempo de permanencia, cargos mensuales, cargos totales y tipo de contrato** tienen un impacto significativo en la probabilidad de churn.

Estos resultados pueden utilizarse para implementar **sistemas de alerta temprana que identifiquen clientes con alto riesgo de abandono**, permitiendo a la empresa aplicar estrategias de retención más efectivas.

---

# ⚙️ Cómo ejecutar el proyecto

### 1️⃣ Abrir el notebook

Abre el archivo en **Google Colab** o en tu entorno local de Python.

---

### 2️⃣ Instalar dependencias

```bash
pip install pandas matplotlib seaborn scikit-learn
```

---

### 3️⃣ Ejecutar el notebook

Ejecuta todas las celdas del archivo:

```
TelecomX_Parte2_LATAM.ipynb
```

para reproducir el **entrenamiento de los modelos y el análisis completo**.

---

# 🛠️ Tecnologías utilizadas

* Python
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

---

# 👨‍💻 Autor

Proyecto desarrollado como parte del **Challenge Telecom X – Predicción de Churn con Machine Learning**
**Alura Latam – Programa ONE (Oracle Next Education)**.
