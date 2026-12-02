<div class="portada" markdown="1">

# ¿Qué gana una partida de League of Legends?

## Informe analítico del proyecto de ciencia de datos

**Juan Camilo Montes Velásquez**

Servicio Nacional de Aprendizaje (SENA)

Tecnólogo en Análisis y Desarrollo de Software · Ficha: _(completar)_

Evidencia GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial

Instructor: Carlos Enrique Navia Torres

2 de diciembre de 2026

</div>

<br clear="all" style="page-break-before: always">

## 2. Resumen ejecutivo

**Pregunta:** ¿qué variables de los primeros 15 minutos de una partida influyen más en la probabilidad de ganar en partidas profesionales de League of Legends, y se mantienen en partidas ranked de alto nivel?

**Respuesta:** la **diferencia de oro** es la variable más relacionada con ganar (correlación de 0,523). Con 1 000 o más de oro de ventaja al minuto 15, un equipo profesional gana el 80,9 % de las veces, y con más de 3 000, el 93,9 %. Entre los objetivos, la **primera torre** es el más importante (70,1 % de victorias), por encima del primer heraldo (66,5 %), el first blood (57,8 %) y el primer dragón (57,6 %). El patrón **se mantiene en ranked**: con más de 1 000 de oro de ventaja al minuto 10 se gana el 79,9 % de las partidas ranked y el 80,8 % de las profesionales.

**Recomendaciones:** usar la diferencia de oro al minuto 15 como indicador principal del juego temprano, con la meta de llegar con al menos 1 000 de ventaja; priorizar la primera torre y el heraldo sobre el first blood y el primer dragón; y entrenar el juego en desventaja, porque el 27,1 % de los ganadores remontó.

## 3. Contexto y pregunta analítica

**Problema.** En League of Legends, dos equipos de cinco jugadores compiten por destruir la base rival. Jugadores, entrenadores y comentaristas discuten mucho qué es lo más importante al inicio de una partida (el oro, las torres, los dragones), pero esas opiniones pocas veces se basan en datos.

**Propósito.** Identificar, con datos de miles de partidas, qué pasa en los primeros minutos que más se relaciona con ganar, para que jugadores y entrenadores sepan en qué enfocarse.

**Pregunta analítica.** ¿Qué variables de los primeros 15 minutos de una partida (diferencia de oro, torres y objetivos neutrales) influyen más en la probabilidad de ganar en partidas profesionales de League of Legends, y se mantienen en partidas ranked de alto nivel?

**Subpreguntas.**

| # | Subpregunta |
|---|---|
| SP1 | ¿Cómo cambia la probabilidad de ganar según la diferencia de oro a los 15 minutos? |
| SP2 | ¿Qué primer objetivo (first blood, dragón, heraldo, torre) se asocia más con ganar? |
| SP3 | ¿Qué variable de los primeros 15 minutos tiene la relación más fuerte con ganar, y cómo se relacionan entre sí? |
| SP4 | ¿Se mantienen esos patrones en partidas ranked de alto nivel? |

**Tipo de análisis.** Descriptivo y diagnóstico. En la EV02 el proyecto se planteó como predictivo; este informe construye la base descriptiva y diagnóstica que un modelo predictivo necesitará después.

## 4. Datos

### Fuentes y confiabilidad

| Fuente | Contenido | Confiabilidad |
|---|---|---|
| Oracle's Elixir (Sevenhuysen, 2025) | Partidas profesionales de 2025: 10 044 partidas de 45 ligas, con estadísticas por equipo y por jugador a los 10, 15, 20 y 25 minutos | Alta: es la fuente de referencia del análisis competitivo, se actualiza a diario y documenta qué partidas tienen datos incompletos |
| Kaggle (Ma, 2019) | 9 879 partidas ranked de nivel Diamante a Maestro con datos de los primeros 10 minutos | Media: datos reales y limpios, pero de una versión antigua del juego, sin fecha ni versión registradas |

### Diccionario de datos

Variables del dataset de análisis (`pro_teams_clean.parquet`, filtrado a las partidas con datos a 15 minutos):

