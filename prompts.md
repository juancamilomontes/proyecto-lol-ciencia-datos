# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Nota:** por indicación del instructor, los prompts de esta bitácora se reconstruyeron siguiendo la guía de la actividad y la presentación «Fundamentos de Prompt Engineering»: muestran cómo debía formularse cada prompt para obtener los resultados que están en el repositorio. Los prompts originales de la conversación con el asistente están en [`docs/ai_conversations/original_prompt_log.md`](docs/ai_conversations/original_prompt_log.md). Las evidencias, los errores detectados y las verificaciones son los reales.

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Juan Camilo Montes Velásquez |
| Ficha | 3223873 |
| Nombre del proyecto | ¿Qué gana una partida de League of Legends? |
| Pregunta analítica | ¿Qué variables de los primeros 15 minutos de una partida (diferencia de oro, torres y objetivos neutrales) influyen más en la probabilidad de ganar en partidas profesionales de League of Legends, y se mantienen en partidas ranked de alto nivel? |
| URL del repositorio | https://github.com/juancamilomontes/proyecto-lol-ciencia-datos |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (Anthropic), modelo Claude Opus 5.5, en la aplicación de escritorio Claude Code |

---

## Índice

1. Catálogo de técnicas de prompting
2. Planteamiento: pregunta analítica y subpreguntas
3. Diccionario de datos y verificación del dataset
4. Carga y validación de los datos
5. Análisis univariado
6. Análisis bivariado y por segmentos
7. Visualización de datos
8. Hallazgos, respuesta a la pregunta y recomendaciones
9. Informe analítico
10. Versionamiento y documentación del repositorio
11. Sustentación
12. Depuración y corrección de errores
13. Resumen y reflexión sobre el uso de la IA

---

## 0. Catálogo de técnicas de prompting

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| Zero-shot | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| Few-shot | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| Rol o persona | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| Contexto estructurado | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| Formato de salida | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| Delimitadores | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| Restricciones | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| Cadena de pensamiento (paso a paso) | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| Descomposición o encadenamiento de prompts | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| Refinamiento iterativo | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| Autoverificación o crítica | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| Generación de alternativas | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## 1. Planteamiento: pregunta analítica y subpreguntas

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Dividir la pregunta analítica en subpreguntas que se puedan responder con las columnas del dataset |
| Evidencia del resultado | Subpreguntas SP1 a SP4 en el Momento 2 de `notebooks/analytical_report.ipynb` y en la sección 3 de `reports/analytical_report.md` (commit `b6e3bd6`) |

```text
Actúa como analista de datos senior. Mi proyecto analiza qué hace ganar una partida de League of Legends.
Pregunta analítica: ¿Qué variables de los primeros 15 minutos (diferencia de oro, torres y objetivos neutrales) influyen más en la probabilidad de ganar en partidas profesionales, y se mantienen en partidas ranked de alto nivel?
Tengo dos datasets procesados:
- pro_teams_clean.parquet: una fila por equipo en una partida profesional de 2025. Columnas: game_id (texto), league (categoría), date (fecha), side (blue/red), result (0/1), first_blood, first_dragon, first_herald, first_tower (0/1), void_grubs (entero), gold_diff_15, xp_diff_15, cs_diff_15 (enteros), kills_15, deaths_15 (enteros), game_length_min (decimal).
- early_game_10min.parquet: profesional y ranked a los 10 minutos. Columnas: source, result, first_blood, gold_diff_10, xp_diff_10, cs_diff_10, kills_10, deaths_10.
Propón entre 3 y 5 subpreguntas que se puedan responder SOLO con estas columnas.
Para cada una indica las columnas que usa, la operación de Pandas sugerida y el tipo de gráfico.
Responde en una tabla.
```

