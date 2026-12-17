# ¿Qué revelan los datos detrás del café arábica?

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Análisis multivariado de 1.070 lotes de café arábica en R: PCA, Kernel PCA, t-SNE, UMAP, análisis factorial, clustering, clasificación, regresión y app Shiny.

[Informes publicados](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/) · Última verificación: 2026-12-16

## Pregunta de investigación

¿Qué estructura tienen los atributos de calidad del café arábica del Coffee Quality Institute (aroma, sabor, acidez, cuerpo, defectos, altitud…), y qué tanto la capturan los métodos multivariados del curso, desde la reducción de dimensionalidad hasta la clasificación y la regresión? Cada módulo aplica un método del programa sobre el mismo conjunto de datos y la misma preparación.

## Hallazgos principales

- La depuración deja 970 de los 1.070 lotes con datos de altitud válidos; el PCA final usa esos 970 lotes y 8 variables.
- El PCA retiene los componentes necesarios para explicar al menos el 75 % de la varianza; cada componente se interpreta por sus cargas, no solo por el porcentaje acumulado.
- K-means se reporta como agrupamiento exploratorio: no se afirma que existan grupos naturales sin contrastar silhouette, estabilidad y perfiles.
- La clase de calidad y el puntaje total se construyen con los mismos atributos sensoriales que sirven de predictores. Las métricas de clasificación y regresión describen la reconstrucción de esa regla, no una predicción independiente de la calidad.

## Resultados

Cada módulo tiene su informe en HTML publicado:

| Módulo | Informe |
|---|---|
| Análisis exploratorio | [eda.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/00-eda/eda.html) |
| Componentes principales (PCA final) | [pca_final.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/01-pca/pca_final.html) |
| Análisis factorial y de correspondencias | [factorial_correspondencias.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/02-factorial-correspondencias/factorial_correspondencias.html) |
| Escalamiento multidimensional | [escalamiento_mds.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/03-escalamiento/escalamiento_mds.html) |
| Agrupamiento | [clustering.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/04-clustering/clustering.html) |
| Clasificación | [clasificacion.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/05-clasificacion/clasificacion.html) |
| Regresión | [regresion.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/06-regresion/regresion.html) |
| Proyecto final: comparación integrada | [proyecto_final.html](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/07-proyecto-final/proyecto_final.html) |