| Variable | Descripción | Tipo en pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| `game_id` | Identificador de la partida | str | Cualitativa nominal | — |
| `league` | Liga o torneo | category | Cualitativa nominal | — |
| `date` | Fecha y hora de la partida | datetime64 | Cuantitativa continua | fecha y hora |
| `patch` | Versión del juego | str | Cualitativa ordinal | — |
| `playoffs` | Eliminatorias (1) o fase regular (0) | int8 | Cualitativa nominal | — |
| `side` | Lado del mapa (blue / red) | category | Cualitativa nominal | — |
| `team` | Nombre del equipo | str | Cualitativa nominal | — |
| `result` | Ganó (1) o perdió (0) | int8 | Cualitativa nominal | — |
| `first_blood`, `first_dragon`, `first_herald`, `first_tower` | Consiguió el primer asesinato, dragón, heraldo o torre (1/0) | Int8 | Cualitativa nominal | — |
| `void_grubs` | Larvas del vacío tomadas | int8 | Cuantitativa discreta | larvas |
| `gold_diff_15` | Diferencia de oro con el rival al minuto 15 | Int32 | Cuantitativa continua | oro |
| `xp_diff_15` | Diferencia de experiencia al minuto 15 | Int32 | Cuantitativa continua | puntos de experiencia |
| `cs_diff_15` | Diferencia de súbditos y monstruos eliminados al minuto 15 | Int16 | Cuantitativa discreta | unidades |
| `kills_15`, `deaths_15` | Asesinatos y muertes del equipo al minuto 15 | Int16 | Cuantitativa discreta | asesinatos / muertes |
| `game_length_min` | Duración de la partida | float64 | Cuantitativa continua | minutos |

El dataset consolidado `early_game_10min.parquet` reúne las dos fuentes con las mismas variables a los 10 minutos (`source`, `result`, `first_blood`, `gold_diff_10`, `xp_diff_10`, `cs_diff_10`, `kills_10`, `deaths_10`). El diccionario completo está en `data/processed/data_dictionary.csv`.

### Preparación y limpieza (EV05 a EV07)

- **Diagnóstico (EV05):** el archivo profesional tenía 120 528 filas y 165 columnas, con 12 filas por partida, nulos en las variables por minuto (partidas incompletas, sobre todo de la LPL), tipos incorrectos (`patch` decimal, `date` como texto) y un año de temporada que no coincidía con la fecha.
- **Preparación (EV07):** se tomaron solo las filas de equipo y las variables de inicio de partida, se excluyeron los totales de fin de partida para evitar fuga de información, se marcaron las partidas incompletas, se corrigieron los tipos y se validó todo con `assert`. El dataset ranked se reestructuró a una fila por equipo, y las dos fuentes se apilaron con el mismo esquema.
- **Verificación (este informe):** las siete acciones del diagnóstico están aplicadas. Se encontró un problema nuevo: los CSV no conservan los tipos (al leerlos, `date` queda como texto), así que el análisis usa los archivos Parquet.

**Dataset final de análisis:** 18 448 equipos de 9 224 partidas profesionales, sin nulos, y 38 206 equipos (profesionales y ranked) a los 10 minutos.

## 5. Metodología

- **Herramientas:** Python con pandas (McKinney, 2022; The pandas development team, 2024) para la carga, las agrupaciones y las tablas dinámicas, y Matplotlib (Hunter, 2007) para las figuras, en un notebook de Jupyter reproducible (`notebooks/analytical_report.ipynb`).
- **Análisis univariado:** medidas de tendencia central (media, mediana) y de dispersión (desviación estándar, rango, cuartiles) para las variables cuantitativas, y frecuencias absolutas y relativas para las cualitativas.
- **Análisis bivariado y por segmentos:** tasas de victoria por grupo con `groupby`, `agg` y `pivot_table`; categorización de la diferencia de oro con `pd.cut`; coeficiente de correlación con el resultado; análisis por mes, por fase del torneo y por lado del mapa; detección de valores atípicos con el rango intercuartil; y una prueba z de diferencia de proporciones.
- **Visualización:** cada gráfica se eligió según el tipo de variable (Wilke, 2019): histogramas para distribuciones, barras para comparar categorías, boxplot para comparar distribuciones por grupo, dispersión para dos variables cuantitativas y líneas para el tiempo.
- **Inteligencia artificial:** el proyecto se desarrolló con el asistente Claude (Anthropic, 2026). Se le entregaron como contexto la guía de cada actividad y los datos procesados del proyecto. El asistente propuso y ejecutó el código, generó las figuras y redactó los borradores, y cada cifra se verificó ejecutando el notebook completo. El detalle de los prompts, las técnicas y las verificaciones está en la bitácora `prompts.md`.

## 6. Resultados

### 6.1 Análisis univariado