**Verificación y ajustes:** se comprobó que cada subpregunta use solo columnas existentes. Se descartó una propuesta sobre la composición de campeones, porque esa variable no está en el dataset procesado. Se dejaron 4 subpreguntas y se cambió el gráfico sugerido para la comparación con ranked de líneas a barras agrupadas, porque el eje es una categoría, según la tabla de la EV08.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación o crítica, restricciones |
| Objetivo del prompt | Confirmar que las subpreguntas cubren las dos partes de la pregunta analítica |
| Evidencia del resultado | Tabla de subpreguntas del Momento 2 del notebook (commit `b6e3bd6`) |

```text
Revisa la tabla de subpreguntas que me diste y responde:
1. ¿Las subpreguntas cubren las dos partes de la pregunta (qué variable influye más y si se mantiene en ranked)?
2. ¿Alguna depende de un dato que no existe en mis columnas?
Si encuentras un problema, corrígelo. No agregues columnas nuevas.
```

**Verificación y ajustes:** la revisión confirmó que la SP4 es la única que responde la parte de ranked, y que solo se puede comparar a los 10 minutos, porque el dataset ranked no llega al 15. Esa limitación se dejó escrita en el informe.

---

## 2. Diccionario de datos y verificación del dataset

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, few-shot, formato de salida |
| Objetivo del prompt | Construir el diccionario de datos con la clasificación estadística de cada variable |
| Evidencia del resultado | Diccionario en el Momento 2 del notebook y en `data/processed/data_dictionary.csv` (commit `b6e3bd6`); documento `EV09_Clasificacion_Variables_y_Graficas` |

```text
Necesito el diccionario de datos de mi dataset pro_teams_clean.parquet con estas columnas: variable, descripcion, dtype_pandas, tipo_estadistico, unidad.
El tipo estadístico debe ser uno de: Cualitativa nominal, Cualitativa ordinal, Cuantitativa discreta, Cuantitativa continua.
Sigue este ejemplo:
variable: gold_diff_15 | descripcion: Diferencia de oro con el rival al minuto 15 | dtype_pandas: Int32 | tipo_estadistico: Cuantitativa continua | unidad: oro
variable: first_tower | descripcion: Destruyó la primera torre (1/0) | dtype_pandas: Int8 | tipo_estadistico: Cualitativa nominal | unidad: —
Hazlo para las 19 variables de análisis (game_id, league, date, patch, playoffs, side, team, result, first_blood, first_dragon, first_herald, first_tower, void_grubs, gold_diff_15, xp_diff_15, cs_diff_15, kills_15, deaths_15, game_length_min) y dame el código de Pandas que lo construye tomando dtype_pandas de df.dtypes.
```

**Verificación y ajustes:** el tipo en pandas no se escribió a mano: se toma de `pro15.dtypes` y se valida con `assert`. Se revisó la clasificación de las variables numéricas que en realidad son categorías: `result` y las banderas `first_*` (0/1) quedaron como nominales, y `patch` como ordinal.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, restricciones, autoverificación o crítica |
| Objetivo del prompt | Comprobar que las acciones de limpieza propuestas en la EV05 estén aplicadas y detectar problemas pendientes |
| Evidencia del resultado | Tabla de verificación de la EV05 en el Momento 2 del notebook (commit `b6e3bd6`) |

```text
En el diagnóstico de calidad (EV05) propuse estas acciones: 1) trabajar con filas de equipo, 2) excluir partidas sin datos a 15 minutos, 3) convertir patch a texto y date a fecha, 4) usar date y no year, 5) revisar partidas sin primer objetivo, 6) quitar columnas redundantes del ranked, 7) llevar ambos datasets a la misma forma.
Escribe código de Pandas que compruebe cada acción sobre los archivos de data/processed/ y arme una tabla con: accion, estado, evidencia.
Si encuentras un problema que no estaba en la lista, agrégalo como fila nueva. No modifiques los archivos de data/raw/.
```

**Verificación y ajustes:** las siete acciones aparecieron aplicadas. La revisión encontró un problema nuevo: al leer los CSV, `date` queda como texto y el `game_id` del ranked como número. Se decidió cargar los archivos Parquet, que conservan los tipos.

---

