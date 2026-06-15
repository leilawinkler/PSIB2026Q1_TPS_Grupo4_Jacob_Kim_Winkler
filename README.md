# PSIB 2026 Q1 — TP Señales - Grupo 4
**Jacob · Kim · Winkler**

Análisis automático de señales electrocardiográficas sobre la base de datos MIT-BIH Arrhythmia Database. Este repositorio contiene un pipeline de detección y clasificación de latidos ectópicos y análisis de Turbulencia de la Frecuencia Cardíaca (HRT), utilizando la base de datos MIT-BIH Arrhythmia Database.

---

## Contenido del repositorio

```
├── PSIB2026Q1_TPS_Grupo4_Jacob_Kim_Winkler.ipynb   # Notebook principal
└── README.md
```

Las señales del dataset no están incluidas en este repositorio. Ver la sección [Dataset](#dataset) para obtenerlas.

---

## Requisitos

El notebook está diseñado para correr en Google Colab. Las siguientes librerías se instalan automáticamente en la primera celda:

```
wfdb
scipy
numpy
matplotlib
pandas
scikit-learn
```

---

## Dataset

Se utiliza la **MIT-BIH Arrhythmia Database**, disponible públicamente en [PhysioNet](https://physionet.org/content/mitdb/1.0.0/).

1. Ingresar a [https://physionet.org/content/mitdb/1.0.0/](https://physionet.org/content/mitdb/1.0.0/)
2. Descargar el dataset completo (botón *Download the ZIP file*)
3. Descomprimir y subir la carpeta a Google Drive

---

## Configuración antes de correr

### 1. Subir el notebook a Google Drive y abrirlo con Colab

En Google Drive: clic derecho sobre el `.ipynb` → *Abrir con* → *Google Colaboratory*.

### 2. Verificar la ruta del dataset

En la **CELDA 1**, modificar `DATASET_PATH` para que apunte a la carpeta donde están los archivos `.hea`, `.dat` y `.atr` de MIT-BIH en Google Drive

```python
DATASET_PATH = '/content/drive/MyDrive/16.63 - PSIB/TP Señales/Dataset'
```
### 3. Montar Google Drive

La **CELDA 1** ejecuta `drive.mount('/content/drive')` automáticamente. Colab pedirá autorización de cuenta de Google la primera vez.

---

## Estructura del pipeline

```
Señal ECG (2 canales)
        │
        ▼
  Preprocesamiento
  (HP 0.5Hz · LP 45Hz · Notch 60Hz)
        │
        ▼
  Detección QRS
  (Pan-Tompkins + fusión AND/OR)
        │
        ▼
  Clasificación de latidos
  (Normal · Atrial · Ventricular)
        │
        ▼
  Filtro Schmidt
  (PVCs aislados en contexto sinusal)
        │
        ▼
  Signal Averaging
  (ventanas de 22 RR por PVC)
        │
        ▼
  Cálculo HRT
  (TO · TS · Categoría de riesgo)
        │
        ▼
  Validación con MIT-BIH (ground truth)
```

