# Examen final — Desarrollo de Aplicaciones para la Visualización de Datos (2026–2027)

Repositorio del examen final. El trabajo analiza datos de clientes de una compañía energética e incluye análisis exploratorio, segmentación de clientes, clasificación de bajas (*churn*) y un dashboard.

## Contenido

| Archivo | Descripción |
|---|---|
| `DAVD_Examen_final_2026_2027.ipynb` | Notebook con el análisis, los modelos, las visualizaciones y sus resultados. |
| `energy_customers.csv` | Dataset utilizado por el notebook. |
| `DAVD26_FINAL_Loro_Parras_Alberto.pdf` | Informe en formato PDF. |
| `requirements.txt` | Dependencias de Python para ejecutar el notebook. |

## Cómo ejecutar el notebook

1. Clona el repositorio y entra en su carpeta:
   ```bash
   git clone https://github.com/albertolorop44/Examen-Final-2026-Desarrollo-de-Aplicaciones-para-la-Visualizaci-n-de-Datos.git
   cd Examen-Final-2026-Desarrollo-de-Aplicaciones-para-la-Visualizaci-n-de-Datos
   ```
2. Crea y activa un entorno virtual (opcional, pero recomendado):
   ```bash
   python -m venv .venv
   # macOS / Linux
   source .venv/bin/activate
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   ```
3. Instala las dependencias:
   ```bash
   python -m pip install -r requirements.txt
   ```
4. Abre Jupyter:
   ```bash
   jupyter notebook DAVD_Examen_final_2026_2027.ipynb
   ```
5. Ejecuta las celdas desde el principio y mantén el archivo `energy_customers.csv` en la misma carpeta que el notebook.

## Dependencias

Las dependencias principales están recogidas en `requirements.txt`. El notebook utiliza Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, scikit-learn e IPython.

## Nota sobre los archivos de entrega

Antes de entregar, comprueba que el informe requerido por el profesor está incluido en el formato solicitado (PDF o DOCX) y que corresponde a la última versión del trabajo.
