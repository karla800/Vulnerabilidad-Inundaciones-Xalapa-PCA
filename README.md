# 🌊 Índice de Vulnerabilidad Socioeconómica ante Inundaciones en Xalapa (PCA + GIS)

![Status](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow?style=for-the-badge)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau%20Public-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Methodology](https://img.shields.io/badge/Metodolog%C3%ADa-SEMMA-2ea44f?style=for-the-badge)

Proyecto de investigación aplicada que integra datos sociodemográficos del **Censo INEGI 2020** (a nivel manzana) con capas geográficas de peligro por inundación del **CENAPRED** para construir un **Índice de Vulnerabilidad Socioeconómica** en el municipio de Xalapa, Veracruz, mediante **Análisis de Componentes Principales (PCA)** en R.

## 🎯 Objetivo General
Desarrollar un **dashboard interactivo** de acceso público y mapas temáticos que identifiquen las manzanas urbanas de Xalapa con mayores condiciones de vulnerabilidad socioeconómica frente a riesgos de inundación, integrando el peligro físico con las carencias estructurales de la población.

## 🔎 Variables de Estudio
El análisis multivariado se basa en cinco indicadores clave del Censo INEGI 2020 y su intersección espacial con zonas inundables:

| Variable | Descripción | Tipo / Escala |
| :--- | :--- | :--- |
| `VPH_PISOTI` | Viviendas particulares habitadas con piso de tierra | Porcentaje `[0, 100]` |
| `VPH_NODREN` | Viviendas particulares sin servicio de drenaje | Porcentaje `[0, 100]` |
| `VPH_S_ELEC` | Viviendas particulares sin energía eléctrica | Porcentaje `[0, 100]` |
| `VPH_SINCINT` | Viviendas particulares sin computadora ni internet | Porcentaje `[0, 100]` |
| `PSINDER` | Población total sin afiliación a servicios de salud | Conteo numérico |
| **Peligro CENAPRED** | Intersección espacial con polígonos de inundación (`st_intersects`) | Binaria (`0` / `1`) |

## 🔄 Metodología (SEMMA)
1. **Sample:** Selección de bases censales a nivel manzana (INEGI 2020) y shapefiles de peligro por inundación (CENAPRED) para Xalapa.
2. **Explore:** Análisis exploratorio de carencias en vivienda, servicios básicos y distribución espacial.
3. **Modify:** Limpieza de datos faltantes, cruce espacial y estandarización de variables en R.
4. **Model:** Reducción de dimensionalidad mediante **PCA** (`prcomp()`) para construir el índice sintético de vulnerabilidad.
5. **Assess:** Validación e interpretación de resultados mediante mapas temáticos y un tablero interactivo en Tableau Public.

## 🛠️ Herramientas y Librerías
* **Lenguaje:** R / RStudio
* **Análisis Geoespacial:** `sf`, `terra`, `exactextractr`
* **Manipulación y Gráficos:** `dplyr`, `ggplot2`
* **Visualización Interactiva:** Tableau Public

## 📦 Entregables
* [x] Protocolo de investigación y diseño metodológico (`Proyecto 13 pasos.pdf`)
* [x] Cartel Científico (V Expo: Estadística en el Entorno)
![Cartel Científico](Cartel%20Inundaciones.png)
* [ ] Scripts de limpieza, cruce espacial y PCA en R
* [ ] Mapas temáticos de vulnerabilidad por manzana
* [ ] Dashboard interactivo en Tableau Public

## 📁 Estructura del Repositorio
```text
├── Proyecto 13 pasos.pdf     # Protocolo completo de investigación y diseño metodológico
├── Cartel Inundaciones.pdf   # Cartel científico (V Expo: Estadística en el Entorno)
└── README.md                 # Este archivo
