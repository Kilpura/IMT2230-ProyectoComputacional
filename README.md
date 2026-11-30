# Proyecto Computacional IMT2230 — Análisis Semántico Latente (LSA) en Juegos de Steam

Repositorio del Proyecto Computacional del curso **Álgebra Lineal Avanzada y Modelamiento (IMT2230)**, Pontificia Universidad Católica de Chile.

- **Integrantes:** Francisco Martínez y Valentina Valdivia

## Descripción

En este proyecto se aplica **Análisis Semántico Latente (LSA)** utilizando la descomposición en valores singulares (**SVD**, $A = U\Sigma V^T$) sobre un corpus de **200 descripciones comerciales de videojuegos** de la plataforma Steam, seleccionadas equitativamente entre cinco géneros:

- **Terror** (_Horror_) — 40 documentos
- **Carreras** (_Racing_) — 40 documentos
- **Estrategia** (_Strategy_) — 40 documentos
- **Rol** (_RPG_) — 40 documentos
- **Simuladores** (_Simulation_) — 40 documentos

A partir del preprocesamiento morfológico y léxico del texto, se construye una matriz término-documento ponderada con **TF-IDF** ($1320 \times 200$), se estudia el decaimiento de sus valores singulares ($k = 5$) y se proyectan tanto términos como documentos en subespacios de baja dimensión para analizar agrupamientos temáticos, relaciones inter-categoría y limitaciones del método.

---

## Fuente de los datos

Los datos provienen del dataset público **Steam Store Games** disponible en Kaggle:

- **Enlace directo:** https://www.kaggle.com/datasets/nikdavis/steam-store-games
- **Archivos utilizados:** `steam.csv` y `steam_description_data.csv`

> **Descarga automática:** No es necesario descargar ni descomprimir manualmente los archivos CSV. Al ejecutar el notebook, la librería `kagglehub` descarga automáticamente la versión pública del dataset y carga los archivos requeridos.

---

## Estructura del repositorio

- `proyecto.ipynb`: Notebook principal con el desarrollo completo de los Pasos 1 al 9, código ejecutable, tablas y todas las figuras generadas.
- `requirements.txt`: Lista de dependencias de Python necesarias para reproducir el análisis y las visualizaciones.
- `README.md`: Instrucciones de instalación, descarga de datos y ejecución.

---

## Instrucciones de ejecución y reproducción

### Opción 1: Ejecución local (Jupyter Notebook / VS Code)

1. Clonar este repositorio:

   ```bash
   git clone https://github.com/Kilpura/IMT2230-ProyectoComputacional.git
   cd IMT2230-ProyectoComputacional
   ```

2. (Opcional) Crear y activar un entorno virtual de Python (3.10+):

   ```bash
   python -m venv .venv
   # En Windows:
   .venv\Scripts\activate
   # En macOS / Linux:
   source .venv/bin/activate
   ```

3. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Abrir `proyecto.ipynb` en **Jupyter Notebook**, **JupyterLab** o **VS Code** y ejecutar todas las celdas en orden (_Run All_).

### Opción 2: Google Colab

1. Subir el archivo `proyecto.ipynb` a [Google Colab](https://colab.research.google.com/) (o abrirlo directamente desde GitHub).
2. Ejecutar todas las celdas en orden (_Entorno de ejecución -> Ejecutar todas_). Las primeras celdas instalarán automáticamente `kagglehub`, `inflect` y `lemminflect` y descargarán el corpus.
