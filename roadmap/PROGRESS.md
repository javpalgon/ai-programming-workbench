# Progreso (Javier) — Actividad 1 PEIA

**Última actualización:** 15 diciembre 2026, ~23:00.  
**Entrega oficial:** 8 enero 2027, 23:59. **Objetivo de subida:** 5 enero.  
**Plan maestro:** `roadmap/ROADMAP.md`. Este fichero es el estado real; el roadmap es el calendario.

## Cómo vamos

Fase 0 cerrada. Fase 1: drill de pandas **A, B y C hechos** (B.3 es solo una frase). **D–G pendientes.** No hay notebook de entrega ni P1–P9.

Sesión de hoy: ~A–C en `practice/notebooks/drill-hacia-actividad1.ipynb` con `practice/datasets/unit1/`. Mañana: **D** (porcentajes dentro de cada país / por año).

## Reglas para otros agentes

- Entregable = pandas + matplotlib + informe PDF. **SQL no.**
- No resolver P1–P9 ni crear `src/*PEIA*` hasta que D (y mejor E–F) salgan sin copiar el día 02.
- El informe interpretativo lo escribe Javier.
- Chuletas Moodle: `practice/class-materials/` (días 01–04, PDFs, `dataset/`).
- Drill en curso: `practice/notebooks/drill-hacia-actividad1.ipynb`.
- Columnas reales del drill: `OrderStatus`, `PaymentMethod`, `TotalAmount`, `ShippingFee`, `CustomerID`, `Country`, `FirstName`. No son los nombres de Olist.

## TODO

### Fase 0 — Orientación

- [x] Enunciado leído (`docs/assignment/`)
- [x] Definiciones: activo, usuarios, dominio, ciclo de vida, nueva deprecación
- [x] Entrega: `Apellidos_Nombre_PEIA_notebook.ipynb` + `Apellidos_Nombre_PEIA_informe.pdf`

### Fase 1 — Pandas (cierre A–D: 16 dic, colchón 17)

- [x] **A** Auditoría: 1000×13 pedidos (3 `Unnamed` vacías), 1000×10 clientes (1 vacía), 1000×9 productos limpios; IDs únicos; `OrderStatus` / `Discontinued`; 0 negativos; `to_datetime`
- [x] **B.1** No pending: 731 pedidos, 73,1 % (`!= "pending"`)
- [x] **B.2** Conteos por estado + % sobre el total (suman 100): pending 26,9 %, shipped 26,8 %, processing 23,5 %, delivered 22,8 %
- [ ] **B.3** Una frase: el estado más frecuente es pending (269). Sin inventar causas
- [x] **C.1** Por `PaymentMethod`: `count` / `sum` / `mean` + `.round(2)`
- [x] **C.2** `merge` inner pedidos–clientes por `CustomerID` (trae `Country`, `FirstName`)
- [x] **C.3** Portugal: `groupby` cliente, `nombre=("FirstName","first")`, `gastado=sum`, ordenado. Máximo: CustomerID 526 Marv, 9424.96. Sin empate en el primero
- [ ] **D** % delivered *dentro de* cada país y por año — **siguiente**
- [ ] **E** Mismo `CustomerID` en varios años — 17–18 dic
- [ ] **F** `concat` de dos periodos — 17–18 dic
- [ ] **G** Matplotlib tipo V1–V4 — 20–21 dic

Criterio de cierre Fase 1: A–D sin copiar el día 02.

### Fase 2 — Piezas del ejercicio (17–19 dic)

- [ ] Unir 8 CSV de `src/data/` + `trimestre` (solo filas e IDs, **sin P1–P9**)
- [ ] % sobre grupo, empates, booleanos tipo `IsCompliance`

### Fase 3–4 — Gráficos y lab Hogwarts (20–23 dic)

- [ ] G del drill / figuras de clase
- [ ] Lab en `practice/`, no en `src/`

### Fase 5 — Entrega (2–5 ene)

- [ ] Notebook en `src/`
- [ ] Informe PDF sin código, sin inventar causas
- [ ] Subir el 5 ene

## Qué he aprendido (15 dic)

La Actividad 1 se programa en **pandas**, no en SQL. Las celdas SQL del día 02 explican la misma pregunta; no se pegan al entregable.

**A — calidad.** Los CSV de clase no están “perfectos”: `order.csv` tiene tres columnas sin nombre, todas NaN, por comas de más. Eso es exactamente el tipo de cosa que pide el bloque 1 de Hogwarts. `Discontinued` llega como strings `TRUE`/`FALSE`; en Hogwarts `IsCompliance` puede hacer lo mismo. Para negativos, hay que `.sum()` de la máscara y **no reutilizar** el mismo nombre de variable (si asignas `TotalAmount` y luego `ShippingFee` al mismo objeto, pierdes el primero). Convertir fechas con `pd.to_datetime` muta el tipo; `errors="coerce"` + `.isna().sum()` es la comprobación que no revienta si hay basura.

**B — filtrar y contar.** “Los que no están pending” es una condición (`!=`), no tres `==` unidos. 731/1000 = 73,1 %. Escribir `n/10` da el mismo número **solo** porque hay 1000 filas; la fórmula correcta es `n / len(orders) * 100`. `groupby` sin `.size()`/`.agg()` no es una tabla, es un `DataFrameGroupBy`. El porcentaje por estado se calcula **después** de contar, no con `mean` (pandas intenta la media también en columnas de texto y peta).

**C — resumir y unir.** `.agg` puede ser un string, una lista, un dict `{columna: cálculo}`, o kwargs con nombre. `.round(2)` y `.rename` van **después**. `merge(..., on="CustomerID", how=...)`: `inner` / `left` / `right` / `outer`. `count` cuenta pedidos; `nunique` cuenta clientes distintos. Un nombre no se agrega con `sum` ni con `""`: se usa `"first"`. En Portugal no había empate en el máximo (Marv 9424.96); en P2/P8 de Hogwarts sí habrá que listar empatados.

Siguiente hueco conceptual (D): el % **dentro de un grupo** (delivered / pedidos de ese país), no el % sobre el total. Eso es P1/P3/P5.
