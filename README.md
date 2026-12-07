# Predicción de Riesgo de Diabetes — Población Argentina 2026

Proyecto de Ciencia de Datos desarrollado en el marco de la mentoría de **Diplodatos 2026**.

**Mentor:** Ignacio Tumas  
**Repositorio referencia:** [nachotu/Mentoria_diplodatos_2026](https://github.com/nachotu/Mentoria_diplodatos_2026)

---

## 📋 Descripción

La diabetes tipo 2 es una de las enfermedades crónicas más prevalentes a nivel mundial y está fuertemente asociada a factores de riesgo como obesidad, sedentarismo, edad y condiciones socioeconómicas.

En este proyecto se analizan datos de la **Encuesta Nacional de Factores de Riesgo (ENFR) 2018 de Argentina** con el objetivo de explorar la relación entre factores demográficos, hábitos de vida y condiciones de salud con el diagnóstico de diabetes.

Se desarrolla un flujo completo de análisis de datos que incluye:
1. Exploración y limpieza de datos.
2. Visualización de variables relevantes.
3. Entrenamiento de modelos de aprendizaje supervisado.
4. Evaluación del desempeño y ajuste de hiperparámetros.
5. Interpretación de los resultados.

El objetivo final es construir modelos capaces de clasificar o estimar la probabilidad de que un individuo pertenezca al grupo con diagnóstico de diabetes.

---

## ❓ Preguntas de investigación

- ¿Cuáles son los factores demográficos, socioeconómicos y de estilo de vida más asociados al diagnóstico de diabetes en la población argentina?
- ¿Es posible predecir la presencia de diabetes a partir de variables demográficas, hábitos de vida y antecedentes de salud?
- ¿Qué algoritmos de aprendizaje supervisado presentan mejor desempeño para la clasificación de individuos con y sin diagnóstico de diabetes?
- ¿Qué variables aportan mayor información al proceso de predicción?

---

## 📊 Dataset

- **Fuente:** Encuesta Nacional de Factores de Riesgo (ENFR) 2018, Argentina.
- **Enlace original del proyecto mentoría:** [github.com/nachotu/Mentoria_diplodatos_2026](https://github.com/nachotu/Mentoria_diplodatos_2026)

> El dataset original no se incluye en este repositorio por peso y derechos de uso. Descárgalo desde la fuente oficial y colócalo en `data/raw/`.

---

## 🗂️ Estructura del repositorio

| Carpeta | Contenido |
|---------|-----------|
| `data/raw/` | Dataset original (no subir si es muy pesado) |
| `data/processed/` | Datos limpios y listos para modelar |
| `notebooks/` | Notebooks de Jupyter por etapa del análisis |
| `src/` | Scripts reutilizables de Python |
| `models/` | Modelos serializados (no subir archivos pesados) |
| `outputs/` | Gráficos, métricas y reportes generados |

---

## 🚀 Cómo ejecutar el proyecto

### 1. Clonar el repositorio

```bash
git clone https://github.com/JmNui/prediccion-diabetes-argentina.git
cd prediccion-diabetes-argentina
2. Crear entorno e instalar dependencias
python -m venv venv
source venv/bin/activate      # En Windows: venv\Scripts\activate

pip install -r requirements.txt
3. Ejecutar los notebooks
Abre los notebooks en orden con Jupyter o VS Code:
jupyter notebook
Sigue la secuencia:
1. 01_exploracion_limpieza.ipynb
2. 02_visualizaciones.ipynb
3. 03_entrenamiento_modelos.ipynb
4. 04_evaluacion_interpretacion.ipynb
🛠️ Tecnologías utilizadas
- Lenguaje: Python 3
- Análisis de datos: pandas, numpy
- Visualización: matplotlib, seaborn, plotly
- Machine Learning: scikit-learn
- Entorno: Jupyter Notebook, VS Code
📈 Resultados principales
(Completa esta sección una vez que tengas los resultados de tus modelos)
Métrica	Modelo A	Modelo B
Accuracy	—	—
Precisión	—	—
Recall	—	—
F1-Score	—	—
AUC-ROC	—	—
Variables más importantes: (ej. edad, IMC, presión arterial, actividad física...)
📄 Licencia
Este proyecto está bajo la licencia MIT.
✍️ Atribución
Proyecto realizado bajo la mentoría de Ignacio Tumas dentro del programa Diplodatos 2026.
El código y la estructura del repositorio son obra propia.
📬 Contacto
- LinkedIn: https://www.linkedin.com/in/jmnuin/
- GitHub: https://github.com/JmNui