# Unidad didáctica 1, 2 y 3: Python

**MUIA — Programación y entornos de trabajo para la IA**

Fuente: `assignment.pdf` (enunciado oficial).

---

## 1. Objetivo

En este entregable analizarás la evolución de un catálogo de Data Products con Python y pandas, usando un asistente de IA como apoyo técnico. El Ministerio no solo quiere resultados: quiere saber que son correctos, que sabes comprobar lo que la IA te propone y que eres capaz de interpretar los datos con tus propias palabras.

## 2. Enunciado

El Ministerio de Magia ha iniciado una inspección exhaustiva de los Data Products implementados en los distintos departamentos de la Escuela de Magia y Hechicería de Hogwarts. Esta revisión busca asegurar que cada recurso digital está en línea con las regulaciones del mundo mágico, promoviendo un manejo de datos eficaz, seguro y conforme a los estándares de la comunidad mágica.

A lo largo de dos años (2024 y 2025), el Ministerio ha llevado a cabo ocho tomas trimestrales para evaluar el estado de los Data Products y observar su evolución en el tiempo. Tu objetivo como funcionario del Ministerio es elaborar un informe completo que responda a las preguntas de negocio de la sección 4, apoyado en un notebook de análisis.

## 3. Fuente de datos

Descarga los datos en este enlace: `Hogwarts_2024_2025_8T.zip`. El ZIP contiene ocho CSV, uno por trimestre. El nombre de cada fichero indica el año y el trimestre; por ejemplo, `20244T` es el trimestre 4 de 2024 (2024 T4). Todos tienen las mismas columnas:

| Columna | Descripción | Ejemplo |
|---|---|---|
| `ID` | Identificador único del Data Product, en formato `"DPXXX"`. | DP001 |
| `Name` | Nombre breve del Data Product, sin espacios. | TrackHechizo |
| `Descriptive Name` | Nombre descriptivo y expandido del Data Product. | Sistema de Seguimiento de Hechizos |
| `Description` | Breve descripción del Data Product y su contexto de uso en Hogwarts. | Data Product relacionado con encantamientos, utilizado en Hogwarts. |
| `Domain` | Dominio (departamento) de Hogwarts al que pertenece el Data Product. | Defensa Contra las Artes Oscuras |
| `Owner` | Nombre del responsable del Data Product. Un mismo Owner puede aparecer en varios dominios. | Severus Snape |
| `IsCompliance` | Valor booleano que indica si el Data Product cumple los estándares de compliance del Ministerio. | True |
| `Status` | Estado del Data Product: Development, Planned, Production o Deprecated. | Production |
| `Version` | Versión del Data Product en formato `"x.x.x"`. | 1.0.0 |
| `NumberUsers` | Número de usuarios que interactúan con el Data Product, entre 0 y 100. | 75 |

Los CSV del workbench están en `src/data/` (el ZIP original de Moodle también).

### Notas sobre los datos

- Cada fila es un Data Product en una toma trimestral. Un mismo `ID` aparece en varios trimestres.
- El catálogo es acumulativo: ningún `ID` desaparece una vez ha aparecido, aunque pase a Deprecated.
- Los nombres de dominio se escriben sin tildes en los CSV (por ejemplo, `Adivinacion`). Úsalos tal cual al filtrar.
- **Usuarios** es la suma de `NumberUsers`. Una misma persona puede usar varios Data Products, así que es un total de usos, no de personas distintas.
- **Dominio** es siempre la columna `Domain` (no uses área ni departamento) y **trimestre** es cada toma, de 2024 T1 a 2025 T4.

## 4. Ejecución

Para cumplir con los rigurosos estándares del Ministerio y dar claridad a la inspección, entregarás dos piezas: un notebook (`.ipynb`) con todo el código y un informe ejecutivo en PDF para directivos sin conocimientos técnicos.

### Estructura del notebook

Piensa en el notebook como el «backstage» de tu hechizo: ahí se ve cómo llegaste a los resultados. Se organiza en cuatro bloques:

