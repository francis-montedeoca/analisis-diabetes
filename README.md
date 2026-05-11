# Análisis Clínico — Diabetes

## Descripción
Análisis exploratorio de variables clínicas para identificar 
factores asociados al diagnóstico de diabetes en 768 pacientes.

## Pregunta de negocio
¿Qué factores clínicos están más asociados al diagnóstico 
de diabetes y pueden ayudar a identificar pacientes en riesgo?

## Dataset
- **Fuente:** Pima Indians Diabetes Database
- **Registros:** 768 pacientes
- **Variables:** 9 columnas clínicas

## Herramientas utilizadas
- Python
- Pandas
- Matplotlib
- Seaborn
- Scipy
- Scikit-learn

## Proceso
1. Carga y exploración inicial
2. Detección de valores imposibles (ceros médicos)
3. Limpieza e imputación con mediana
4. Análisis estadístico y pruebas de hipótesis
5. Correlación con el diagnóstico
6. Regresión lineal simple y múltiple

## Hallazgos principales
- Las **7 variables clínicas** mostraron diferencias estadísticamente significativas (p < 0.0001)
- **Glucosa** es el predictor más fuerte (correlación: 0.49)
- **BMI** es el segundo factor más relevante (correlación: 0.31)
- Un paciente con glucosa de 160 tiene **64.5%** de probabilidad de diabetes
- El modelo multivariable explica el **32%** de la variación en el diagnóstico

## Perfil de mayor riesgo
> Paciente con glucosa elevada + BMI alto + edad avanzada

---

## Informe completo de análisis

### Contexto del análisis
El dataset analizado está compuesto por 768 registros distribuidos 
en 9 columnas, correspondientes a variables clínicas utilizadas 
para evaluar el riesgo de diabetes en pacientes. Entre las variables 
estudiadas se encuentran niveles de glucosa, presión arterial, 
índice de masa corporal (BMI), grosor del pliegue cutáneo, niveles 
de insulina, edad, embarazos y antecedentes hereditarios de diabetes.

El objetivo principal fue identificar qué variables tienen mayor 
relación con el diagnóstico de diabetes y evaluar la calidad de 
los datos antes de construir modelos estadísticos.

---

### Limpieza y preparación de datos
Durante la exploración se detectó un problema crítico: múltiples 
variables clínicas contenían valores en cero, algo médicamente 
imposible en pacientes vivos. Esto ocurre porque históricamente 
algunos sistemas médicos registraban valores faltantes como "0".

**Valores en cero detectados:**
| Variable | Valores en 0 | Porcentaje |
|---|---|---|
| Glucose | 5 | 0.7% |
| BloodPressure | 35 | 4.6% |
| SkinThickness | 227 | 29.6% |
| Insulin | 374 | 48.7% |
| BMI | 11 | 1.4% |

**Decisión para Insulin (48.7% de ceros):**
Se realizó análisis estadístico previo:
- Media: 155.55
- Mediana: 125.00
- Desviación estándar: 118.78 (76% de la media)

Dado el alto sesgo y dispersión, la mediana resultó más 
representativa. Se imputaron los ceros con la mediana de 
cada variable respectiva.

---

### Hallazgos principales

#### Distribución del diagnóstico
- **34.9%** de los pacientes tienen diabetes
- **65.1%** no tienen diabetes

#### Todas las variables son estadísticamente significativas
Las 7 variables clínicas mostraron diferencias significativas 
entre pacientes diabéticos y no diabéticos (p < 0.0001).

#### Correlación con el diagnóstico
| Variable | Correlación |
|---|---|
| Glucose | 0.4928 |
| BMI | 0.3120 |
| Age | 0.2384 |
| Pregnancies | 0.2219 |
| SkinThickness | 0.2149 |
| Insulin | 0.2038 |
| DiabetesPedigreeFunction | 0.1738 |
| BloodPressure | 0.1657 |

#### Modelo de regresión
- **R² con solo Glucosa:** 0.2428
- **R² con todas las variables:** 0.3212
- **Predicción:** Glucosa de 160 → 64.5% de probabilidad de diabetes

---

### Interpretación clínica

**Glucose (0.4928):** Principal indicador del riesgo diabético. 
El nivel de glucosa en sangre es la base del diagnóstico clínico.

**BMI (0.3120):** El sobrepeso y la obesidad están directamente 
relacionados con la resistencia a la insulina.

**Age (0.2384):** Con la edad disminuye la capacidad funcional 
del páncreas para producir insulina.

**Pregnancies (0.2219):** La diabetes gestacional incrementa 
el riesgo futuro de diabetes tipo 2.

**DiabetesPedigreeFunction:** Confirma la influencia hereditaria 
de la enfermedad.

---

### Limitaciones del análisis

**Variables faltantes:**
- Alimentación y hábitos nutricionales
- Actividad física
- Niveles de estrés
- Antecedentes clínicos detallados

**Limitaciones metodológicas:**
El R² de 0.32 es razonable en contextos médicos complejos. 
La regresión lineal no es ideal para clasificación binaria. 
Se recomienda usar modelos más especializados como:
- Regresión Logística
- Random Forest
- XGBoost

---

### Recomendaciones clínicas

**1. Monitoreo prioritario de glucosa y BMI**
Dar prioridad a pacientes con niveles elevados de glucosa 
y BMI alto como indicadores de alerta temprana.

**2. Controles preventivos por edad y embarazos**
Implementar controles más frecuentes en pacientes mayores 
y mujeres con antecedentes de diabetes gestacional.

**3. Evaluación de antecedentes familiares**
Usar la función hereditaria como factor de alerta temprana 
en el perfil de riesgo del paciente.

**4. Modelos predictivos avanzados**
Utilizar modelos más avanzados para apoyar la toma de 
decisiones clínicas y detectar pacientes en riesgo de 
forma más temprana y precisa.

---

### Conclusión general
El análisis confirma que la diabetes es una enfermedad compleja 
y multifactorial, donde la glucosa sigue siendo el predictor 
más importante, pero cuya detección mejora considerablemente 
cuando se analizan múltiples variables clínicas en conjunto.

Un sistema de alerta temprana basado en glucosa, BMI y edad 
podría identificar pacientes en riesgo antes de que desarrollen 
complicaciones graves, reduciendo costos clínicos y mejorando 
la calidad de vida de los pacientes.

---

## Limitaciones
- Análisis descriptivo y exploratorio
- Variables importantes ausentes: alimentación, actividad física, estrés
- Modelos avanzados recomendados: Regresión Logística, Random Forest

## Archivos
- `diabetes_analysis.ipynb` — Notebook completo con el análisis