A los 15 minutos, la mitad de los equipos tiene una diferencia de oro entre -1 552 y 1 552 (rango intercuartil de 3 104), pero el rango completo va de -13 867 a 13 867 (Figura 1). Las diferencias tienen media 0 porque cada partida aporta dos equipos con valores opuestos. Un equipo tiene en promedio 4,5 asesinatos al minuto 15 y toma 2,1 larvas del vacío. Las partidas duran en promedio 32,0 minutos (mediana de 30,9), y 810 pasan de 40 minutos (Figura 2). Los datos cubren 44 ligas, y ninguna domina: la LCK, la que más aporta, tiene el 6,0 % de las partidas (Figura 3).

**Figura 1.** *Distribución de la diferencia de oro al minuto 15*

![Figura 1](figures/gold_diff_15_distribution.png)

*Nota.* Histograma de 18 448 equipos. La distribución es simétrica y está centrada en 0.

**Figura 2.** *Duración de las partidas profesionales*

![Figura 2](figures/game_length_distribution.png)

*Nota.* Histograma de 9 224 partidas. El minuto 15 corresponde a cerca de la mitad de una partida típica.

**Figura 3.** *Las 10 ligas con más partidas con datos a 15 minutos*

![Figura 3](figures/matches_by_league.png)

*Nota.* La LPL no aparece porque sus partidas no tienen datos por minuto.

### 6.2 Análisis bivariado

**SP1. Diferencia de oro y victoria.** La tasa de victoria sube del 6,1 % (más de 3 000 de oro abajo) al 93,9 % (más de 3 000 arriba), y en las partidas parejas es del 50 % (Figura 4). Las distribuciones de ganadores y perdedores casi no se superponen: la mediana de los ganadores es +1 176,5 de oro. Aun así, el 27,1 % de los ganadores iba detrás en oro al minuto 15 (Figura 5).

**Figura 4.** *Tasa de victoria según la diferencia de oro al minuto 15*

![Figura 4](figures/win_rate_by_gold_diff.png)

**Figura 5.** *Diferencia de oro al minuto 15 según el resultado*

![Figura 5](figures/gold_diff_15_by_result.png)

*Nota.* Boxplot. El máximo déficit de oro remontado fue de 5 777.

**SP2. Primeros objetivos.** La primera torre da el 70,1 % de victorias (frente al 29,9 % sin ella), el primer heraldo el 66,5 %, el first blood el 57,8 % y el primer dragón el 57,6 % (Figura 6). La diferencia de la primera torre es estadísticamente significativa (prueba z = 54,66; p < 0,001).

**Figura 6.** *Tasa de victoria según el primer objetivo conseguido*

![Figura 6](figures/win_rate_by_first_objective.png)

**SP3. Variable más influyente.** Por su correlación con ganar, el orden es: diferencia de oro (0,523), de experiencia (0,492) y de CS (0,449), primera torre (0,402), primer heraldo (0,329), larvas del vacío (0,196), first blood (0,155) y primer dragón (0,152) (Figura 7). Oro y experiencia están muy relacionados entre sí (0,851; Figura 8).

**Figura 7.** *Correlación de las variables de los primeros 15 minutos con ganar*

![Figura 7](figures/correlation_with_win.png)

**Figura 8.** *Diferencia de oro y de experiencia al minuto 15, según el resultado*

![Figura 8](figures/gold_vs_xp_diff_15.png)

*Nota.* Diagrama de dispersión con transparencia, porque los puntos se superponen.

**SP4. Profesional frente a ranked.** Con más de 1 000 de oro de ventaja al minuto 10 se gana el 80,8 % de las partidas profesionales y el 79,9 % de las ranked; con desventaja, el 19,2 % y el 20,2 % (Figura 9). En ranked, el oro (0,511) y la experiencia (0,490) tienen una relación con ganar incluso más fuerte que en el juego profesional (0,431 y 0,394).

**Figura 9.** *Tasa de victoria según la ventaja de oro al minuto 10: profesional y ranked*

![Figura 9](figures/pro_vs_ranked_gold_lead_10.png)

### 6.3 Tiempo, segmentos y valores atípicos

Entre enero y octubre de 2025, la tasa de victoria con 1 000 o más de oro de ventaja se mantuvo entre 79 % y 82 %, y la de la primera torre entre 66,5 % y 72,7 % (Figura 10). Noviembre y diciembre varían más porque tienen pocas partidas (94 y 131). La primera torre pesa casi igual en fase regular (70,6 %) que en eliminatorias (68,4 %), y el lado azul gana el 53,3 % de las partidas. Hay 466 equipos (2,5 %) con diferencias de oro atípicas; quitarlos casi no cambia la correlación con ganar (de 0,523 a 0,516), así que se conservaron.

