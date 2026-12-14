# Roadmap: aprender UD1–UD3 y resolver Actividad 1

**Objetivo:** dominar Python, pandas y matplotlib de la asignatura, y con eso entregar Actividad 1 (notebook + informe PDF).

**Fecha límite:** viernes 8 de enero de 2027, 23:59. Hoy es 14 de diciembre: quedan unas 3,5 semanas.

**Regla de este plan:** no resolver todavía las preguntas P1–P9. Primero estudiar y practicar; el ejercicio se hace cuando te veas capaz de explicar el código en voz alta.

---

## Estructura del workbench

| Ruta | Para qué |
|---|---|
| `docs/assignment/assignment.pdf` | Enunciado oficial (PDF) |
| `docs/assignment/assignment.md` | El mismo enunciado en Markdown (español) |
| `src/` | Código evaluable (notebook de entrega) |
| `src/data/` | Los 8 CSV de Hogwarts + el ZIP original |
| `practice/notebooks/` | Notebooks de clase (día 01 y 02) |
| `practice/datasets/unit1/` | Datasets de práctica (clientes, pedidos, productos) |
| `practice/business-questions.md` | Preguntas de negocio (misma forma de pensar que P1–P9) |
| `roadmap/` | Este plan (Markdown + HTML) |

Ocho tomas trimestrales, de 50 filas (2024 T1) a 136 (2025 T4). Columnas: `ID`, `Name`, `Descriptive Name`, `Description`, `Domain`, `Owner`, `IsCompliance`, `Status`, `Version`, `NumberUsers`.

Los CSV se llaman `hogwarts-2024-t1.csv` … `hogwarts-2025-t4.csv`. En Moodle venían como `Hogwards` (typo).

---

## Qué hay fuera de este workbench

- `tema1/` — teoría UD1 y cheat sheets de NumPy, pandas, matplotlib y SQL (carpeta hermana del workbench)

El ejercicio **no pide** scikit-learn ni TensorFlow (UD3). Es un EDA con pandas + matplotlib + un informe ejecutivo.

---

## Fase 0 — Orientación (1 sesión)

Leer el enunciado entero (`docs/assignment/`). Anotar, sin calcular nada:

1. Qué hay que entregar y con qué nombre de ficheros.
2. Definiciones del enunciado: *activo*, *usuarios*, *por dominio*, *ciclo de vida*, *nueva deprecación*.
3. Qué bloque de la rúbrica pesa más (corrección 30 %, interpretación 25 %, auditoría/IA 20 %).

Criterio de cierre: puedes explicar a alguien, en 3 minutos, qué pide el Ministerio y qué dos ficheros hay que subir.

---

## Fase 1 — Pandas de clase (lo que queda: 14–16 dic)

Trabajar con los notebooks de `practice/`, no con Hogwarts.

Repasar hasta poder hacerlo sin copiar:

- `read_csv`, `head`/`tail`, `info`, `describe`, `dtypes`
- filtros booleanos (`==`, `isin`, `&` / `|`)
- `groupby` + `agg` / `size` / `mean` / `sum`
- `merge` / `concat`
- nulos, duplicados, `value_counts`

Material: `practice/notebooks/day-01-programming-environments.ipynb` y `day-02-class-exercises.ipynb`, `Pandas_Cheat_Sheet.pdf` en `tema1/`, y las preguntas de `practice/business-questions.md` pensadas en pandas (groupby ≈ GROUP BY, filtros ≈ WHERE).

Criterio de cierre: coges `practice/datasets/unit1/order.csv` + `customer.csv` y, sin mirar soluciones, respondes 4–5 de esas preguntas de negocio en pandas.

---

## Fase 2 — Lo que el ejercicio exige y la clase apenas cubre (unos 4–5 días)

Practicar estas piezas con datasets de clase o con Hogwarts **solo para explorar**, no para responder P1–P9:

| Pieza | Dónde aparece en el ejercicio |
|---|---|
| `pd.concat` de varios CSV + columna `trimestre` | Unificar las 8 tomas |
| Auditoría: nulos, duplicados, rangos, formatos | Bloque 1 del notebook |
| Un mismo `ID` a lo largo del tiempo | P2 (ciclo de vida), P5 (nueva deprecación) |
| Porcentajes sobre un grupo (`transform` o `sum` del grupo) | P1, P3, P5 |
| Empates (no cortar en el quinto si hay empate) | P2, P8 |
| Booleanos `IsCompliance` (True/False, a veces strings) | P3, P4 |

