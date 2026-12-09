# 📌 ¿Qué revelan los datos detrás del café arábica?

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Análisis multivariado de 1.070 lotes de café arábica. Aplicación integral de los métodos de analítica multivariada sobre un dataset real de calidad de café arábica del [Coffee Quality Institute](https://www.coffeeinstitute.org/) (1.070 lotes; 970 tras la depuración). Cada módulo corresponde a un bloque temático del programa y reutiliza el mismo pipeline de preprocesamiento.

---

## 👥 Autores

JAIME ROBERTO MUÑOZ LUQUE, Ph.D.  
- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)  
- DIEGO HERNANDO NOCUA → [diego.nocua-g@mail.escuelaing.edu.co](mailto:diego.nocua-g@mail.escuelaing.edu.co)  
- ESTEBAN VALENTE ARENAS → [esteban.valente-a@mail.escuelaing.edu.co](mailto:esteban.valente-a@mail.escuelaing.edu.co)  

Analítica y Métodos Multivariados  
Coordinación de Ingeniería Estadística  
Programa de Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-2  

---

## 🧠 Índice

- 📌 [Nombre del Proyecto](#-análisis-multivariado-de-la-calidad-del-café-arábica)
- 👥 [Autores](#-autores)
- 🚀 [Características](#-características)
- ⚙️ [Tecnologías](#️-tecnologías)
- 📦 [Instalación y Requisitos](#-instalación-y-requisitos)
- ▶️ [Uso](#️-uso)
- 🧪 [Pruebas](#-pruebas)
- 📁 [Estructura del Proyecto](#-estructura-del-proyecto)
- 🗂️ [Selección del dataset](#️-selección-del-dataset)
- 📌 [TODOs / Funcionalidades Futuras](#-todos--funcionalidades-futuras)
- 📊 [Estadísticas del Repositorio](#-estadísticas-del-repositorio)
- 📄 [Licencia](#-licencia)

---

## 🚀 Características

- ✅ Análisis exploratorio (EDA) y depuración de la matriz de datos (1.070 → 970 lotes).
- ✅ Componentes principales (PCA), Kernel PCA, t-SNE y UMAP.
- ✅ Análisis factorial y análisis de correspondencias.
- ✅ Escalamiento multidimensional (MDS) y representación de proximidades.
- ✅ Conglomerados: K-means, Ward.D2 y HDBSCAN (R y Python).
- ✅ Clasificación (LDA, QDA, SVM, Random Forest) y regresión lineal multivariada.
- ✅ Comparación integrada de métodos y explorador interactivo en Shiny.

---

## ⚙️ Tecnologías

- Lenguaje(s): `R`, `Python` (complementario, HDBSCAN)
- Herramientas: `R Markdown`, `Shiny`
- Dependencias: `prcomp`, `car`, `factoextra`, `dbscan`, `MASS`, `kernlab`, `Rtsne`, `uwot`

---

## 📦 Instalación y Requisitos

### Clonar el repositorio
```bash
git clone https://github.com/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV.git
```

### Requisitos

* R con los paquetes indicados en [Tecnologías](#️-tecnologías)
* Python 3 para HDBSCAN (dependencias en `04-clustering/requirements-hdbscan.txt`)

### Instalación

```powershell
py -3.14 -m pip install -r 04-clustering/requirements-hdbscan.txt
```

---

## ▶️ Uso

### Ruta de consulta de los módulos

| Módulo | Guía de navegación | Informe publicado |
|---|---|---|
| **Análisis exploratorio (EDA)** | [00-eda/README.md](./00-eda/README.md) | [Abrir EDA](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/00-eda/eda.html) |
| **Componentes principales (PCA)** | [01-pca/README.md](./01-pca/README.md) | [Abrir PCA final](https://juanguayazanc.github.io/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV/01-pca/pca_final.html) |
| **Explorador interactivo** | [shiny/README.md](./shiny/README.md) | [Consultar código de la aplicación](./shiny/app.R) |

**Orden recomendado para la sustentación:** EDA → depuración de la matriz → PCA final → exploraciones complementarias → aplicación Shiny.

### Ejecución de HDBSCAN

HDBSCAN se ejecuta por separado con Python. El script lee el CSV, prepara su propia matriz de análisis y guarda etiquetas, resumen de tamaños y gráfico en `04-clustering/`:

```powershell
py 04-clustering/hdbscan_python.py
```

> [!NOTE]
> El repositorio contiene el código fuente Shiny y una representación HTML estática. GitHub Pages no ejecuta el servidor Shiny; por tanto, la aplicación interactiva debe ejecutarse localmente o desplegarse en un servicio compatible.

> [!IMPORTANT]
> Los scripts de `01-pca/` se ejecutan con `01-pca/` como directorio de trabajo, porque leen y escriben rutas relativas a esa carpeta.

---

## 🧪 Pruebas

Este proyecto no incluye pruebas automatizadas. La cadena de depuración (`01-pca/depuracion.Rmd`) reconstruye y verifica `datos_final_970.rds`.

---

## 📁 Estructura del Proyecto

Cada tema tiene su carpeta con su `.Rmd` (el HTML generado es el anexo que se abre si preguntan por ese tema), sus scripts y sus figuras. Los datos intermedios compartidos están en `data/processed/`.

```
├── data/
│   ├── raw/                            ← CSV originales (no modificar)
│   └── processed/                      ← .rds intermedios compartidos (leídos por 01-pca y shiny)
├── R/clean_coffee_data.R               ← limpieza inicial del CSV (se ejecuta desde la raíz)
├── assets/estilos.css                  ← estilos compartidos de los informes HTML
├── outputs/presentacion/               ← imágenes de la presentación (las generan los .Rmd de clustering)
│
├── 00-eda/                             ← Semanas 2-3: EDA (README de navegación, eda.Rmd y HTML)
├── 01-pca/                             ← PCA, Kernel PCA, t-SNE, UMAP (README con ruta de sustentación)
│   ├── figuras/                        ← figuras generadas, por tema
│   │   ├── revision_profesor/          ← revisión del profesor (PCA y agrupamiento)
│   │   ├── taller_970/                 ← taller PCA (970 lotes)
│   │   ├── pca_revision/               ← revisión PCA
│   │   └── proceso/                    ← proceso de depuración de atípicos
│   ├── pca_final.Rmd/.html             ← PCA final oficial: 970 lotes, 8 variables (demo y anexo)
│   ├── historico/                      ← informes del método anterior (11 y 8 variables); no son el oficial
│   ├── guia_teorica_reduccion_dimensional.Rmd/.html
│   ├── depuracion.Rmd/.html            ← cadena de depuración 1.070 → 970; reconstruye y verifica datos_final_970.rds
│   ├── figuras_pca.Rmd/.html           ← figuras de varias etapas; distinguir 1.070 y 970 (en figuras/secuencia/)
│   └── metodos_exploratorios.Rmd/.html ← Kernel PCA (10 núcleos), UMAP, t-SNE y MDS sobre todas las bases (en figuras/exploratorios/)
├── 02-factorial-correspondencias/      ← Semana 7: AF + análisis de correspondencias
│                                     factorial_correspondencias.html es la versión de Esteban (19-nov).
│                                     No re-renderizar el .Rmd: es la versión anterior. historico/ tiene la otra.
├── 03-escalamiento/                    ← Semana 8: MDS y representación de proximidades
├── 04-clustering/                      ← K-means, Ward.D2, HDBSCAN y revisión del agrupamiento (R y Python)
│                                     clustering_HDBSCAN.html es la versión de Esteban (19-nov).
│                                     No re-renderizar clustering_HDBSCAN.Rmd: es la versión anterior.
│   └── figuras/revision_profesor/      ← figuras de la revisión de agrupamiento
├── 05-clasificacion/                   ← Semanas 12-13: LDA, QDA, SVM, Random Forest
├── 06-regresion/                       ← Semana 14: regresión lineal multivariada
├── 07-proyecto-final/                  ← Semanas 15-17: comparación integrada
├── scraper/                            ← scripts Python de extracción
└── shiny/
    └── app.R / app.html                ← app.R es la fuente Shiny; app.html es solo una representación estática
```

---

## 🗂️ Selección del dataset

Antes de empezar, se descargaron y analizaron tres candidatos con Python/pandas (dimensiones, tipos de variable, valores faltantes, correlaciones, balance de clases y outliers). Luego se consultó a cinco agentes de IA con enfoques distintos (LLM Council: Contrarian, First Principles, Expansionist, Outsider y Executor). Cada agente respondió sin ver a los demás, después revisó anónimamente las cinco respuestas, y un agente sintetizó el veredicto final.

| Dataset | Tamaño | Hallazgo clave (verificado) | Decisión |
|---|---|---|---|
| Coffee Quality Institute (`arabica_data_cleaned.csv`) | 1.311 filas × 44 columnas | Variables de catación correlacionadas de forma natural (r ≈ 0,8–0,9) | **Elegido** |
| AI vs Human Academic Writing | 10.200 filas × 20 columnas | Dos variables (Typing_Speed r = 0,81; Revision_Count r = −0,87) casi resuelven la clasificación solas; desbalance 85/15 | Descartado: riesgo de resultados engañosos y poca exigencia multivariada |
| Smart City Traffic (CityFlow) | 204.000 filas × 47 columnas | Pares con r = 1,00 y 0,99: identidades algebraicas, no estructura latente. 94 vías repetidas miles de veces (pseudo-replicación) | Descartado: invalida la independencia de las observaciones |

**Recomendación del consejo:** usar CQI para el taller y para el proyecto final, un solo dataset para las 17 semanas del semestre.

**Puntos ciegos detectados en la revisión cruzada**
- `Processing.Method` tiene grupos pequeños (56, 26 y 14 filas). El análisis discriminante puede fallar por matrices de covarianza casi singulares. Se decidió colapsar las categorías de procesamiento.
- `Total.Cup.Points` es prácticamente la suma de los atributos de catación. Usarla como respuesta en la regresión, después de usar esos mismos atributos en el análisis factorial, es una fuga de información. Por eso la regresión usa `Puntaje.Total` solo como referencia y se advierte en el notebook.
- `Country.of.Origin` tiene 36 niveles. Si se usa en discriminante, debe colapsarse a un grupo de países fijado de antemano, no elegido después de ver los resultados.
- Con 1.311 filas repartidas entre PCA, factorial, conglomerados, discriminante y regresión, cada técnica debe declarar si parte de las variables originales o reutiliza resultados previos.

**Antes de cada análisis**
- Probar un LDA rápido con `Processing.Method` y confirmar si hay matrices singulares.
- Definir la variable de clase del discriminante antes de ver resultados.
- Filtrar o imputar el outlier de altitud (190.164 m) y los 227 NA de esa columna.
- Evitar `Total.Cup.Points` como respuesta si sus componentes ya se usaron en el análisis factorial.

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Desplegar la aplicación Shiny en un servicio compatible (GitHub Pages solo sirve el HTML estático)

---

## 📊 Estadísticas del Repositorio

![Lenguaje principal](https://img.shields.io/github/languages/top/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV?style=flat-square)
![Tamaño del repositorio](https://img.shields.io/github/repo-size/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV?style=flat-square)
![Stars](https://img.shields.io/github/stars/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV?style=flat-square)
![Forks](https://img.shields.io/github/forks/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV?style=flat-square)
![Issues abiertas](https://img.shields.io/github/issues/JuanGuayazanC/Que-Revelan-los-Datos-Detras-del-Cafe-Arabica-AMMV?style=flat-square)

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Puedes consultar el archivo [LICENSE](./LICENSE) para más información.

---
