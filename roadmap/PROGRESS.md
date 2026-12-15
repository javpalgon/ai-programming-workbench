# Progreso (Javier) — Actividad 1 PEIA

**Última actualización:** 15 diciembre 2026, noche.  
**Entrega oficial:** 8 enero 2027, 23:59. **Objetivo de subida:** 5 enero.  
**Plan maestro:** `roadmap/ROADMAP.md` (no sustituye este fichero: aquí está el estado real).

## Cómo vamos (una línea)

Fase 0 hecha. Fase 1 (pandas) a medias: drill A–C en curso. **No tocar P1–P9 ni el notebook de entrega todavía.**

## Reglas para otros agentes

- Entregable = pandas + matplotlib + informe PDF. **SQL no.**
- No resolver P1–P9 ni escribir `src/*PEIA*` hasta que A–D del drill salgan sin copiar.
- El informe interpretativo lo escribe Javier.
- Chuletas de clase: `practice/class-materials/` (Moodle, días 01–04 + PDFs + `dataset/`).
- Drill que está rellenando: `practice/notebooks/drill-hacia-actividad1.ipynb`.
- Datos del drill: `practice/datasets/unit1/` (mismos CSV que el zip de Moodle). Columnas reales: `OrderStatus`, `PaymentMethod`, `TotalAmount`, `CustomerID`, `Country` (no nombres Olist).

## TODO

### Fase 0 — Orientación

- [x] Leer el enunciado (`docs/assignment/`)
- [x] Tener claras las definiciones: activo, usuarios, dominio, ciclo de vida, nueva deprecación
- [x] Saber qué se sube: `Apellidos_Nombre_PEIA_notebook.ipynb` + `Apellidos_Nombre_PEIA_informe.pdf`

### Fase 1 — Pandas (objetivo: 16 dic, colchón 17)

Drill `drill-hacia-actividad1.ipynb`:

- [x] **A** Auditoría (filas/columnas, nulos `Unnamed`, IDs únicos, `OrderStatus` / `Discontinued`, negativos, `to_datetime`)
- [x] **B.1** No pending → 731 (73,1 %). Usar `!=` y `n / len(orders) * 100` (no `n/10`)
- [x] **B.2** Tabla por estado + % que suman 100 (`agg` count, luego dividir; no `mean` sobre strings)
- [ ] **B.3** Frase: estado más frecuente (pending, 269) sin inventar causas
- [ ] **C.1** Cerrar: `count` + `sum` + `mean`, `.round(2)`, nombres de columnas
- [ ] **C.2** `merge` pedidos–clientes, `groupby` país: `nunique` clientes + `count` pedidos
- [ ] **C.3** Un país: cliente que más gasta; empates todos; nombre con `("FirstName", "first")`
- [ ] **D** % *dentro de* cada país / por año (delivered)
- [ ] **E** Mismo `CustomerID` en varios años (puente a P2/P5) — 17–18 dic
- [ ] **F** `concat` de dos periodos — 17–18 dic
- [ ] **G** Matplotlib (V1–V4 de juguete) — 20–21 dic, no bloquea pandas

Criterio de cierre Fase 1: A–D sin copiar el día 02.

### Fase 2 — Piezas que el ejercicio pide (17–19 dic)

- [ ] Unir los 8 CSV de `src/data/` + columna `trimestre` (solo contar filas e IDs, **sin P1–P9**)
- [ ] Practicar % sobre grupo, empates, booleanos tipo `IsCompliance`

### Fase 3–4 — Gráficos y lab Hogwarts (20–23 dic)

- [ ] G del drill / figuras de clase
- [ ] Notebook de laboratorio en `practice/`, no en `src/`

### Fase 5 — Entrega (2–5 ene)

- [ ] Notebook de entrega en `src/` (auditoría → transformaciones → P1–P9 y V1–V4 → IA)
- [ ] Informe PDF sin código, sin inventar causas
- [ ] Subir el 5 ene

## Qué he aprendido (15 dic, drill A–C)

La Actividad 1 va en **pandas**, no en SQL. Las celdas SQL del día 02 son solo pista.

- Auditoría: `info()`, IDs con duplicados = 0, `Discontinued` es texto `TRUE`/`FALSE`. `to_datetime` cambia el tipo; `errors="coerce"` + `.isna().sum()` **cuenta** fechas que fallan sin petar.
- Filtro “no pending”: `orders["OrderStatus"] != "pending"` (731, 73,1 %). Porcentaje = `n / len(orders) * 100`, no `n / 10`.
- `groupby` solo no enseña tabla (`DataFrameGroupBy`). Hay que `.size()` o `.agg()`.
- `.agg` admite string, lista, dict `{col: calc}`, o nombres `n_pedidos=("OrderID", "count")`.
- No hacer `.agg(["sum", "mean"])` sobre todo el DataFrame: `mean` peta en columnas `str`.
- El % no es un método de `agg`: primero cuentas, luego divides.
- `merge` por `CustomerID`; `how`: `inner` / `left` / `right` / `outer`.
- Nombre al agrupar por cliente: `("FirstName", "first")`, no sumar ni `""`.
- `.rename(columns=...)` y `.round(2)` van **después** del `agg`.
