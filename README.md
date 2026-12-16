# 🛒 La cesta de la compra

**¿Cuánto cuesta comer en el mundo?** Análisis del gasto alimentario y de los precios de los alimentos con Python y SQLite.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Noura11399/Ejercicio-5-/blob/main/Cesta_de_la_compra_SQL.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

---

## 🎯 Preguntas del proyecto

| | Pregunta | Consulta SQL |
|---|---|---|
| 🥩 | ¿Qué categoría de productos tiene el precio medio más alto? | `q1` |
| ↔️ | ¿Qué productos presentan mayores diferencias de precio? | `q2` |
| 📈 | ¿Qué productos han aumentado más de precio? | `q3` |
| 🌍 | ¿Qué diferencias hay entre países y mercados? | `q4a`, `q4b`, `q4c` |

## 📦 Datos

| Archivo | Contenido |
|---|---|
| `food-expenditure-vs-gdp.csv` | Gasto alimentario y PIB por país (2017–2023) |
| `wfp_food_prices_global_2022.csv` | Precios del Programa Mundial de Alimentos (WFP), 2022 |
| `wfp_food_prices_global_2023.csv` | Precios del WFP, 2023 |

Los datos de precios suman **1.004.178 registros**, con 705 productos.

## 🔍 Primeros hallazgos

**Gasto alimentario medio por región**

| Región | Gasto medio |
|---|---:|
| Oceanía | 3.215,91 |
| Europa | 2.267,54 |
| Norteamérica | 1.736,53 |
| Asia | 1.357,10 |
| Sudamérica | 1.120,67 |
| África | 602,11 |

- 🚀 **Mayor aumento porcentual del gasto:** Uzbekistán, Georgia, Venezuela, Bulgaria y Camboya.
- 🍬 **Productos con más registros:** azúcar, tomates, huevos, aceite vegetal y cebollas.

## 🧰 Qué incluye el análisis

1. Exploración y limpieza con **pandas**
2. Visualizaciones con **matplotlib** y **seaborn**
3. Consultas con **SQLite**: precios por kg o litro y filtro de valores extremos
4. Comparación de precios 2022–2023 por país

## ▶️ Cómo ejecutarlo

1. Abre el cuaderno en Google Colab con el botón de arriba.
2. Sube los tres archivos CSV al panel **Archivos**.
3. Ejecuta las celdas en orden.

## ⚠️ Limitaciones

- El número de registros **no** equivale a volumen de ventas.
- Los datos llegan al nivel de mercado, sin supermercados ni tiendas concretas.
- Las subidas en moneda local incluyen el efecto de la inflación.

---

✍️ Proyecto de [Noura11399](https://github.com/Noura11399)
