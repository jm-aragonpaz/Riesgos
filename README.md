# Proyecto: Riesgo crediticio (Credit Risk)

Análisis de **riesgo de crédito** y predicción de **default** a partir de información del prestatario y del préstamo. El flujo completo (EDA, preparación de datos, ingeniería de variables y entrenamiento/evaluación de modelos) está documentado en un notebook.

## Contenido del repositorio

- `credit_risk.ipynb`: notebook principal del proyecto (explicación + análisis + modelos).
- `credit_risk_dataset.csv`: dataset en formato CSV.
- `function_definitions.py`: funciones auxiliares usadas en el notebook (métricas y dummies).
- `requirements.txt`: dependencias de Python.

## Dataset

- **Fuente**: Kaggle, *Credit Risk Dataset* (`https://www.kaggle.com/datasets/laotse/credit-risk-dataset`)
- **Target**: `loan_status` (0/1)

## Requisitos

- Python 3.10+ (recomendado)

## Instalación

Crear un entorno virtual e instalar dependencias:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Ejecución

Abrir y ejecutar el notebook:

```bash
jupyter notebook credit_risk.ipynb
```

Alternativamente (si usás JupyterLab):

```bash
jupyter lab
```

## Qué incluye el notebook

- Descripción general del dataset
- Data wrangling
- Análisis exploratorio (uni/bivariado/multivariado)
- PCA
- Feature engineering y preparación final
- Modelos de clasificación (KNN, árboles, Random Forest, regresión logística, SVM)
- Comparación de modelos y mejora con boosting

## Tests (opcional)

Si agregás/tenés tests con `pytest`, podés correr:

```bash
pytest -q
```

