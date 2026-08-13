# Machine Learning - Platzi

![Python](https://img.shields.io/badge/Python-3.8+-3776ab?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37726?style=flat-square&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.20+-013243?style=flat-square&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0+-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.0+-000000?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-1.0+-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)

Repositorio de aprendizaje de **Machine Learning** en Platzi. Este proyecto contiene cursos y ejercicios organizados por ramas temáticas, cada una enfocada en un módulo diferente del aprendizaje de ML.

## 📚 Estructura de Ramas

Cada rama del repositorio corresponde a un curso o módulo diferente:

| Rama | Descripción | Estado |
|------|-------------|--------|
| `01-machine-learning-introduction` | Introducción a Machine Learning: conceptos fundamentales, tipos de aprendizaje, y primeros pasos | 📋 Próximamente |
| `02-supervised-learning` | Aprendizaje Supervisado: regresión, clasificación, evaluación de modelos | 📋 Próximamente |
| `03-unsupervised-learning` | Aprendizaje No Supervisado: clustering, reducción de dimensionalidad | 📋 Próximamente |
| `04-deep-learning` | Deep Learning: redes neuronales, CNN, RNN, transformers | 📋 Próximamente |
| `05-nlp` | Natural Language Processing: procesamiento de texto, embeddings, modelos de lenguaje | 📋 Próximamente |
| `06-computer-vision` | Visión por Computadora: clasificación de imágenes, detección de objetos | 📋 Próximamente |

## 🚀 Inicio Rápido

### Requisitos Previos
- Python 3.8 o superior
- pip o conda
- Git

### Instalación

1. **Clonar el repositorio:**
```bash
git clone https://github.com/tu-usuario/machine-learning-platzi.git
cd machine-learning-platzi
```

2. **Crear un entorno virtual:**
```bash
# Con venv
python -m venv venv

# Activar (Windows)
venv\Scripts\activate

# Activar (macOS/Linux)
source venv/bin/activate
```

3. **Instalar dependencias:**
```bash
pip install -r requirements.txt
```

4. **Cambiar a la rama del curso deseado:**
```bash
git checkout 01-machine-learning-introduction
```

## 📁 Estructura del Proyecto

```
machine-learning-platzi/
├── notebooks/                 # Jupyter notebooks por tema
│   ├── 01_exploratory_analysis.ipynb
│   ├── 02_data_preprocessing.ipynb
│   └── ...
├── src/                       # Código fuente reutilizable
│   ├── __init__.py
│   ├── preprocessing.py
│   ├── models.py
│   ├── utils.py
│   └── ...
├── data/                      # Datos (local, no versionado)
│   ├── raw/                   # Datos originales
│   └── processed/             # Datos procesados
├── models/                    # Modelos entrenados (no versionados)
├── scripts/                   # Scripts ejecutables
│   └── train_model.py
├── tests/                     # Tests unitarios
├── requirements.txt           # Dependencias Python
├── .gitignore                 # Archivos a ignorar
├── CLAUDE.md                  # Guía para Claude Code
└── README.md                  # Este archivo
```

## 🛠️ Herramientas y Tecnologías

### Análisis de Datos
- **Pandas** - Manipulación y análisis de datos
- **NumPy** - Computación numérica
- **SciPy** - Algoritmos científicos

### Machine Learning
- **Scikit-learn** - Modelos de ML clásico
- **TensorFlow / Keras** - Deep Learning
- **PyTorch** - Investigación en Deep Learning

### Visualización
- **Matplotlib** - Gráficos estáticos
- **Seaborn** - Visualizaciones estadísticas
- **Plotly** - Gráficos interactivos
- **Streamlit** - Aplicaciones interactivas

### Notebooks Interactivos
- **Jupyter** - Notebooks para experimentación
- **Marimo** - Notebooks reactivos

### Desarrollo
- **Ruff** - Linting y formateo rápido
- **MyPy** - Type checking
- **Pytest** - Testing

## 📖 Cómo Usar Este Repositorio

### Para Exploración y Aprendizaje
1. Navega a la rama del curso que deseas seguir
2. Abre los Jupyter notebooks en `notebooks/`
3. Ejecuta las celdas paso a paso
4. Experimenta con los parámetros

### Para Ejecutar Scripts
```bash
# Entrenar un modelo
python scripts/train_model.py

# Correr la aplicación Streamlit
streamlit run app.py
```

### Para Tests
```bash
# Ejecutar todos los tests
pytest

# Ejecutar un test específico
pytest tests/test_models.py::test_specific
```

## 📝 Notas de Aprendizaje

Cada rama contiene:
- **Notebooks** con explicaciones paso a paso
- **Código fuente** organizado y documentado
- **Ejercicios** prácticos
- **Proyectos** integrados

## 🤝 Contribuir

Este es un repositorio personal de aprendizaje. Los cambios principales se hacen en ramas temáticas.

Para agregar nuevo contenido:
1. Crea una rama descriptiva
2. Agrega contenido (notebooks, código, etc.)
3. Haz commit descriptivos
4. Documenta los cambios en el README de la rama

## 📚 Recursos Recomendados

- [Platzi - Machine Learning Path](https://platzi.com)
- [Documentación Scikit-learn](https://scikit-learn.org)
- [Documentación TensorFlow](https://www.tensorflow.org)
- [Documentación PyTorch](https://pytorch.org)

## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## ✍️ Autor

**Juan Gómez** - [gb.jc@outlook.com](mailto:gb.jc@outlook.com)

---

**Última actualización:** Agosto 2026

*Este repositorio es un proyecto de aprendizaje continuo. Se actualizará regularmente con nuevos cursos y ejercicios.*