## 3. Carga y validación de los datos

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, restricciones, formato de salida |
| Objetivo del prompt | Obtener el código de carga con rutas relativas y su validación frente al diccionario |
| Evidencia del resultado | Momento 3 del notebook: carga, `shape`, `info()` y validaciones con `assert` (commit `b6e3bd6`) |

```text
Actúa como desarrollador de Python que enseña Pandas.
Mi notebook está en notebooks/ y los datos en data/processed/.
Escribe el código para:
1. Cargar pro_teams_clean.parquet y early_game_10min.parquet con rutas relativas usando pathlib.
2. Filtrar las filas con has_early_stats == True en un DataFrame llamado pro15.
3. Mostrar shape e info() de cada uno.
4. Validar con assert que las columnas del diccionario existen, que no hay nulos en las variables de análisis y que cada game_id tiene 2 filas y un ganador.
Restricciones: solo pandas y pathlib; nada de rutas absolutas.
Formato: celdas de código separadas, con comentarios cortos en español.
```

**Verificación y ajustes:** el código se ejecutó sin errores: (18448, 29) para `pro15` y (38206, 10) para `early_game_10min`. Se agregó una comprobación extra: que el CSV y el Parquet tengan el mismo número de registros.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Refinamiento iterativo, delimitadores |
| Objetivo del prompt | Corregir la carga después de detectar que el CSV no conservaba los tipos |
| Evidencia del resultado | Celda de carga con Parquet y nota explicativa en el Momento 3 (commit `b6e3bd6`) |

```text
Al cargar pro_teams_15min.csv obtengo esto:
"""
date    str
game_id str
"""
pero en el diccionario date debe ser datetime64. ¿Por qué pasa esto y cómo lo corrijo sin volver a limpiar los datos?
```

**Verificación y ajustes:** la explicación fue que el CSV guarda todo como texto y no conserva los tipos. Se cambió la carga a Parquet, y `info()` mostró `date` como `datetime64[us]` y las banderas como `Int8`.

---

## 4. Análisis univariado

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Calcular medidas de tendencia central, dispersión y frecuencias |
| Evidencia del resultado | Tablas del Momento 4 del notebook (commit `054880a`) |

```text
Con el DataFrame pro15, escribe código de Pandas para:
1. Variables cuantitativas (gold_diff_15, xp_diff_15, cs_diff_15, kills_15, deaths_15, void_grubs, game_length_min): una sola tabla con count, media, mediana, desviación estándar, mínimo, cuartiles, máximo, rango y rango intercuartil.
2. Variables cualitativas (result, side, first_blood, first_dragon, first_herald, first_tower, playoffs): frecuencia absoluta y porcentaje con value_counts() y value_counts(normalize=True) en una sola tabla.
Restricciones: sin bucles para calcular las estadísticas; redondea a 2 decimales.
```

**Verificación y ajustes:** se ejecutó y se revisaron los valores. El rango intercuartil de la diferencia de oro es 3 104, y la mediana de la duración es 30,92 minutos.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), delimitadores |
| Objetivo del prompt | Entender un resultado extraño antes de interpretarlo |
| Evidencia del resultado | Interpretación de las variables cuantitativas en el Momento 4 del notebook |

```text
En mi tabla, la media y la mediana de gold_diff_15, xp_diff_15 y cs_diff_15 dan exactamente 0:
"""
gold_diff_15  mean 0.00  mediana 0.00  std 2571.06
"""
Explica paso a paso por qué pasa esto y qué medida debo usar entonces para describir estas variables.
```

**Verificación y ajustes:** la explicación fue que cada partida aporta dos equipos con diferencias opuestas, que se cancelan. Se comprobó con código que la suma de `gold_diff_15` por partida es 0 en las 9 224 partidas. Desde entonces, estas variables se describen por su dispersión y se comparan según el resultado.

---

## 5. Análisis bivariado y por segmentos

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts, contexto estructurado, formato de salida |
| Objetivo del prompt | Responder la SP1 con tramos de diferencia de oro |
| Evidencia del resultado | Tabla de la SP1 en el Momento 5 del notebook (commit `740530f`) |

