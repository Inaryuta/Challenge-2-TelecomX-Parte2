# 📊 Telecom X – Predicción de Cancelación de Clientes Parte 2

## Descripción del Proyecto

Este proyecto tiene como objetivo analizar y predecir la **cancelación de clientes (Churn)** en Telecom X mediante técnicas de **análisis de datos y machine learning**.

La cancelación de clientes representa un problema importante para empresas de telecomunicaciones, ya que implica pérdida de ingresos y aumento en los costos de adquisición de nuevos clientes. Por esta razón, identificar patrones que expliquen por qué los clientes cancelan el servicio permite a la empresa tomar decisiones estratégicas para mejorar la retención.

En este proyecto se desarrolló un **pipeline de análisis y modelado predictivo**, incluyendo limpieza de datos, análisis exploratorio, preparación de datos para machine learning, entrenamiento de modelos y evaluación de resultados.

---

# Objetivos

- Analizar el comportamiento de los clientes y detectar patrones asociados al churn.
- Preparar los datos para modelos de Machine Learning.
- Entrenar modelos predictivos para estimar la probabilidad de cancelación.
- Evaluar el desempeño de los modelos mediante métricas de clasificación.
- Identificar las variables más importantes que influyen en la cancelación.
- Proponer estrategias de retención basadas en los resultados obtenidos.

---


**Descripción de archivos**

- **TelecomX_EDA.ipynb** → Análisis exploratorio de datos y limpieza.
- **TelecomX_ML.ipynb** → Modelado predictivo y evaluación de modelos.
- **dataset/** → Conjunto de datos tratado utilizado para el modelo.
- **README.md** → Documentación del proyecto.

---

# Tecnologías Utilizadas

Este proyecto fue desarrollado utilizando **Python** y librerías de ciencia de datos.

Principales herramientas:

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

# Etapas del Proyecto

## 1. Extracción y Limpieza de Datos

Los datos fueron obtenidos desde un archivo JSON y posteriormente transformados en un DataFrame utilizando **Pandas**.

Durante la limpieza se realizaron tareas como:

- Eliminación de valores nulos
- Corrección de tipos de datos
- Conversión de variables categóricas
- Creación de nuevas variables derivadas
- Estandarización de nombres de columnas

---

## 2. Análisis Exploratorio de Datos (EDA)

Se realizó un análisis descriptivo para comprender mejor el comportamiento de los clientes.

Algunas de las técnicas utilizadas fueron:

- Estadísticas descriptivas
- Distribución de la variable **Churn**
- Análisis por variables categóricas
- Análisis por variables numéricas
- Visualización con gráficos

Este análisis permitió detectar patrones importantes relacionados con la cancelación.

---

## 3. Preparación de Datos para Machine Learning

Para poder entrenar modelos predictivos se realizaron las siguientes etapas:

- Eliminación de columnas irrelevantes
- Codificación de variables categóricas (**One-Hot Encoding**)
- División del dataset en **entrenamiento y prueba**
- Normalización de variables para modelos sensibles a escala

---

## 4. Modelos Predictivos

Se entrenaron dos modelos de clasificación:

### Regresión Logística
Modelo lineal utilizado para estimar la probabilidad de cancelación de clientes.

### Random Forest
Modelo basado en árboles de decisión que combina múltiples árboles para mejorar la precisión del modelo.

---

## 5. Evaluación de Modelos

Los modelos fueron evaluados utilizando las siguientes métricas:

- **Accuracy**
- **Precision**
- **Recall**
- **F1-score**
- **Matriz de confusión**

Estas métricas permiten evaluar la capacidad del modelo para identificar correctamente a los clientes que cancelarán el servicio.

---

# Resultados y Hallazgos

El análisis permitió identificar algunos factores importantes asociados al churn:

- Clientes con **menor tiempo de permanencia (tenure)** presentan mayor probabilidad de cancelar.
- Los **contratos mensuales** tienen mayor tasa de cancelación que contratos a largo plazo.
- Clientes con **cargos mensuales más altos** tienden a cancelar con mayor frecuencia.
- La ausencia de servicios adicionales como **soporte técnico o seguridad online** puede influir en la cancelación.

Estos hallazgos pueden ayudar a Telecom X a diseñar estrategias de retención más efectivas.

---

# Recomendaciones Estratégicas

A partir de los resultados del análisis y los modelos predictivos, se sugieren las siguientes acciones:

- Implementar **programas de fidelización** para nuevos clientes.
- Incentivar la migración hacia **contratos de mayor duración**.
- Ofrecer **paquetes de servicios adicionales** para aumentar el valor percibido.
- Desarrollar **campañas de retención dirigidas a clientes con alto riesgo de churn**.

---

# Cómo Ejecutar el Proyecto

1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/telecom-churn-prediction.git
```
2. Instalar dependencias

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Abrir el notebook en Jupyter Notebook o Google Colab
