# Diccionario y procedencia de los datos

Este documento registra el origen exacto de cada archivo de datos, de modo que un tercero pueda replicar la recolección desde el portal SPADIES 3.0.

## Fuente

Todas las consultas se realizaron en el portal público **SPADIES 3.0** del Ministerio de Educación Nacional (https://www.mineducacion.gov.co/sistemasinfo/spadies/), como *Usuario Público Registrado*.

## Parámetros comunes a todas las consultas

| Parámetro | Valor |
|-----------|-------|
| Tipo de consulta | Deserción por Cohorte |
| Tipo de cálculo | Sistema |
| Institución (IES) | Sin filtro (todas) |
| Formato descargado | Porcentajes |

Cada consulta aísla **una sola** característica de caracterización, dejando el resto sin filtrar. Así, cada archivo mide el efecto puro de esa característica sobre la deserción.

## Archivos de datos

| Archivo | Filtro aplicado (característica = valor) | Cohortes |
|---------|------------------------------------------|:--------:|
| `estrato1.csv` | Estrato Saber 11 = 1 | 53 |
| `estrato2.csv` | Estrato Saber 11 = 2 | 54 |
| `estrato3.csv` | Estrato Saber 11 = 3 | 54 |
| `estrato4.csv` | Estrato Saber 11 = 4 | 53 |
| `estrato5.csv` | Estrato Saber 11 = 5 | 51 |
| `estrato6.csv` | Estrato Saber 11 = 6 | 50 |
| `mujer.csv` | Sexo Saber 11 = Mujer | 54 |
| `hombre.csv` | Sexo Saber 11 = Hombre | 54 |
| `bajo.csv` | Nivel Saber 11 = Bajo | 54 |
| `medio.csv` | Nivel Saber 11 = Medio | 54 |
| `alto.csv` | Nivel Saber 11 = Alto | 53 |

## Estructura de cada archivo

Cada CSV se descarga con separador punto y coma (`;`) y codificación UTF-8. Su estructura es:

| Columna | Significado |
|---------|-------------|
| `COHORTE` | Período de ingreso del grupo (por ejemplo, `2010-1`) |
| `S1`, `S2`, … `S54` | Porcentaje acumulado de deserción en cada semestre transcurrido en el sistema |

El valor de la columna `S10` (deserción acumulada al semestre 10) es el que se emplea como base de la variable objetivo, por ser un horizonte comparable entre cohortes.

## Variables de caracterización

| Variable | Tipo | Descripción |
|----------|------|-------------|
| Estrato Saber 11 | Socioeconómica | Estrato de la vivienda del estudiante al presentar el examen Saber 11 (1 a 6) |
| Sexo Saber 11 | Demográfica | Sexo reportado en el examen Saber 11 |
| Nivel Saber 11 | Académica | Nivel de desempeño en el examen de Estado Saber 11 (Bajo / Medio / Alto) |

> **Nota sobre Saber 11 vs. Saber PRO:** se utiliza el examen **Saber 11** (presentado al terminar el bachillerato, antes del ingreso a la educación superior) porque sus datos existen para todos los estudiantes, incluidos los que desertan. El examen Saber PRO se presenta al graduarse, por lo que no está disponible para quienes abandonaron.