La aplicación Shiny se ejecuta en local (paso 5 de [Reproducción](#reproducción)): GitHub Pages solo sirve una versión estática, `shiny/app.html`.

## Datos

| | |
|---|---|
| Fuente | [Coffee Quality Institute](https://www.coffeeinstitute.org/), datos recopilados en [jldbc/coffee-quality-database](https://github.com/jldbc/coffee-quality-database), del que este repositorio es un fork |
| Licencia de los datos | MIT, la del repositorio original |
| Cobertura | 1.311 lotes de arábica (y los de robusta, que no se usan); 1.070 con altitud válida, 970 tras la depuración |
| Unidad de observación | Un lote de café catado |
| Variables clave | 10 atributos sensoriales (aroma, sabor, retrogusto, acidez, cuerpo, balance, uniformidad, taza limpia, dulzura, puntaje del catador), humedad, defectos de categorías 1 y 2, altitud y puntaje total |

Los datos crudos y limpios están en `data/raw/`; los intermedios del análisis, en `data/processed/`.

## Metodología

1. **Selección del conjunto de datos:** se compararon tres candidatos (CQI, *AI vs Human Academic Writing* y *Smart City Traffic*) y se eligió CQI, porque los otros dos tenían variables que resolvían el problema solas o identidades algebraicas en lugar de estructura latente.
2. **Exploración:** vector de medias, matriz de covarianzas, correlaciones, distancias euclídea y de Mahalanobis.
3. **Depuración:** filtro de altitud, transformación Yeo-Johnson y tratamiento de atípicos; de 1.070 a 970 lotes.
4. **Reducción de dimensionalidad:** PCA, Kernel PCA con 10 núcleos, t-SNE, UMAP y escalamiento multidimensional.
5. **Análisis factorial y de correspondencias.**
6. **Agrupamiento:** K-means, Ward.D2 y HDBSCAN (este último en Python).
7. **Clasificación:** LDA, QDA, SVM y Random Forest.
8. **Regresión lineal multivariada** del puntaje total.
9. **Comparación integrada** de todos los métodos en el proyecto final.

## Verificación

- `01-pca/depuracion.Rmd` reconstruye y verifica `data/processed/datos_final_970.rds` desde los datos crudos.
- Los resultados de la revisión del profesor sobre PCA y agrupamiento están en `01-pca/resultados_revision_profesor.txt` y `04-clustering/resultados_clustering_profesor.txt`.
- El agrupamiento se contrasta con silhouette, y K-means y HDBSCAN se comparan en `04-clustering/`.

## Limitaciones

- La clase de calidad y el puntaje total se derivan de los mismos atributos que se usan como predictores: las métricas de los modelos supervisados no son validación predictiva independiente.
- `Processing.Method` tiene grupos pequeños (56, 26 y 14 lotes), que pueden volver casi singular la covarianza del análisis discriminante; por eso se colapsaron sus categorías.
- La aplicación Shiny no está desplegada.
- `02-factorial-correspondencias/factorial_correspondencias.html` y `04-clustering/clustering_HDBSCAN.html` son una versión posterior a su `.Rmd`: no se deben volver a generar desde ese `.Rmd`.

## Tecnologías

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![R Markdown](https://img.shields.io/badge/R%20Markdown-276DC3?style=flat-square&logo=r&logoColor=white) ![Shiny](https://img.shields.io/badge/Shiny-0071C5?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Estructura del proyecto

```
📦 Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV
 ┣ 📂 data/
 ┃ ┣ 📂 raw/                         # CSV crudos y limpios de arábica y robusta (no se modifican)
 ┃ ┗ 📂 processed/                   # .rds intermedios: bases de 1.070 y 970 lotes
 ┣ 📂 R/
 ┃ ┗ 📜 clean_coffee_data.R          # Limpieza del CSV crudo, del repositorio original
 ┣ 📂 00-eda/                        # Análisis exploratorio
 ┣ 📂 01-pca/                        # Depuración, PCA final, Kernel PCA, t-SNE, UMAP y MDS
 ┃ ┣ 📓 depuracion.Rmd               # Cadena 1.070 → 970; genera datos_final_970.rds
 ┃ ┣ 📓 pca_final.Rmd                # PCA oficial: 970 lotes, 8 variables
 ┃ ┗ 📂 historico/                   # Informes del método anterior; no son el oficial
 ┣ 📂 02-factorial-correspondencias/ # Análisis factorial y de correspondencias
 ┣ 📂 03-escalamiento/               # Escalamiento multidimensional
 ┣ 📂 04-clustering/                 # K-means, Ward.D2 y HDBSCAN
 ┃ ┣ 📜 hdbscan_python.py            # HDBSCAN en Python
 ┃ ┗ ⚙️ requirements-hdbscan.txt     # Dependencias de Python
 ┣ 📂 05-clasificacion/              # LDA, QDA, SVM y Random Forest
 ┣ 📂 06-regresion/                  # Regresión lineal multivariada
 ┣ 📂 07-proyecto-final/             # Comparación integrada de métodos
 ┣ 📂 shiny/
 ┃ ┣ 📜 app.R                        # Explorador interactivo
 ┃ ┗ 📄 app.html                     # Versión estática para GitHub Pages
 ┣ 📂 scraper/                       # Scripts de Python que extraen los datos del CQI
 ┣ 📂 outputs/presentacion/          # Figuras de la presentación
 ┣ 📂 assets/                        # Estilos de los informes HTML
 ┣ 📄 LICENSE                        # Licencia MIT
 ┗ 📄 README.md                      # Este archivo
```

Cada módulo tiene su `.Rmd` y el `.html` que genera; algunos traen su propio `README.md` como guía.

## Reproducción

### 1. Paquetes

```bash
git clone https://github.com/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV.git
cd Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV
```

```r
install.packages(c("dplyr", "tidyr", "ggplot2", "car", "factoextra", "FactoMineR", "robustbase",
                   "cluster", "MASS", "kernlab", "Rtsne", "uwot", "randomForest", "caret", "e1071",
                   "psych", "corrplot", "GGally", "leaps", "broom", "fastDummies", "shiny", "rmarkdown"))
```

```bash
pip install -r 04-clustering/requirements-hdbscan.txt
```

### 2. Datos

Los datos ya están en el repositorio. Para volver a generar los CSV limpios desde los crudos (no hace falta para el análisis):

```bash
Rscript R/clean_coffee_data.R
```

### 3. Ejecución

> [!IMPORTANT]
> Primero va `01-pca/depuracion.Rmd`, que genera los `.rds` que usan los demás módulos y la aplicación. Cada `.Rmd` lee sus rutas relativas a su propia carpeta.

```bash
Rscript -e "rmarkdown::render('01-pca/depuracion.Rmd')"
Rscript -e "rmarkdown::render('00-eda/eda.Rmd')"
Rscript -e "rmarkdown::render('01-pca/pca_final.Rmd')"
Rscript -e "rmarkdown::render('03-escalamiento/escalamiento_mds.Rmd')"
Rscript -e "rmarkdown::render('04-clustering/clustering.Rmd')"
Rscript -e "rmarkdown::render('05-clasificacion/clasificacion.Rmd')"
Rscript -e "rmarkdown::render('06-regresion/regresion.Rmd')"
Rscript -e "rmarkdown::render('07-proyecto-final/proyecto_final.Rmd')"
python 04-clustering/hdbscan_python.py
```

### 4. Informe

Cada comando anterior deja su `.html` junto al `.Rmd`.

### 5. Aplicación

```bash
Rscript -e "shiny::runApp('shiny', launch.browser = TRUE)"
```

### 6. Resultado esperado

Al terminar, cada módulo tiene su `.html` actualizado, `data/processed/` tiene `datos_final_970.rds` y `04-clustering/` tiene `hdbscan_resultados.csv` y `hdbscan_tamanos.csv`.

> [!TIP]
> Las partes aleatorias fijan su semilla (`set.seed(2026)`), así que los resultados se reproducen exactamente.

## Autores

JAIME ROBERTO MUÑOZ LUQUE  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)
* DIEGO HERNANDO NOCUA
* [ESTEBAN VALENTE ARENAS](https://github.com/estebanescuelaing)

Analítica y Métodos Multivariados (MATE AMMV - 1)  
Coordinación de Ingeniería Estadística (IEST)  
Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-2  

## Procedencia

- `data/raw/`, `R/clean_coffee_data.R` y `scraper/` vienen de [jldbc/coffee-quality-database](https://github.com/jldbc/coffee-quality-database) (James LeDoux, 2018), del que este repositorio es un fork.

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo) ![Despliegue](https://img.shields.io/website?url=https%3A%2F%2Fjuanguayazanc.github.io%2FQue-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV%2F&style=flat-square&label=informes&up_message=en%20l%C3%ADnea&down_message=ca%C3%ADdo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE).
