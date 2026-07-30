# Guía del repositorio — Fase 4 (Implementación)

Esta guía explica cómo está organizado el repositorio del proyecto y cómo publicarlo en GitHub con versionado. Cubre los entregables de la Fase 4: *configuración del repositorio*, *desarrollo modular*, *integración de componentes*, *publicación del prototipo funcional* y *repositorio versionado*.

---

## 1. Estructura del repositorio

Organiza los archivos en tu computador con esta estructura antes de subirlos:

```
modelo-desercion-spadies/
│
├── README.md                     ← descripción del proyecto (ya generado)
├── LICENSE                       ← licencia MIT (ya generado)
├── requirements.txt              ← dependencias (ya generado)
├── .gitignore                    ← archivos a excluir (ya generado)
│
├── datos/
│   ├── crudos/                   ← los 11 CSV del SPADIES (inmutables)
│   │   ├── estrato1.csv
│   │   ├── ... (los 11 archivos)
│   │   └── alto.csv
│   ├── procesados/               ← se genera al ejecutar (vacío al inicio)
│   └── DICCIONARIO.md            ← procedencia de los datos (ya generado)
│
├── notebooks/
│   └── Modelo_Desercion_SPADIES.ipynb   ← notebook documentado (ya generado)
│
├── resultados/
│   ├── figuras/                  ← gráficas exportadas
│   ├── modelos/                  ← modelo entrenado (.joblib)
│   └── metricas/                 ← métricas (.json)
│
└── documentos/                   ← entregables de las fases
    ├── Fase1_Caracterizacion.pdf
    ├── Fase2_Requisitos_ERS.pdf
    ├── Fase3_DAS.pdf
    └── Informe_Resultados.pdf
```

> **Carpetas vacías:** Git no versiona carpetas vacías. Para conservar la estructura, coloca un archivo llamado `.gitkeep` (vacío) dentro de `datos/procesados/`, `resultados/figuras/`, `resultados/modelos/` y `resultados/metricas/`.

---

## 2. Convenciones de nomenclatura

- Nombres de carpetas y archivos en minúsculas, sin espacios ni tildes.
- Los documentos de fase llevan el número de fase al inicio, para que se ordenen solos.
- Los datos crudos usan el patrón `caracteristica+valor` (por ejemplo, `estrato1.csv`, `nivel_bajo.csv`).

---

## 3. Publicación en GitHub — paso a paso

### Opción A — Desde la web (más simple)

1. Entra a [github.com](https://github.com) → botón **New repository**.
2. Nombre sugerido: `modelo-desercion-spadies`. Descripción breve. Visibilidad **Public** (para la ponencia y el portafolio).
3. **No** marques "Add a README" (ya tienes el tuyo).
4. Crea el repositorio y usa **Add file → Upload files** para arrastrar toda la estructura.
5. Escribe un mensaje de commit (por ejemplo, `Versión inicial — Fase 4 completa`) y confirma.

### Opción B — Desde la terminal (versionado profesional)

```bash
# 1. Sitúate en la carpeta del proyecto
cd modelo-desercion-spadies

# 2. Inicializa el repositorio
git init
git branch -M main

# 3. Agrega todos los archivos y haz el primer commit
git add .
git commit -m "Versión inicial — Fase 4: implementación y prototipo funcional"

# 4. Conecta con el repositorio remoto (crea antes uno vacío en GitHub)
git remote add origin https://github.com/TU_USUARIO/modelo-desercion-spadies.git

# 5. Sube el proyecto
git push -u origin main
```

---

## 4. Versionado por fases (recomendado para la evidencia)

Para que el repositorio muestre el avance del proyecto —útil como evidencia ante el semillero—, marca cada fase con una *etiqueta* (tag):

```bash
git tag -a v0.4 -m "Fase 4 — Implementación completa"
git push origin v0.4
```

A medida que cierres las fases 5, 6 y 7, repite con `v0.5`, `v0.6`, `v0.7`. Así queda un historial claro de la evolución del proyecto, y cada entrega tiene un punto exacto al que volver.

---

## 5. Verificación de cierre de la Fase 4

Marca cada punto cuando esté listo:

- [ ] Estructura de carpetas creada
- [ ] README.md, LICENSE, requirements.txt y .gitignore en la raíz
- [ ] Los 11 datos crudos en `datos/crudos/`
- [ ] Notebook documentado en `notebooks/`
- [ ] Documentos de las fases 1 a 3 en `documentos/`
- [ ] Repositorio publicado en GitHub (público)
- [ ] Primer commit y etiqueta `v0.4` creados
- [ ] El README se ve correctamente en la página principal del repositorio

Con todos los puntos marcados, la **Fase 4 queda cerrada**.