1. **Auditoría de datos.** Antes de responder nada, comprueba la calidad de los datos: formato de `ID` y `Version`, valores de `Status`, rango de `NumberUsers`, nulos, duplicados por ID y trimestre, y coherencia de `Name`, `Domain` y `Owner` de un mismo ID entre trimestres. Presenta una tabla con cada comprobación y su resultado, incluso si no encuentras ninguna anomalía.
2. **Transformaciones y cálculos.** Carga los ocho CSV, unifícalos en un único DataFrame con una columna `trimestre` y calcula todo lo necesario. Cada celda lleva un comentario que explique qué hace.
3. **Resultados finales.** Tablas y variables listas para el informe.
4. **Declaración de IA y verificaciones**, como se describe en la sección 5.

### Informe ejecutivo (PDF)

El segundo entregable es un informe ejecutivo: un documento para los directivos del Ministerio, que no saben programar. No contiene código ni fragmentos de código: solo resultados, tablas, gráficos y texto. Cada resultado va acompañado de una explicación en lenguaje claro que diga qué significa y por qué importa para el Ministerio. Pegar tablas o gráficos sin explicarlos no basta.

### Definiciones comunes

Valen para todas las preguntas:

- **Activo:** Data Product cuyo `Status` no es Deprecated.
- **Usuarios:** suma de `NumberUsers`.
- **Por dominio:** agrupar por la columna `Domain`.

### Preguntas de negocio que el Ministerio quiere resolver

¡Están en juego la seguridad y el buen funcionamiento de los Data Products mágicos! Los temas que debes abordar son los siguientes.

#### A. Estado actual del catálogo (2025 T4)

**P1.** ¿Cuántos Data Products existen en 2025 T4 y cuántos de ellos están activos? Desglósalo por dominio y estado. Indica qué dominio está mejor y cuál peor preparado según el porcentaje de sus Data Products que están en Production, y justifica el criterio.

**P2.** Un Data Product ha completado el ciclo de vida si lo has visto en Development, después en Planned y después en Production, aunque no sea en trimestres consecutivos. ¿Cuántos lo han completado?

- De esos, ¿cuántos siguen en Production en 2025 T4 y cuántos han pasado a Deprecated?
- Tiempo de ciclo = trimestres transcurridos entre su primera toma en Development y su primera toma en Production. Lista los cinco con mayor tiempo de ciclo; si hay empate en el quinto puesto, incluye a todos los empatados.

#### B. Planned o Production, por trimestre

**P3.** En cada trimestre, ¿cuántos Data Products en Planned o Production cumplen compliance y qué porcentaje representan? ¿Bajó ese porcentaje de un trimestre al siguiente? Si no bajó, dilo. Los datos no contienen causas: no las inventes, y explica qué información adicional haría falta para explicar una variación.

**P4.** En cada trimestre y dominio, ¿cuántos usuarios totales hay en Data Products en Planned o Production y cuál es el promedio de usuarios por Data Product?

- En los que no cumplen compliance, ¿cuántos usuarios hay en cada trimestre?

#### C. Deprecated, por trimestre

**P5.** ¿Cuántos Data Products Deprecated hay en cada dominio y trimestre? Se considera **nueva deprecación** un Data Product que pasa a Deprecated desde otro estado entre dos trimestres consecutivos. ¿En qué trimestre hay más?

- ¿Cuántos usuarios siguen conectados a Data Products Deprecated en cada trimestre y qué porcentaje del total de usuarios suponen? (riesgo de seguridad activo)

#### D. Owners (funcionarios), por trimestre

**P6.** ¿Cuántos Owners distintos hay en cada trimestre? Para 2025 T4, ¿cuántos Data Products tiene cada Owner por estado?

**P7.** En 2025 T4, ¿qué Owner tiene más usuarios en Data Products en Planned o Production en cada dominio?

**P8.** En 2025 T4, ¿qué Owner tiene más Data Products Deprecated en cada dominio? Si hay empate, lista a todos los empatados.

**P9.** ¿Hay algún Owner «polifacético» en 2025 T4, es decir, con al menos un Data Product activo en más de un dominio? Indica en cuántos dominios aparece y qué cambiaría si también contaras los Data Products Deprecated.

### Visualizaciones esperadas

No puede faltar una pizca de magia visual en el informe. Las gráficas que espera el Ministerio son:

| # | Gráfica | Definición exacta | Tipo recomendado |
|---|---|---|---|
| V1 | Data Products por dominio y estado 2025 T4 | Con los cuatro estados. | Barras apiladas horizontales |
| V2 | Usuarios en producción por trimestre | Solo `Status = Production`. Una línea por dominio. | Líneas |
| V3 | Data Products totales frente a los que cumplen compliance | Totales: todos los estados. Con compliance: solo Planned o Production con `IsCompliance = True`. | Líneas duales o área |
| V4 | Owners distintos por dominio y trimestre | Todos los estados. | Líneas o barras agrupadas |

Cada gráfico lleva título, ejes con unidades y leyenda, y debe entenderse sin leer el código.

## 5. Uso de la IA generativa

> «La magia es una herramienta poderosa. Usarla sin comprenderla es el camino más corto al desastre.» — Albus Dumbledore

El Ministerio es consciente de que los funcionarios del siglo XXI disponen de poderosos encantamientos tecnológicos conocidos como herramientas de IA generativa. En este ejercicio puedes y debes apoyarte en un asistente de IA para programar. Como toda magia avanzada, su uso requiere criterio, y lo que se evalúa es si sabes comprobar lo que te devuelve.

### Una advertencia antes de empezar: la IA también se equivoca

La IA generativa no es una varita mágica infalible: es más bien un libro de hechizos escrito por aprendices muy entusiastas que a veces inventan palabras. En este ejercicio puede:

- Generar código que parece correcto pero produce resultados erróneos: un `groupby` mal construido, un `merge` que duplica filas sin avisar o un filtro que excluye datos sin que te enteres.
- Inventar causas o tendencias que no existen en los datos si le pides que interprete resultados sin haberlos calculado primero.
- Producir explicaciones genéricas y vacías que no mencionan ninguna cifra real del ejercicio.

Un auror experimentado no lanza un Expelliarmus a ciegas: revisa, verifica y comprende lo que hace. Tú tampoco deberías ejecutar código sin entender qué produce.

### Notebook: tu laboratorio de pociones (uso libre)

Puedes usar IA generativa con total libertad para escribir, depurar y optimizar el código Python; generar comentarios técnicos que expliquen cada celda; resolver dudas de pandas, matplotlib u otras librerías; y generar los gráficos y las tablas de resultados. Lo que sí te pedimos es que entiendas el código que entregas: si la IA genera una celda y tú no sabrías explicarla en voz alta, vuelve a preguntarle hasta que la entiendas.

### Informe en PDF: tu prueba de N.E.W.T. (interpretación propia)

La interpretación, las conclusiones de cada bloque y el resumen ejecutivo son tu aportación, y se espera que los redactes tú. El informe se evalúa por su contenido: cada afirmación debe apoyarse en una cifra de tus tablas, y una causa que los datos no demuestran no puntúa.

### Lo que debes añadir al notebook

Para que tu uso de la IA sea comprobable, el cuarto bloque del notebook incluye:

1. **Declaración de uso de IA** (una celda al final): qué herramienta usaste, para qué tareas, y al menos dos casos concretos en los que la IA se equivocó o hubo que corregirla, con el fragmento erróneo y la corrección.
2. **Verificación independiente** de al menos dos resultados de las preguntas P1 a P9: recálculo por otro método, o comprobación a mano sobre un dominio concreto. Muestra ambas cifras y que coinciden.

### Cómo se puntúa

No se juzga el estilo del texto. Se aplican criterios verificables:

- Cada afirmación del informe debe apoyarse en una cifra que aparezca en tus tablas. Una afirmación sin cifra, o una causa que los datos no pueden demostrar, no puntúa.
- La declaración de IA y las verificaciones se puntúan por su contenido: casos reales y cifras que coinciden, no la herramienta usada.
- El uso de IA en el notebook no se penaliza. Una declaración vacía o genérica, sin casos concretos, no puntúa.

### Plantilla de la declaración de IA

Puedes copiar esta estructura en una celda de texto al final del notebook:

| Apartado | Qué debes contar |
|---|---|
| Herramienta(s) usada(s) | Nombre y versión o modelo, si lo conoces. |
| Tareas para las que la usé | Por ejemplo: escribir una función, depurar un error, generar un gráfico. |
| Caso 1 de corrección | Qué propuso la IA, qué estaba mal, cómo lo detectaste y cómo lo corregiste. Incluye el fragmento erróneo y el corregido. |
| Caso 2 de corrección | Igual que el caso 1, con un error distinto. |
| Verificación 1 | Qué resultado comprobaste (P1 a P9), con qué método alternativo, y las dos cifras que comparas. |
| Verificación 2 | Igual que la verificación 1, sobre otra pregunta. |