```text
Ahora resolvamos la SP1: ¿cómo cambia la probabilidad de ganar según la diferencia de oro a los 15 minutos?
Usa pd.cut para crear 5 tramos de gold_diff_15: menos de -3000, de -3000 a -1000, de -1000 a 1000, de 1000 a 3000 y más de 3000.
Luego agrupa con groupby y agg para obtener el número de equipos y la tasa de victoria (media de result) de cada tramo.
Agrega una línea que muestre la tasa de victoria de los equipos con 1000 o más de ventaja.
```

**Verificación y ajustes:** la tasa sube del 0,061 al 0,939 entre el primer y el último tramo, y es exactamente 0,500 en el tramo parejo, como se espera por la simetría de los datos. Con 1 000 o más de ventaja, la tasa es 0,809.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, restricciones |
| Objetivo del prompt | Responder la SP2 y la SP3: tasa de victoria por primer objetivo y correlación con ganar |
| Evidencia del resultado | Tablas de la SP2 y la SP3 en el Momento 5 del notebook (commit `740530f`) |

```text
Para la SP2 calcula, con groupby, la tasa de victoria con y sin cada primer objetivo (first_tower, first_herald, first_blood, first_dragon) y la diferencia en puntos porcentuales. Ordena de mayor a menor.
Para la SP3 calcula la correlación de gold_diff_15, xp_diff_15, cs_diff_15, void_grubs y las cuatro banderas con result, y la matriz de correlación entre las tres diferencias.
Restricciones: usa corrwith y corr de Pandas; convierte a float antes de correlacionar, porque las columnas son enteros nullable.
```

**Verificación y ajustes:** los resultados coinciden con los indicadores calculados en la EV07: 70,1 % con la primera torre y una correlación de 0,523 para el oro. Se detectó que oro y experiencia tienen una correlación de 0,851 entre sí, y se dejó anotado como limitación para un modelo futuro.

### Prompt 3

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), autoverificación o crítica |
| Objetivo del prompt | Probar la hipótesis de la primera torre y revisar el efecto de los valores atípicos |
| Evidencia del resultado | Prueba z y análisis de atípicos en el Momento 5 del notebook (commit `740530f`) |

```text
Quiero probar si la diferencia de tasa de victoria con y sin la primera torre (0,701 frente a 0,299) es estadísticamente significativa.
Explica paso a paso qué prueba usar, cuáles son H0 y H1, y escribe el código sin scipy.
Después identifica los valores atípicos de gold_diff_15 con el rango intercuartil y dime si cambian la correlación con result.
Al final, revisa tu propia conclusión: ¿la prueba demuestra que la torre causa la victoria?
```

**Verificación y ajustes:** se usó una prueba z de diferencia de proporciones (z = 54,66). La autoverificación aclaró que la prueba indica que la diferencia no es azar, pero no que haya causalidad, y eso quedó escrito en el informe. Los atípicos son 466 equipos (2,5 %), y quitarlos casi no cambia la correlación (de 0,523 a 0,516).

---

## 6. Visualización de datos

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Generación de alternativas, contexto estructurado |
| Objetivo del prompt | Elegir la mejor forma de mostrar la relación entre la diferencia de oro y ganar |
| Evidencia del resultado | Figuras 4 (`win_rate_by_gold_diff.png`) y 5 (`gold_diff_15_by_result.png`) en `reports/figures/` (commit `8064a37`) |

```text
Quiero visualizar la relación entre gold_diff_15 (cuantitativa continua) y result (cualitativa dicotómica).
Propón 3 formas de visualizarla, con las ventajas y desventajas de cada una, teniendo en cuenta mi tabla de la EV08: boxplot para una cuantitativa por grupos y barras para comparar categorías.
```

**Verificación y ajustes:** de las tres alternativas (barras de tasa por tramo, boxplot por resultado e histograma superpuesto), se eligieron las dos primeras. El histograma superpuesto se descartó porque, con distribuciones simétricas, las dos curvas se tapan.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Restricciones, formato de salida |
| Objetivo del prompt | Generar las figuras con todos los requisitos de la guía y exportarlas |
| Evidencia del resultado | 10 figuras en `reports/figures/` (commit `8064a37`) |

