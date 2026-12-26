# Sistema inteligente de recomendación de cultivos

Proyecto académico que estudia la recomendación de cultivos a partir de variables del suelo y condiciones climáticas mediante aprendizaje automático, lógica difusa y selección de características con algoritmo genético.

## Objetivo

Construir un flujo reproducible que compare modelos supervisados y estudie cómo la selección de variables y la incertidumbre influyen en una recomendación.

## Componentes

1. **Aprendizaje automático:** comparación de SVM y Random Forest.
2. **Selección de características:** algoritmo genético con F1 macro y validación cruzada.
3. **Decisión difusa:** evaluación de confianza y novedad respecto al dominio de entrenamiento para recomendar, solicitar revisión o abstenerse.

## Dataset

Utiliza [Crop Recommendation de Kaggle](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset). Descarga `Crop_recommendation.csv` y colócalo en `data/`.

Columnas esperadas: `N`, `P`, `K`, `temperature`, `humidity`, `ph`, `rainfall`, `label`.

Cita la fuente y revisa las condiciones de uso antes de redistribuir el dataset.

**Limitación:** las etiquetas no equivalen a ensayos controlados de rendimiento ni garantizan recomendaciones agronómicas válidas para todas las regiones. Es un proyecto académico y debe abstenerse ante casos inciertos o fuera del dominio de los datos.

## Requisitos e instalación

Python 3.10 o superior:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Entrenamiento

```bash
python -m src.train --data data/Crop_recommendation.csv
```

El flujo compara SVM y Random Forest, calcula validación cruzada estratificada y ejecuta la búsqueda genética. Mantén el conjunto de prueba separado para la evaluación final.

## Predicción

Después del entrenamiento:

```bash
python -m src.predict --n 90 --p 42 --k 43 --temperature 20.9 --humidity 82 --ph 6.5 --rainfall 202
```

Los resultados se guardan en `outputs/`; los modelos serializados, en `models/`.

## Estructura

```text
TC_IA_Agricultura/
├── data/
├── defensa/
├── docs/
├── models/
├── outputs/
├── src/
├── requirements.txt
└── README.md
```

## Reproducibilidad

Se fijan semillas para particiones, modelos y búsqueda genética. Publica únicamente métricas generadas por ejecuciones reales. Completa el informe y la presentación con resultados obtenidos por el equipo.

Proyecto académico publicado en **SunolDev**.