## 6. Criterios de evaluación

¡Atención, brujas y magos! El Ministerio de Magia quiere un informe correcto, claro y, sobre todo, entendible para todos. Muchos responsables ministeriales no están familiarizados con esas «cositas técnicas de muggles» como el código y los gráficos. Así que, igual que en un buen encantamiento, aquí se premia tanto la técnica como la presentación. Los pesos son orientativos y el profesor puede ajustarlos.

| Criterio | Qué se valora | Peso |
|---|---|---|
| Corrección de los resultados | Cifras de P1 a P9 correctas, aplicando las definiciones del enunciado. Los empates y las preguntas sin respuesta (por ejemplo, una caída que no existe) se tratan como pide el enunciado. | 30 % |
| Auditoría y verificación | Auditoría de datos completa, dos verificaciones independientes y declaración de uso de IA con casos reales de corrección. | 20 % |
| Interpretación en el informe | Explicaciones y conclusiones propias, en lenguaje claro para un directivo, apoyadas en cifras de tus tablas y sin causas inventadas. | 25 % |
| Claridad del código | Notebook ejecutable de arriba abajo sin errores, celdas comentadas y bloques bien separados. | 10 % |
| Tablas | Títulos claros, datos organizados y legibles para un directivo. | 5 % |
| Gráficos | V1 a V4 con título, ejes con unidades, leyenda y tipo adecuado. | 10 % |

### Claridad del código

Cada celda de código debe estar comentada y describir qué hace, para que incluso el mago más despistado entienda la lógica detrás de cada transformación y cálculo. Piensa que, al leerlo, incluso un auror ocupado debería poder seguir tus razonamientos.

### Formato de tablas

Las tablas deben tener títulos claros y datos organizados. Imagina que son los pergaminos oficiales del Ministerio: todo debe ser legible y directo, sin necesidad de una poción de claridad mental.

### Claridad y nomenclatura de los gráficos

Los gráficos deben tener títulos y etiquetas claras. No se espera que sigas una nomenclatura específica, pero asegúrate de pensar en la audiencia: un buen gráfico es el que le da a cualquier miembro del Ministerio, sin importar su nivel técnico, la capacidad de comprender de un vistazo la situación y evolución de los Data Products en Hogwarts, como si leyera un mapa del Merodeador.

## 7. Entregables

Se esperan dos entregables diferenciados y complementarios.

### Entregable 1: notebook de análisis (`.ipynb`)

- Los cuatro bloques de la sección 4: auditoría de datos, transformaciones y cálculos, resultados finales, y declaración de IA con verificaciones.
- Todo el código necesario para cargar, combinar y transformar los ocho CSV. Usa `pd.concat()` con una columna `trimestre` para unificar los datos.
- Cada celda comentada explicando qué hace. Puede haber sido asistida por IA.
- Las gráficas se generan aquí y pueden guardarse como imágenes para el informe.
- El notebook debe poder ejecutarse de arriba abajo sin errores.

**Uso de IA generativa:** permitido como apoyo.

### Entregable 2: informe ejecutivo (PDF)

- Es un informe ejecutivo para directivos del Ministerio sin conocimientos técnicos. No contiene código: solo resultados, tablas, gráficos y explicaciones en lenguaje claro.
- Cada tabla y cada gráfico lleva una explicación que diga qué muestra y qué implica para el Ministerio.
- Estructura recomendada: resumen ejecutivo breve, los cuatro bloques A a D con sus tablas y gráficos, y una conclusión por cada bloque que resuma los hallazgos clave.
- Responde cada pregunta de negocio (P1 a P9) con una tabla o un párrafo claro y conciso.
- Incluye las cuatro visualizaciones requeridas (V1 a V4) con contexto narrativo.
- Formato libre: Word exportado a PDF, Markdown exportado desde el notebook, o cualquier otra herramienta de composición de documentos.

El texto interpretativo lo redactas tú (sección 5).

### Condiciones de entrega

- Nombre de los ficheros: `Apellidos_Nombre_PEIA_notebook.ipynb` y `Apellidos_Nombre_PEIA_informe.pdf`.
- Plataforma: campus virtual.

En este workbench, el código evaluable se trabaja en `src/`.