```text
Escribe el código de Matplotlib para las figuras del informe con estos requisitos:
- Cada figura con título, ejes con etiqueta y unidad (por ejemplo "Diferencia de oro al minuto 15 (oro)") y leyenda cuando aplique.
- Una función guardar(fig, nombre) que use plt.savefig en ../reports/figures/ con dpi=150 y bbox_inches="tight".
- Nombres de archivo en inglés, como win_rate_by_gold_diff.png.
- Solo Matplotlib, sin seaborn.
- Colores azul y naranja, que se distinguen también con daltonismo.
```

**Verificación y ajustes:** se revisó cada figura como imagen. Se agregaron etiquetas con el valor sobre las barras, y la línea del 50 % como referencia en las tasas de victoria.

### Prompt 3

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Refinamiento iterativo |
| Objetivo del prompt | Mejorar el diagrama de dispersión |
| Evidencia del resultado | Figura 8 (`gold_vs_xp_diff_15.png`) |

```text
En el diagrama de dispersión de gold_diff_15 contra xp_diff_15 hay más de 18 000 puntos y se forma una mancha. Agrega transparencia, puntos más pequeños, líneas de referencia en 0 y colorea por result con una leyenda que tenga marcadores más grandes.
```

**Verificación y ajustes:** con `alpha=0.25` y `s=4` se distingue la nube. La nota de la figura aclara que los puntos se superponen.

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Delimitadores, contexto estructurado, restricciones, formato de salida |
| Objetivo del prompt | Redactar la respuesta a la pregunta, los hallazgos y las recomendaciones a partir de los resultados reales |
| Evidencia del resultado | Momento 6 del notebook (commit `740530f`) y secciones 7 y 8 del informe |

```text
Estos son mis resultados reales del notebook:
<resultados>
Tasa de victoria por tramo de oro a los 15 min: <-3000: 0,061 | -3000 a -1000: 0,255 | -1000 a 1000: 0,500 | 1000 a 3000: 0,745 | >3000: 0,939
Con 1000 o más de ventaja: 0,809. Ganadores que iban detrás en oro: 27,1 %
Primera torre 0,701 | primer heraldo 0,665 | first blood 0,578 | primer dragón 0,576
Correlación con ganar: oro 0,523, experiencia 0,492, CS 0,449, primera torre 0,402
Ventaja de más de 1000 de oro al minuto 10: profesional 0,808, ranked 0,799
</resultados>
Con estos datos, y solo con estos, redacta: 1) la respuesta a la pregunta analítica en un párrafo, 2) entre 3 y 5 hallazgos con qué se encontró, con qué evidencia y qué implica, 3) al menos 3 recomendaciones accionables. No inventes cifras.
```

**Verificación y ajustes:** cada cifra del texto se buscó en una salida del notebook. Se agregó como hallazgo que el patrón es estable en el tiempo (Figura 10), que no estaba en los resultados entregados en el prompt.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Few-shot |
| Objetivo del prompt | Redactar las limitaciones con un formato uniforme |
| Evidencia del resultado | Sección 9 del informe y Momento 6 del notebook |

```text
Así redacté una limitación:
"La LPL (805 partidas) y otras 15 partidas incompletas no tienen datos a 15 minutos, así que no están representadas."
Redacta con el mismo formato (qué falta, cuánto y qué implica) las limitaciones sobre causalidad, el minuto de los objetivos, la antigüedad del dataset ranked y el período analizado.
```

**Verificación y ajustes:** se comprobó la cifra de la LPL (805 partidas `partial`) y se ajustó la redacción de la limitación de causalidad para relacionarla con la primera torre.

---