Criterio de cierre: unes los 8 CSV de `src/data/` en un DataFrame, creas `trimestre`, y sabes decir cuántas filas y cuántos `ID` distintos hay. Todavía no contestas las preguntas de negocio.

---

## Fase 3 — Gráficos (2–3 días)

Cheat sheet: `tema1/matplotlib_cheatsheets.pdf`. Objetivo: las 4 figuras del enunciado, primero con datos de juguete o de clase.

- V1 barras apiladas horizontales
- V2 líneas (una serie por dominio)
- V3 dos series en el tiempo (totales vs compliance)
- V4 líneas o barras agrupadas

Cada gráfico: título, ejes con unidades, leyenda. Tiene que entenderse sin leer el código.

Criterio de cierre: reproduces un gráfico de clase (día 01) y uno de tipo V1/V2 sin mirar el notebook.

---

## Fase 4 — Laboratorio Hogwarts, aún sin entrega (3–4 días)

Notebook de práctica en `practice/`, **aparte** del entregable en `src/`. Solo exploración:

1. Auditoría de calidad (formato de `ID` y `Version`, valores de `Status`, rango de `NumberUsers`, nulos, duplicados por ID+trimestre, si Name/Domain/Owner de un ID cambian).
2. Conteos simples: productos por trimestre, por dominio, por estado.
3. Un par de gráficos sucios para ver la forma de los datos.

Si sales con cifras de P1–P9, las dejas en el laboratorio. El notebook de entrega se escribe después, limpio, en `src/`.

Criterio de cierre: tienes una tabla de auditoría y no te sorprende ninguna columna.

---

## Fase 5 — Hacer el ejercicio (última semana, o cuando cumplas los criterios)

Orden recomendado, alineado con el enunciado:

1. Notebook bloque 1: auditoría.
2. Bloque 2: transformaciones (concat, trimestre, columnas auxiliares).
3. Bloque 3: P1 → P9 y V1 → V4.
4. Bloque 4: declaración de IA (herramienta, tareas, **dos errores reales** que hayas corregido) y **dos verificaciones** por otro método.
5. Informe PDF: sin código, cada cifra explicada, sin inventar causas.

Nombres: `Apellidos_Nombre_PEIA_notebook.ipynb` y `Apellidos_Nombre_PEIA_informe.pdf` (en `src/`).

Criterio de cierre: el notebook corre de arriba abajo; cada afirmación del PDF apunta a una cifra de una tabla tuya.

---

## Cómo usar Cursor en este plan

- **Ahora (fases 0–4):** dudas de pandas/matplotlib, revisar tus notebooks de clase, explicar un error, proponer ejercicios extra. No pedir las respuestas de P1–P9.
- **Cuando te veas listo:** hacer tú el ejercicio y pedir revisión, o pedirme que vaya bloque a bloque contigo (tú decides el ritmo).
- **Siempre:** el informe interpretativo tiene que ser tuyo; el enunciado lo puntúa así.

---

## Calendario con Navidad floja (objetivo: no llegar al 8)

Ritmo: 90 min entre semana, 2–3 h el sábado o el domingo. Total real: **36–40 h**. Fecha de subida: **5 de enero**. El 8 es colchón.

Hoy (14 dic) estás en la fase 1. Quedan ~10 días útiles antes de Nochebuena.

| Fase | Horas | Cuándo | Sesiones |
|---|---|---|---|
| 0 Orientación | 2 h | Si no está hecha: hoy | 1 sesión |
| 1 Pandas | resto de 8–10 h | 14–16 dic | Noches de 90 min + el fin de semana |
| 2 Piezas | 5–6 h | 17–19 dic | 3 sesiones |
| 3 Matplotlib | 4–5 h | 20–21 dic | 2 sesiones |
| 4 Lab Hogwarts | 4–5 h | 22–23 dic | 2 sesiones. Cerrar antes de Nochebuena |
| Navidad | 0–2 h | 24 dic – 1 ene | Solo si el lab quedó a medias (27 o 28) |
| 5 Entrega | 10–12 h | 2–5 ene | Subir el 5. Reyes (6) y el 8, fuera |

Si en la semana del 17 aún te trabas con `groupby`, recorta matplotlib a una sesión y alarga pandas: el cuello de botella no es el gráfico, es pandas + las definiciones del enunciado.
