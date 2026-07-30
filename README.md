# Modelo de Analítica Educativa para la Predicción de la Deserción Estudiantil

**Semillero SEDETES · Corporación Universitaria Minuto de Dios (UNIMINUTO)**
Programa de Ingeniería de Sistemas · Práctica Profesional de Investigación

---

## Descripción

Este proyecto desarrolla un modelo de *machine learning* que estima el riesgo de deserción en la educación superior colombiana a partir de datos abiertos del **SPADIES 3.0** (Sistema para la Prevención y Análisis de la Deserción, Ministerio de Educación Nacional).

El sistema no administra información: la transforma en conocimiento predictivo. Toma la trayectoria histórica de deserción de distintas subpoblaciones de estudiantes y aprende qué perfiles presentan mayor riesgo de abandono, junto con los factores que lo explican.

El objetivo es aportar información accionable a los equipos de bienestar universitario e instituciones de educación superior para orientar sus estrategias de permanencia.

## Estado del proyecto

| Fase | Descripción | Estado |
|------|-------------|--------|
| Fase 1 | Caracterización del problema y del contexto | Completada |
| Fase 2 | Especificación de requisitos (ERS/SRS) | Completada |
| Fase 3 | Diseño de arquitectura del software (DAS) | Completada |
| Fase 4 | Implementación y análisis de resultados | En curso |

## Arquitectura

El sistema es un **pipeline analítico por lotes** organizado en cinco capas secuenciales de responsabilidad única. El dato fluye en una sola dirección, y cada capa entrega un artefacto verificable a la siguiente:

```
Consultas SPADIES (CSV)
        │
        ▼
  C-1  Ingesta          →  carga y valida los datos
        ▼
  C-2  Preparación      →  limpia, codifica y normaliza
        ▼
  C-3  Exploración      →  analiza y selecciona variables
        ▼
  C-4  Modelado         →  entrena y evalúa dos modelos
        ▼
  C-5  Presentación     →  visualiza e interpreta resultados
```

El diseño sigue el ciclo de referencia CRISP-DM y los estándares ISO/IEC/IEEE 42010 (descripción de arquitectura) e ISO/IEC/IEEE 12207 (procesos del ciclo de vida).

## Datos

- **Fuente:** consultas de "Deserción por Cohorte" del portal público SPADIES 3.0, con cálculo por Sistema.
- **Naturaleza:** datos **agregados y anonimizados** por el Ministerio de Educación. El sistema no procesa datos personales identificables.
- **Unidad de análisis:** el grupo (cohorte × subpoblación), no el estudiante individual.
- **Variable objetivo:** tasa de deserción al semestre 10, binarizada en "Alta" o "Baja" según la mediana del conjunto.
- **Matriz analítica:** 468 grupos derivados de 11 subpoblaciones (6 por estrato, 2 por sexo, 3 por nivel Saber 11).

El registro de procedencia de cada archivo se documenta en `datos/DICCIONARIO.md`.

## Modelos y resultados

Se entrenan y comparan dos algoritmos de clasificación supervisada, con partición estratificada 70/30, semilla fija y ponderación de clases:

| Modelo | Exactitud | Precisión | Recall | F1 | AUC-ROC |
|--------|:---------:|:---------:|:------:|:--:|:-------:|
| Regresión Logística | 0,929 | 0,984 | 0,871 | 0,924 | 0,964 |
| **Random Forest** | **0,936** | 0,969 | **0,900** | **0,933** | **0,976** |

El Random Forest obtiene el mejor desempeño. Los factores de mayor peso predictivo son el nivel académico de ingreso (Saber 11) y el estrato socioeconómico, coherentes con la literatura sobre deserción en Colombia.

> **Alcance:** el modelo clasifica grupos, no estudiantes individuales. Dado que cada consulta filtró una sola característica, no captura interacciones entre variables; su incorporación se documenta como línea de extensión.

## Estructura del repositorio

```
├── datos/
│   ├── crudos/            # CSV descargados del SPADIES (inmutables)
│   ├── procesados/        # matriz analítica generada por el pipeline
│   └── DICCIONARIO.md     # procedencia de cada archivo de datos
├── notebooks/
│   └── Modelo_Desercion_SPADIES.ipynb
├── resultados/
│   ├── figuras/           # gráficas exportadas
│   ├── modelos/           # modelo entrenado (.joblib)
│   └── metricas/          # registro de métricas (.json)
├── documentos/            # entregables de las fases 1 a 4
└── README.md
```

## Cómo ejecutar

1. Descarga las 11 consultas de "Deserción por Cohorte" del portal SPADIES 3.0 (formato Porcentajes) y colócalas en `datos/crudos/`.
2. Sube la carpeta a tu Google Drive.
3. Abre `notebooks/Modelo_Desercion_SPADIES.ipynb` en Google Colab.
4. Ejecuta la celda de configuración para montar el Drive y ajusta la ruta de la carpeta de datos.
5. Ejecuta el resto de las celdas en orden, o usa *Entorno de ejecución → Ejecutar todo*.

### Dependencias

Todas de código abierto, preinstaladas en Google Colab:

`python 3.x` · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `seaborn` · `joblib`

## Reproducibilidad

El pipeline es determinista: la fijación de una semilla aleatoria única (`random_state = 42`) garantiza que dos ejecuciones distintas produzcan resultados idénticos. La ejecución del notebook en un entorno independiente reprodujo exactamente las métricas reportadas.

## Créditos

- **Estudiante investigador:** Marcos Vega Angulo
- **Tutora:** Carmen Rubio
- **Semillero:** SEDETES — UNIMINUTO

## Fuente de datos

Ministerio de Educación Nacional. (2018). *SPADIES 3.0: Sistema para la Prevención y Análisis de la Deserción en las Instituciones de Educación Superior.* https://www.mineducacion.gov.co/sistemasinfo/spadies/
