# TFM — Análisis del impacto de Airbnb en el mercado de alquiler residencial en Madrid

Trabajo de Fin de Máster para el **Máster en Big Data y Visual Analytics** de la
**Universidad Internacional de La Rioja (UNIR)**.

El proyecto analiza la relación entre el crecimiento de Airbnb y la evolución de los precios
del alquiler residencial en los distritos de Madrid, combinando técnicas de Big Data,
Visual Analytics y modelado estadístico.

## Estructura del proyecto

````
tfm_finalCode/
├── Datos/
│   └── DatosDeAlquilerResidencial/     # Datos del índice estatal de alquiler por distritos
│
├── DatosdeAlquilerResidencial.ipynb    # Carga y exploración inicial de datos de alquiler
├── datos_vivienda_graficas.ipynb       # Visualizaciones sobre precios de vivienda
│
├── listing_limpieza.ipynb              # Limpieza y preprocesamiento del dataset de listings de Airbnb
├── listing_analisis.ipynb              # Análisis exploratorio de los listings
│
├── residencias_limpieza.ipynb          # Limpieza del dataset de residencias
├── reviews_limpieza.ipynb              # Limpieza del dataset de reseñas de Airbnb
│
├── modeloestadistico.ipynb             # Modelo estadístico inicial
├── modeloestadistico_completo.ipynb    # Modelo ampliado con todas las variables
└── modeloestadistico_completo_2.ipynb  # Versión refinada del modelo completo
````
## Fuentes de datos

- **Índice Estatal de Alquiler** — datos oficiales de precios de alquiler residencial por distritos de Madrid (Ministerio de Transportes, Movilidad y Agenda Urbana)
- **Inside Airbnb** — listings, reseñas y disponibilidad de alojamientos turísticos en Madrid

> Los archivos de datos deben colocarse en `Datos/DatosDeAlquilerResidencial/` respetando
> la estructura del repositorio para que las rutas relativas de los notebooks funcionen correctamente.

---

## Requisitos

Python 3.8 o superior. Instalación de dependencias:

```bash
pip install pandas matplotlib seaborn scipy statsmodels openpyxl jupyter
```

---

## Orden de ejecución recomendado

Los notebooks deben ejecutarse en el siguiente orden para garantizar que los datos
procesados estén disponibles en cada fase:

1. `listing_limpieza.ipynb` — limpieza del dataset principal de Airbnb
2. `residencias_limpieza.ipynb` — limpieza del dataset de residencias
3. `reviews_limpieza.ipynb` — limpieza del dataset de reseñas
4. `DatosdeAlquilerResidencial.ipynb` — carga y exploración de datos de alquiler oficial
5. `datos_vivienda_graficas.ipynb` — visualización de la evolución de precios
6. `listing_analisis.ipynb` — análisis exploratorio de la oferta Airbnb
7. `modeloestadistico.ipynb` — modelo estadístico inicial
8. `modeloestadistico_completo.ipynb` — modelo ampliado
9. `modeloestadistico_completo_2.ipynb` — versión refinada del modelo completo

---

## Tecnologías

- Python 3.x
- Jupyter Notebook
- pandas
- matplotlib / seaborn
- scipy / statsmodels

---

## Alcance

El análisis está acotado exclusivamente al municipio de **Madrid** a nivel de distrito.
