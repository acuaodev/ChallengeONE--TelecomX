# Informe Final - Análisis de Evasión de Clientes en Telecom X

## Introducción

El presente informe tiene como objetivo analizar la evasión de clientes (*Churn*) en la empresa ficticia **Telecom X**.  
El churn es un problema crítico en las compañías de telecomunicaciones, ya que implica la pérdida de clientes hacia la competencia, lo que se traduce en una disminución de los ingresos y mayores costos asociados a la adquisición de nuevos usuarios.  

Este análisis busca identificar los patrones de cancelación, las variables críticas y los factores de riesgo que influyen en la evasión, con el fin de proponer estrategias accionables que permitan reducirla de forma efectiva.

---

## Limpieza y Tratamiento de Datos

### 1. Extracción
- Los datos fueron extraídos directamente desde la **API pública** provista para el desafío, en formato JSON, utilizando la librería `requests`.
- La ingesta inicial constó de un bloque de datos anidados, que fueron convertidos a un `DataFrame` de Pandas mediante `pd.json_normalize()` para aplanar la estructura.

### 2. Transformación y Manejo de Inconsistencias
- **Detección de valores nulos:** Se identificó que la variable objetivo `churn` contenía **224 valores vacíos** (espacios en blanco `""`), además de otros campos con inconsistencias, los cuales fueron debidamente tratados.
- **Normalización de columnas:** Los nombres de las columnas fueron estandarizados a minúsculas para facilitar su manipulación.
- **Transformación de variables binarias:** Las respuestas "Yes" y "No" se convirtieron en `1` y `0` respectivamente, y en casos ambiguos ("No internet service", "No phone service") se estableció el valor `-1`.
- **Traducción de variables categóricas:** Diversas categorías fueron traducidas del inglés al español para estandarizar el conjunto de datos (ej. métodos de pago y tipos de contrato).
- **Creación de nueva característica:** Se generó la variable derivada **`cuenta.cuentas_diarias`**, calculada a partir de la división de `cuenta.cargos_mensuales` entre 30, permitiendo observar el gasto diario de los usuarios.

---

## Análisis Exploratorio de Datos (EDA)

Durante el proceso de exploración visual y estadística, se hallaron los siguientes puntos clave:

1. **Distribución general del Churn**  
   - Los gráficos circulares y de barras demostraron una clara desproporción: una minoría significativa de clientes son los que cancelan, mientras que la base mayoritaria permanece activa.

2. **Impacto de variables categóricas**  
   - **Tipo de contrato:** Se visualizó mediante barras apiladas que los clientes con contrato *Mes a mes (Month-to-month)* tienen una probabilidad drásticamente mayor de abandonar el servicio en comparación con los contratos a uno o dos años.
   - **Método de pago:** El pago con *Cheque electrónico (Electronic check)* concentra la mayor cantidad de cancelaciones, mientras que los pagos automáticos (tarjeta de crédito o transferencia bancaria) muestran una mayor retención.

3. **Impacto de variables numéricas**  
   - **Antigüedad (Tenure):** Los histogramas revelaron que la mayor concentración de cancelaciones ocurre en los primeros meses de servicio. Los clientes con mayor tiempo en la empresa (alta antigüedad) tienden a ser mucho más leales.
   - **Cargos mensuales:** Existe una tendencia visible donde facturas mensuales más elevadas se correlacionan con una mayor tasa de evasión.

---

## Conclusiones e Insights

A partir de los análisis realizados, se resumen los siguientes hallazgos principales:

- **Riesgo en el corto plazo:** El contrato mensual (*Mes a mes*) es el mayor predictor de evasión. Los clientes no sienten un compromiso y abandonan rápidamente.
- **Fricción en los pagos:** El método de pago con *Cheque electrónico* parece estar asociado a clientes insatisfechos o con menor nivel de automatización, lo que facilita el proceso de cancelación.
- **El factor tiempo:** Los clientes son altamente vulnerables durante su primer año (*antigüedad baja*); si logran superar esta barrera, su lealtad aumenta considerablemente.
- **Sensibilidad al precio:** Los planes de mayor costo (cargos mensuales elevados) presentan menor tolerancia al error o mal servicio, resultando en un churn más frecuente.

**Cómo estos datos pueden ayudar a reducir la evasión:**
Esta información es clave para que Telecom X cambie su enfoque de retención de uno reactivo a uno predictivo y proactivo. Al conocer los perfiles de riesgo (ej. cliente nuevo con pago electrónico y contrato mensual), el equipo de Data Science puede construir modelos que predigan qué clientes están a punto de cancelar, permitiendo al equipo de marketing lanzar campañas de fidelización y descuentos personalizados antes de que el usuario tome la decisión de irse.

---

## Recomendaciones Estratégicas

1. **Fidelización temprana (Onboarding)**  
   - Implementar programas de bienvenida y seguimiento especial durante los primeros 6 a 12 meses del cliente para asegurar su satisfacción y reducir la fuga temprana.

2. **Incentivos para contratos a largo plazo**  
   - Ofrecer descuentos agresivos, meses gratis o beneficios adicionales de servicio a aquellos usuarios *mes a mes* que decidan migrar a contratos de 1 o 2 años.

3. **Promoción de pagos automáticos**  
   - Desaconsejar el *Cheque electrónico* ofreciendo incentivos (ej. un 5% de descuento en la factura) a los clientes que afilien su línea a una tarjeta de crédito o débito automático.

4. **Revisión de la oferta para planes costosos**  
   - Brindar valor agregado (como suscripciones gratuitas a streaming, mayor velocidad o mejor soporte técnico) a los clientes con cargos mensuales altos para justificar el precio y mitigar su propensión a cancelar.

---

## Archivo y Reproducibilidad

Todo el flujo de trabajo, desde la ingesta de los datos crudos a través de la API hasta la generación de los gráficos de análisis, se encuentra centralizado en el notebook principal: **`Challenge_TelecomX.ipynb`**.  
El entorno utilizado incluye librerías estándar del ecosistema de Data Science como `Pandas`, `Matplotlib` y `Seaborn`.