## 8. Informe analítico

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, formato de salida, restricciones |
| Objetivo del prompt | Estructurar el informe con los 10 apartados de la guía y redactar el resumen ejecutivo |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf` (commit `766bad5`) |

```text
Actúa como analista de datos que escribe para un entrenador de esports sin conocimientos técnicos.
Organiza mi informe en Markdown con estos apartados: portada, resumen ejecutivo, contexto y pregunta, datos, metodología, resultados, respuesta y hallazgos, recomendaciones, limitaciones y próximos pasos, y referencias en APA 7.
Redacta el resumen ejecutivo en máximo media página, con la pregunta, la respuesta, los hallazgos principales y las recomendaciones.
Usa solo las cifras de los resultados que te di. Numera y titula las figuras.
```

**Verificación y ajustes:** se revisó que el resumen ejecutivo no pase de media página y que las 10 figuras estén numeradas, tituladas e interpretadas. En la primera exportación a PDF, la portada salió sin formato y se corrigió.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación o crítica |
| Objetivo del prompt | Revisar las cifras y las referencias del informe |
| Evidencia del resultado | Lista de referencias del informe y revisión de 51 cifras contra el notebook |

```text
Revisa el informe completo:
1. Haz una lista de cada cifra y dime en qué salida del notebook aparece. Marca las que no encuentres.
2. Revisa que cada referencia en APA 7 sea real y tenga DOI o URL oficial. Marca cualquiera que no puedas confirmar.
```

**Verificación y ajustes:** se comprobaron 51 cifras del informe contra las salidas del notebook, y todas aparecen. Las referencias tienen DOI o URL oficial; el autor y el año del dataset de Kaggle se confirmaron en la página de Kaggle.

---

## 9. Versionamiento y documentación del repositorio

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, formato de salida |
| Objetivo del prompt | Redactar el README con lo que pide la guía |
| Evidencia del resultado | `README.md` (commit `1f9743b`) |

```text
Redacta el README.md de mi repositorio con estas secciones: descripción y pregunta analítica, resumen de resultados con 2 figuras de reports/figures/, evidencias del proyecto (EV05, EV07 y EV09), fuentes de datos, estructura del repositorio en árbol, instrucciones para reproducir el análisis en Windows con un entorno virtual, y enlace a prompts.md.
Los datos crudos no se suben: explica de dónde descargarlos.
```

**Verificación y ajustes:** se verificó que las dos figuras y los enlaces del README se vean en GitHub, y que `requirements.txt` incluya pandas, PyArrow y Matplotlib.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), restricciones |
| Objetivo del prompt | Hacer el flujo de Git pedido por la guía |
| Evidencia del resultado | Rama `feature/analytical-report` fusionada en `develop` y `main`, con el tag `v1.0.0` |

```text
Explícame paso a paso los comandos de Git para: crear la rama feature/analytical-report desde develop actualizada, hacer los commits con los mensajes de la guía, subir la rama, fusionarla con develop con --no-ff, fusionar develop con main y crear la etiqueta v1.0.0.
No uses comandos que reescriban el historial.
```

**Verificación y ajustes:** se comprobó con `git log --graph` y en GitHub que estén los commits indicados por la guía. Cuando hubo que actualizar la etiqueta `v1.0.0` después de cambios, el push con `--force` de la etiqueta se ejecutó en la terminal del aprendiz.

### Prompt 3

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Zero-shot |
| Objetivo del prompt | Quitar del historial la línea de coautor que la IA agregaba a los commits |
| Evidencia del resultado | Historial de Git sin líneas `Co-Authored-By` |

```text
Quita la línea Co-Authored-By de todos los commits del repositorio.
```

**Verificación y ajustes:** se comprobó con `git log` que no quedara ninguna línea de coautor, ni local ni en GitHub.

---

## 10. Sustentación

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, formato de salida, restricciones |
| Objetivo del prompt | Estructurar la presentación de 8 a 10 minutos |
| Evidencia del resultado | Presentación de 8 diapositivas: https://claude.ai/artifact/8bPRfncBK14HVDca8eqiGm |

```text
Actúa como instructor que evalúa sustentaciones de proyectos de datos.
Ayúdame a estructurar una presentación de 8 a 10 minutos con 5 a 8 diapositivas que incluya: el problema y la pregunta, los datos y su preparación, 2 o 3 visualizaciones clave, la respuesta y las recomendaciones, las limitaciones y un ejemplo de mi bitácora de prompts.
Para cada diapositiva dame el título, el contenido y el tiempo.
Usa solo mis resultados reales.
```

**Verificación y ajustes:** se comprobó que la estructura cubra cada punto del Momento 9 de la guía y que las cifras coincidan con el notebook.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Refinamiento iterativo |
| Objetivo del prompt | Convertir el esquema en diapositivas con notas del orador |
| Evidencia del resultado | Diapositivas con las Figuras 4, 6 y 9 y notas del orador |

```text
Bien, ahora conviértelo en diapositivas reales: usa mis figuras 4, 6 y 9, una cifra grande destacada en cada diapositiva de resultados y notas del orador con lo que debo decir.
```

**Verificación y ajustes:** se revisó que las figuras sean las mismas del informe y que las notas del orador no tengan cifras distintas a las del notebook.

### Prompt 3

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Rol o persona, autoverificación o crítica |
| Objetivo del prompt | Practicar las preguntas del instructor y revisar que la presentación esté completa |
| Evidencia del resultado | Tabla de preguntas probables con sus respuestas en las notas del orador |

```text
Actúa como el instructor que me va a evaluar. Revisa mi presentación contra el Momento 9 de la guía y dime si falta algo.
Después hazme las 8 preguntas más probables sobre mi código, mis cifras y mis decisiones (por ejemplo, por qué uso Parquet o qué hace pd.cut), con la respuesta corta que debería dar.
```

**Verificación y ajustes:** la revisión confirmó que la presentación cubre todo lo que pide la guía, y se comprobó que el repositorio y el tag `v1.0.0` se abren sin iniciar sesión.

---

## 11. Depuración y corrección de errores

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Delimitadores, contexto estructurado |
| Objetivo del prompt | Corregir el p-valor de la prueba z, que aparecía como 0 |
| Evidencia del resultado | Celda de la prueba de hipótesis en el Momento 5 del notebook |

```text
Mi prueba z imprime esto:
"""
z = 54.66 | p-valor = 0
"""
con este código:
"""
p_valor = math.erfc(abs(z) / math.sqrt(2))
print(f'z = {z:.2f} | p-valor = {p_valor:.3g}')
"""
¿Por qué el p-valor da exactamente 0? Corrige el print para que no parezca un error.
```

**Verificación y ajustes:** la causa es que el número es más pequeño de lo que el computador puede representar (*underflow*). Se cambió el `print` para que muestre "p-valor < 1e-300 (prácticamente 0)".

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5 |
| Técnica(s) de prompting | Delimitadores, refinamiento iterativo |
| Objetivo del prompt | Corregir la exportación del informe a PDF |
| Evidencia del resultado | `reports/analytical_report.pdf` con la portada en su propia página |

```text
Al exportar el informe a PDF, la portada sale así, como texto plano y pegada al resumen:
"""
# ¿Qué gana una partida de League of Legends? ## Informe analítico... **Juan Camilo Montes Velásquez**
"""
Corrige la conversión para que el Markdown dentro del bloque de la portada se interprete y la portada quede sola en la primera página.
```

**Verificación y ajustes:** se agregó `markdown="1"` al bloque de la portada y un salto de página. Se revisó el PDF como imagen, página por página.

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | | | X | X | X | | X | | | | X | |
| 2. Diccionario de datos | | X | | X | X | | X | | | | X | |
| 3. Carga y validación | | | X | | X | X | X | | | X | | |
| 4. Análisis univariado | | | | X | X | X | X | X | | | | |
| 5. Análisis bivariado | | | | X | X | | X | X | X | | X | |
| 6. Visualización | | | | X | X | | X | | | X | | X |
| 7. Hallazgos | | X | | X | X | X | X | | | | | |
| 8. Informe | | | X | | X | | X | | | | X | |
| 9. Repositorio | X | | | X | X | | X | X | | | | |
| 10. Sustentación | | | X | | X | | X | | | X | X | |
| 11. Depuración | | | | X | | X | | | | X | | |

**Técnicas distintas aplicadas: 12 de 12.**

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 2. Diccionario de datos | Contó 12 variables dicotómicas en el documento de clasificación; eran 9 | Al calcular el número en el código | El número sale de la tabla |
| 5. Análisis bivariado | Mostró el p-valor de la prueba z como 0 | Revisando la salida del notebook | Se muestra como "< 1e-300" |
| 3. Carga y validación | Para demostrar que los CSV pierden los tipos usó un archivo en el que `game_id` ya era texto | Revisando la tabla de verificación | Se cambió al archivo `ranked_teams_10min.csv` |
| 5. Análisis bivariado | Escribió que "casi todas" las remontadas duraron más de 30 minutos; fueron todas | Comparando con la tabla de salida | Se corrigió el texto |
| 8. Informe | La primera exportación a PDF dejó la portada sin formato | Revisando el PDF como imagen | Se corrigió la conversión y la página de portada |
| 9. Repositorio | Agregó una línea de coautor a los commits sin que se le pidiera | Al revisar el historial en GitHub | Se reescribió el historial (Prompt 3 del apartado 9) |

### 12.3 Reflexión final

**1. ¿En qué apartados te ayudó más la IA y por qué?**
En el análisis bivariado y la visualización (apartados 5 y 6). La IA escribió y ejecutó el código de pandas y Matplotlib, propuso alternativas de gráficos y ayudó a interpretar resultados que no eran obvios, como la media 0 de las diferencias o la prueba de hipótesis. También ayudó mucho con Git, porque explicó cada comando del flujo de ramas y etiquetas que pedía la guía.

**2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.**
El contexto estructurado combinado con delimitadores. Cuando le entregué a la IA mis resultados reales entre etiquetas `<resultados>` (apartado 7), la redacción de los hallazgos usó exactamente mis cifras y no inventó ninguna. La autoverificación también fue clave: al pedirle revisar si la prueba z demostraba causalidad (apartado 5), la IA corrigió su propia conclusión y aclaró que solo muestra asociación.

**3. ¿Qué decisiones del proyecto tomaste tú y no la IA?**
Elegí el tema (League of Legends) y la pregunta analítica en la EV02, decidí conservar el tema cuando revisé si los datos alcanzaban y escogí Oracle's Elixir como dataset principal. También decidí qué subpreguntas quedaban, qué gráficos usar entre las alternativas propuestas, descartar el histograma superpuesto, quitar el coautor de los commits y no guardar la presentación en el repositorio.

**4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?**
Que un prompt con rol, contexto, formato y restricciones da resultados que se pueden usar casi sin cambios, mientras que un prompt vago obliga a la IA a suponer. Aprendí que siempre hay que darle los resultados reales y pedirle que no invente cifras, y que todo lo que responde hay que verificarlo: la IA cometió errores reales (un conteo equivocado, un p-valor mal mostrado y un PDF mal formateado) que solo aparecieron al revisar las salidas.

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| Todos | Prompts originales de la conversación con el asistente: [`docs/ai_conversations/original_prompt_log.md`](docs/ai_conversations/original_prompt_log.md) |
| Momento 1 | Práctica zero-shot frente a prompt estructurado: [`docs/ai_conversations/momento1_prompt_practice.md`](docs/ai_conversations/momento1_prompt_practice.md) |
| 10. Sustentación | Presentación: https://claude.ai/artifact/8bPRfncBK14HVDca8eqiGm |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

*Por indicación del instructor, los prompts de los apartados 1 a 11 se reconstruyeron siguiendo la guía; los prompts originales están en `docs/ai_conversations/original_prompt_log.md`.*

**Nombre del aprendiz:** Juan Camilo Montes Velásquez **Fecha:** 3 de diciembre de 2026

En la lista de referencias del informe, el asistente de IA está citado en formato APA 7.ª: Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai
