# 📡 Telecom X — Análisis de Evasión de Clientes 

Proyecto desarrollado como parte del **Challenge #2 de Data Science** — Alura ONE LATAM

---

## 📋 Descripción

Este proyecto fue desarrollado en el contexto del desafío **"Churn de Clientes"** de **Telecom X**, una empresa de telecomunicaciones que enfrenta una alta tasa de cancelaciones. La misión para el desarrollo del desafio fue recopilar, procesar y analizar los datos de clientes para identificar los factores que impulsan la evasión.

---

## 🎯 Objetivos del Desafío

- ✅ Importar y manipular datos desde una API (JSON)
- ✅ Aplicar los conceptos de **ETL** en la preparación de los datos
- ✅ Crear **visualizaciones estratégicas** para identificar patrones y tendencias
- ✅ Realizar un **Análisis Exploratorio de Datos** 
- ✅ Generar un **informe** con insights relevantes y recomendaciones

---

## 🗂️ Estructura del Proyecto

```
Challenge02 - TelecomX/
│
├── Challenge_TelecomX.ipynb   # Notebook principal con todo el proceso ETL y EDA
├── Informe.md                 # Informe final con conclusiones y recomendaciones
└── README.md                  # Este archivo
```

---

## 🔄 Etapas del Análisis

### 1. 📥 Extracción de Datos
Los datos fueron importados directamente desde la API pública de Telecom X en formato JSON:

🔗 [`TelecomX_Data.json`](https://github.com/alura-cursos/challenge2-data-science-LATAM/blob/main/TelecomX_Data.json)

Los registros fueron normalizados con `pd.json_normalize()` y convertidos a un `DataFrame` de Pandas para facilitar su manipulación.

### 2. 🔍 Conocimiento del Dataset
Se exploró la estructura del dataset, tipos de datos y el significado de cada variable usando `DataFrame.info()` y `DataFrame.dtypes`, identificando las columnas más relevantes para el análisis de evasión.

### 3. 🧹 Limpieza y Transformación

| Problema detectado | Solución aplicada |
|---|---|
| Estructura JSON anidada | Expansión con `pd.json_normalize()` |
| `cargos_totales` en formato string | Conversión a `float` |
| Valores nulos en columnas numéricas | Revisión y tratamiento de nulos |
| Variables binarias en texto (`Yes`/`No`) | Conversión a numérico (`1`/`0`/`-1`) |
| Categorías en inglés | Traducción al español para mayor claridad |
| Nombres de columnas inconsistentes | Normalización a minúsculas en español |

Se creó además la variable derivada **`cuenta.cuentas_diarias`** = `cargos_mensuales / 30` para análisis adicional.

### 4. 📊 Carga y Análisis (EDA)

- **Análisis descriptivo**: métricas estadísticas (media, mediana, desviación estándar) de las variables numéricas.
- **Distribución del Churn**: ~**27% de los clientes cancelaron** el servicio, confirmando el problema de evasión.
- **Variables categóricas**: análisis del churn según tipo de contrato, método de pago, género y otros perfiles.
- **Variables numéricas**: distribución de cancelaciones según antigüedad, cargos mensuales y cargos totales.

---

## 💡 Principales Hallazgos

- 📌 El **~27% de los clientes** canceló el servicio.
- 📌 Los clientes con **contratos mes a mes** tienen la mayor tasa de cancelación.
- 📌 El pago con **cheque electrónico** se asocia a mayor churn; el pago **automático (transferencia bancaria)** muestra menor evasión.
- 📌 Los clientes con **antigüedad menor a 12 meses** cancelan con mayor frecuencia.
- 📌 Los **cargos mensuales altos** también se correlacionan con una mayor propensión a cancelar.
- 📌 El **género** no representa una diferencia significativa en la tasa de evasión.

---

## 🚀 Recomendaciones Estratégicas

1. **Programa de onboarding** — Ofrecer beneficios y acompañamiento especial en los primeros 12 meses.
2. **Incentivar contratos a largo plazo** — Descuentos y ventajas exclusivas para planes anuales o bianuales.
3. **Promover pagos automáticos** — Incentivar débito automático o transferencia bancaria como método preferente.
4. **Revisar los planes de alto costo** — Evaluar si la percepción de sobreprecio está empujando la fuga de clientes.

---


## ▶️ Cómo Ejecutar

1. Abrí el notebook `Challenge_TelecomX.ipynb` en **Google Colab** o **Jupyter Notebook**.
2. Ejecutá las celdas en orden secuencial.
3. Los datos se cargan automáticamente desde la API.

---

## 📄 Informe Final

El análisis completo con conclusiones se encuentra en:
👉 [`Informe.md`](./Informe.md)