**Figura 10.** *Tasa de victoria mensual en 2025*

![Figura 10](figures/monthly_win_rate.png)

## 7. Respuesta a la pregunta analítica y hallazgos clave

En las partidas profesionales de 2025, la variable de los primeros 15 minutos que más influye en la probabilidad de ganar es la **diferencia de oro** (correlación de 0,523): con 1 000 o más de ventaja al minuto 15, un equipo gana el 80,9 % de las veces, y con más de 3 000, el 93,9 %. Entre los objetivos, la **primera torre** es la más importante (70,1 % de victorias), seguida del primer heraldo (66,5 %); el first blood y el primer dragón aportan poco (cerca de 58 %). Estos patrones **se mantienen en partidas ranked de alto nivel**: a los 10 minutos, una ventaja de más de 1 000 de oro da el 79,9 % de victorias en ranked y el 80,8 % en profesional.

1. **La ventaja de oro es la mejor señal temprana de victoria.** Es la variable más correlacionada con ganar (0,523), y la tasa de victoria sube del 6,1 % al 93,9 % según el tramo. *Implica* que el oro al minuto 15 debe ser el indicador principal para evaluar el juego temprano.
2. **La primera torre vale más que el primer dragón o el first blood.** Da el 70,1 % de victorias frente al 57,6 % del primer dragón, y la diferencia es estadísticamente significativa. *Implica* priorizar las torres entre los objetivos tempranos.
3. **Ir detrás no es estar derrotado.** El 27,1 % de los ganadores iba detrás en oro al minuto 15. *Implica* que la ventaja temprana aumenta mucho la probabilidad de ganar, pero no la garantiza.
4. **El patrón es estable.** Se mantiene mes a mes, en fase regular y en eliminatorias, y en ranked igual que en profesional. *Implica* que las recomendaciones sirven para los dos niveles de juego.

## 8. Recomendaciones

1. **Usar la diferencia de oro al minuto 15 como indicador principal** al revisar partidas, con una meta concreta: llegar al minuto 15 con al menos 1 000 de oro de ventaja, lo que se asocia con el 80,9 % de victorias.
2. **Priorizar la primera torre y el heraldo** en el plan de inicio de partida, por encima de pelear el first blood o el primer dragón cuando haya que elegir.
3. **Entrenar el juego en desventaja** en lugar de dar la partida por perdida: el 27,1 % de los ganadores remontó desde atrás.
4. **Para jugadores de ranked**, enfocar el entrenamiento en la ventaja de recursos de los primeros 10 minutos (oro, experiencia y CS), que da casi la misma tasa de victoria que en el juego profesional.

## 9. Limitaciones y próximos pasos

**Limitaciones.**

- La LPL (805 partidas) y otras 15 partidas incompletas no tienen datos a 15 minutos, así que no están representadas.
- Los resultados muestran **asociación, no causalidad**: quien toma la primera torre suele ser quien ya va mejor.
- Las banderas de primer objetivo no indican en qué minuto se tomó el objetivo.
- El dataset ranked es de una versión antigua del juego, solo cubre de Diamante a Maestro y solo llega al minuto 10.
- Solo se analiza un año (2025), sin considerar los campeones elegidos ni el tipo de dragón.

**Próximos pasos.**

1. Construir un modelo predictivo (por ejemplo, una regresión logística) con la diferencia de oro y la primera torre, como se planteó en la EV02.
2. Descargar partidas ranked recientes con la API de Riot Games para compararlas con la misma versión del juego.
3. Buscar una fuente que incluya la LPL con datos por minuto.

## 10. Referencias

<div class="referencias" markdown="1">

American Psychological Association. (2020). *Publication manual of the American Psychological Association* (7th ed.). https://doi.org/10.1037/0000165-000

Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Ma, Y. L. (2019). *League of Legends Diamond ranked games (10 min)* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min

McKinney, W. (2022). *Python for data analysis: Data wrangling with pandas, NumPy, and Jupyter* (3rd ed.). O'Reilly Media.

Sevenhuysen, T. (2025). *2025 LoL esports match data* [Conjunto de datos]. Oracle's Elixir. https://oracleselixir.com/tools/downloads

The pandas development team. (2024). *pandas-dev/pandas: Pandas* [Software]. Zenodo. https://doi.org/10.5281/zenodo.3509134

Wilke, C. O. (2019). *Fundamentals of data visualization: A primer on making informative and compelling figures*. O'Reilly Media. https://clauswilke.com/dataviz/

</div>
