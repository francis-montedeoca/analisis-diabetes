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

## Limitaciones
- La regresión lineal no es ideal para clasificación binaria
- Variables importantes ausentes: alimentación, actividad física, estrés
- Modelos más avanzados como Regresión Logística o Random Forest 
  mejorarían significativamente la predicción

## Conclusión
La diabetes es una enfermedad multifactorial donde la glucosa 
sigue siendo el predictor más importante, pero cuya detección 
mejora considerablemente analizando múltiples variables clínicas 
en conjunto. Se recomienda priorizar el monitoreo de pacientes 
con glucosa elevada, BMI alto y edad avanzada.

## Archivos
- `diabetes_analysis.ipynb` — Notebook completo con el análisis
