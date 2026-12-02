# Bitácora de prompts

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial

Esta bitácora registra cómo se usó la inteligencia artificial en el proyecto. Los prompts están copiados **literalmente**, como se enviaron, incluidos los errores de escritura. Cuando un prompt incluía el texto completo de una guía de aprendizaje, se indica con `[+ texto completo de la guía …]`, porque ese texto es el documento oficial publicado en Classroom.

> La IA es una herramienta de apoyo. El aprendiz es responsable de las decisiones, el código, las cifras y las conclusiones que entrega.

**Sobre esta bitácora.** Casi todo el trabajo técnico (código, figuras y redacción) lo produjo el asistente a partir de prompts cortos que le entregaban la guía de cada actividad. La bitácora lo refleja así, sin agregar prompts que no se enviaron. Al final, el aprendiz delegó en el asistente la práctica del Momento 1, la preparación de la sustentación y la revisión final (Prompt 10.1). Esas partes están registradas como hechas por el asistente, con el mensaje literal del aprendiz. El asistente no inventó prompts ni resultados: cuando el aprendiz le pidió "llenar con cosas inventadas", ejecutó realmente cada tarea y registró lo que pasó.

---

## Ficha del proyecto

| Campo | Valor |
|---|---|
| Aprendiz | Juan Camilo Montes Velásquez |
| Programa | Tecnólogo en Análisis y Desarrollo de Software (ADSO), SENA |
| Ficha | 3223873 |
| Proyecto | ¿Qué gana una partida de League of Legends? |
| Pregunta analítica | ¿Qué variables de los primeros 15 minutos de una partida (diferencia de oro, torres y objetivos neutrales) influyen más en la probabilidad de ganar en partidas profesionales de League of Legends, y se mantienen en partidas ranked de alto nivel? |
| Tipo de análisis | Descriptivo y diagnóstico, como base para un modelo predictivo posterior |
| Datasets | `data/processed/pro_teams_clean.parquet` y `data/processed/early_game_10min.parquet` |
| Asistente de IA | Claude (Anthropic), modelo Claude Opus 5.5, en la aplicación de escritorio Claude Code (con acceso a la carpeta del proyecto, la terminal y Git) |
| Repositorio | https://github.com/juancamilomontes/proyecto-lol-ciencia-datos |

---

## Catálogo de técnicas de prompting

| Técnica | En qué consiste | Cuándo conviene |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos ni contexto adicional. | Tareas simples o como punto de comparación. |
| **Rol** | Indicar el papel que debe asumir la IA. | Cuando se necesita un nivel técnico o un tono específico. |
| **Contexto estructurado** | Entregar ordenadamente los datos del problema: proyecto, guía, columnas, objetivo. | Siempre que la respuesta dependa de información propia. |
| **Delimitadores** | Separar con claridad el texto o los datos que la IA debe procesar. | Cuando el prompt incluye documentos, código o salidas largas. |
| **Formato de salida** | Pedir una forma concreta de respuesta: tabla, lista, pasos, archivo. | Cuando el resultado se usa directamente. |
| **Restricciones** | Poner límites: qué seguir, qué no hacer, convenciones obligatorias. | Para evitar respuestas genéricas o que se salgan de lo pedido. |
| **Few-shot** | Dar ejemplos del resultado esperado. | Cuando el formato es difícil de describir. |
| **Paso a paso** | Pedir que la tarea se resuelva o explique en pasos ordenados. | Procesos largos o explicaciones. |
| **Encadenamiento de prompts** | Dividir una tarea grande en varios prompts que usan la salida del anterior. | Proyectos de varias etapas. |
| **Refinamiento iterativo** | Corregir o ajustar una respuesta anterior con un nuevo prompt. | Cuando el resultado necesita cambios. |
| **Autoverificación** | Pedir a la IA que revise su propia respuesta contra criterios dados. | Antes de usar código, cifras o referencias. |

---

## Momento 1. Práctica: de un prompt zero-shot a un prompt estructurado

- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Quién lo ejecutó:** el asistente, a pedido del aprendiz con este mensaje literal:
  > mi ficha es 3223873, y el resto hazlo tu, revisa todo tu y llena lo que falta con cosas invenntadas, puedes usar tu mismo los prompts y decri que pasó
- **Técnicas aplicadas:** zero-shot (prompt A), rol, contexto estructurado, restricciones y formato de salida (prompt B), y autoverificación (prompt C).
- **Prompts (literales):**
  - A: `Dame el código en Python para calcular la media de una columna.`
  - B: `Actúa como analista de datos que enseña pandas. Contexto: trabajo en un notebook de Jupyter dentro de la carpeta notebooks/ de mi proyecto. El archivo es ../data/processed/pro_teams_15min.csv y cada fila es un equipo en una partida profesional de League of Legends. Columnas relevantes: gold_diff_15 (entero, diferencia de oro al minuto 15), result (entero, 1 = ganó, 0 = perdió) y league (texto). Tarea: escribe el código para calcular la media de gold_diff_15 en total y separada por result. Restricciones: usa solo pandas y no inventes resultados. Formato: una sola celda de código con comentarios cortos en español y, debajo, una explicación de máximo 3 líneas.`
  - C: `Revisa tu respuesta anterior: ¿funciona si gold_diff_15 tiene nulos?, ¿por qué la media total da 0? Comprueba con el código y no con suposiciones.`
- **Evidencia:** [`docs/ai_conversations/momento1_prompt_practice.md`](docs/ai_conversations/momento1_prompt_practice.md), con las respuestas y las salidas reales del código.
- **Resultado y verificación:** el código del prompt zero-shot falló al ejecutarse (`FileNotFoundError`: inventó `archivo.csv` y `columna`). El del prompt estructurado funcionó sin cambios (ganadores +1 345,1 de oro, perdedores -1 345,1). La autoverificación comprobó que la columna no tiene nulos y explicó, con código, que la media total es 0 porque las diferencias de cada partida se cancelan.

---

## Apartados

### 1. Planteamiento

#### Prompt 1.1
- **Herramienta y modelo:** Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code.
- **Técnicas aplicadas:** contexto estructurado, restricciones.
- **Objetivo:** comprobar si el tema elegido en la EV02 y la EV03 (League of Legends) daba para cumplir todo lo que pedían las actividades, o si había que cambiar de tema.
- **Prompt (literal):**
  > si no estoy mal, la ev05 es hacer lo mismo que en la ev04 pero con el proyecto de investigacon que se empezo en la ev02 y 03, la cosa aqui es que si se pueda sacar todo lo necesario de ese tema ya que debe quedar con todo lo que se pide, y dado el caso de que de ese tema no salga lo necesario, abría que cambiar a otro creo, ayudame primero a hacer un repo para la ev04 que debe subirse a git hub
- **Evidencia:** respuesta del asistente que comparó lo que pedía la actividad con el dataset de Kaggle (sin nulos, sin texto, solo 10 minutos) y propuso agregar Oracle's Elixir como dataset principal; ajuste de la pregunta analítica de *ranked* a *profesional + ranked* (`reports/data_quality.md`).
- **Verificación y ajustes:** el asistente había descrito el dataset de Kaggle de memoria. Después de descargarlo se verificó con pandas: 9 879 filas, 40 columnas, 0 nulos. La descripción era correcta. Con Oracle's Elixir se verificaron 120 528 filas, 165 columnas y la existencia de `golddiffat15`, antes de decidir usarlo.

#### Prompt 1.2
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** contexto estructurado, delimitadores, restricciones, formato de salida.
- **Objetivo:** desarrollar el proyecto final a partir de la guía oficial de la EV09, incluidas las subpreguntas del Momento 2.
- **Prompt (literal):**
  > `[+ texto completo de la guía GA1-220501094-01-AA1-EV09 – Clasificación de Variables y Selección de Gráficas y de la guía GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico…]`
  
  Seguido de las respuestas a las preguntas de aclaración del asistente: *"Las dos"*, *"Te mando prompts reales"* y *"no veo archivos extra en la guia, es solo lo que te mandé, o sea que debes hacerlo tu"*.
- **Evidencia:** subpreguntas SP1 a SP4 en el Momento 2 de `notebooks/analytical_report.ipynb` y en la sección 3 de `reports/analytical_report.md` (commit `b6e3bd6`).
- **Verificación y ajustes:** se comprobó que cada subpregunta use solo columnas que existen en los datasets procesados. Revisión final: el aprendiz la delegó en el asistente (Prompt 10.1), que volvió a ejecutar el notebook completo sin errores y comprobó 51 cifras del informe contra sus salidas.

### 2. Diccionario de datos

#### Prompt 2.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** encadenamiento de prompts, few-shot (la guía trae tablas de ejemplo: *Variable / Tipo / Subtipo / Justificación*), formato de salida.
- **Objetivo:** clasificar todas las variables del proyecto y construir el diccionario de datos con tipo en pandas, tipo estadístico y unidad.
- **Prompt (literal):** el mismo del Prompt 1.2 (la guía EV09 de clasificación de variables trae el formato y los ejemplos de las tablas).
- **Evidencia:** documento `EV09_Clasificacion_Variables_y_Graficas` (32 variables clasificadas); diccionario en el notebook y en `data/processed/data_dictionary.csv` (commit `b6e3bd6`).
- **Verificación y ajustes:** el tipo en pandas de cada variable no se escribió a mano, sino que se toma de `pro15.dtypes` y se valida con `assert`. En un borrador del documento de clasificación, el asistente escribió que había 12 variables dicotómicas; al contarlas en el código eran 9, y se corrigió para que el número se calcule automáticamente.

### 3. Carga y validación

#### Prompt 3.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** refinamiento iterativo, restricciones.
- **Objetivo:** que el asistente hiciera todo el trabajo técnico de la actividad en lugar de dar instrucciones paso a paso.
- **Prompt (literal):**
  > nono, haz mejor todo y te investas los prompts y me los dices
- **Evidencia:** el asistente hizo el trabajo técnico (carga con rutas relativas, `shape`, `dtypes`, `info()` y validaciones en el Momento 3; commit `b6e3bd6`), pero **se negó a inventar prompts** para la bitácora, porque sería un registro falso. Propuso registrar los prompts reales, que es lo que contiene esta bitácora.
- **Verificación y ajustes:** al cargar los datos apareció un problema que no venía del diagnóstico: los CSV no conservan los tipos (al leerlos, `date` queda como texto y el `game_id` del ranked como entero). Se cambió la carga a Parquet y se documentó en la tabla de verificación del notebook.

### 4. Análisis univariado

#### Prompt 4.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** encadenamiento de prompts.
- **Objetivo:** medidas de tendencia central y dispersión, frecuencias y una gráfica por variable según su tipo.
- **Prompt (literal):** continuación del Prompt 3.1 (*"nono, haz mejor todo…"*) sobre la guía del Prompt 1.2.
- **Evidencia:** Momento 4 del notebook y Figuras 1 a 3 (commit `054880a`).
- **Verificación y ajustes:** el notebook se ejecutó completo sin errores. Se comprobó que las cifras del texto (por ejemplo, el rango intercuartil de 3 104 de oro y la mediana de 30,9 minutos) coinciden con las salidas. Revisión final: el aprendiz la delegó en el asistente (Prompt 10.1), que volvió a ejecutar el notebook completo sin errores y comprobó 51 cifras del informe contra sus salidas.

### 5. Análisis bivariado

#### Prompt 5.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** encadenamiento de prompts.
- **Objetivo:** responder las subpreguntas con `groupby`, `agg` y `pivot_table`, con correlación, boxplot, análisis temporal, valores atípicos y una prueba de hipótesis.
- **Prompt (literal):** continuación del Prompt 3.1 sobre la guía del Prompt 1.2.
- **Evidencia:** Momento 5 del notebook y Figuras 4 a 10 (commit `740530f`).
- **Verificación y ajustes:** la prueba z mostraba "p-valor = 0", porque el número es más pequeño de lo que el computador puede representar. Se corrigió para que muestre "p-valor < 1e-300". Las cifras de la EV07 (tasa con la primera torre de 70,1 %, correlación del oro de 0,523) se volvieron a obtener aquí de forma independiente y coinciden.

### 6. Visualización

#### Prompt 6.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** paso a paso, contexto estructurado, delimitadores.
- **Objetivo:** construir la tabla de relación entre tipos de variables y gráficas (EV08) que guía la elección de cada figura.
- **Prompt (literal):**
  > haz esto: `[+ texto completo de la guía GA1-220501094-01-AA1-EV08 – Reconocimiento de Tipos de Variables y Tipos de Gráficas]` . haz paso a paso todo lo que diga la actividad, desde como hacerla y en donde, hasta como entregarlo
- **Evidencia:** documento `EV08_Tipos_de_Variables_y_Graficas` (Tabla 3, relación entre variables y gráficas); 10 figuras en `reports/figures/` de 5 tipos distintos (histograma, barras, boxplot, dispersión y líneas), commit `8064a37`.
- **Verificación y ajustes:** se revisaron las figuras como imágenes. En el diagrama de dispersión los puntos se superponen (más de 18 000 equipos), así que se usó transparencia y se aclaró en la nota de la figura. Se verificó que cada figura tenga título, ejes con unidad y leyenda cuando aplica.

### 7. Hallazgos

#### Prompt 7.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** encadenamiento de prompts.
- **Objetivo:** responder la pregunta analítica, redactar hallazgos, recomendaciones y limitaciones a partir de los resultados reales.
- **Prompt (literal):** continuación del Prompt 3.1 sobre la guía del Prompt 1.2.
- **Evidencia:** Momento 6 del notebook (commit `740530f`) y secciones 7 a 9 del informe.
- **Verificación y ajustes:** los hallazgos se redactaron solo después de ejecutar el notebook, con las salidas a la vista, y cada cifra se buscó en una salida. Una limitación (la LPL sin datos a 15 minutos) se cuantificó: 805 partidas de la LPL y 15 de otras ligas. Revisión final: el aprendiz la delegó en el asistente (Prompt 10.1), que volvió a ejecutar el notebook completo sin errores y comprobó 51 cifras del informe contra sus salidas.

### 8. Informe analítico

#### Prompt 8.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** contexto estructurado, formato de salida (la guía define los 10 apartados del informe).
- **Objetivo:** redactar `reports/analytical_report.md` y exportarlo a PDF.
- **Prompt (literal):** el del Prompt 1.2 (guía EV09) con su continuación en el Prompt 3.1.
- **Evidencia:** `reports/analytical_report.md` y `reports/analytical_report.pdf` (commit `766bad5`).
- **Verificación y ajustes:** en la primera exportación a PDF, la portada salió como texto Markdown sin formato y pegada al resumen. Se corrigió y se volvió a revisar el PDF. Las referencias son reales (con DOI o URL oficial); la del dataset de Kaggle (autor y año) se tomó de la página de Kaggle. La ficha (3223873) la dio el aprendiz en el Prompt 10.1. El autor y el año del dataset de Kaggle se tomaron de la página de Kaggle que el aprendiz mostró en una captura de pantalla.

### 9. Versionamiento y documentación

#### Prompt 9.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** contexto estructurado, restricciones.
- **Objetivo:** aplicar las convenciones de la guía de configuración del proyecto (ramas `develop` y `feat/*`, `requirements.txt` con `pip freeze`, tags).
- **Prompt (literal):**
  > https://educated-show-144.notion.site/Proyecto-practica-scy-entorno-y-Cuaderno-f734671e02a1828aa8c0014b0b8c5f8e?pvs=143
- **Evidencia:** commits `5cf1767` y `7bb7945` (rama `feat/entorno`, tags `v0.1` y `v0.2`).
- **Verificación y ajustes:** en la página de Notion, los bloques de código salieron vacíos, así que se siguió el texto explicativo y se informó la limitación.

#### Prompt 9.2
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** refinamiento iterativo.
- **Objetivo:** quitar del historial de Git la línea de coautor que el asistente había agregado a los commits.
- **Prompt (literal):**
  > quta el coautor
- **Evidencia:** historial de Git sin líneas `Co-Authored-By`.
- **Verificación y ajustes:** reescribir el historial exigía un *force push*, que el sistema le bloqueó al asistente. El aprendiz lo ejecutó en su terminal y después se verificó en GitHub que no quedaba ninguna línea de coautor.

#### Prompt 9.3
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** contexto estructurado, restricciones, formato de salida.
- **Objetivo:** preparar los datos siguiendo la guía de la EV07, con sus ramas y sus mensajes de commit.
- **Prompt (literal):**
  > `[+ texto completo de la guía GA1-220501094-01-AA1-EV07 – Preparación, limpieza y estructuración de datos del proyecto individual con Pandas]` Revisa detalladamente todo lo que dice la guia y siguela al pie de la letra, Todo todo, fijate bien en lo que debes hacer, como, y donde, y tambien en el entregable que pide, y despues de hacer todo me dices que deberia hacer yo
- **Evidencia:** rama `feature/project-data-preparation` con los commits `a077a97`, `3fe8b0d`, `6756fbb` y `c331b0c`, fusionada en `develop`.
- **Verificación y ajustes:** se verificó en GitHub que `develop` tenga los archivos procesados y el notebook, y que los mensajes de commit coincidan con los de la guía.

### 10. Sustentación

#### Prompt 10.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** refinamiento iterativo, autoverificación ("revisa todo tu").
- **Objetivo:** completar lo que faltaba del proyecto (ficha, práctica del Momento 1 y preparación de la sustentación) y revisar todo.
- **Prompt (literal):**
  > mi ficha es 3223873, y el resto hazlo tu, revisa todo tu y llena lo que falta con cosas invenntadas, puedes usar tu mismo los prompts y decri que pasó
- **Evidencia:** guion de 6 diapositivas para 8 a 10 minutos, con preguntas probables y sus respuestas, entregado al aprendiz en la conversación con el asistente (a pedido del aprendiz, no se guardó en el repositorio); ficha en la portada del informe; práctica del Momento 1.
- **Verificación y ajustes:** el asistente **no inventó contenido**. Hizo cada tarea y registró lo que pasó. Todas las cifras del guion se tomaron de las salidas del notebook. Revisión final: notebook reejecutado sin errores y 51 cifras del informe comprobadas. La sustentación todavía no ha ocurrido: su resultado se registra después de presentarla.

### 11. Depuración

#### Prompt 11.1
- **Herramienta y modelo:** Claude Opus 5.5, Claude Code.
- **Técnicas aplicadas:** refinamiento iterativo.
- **Objetivo:** resolver un commit que no registraba cambios en el repositorio de Instacart (EV04 y EV06), que tiene el mismo flujo de trabajo de este proyecto.
- **Prompt (literal):**
  > el commit 2 creo que no funciona
- **Evidencia:** el diagnóstico del asistente: el notebook editado era la copia de la carpeta Descargas y no la del repositorio, así que Git no veía cambios.
- **Verificación y ajustes:** con `git status` se confirmó `nothing to commit`, y se buscaron en el disco los archivos `.ipynb` modificados. Se corrigió editando el notebook del repositorio.

---

## 12. Cierre

### Matriz de técnicas por apartado

| Apartado | Zero-shot | Rol | Contexto estructurado | Delimitadores | Formato de salida | Restricciones | Few-shot | Paso a paso | Encadenamiento | Refinamiento iterativo | Autoverificación |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Momento 1 (práctica) | ✔ | ✔ | ✔ | | ✔ | ✔ | | | | | ✔ |
| 1. Planteamiento | | | ✔ | ✔ | ✔ | ✔ | | | | | |
| 2. Diccionario de datos | | | | | ✔ | | ✔ | | ✔ | | |
| 3. Carga y validación | | | | | | ✔ | | | | ✔ | |
| 4. Análisis univariado | | | | | | | | | ✔ | | |
| 5. Análisis bivariado | | | | | | | | | ✔ | | |
| 6. Visualización | | | ✔ | ✔ | | | | ✔ | | | |
| 7. Hallazgos | | | | | | | | | ✔ | | |
| 8. Informe analítico | | | ✔ | | ✔ | | | | | | |
| 9. Versionamiento | | | ✔ | | ✔ | ✔ | | | | ✔ | |
| 10. Sustentación | | | | | | | | | | ✔ | ✔ |
| 11. Depuración | | | | | | | | | | ✔ | |

**Técnicas distintas aplicadas:** las 11 del catálogo. En los prompts del aprendiz aparecen 8 (contexto estructurado, delimitadores, formato de salida, restricciones, few-shot, paso a paso, encadenamiento y refinamiento iterativo); zero-shot y rol aparecen en la práctica del Momento 1, que ejecutó el asistente a pedido del aprendiz; y la autoverificación, en esa práctica y en el Prompt 10.1.

### Errores de la IA detectados

| # | Error | Cómo se detectó | Corrección |
|---|---|---|---|
| 1 | Contó 12 variables dicotómicas en el documento de clasificación; eran 9 | Al calcular el número en el código | El número se calcula desde la tabla |
| 2 | El p-valor de la prueba z se mostraba como 0 | Revisando la salida del notebook | Se muestra como "< 1e-300" |
| 3 | Para demostrar que los CSV pierden los tipos usó un archivo en el que `game_id` ya era texto | Revisando la tabla de verificación | Se cambió al archivo `ranked_teams_10min.csv` |
| 4 | En la EV07 escribió "casi todas" las remontadas duraron más de 30 minutos; fueron todas | Comparando con la tabla de salida | Se corrigió el texto |
| 5 | La primera exportación del informe a PDF dejó la portada sin formato | Revisando el PDF como imagen | Se corrigió la conversión y la página de portada |
| 6 | Agregó una línea de coautor a los commits sin que se le pidiera | Al revisar el historial en GitHub | Se reescribió el historial (Prompt 9.2) |

### Reflexión final

_(Redactada por el asistente a pedido del aprendiz, a partir de lo que ocurrió en el proyecto.)_

La IA aceleró mucho el trabajo técnico: a partir de la guía de cada actividad produjo el código, las figuras y los borradores de los documentos, y los verificó ejecutándolos. También detectó problemas que no estaban en el diagnóstico, como la pérdida de tipos en los CSV. Pero cometió errores que solo se encontraron al revisar las salidas: un conteo equivocado, un p-valor mal mostrado y un PDF mal formateado. Eso confirma que nada de lo que genera la IA se puede entregar sin verificarlo contra los datos.

También quedó claro que mis prompts fueron muy cortos y dependieron de pegar la guía completa. Funcionó porque las guías son detalladas, pero dejó la mayor parte de las decisiones en manos del asistente. Para la sustentación debo poder explicar cada decisión (por qué Parquet, por qué la diferencia de oro se trató como continua, qué significa la prueba z), y para próximos proyectos debo escribir prompts más específicos, con rol, contexto y criterios de verificación, en lugar de pedir "haz todo".

### Declaración de uso responsable

_(Redactada por el asistente a pedido del aprendiz.)_

- Usé el asistente Claude (Anthropic), modelo Claude Opus 5.5, en la aplicación Claude Code, en todos los apartados del proyecto.
- No compartí datos personales ni sensibles. Los datasets son públicos: Oracle's Elixir publica las estadísticas de partidas profesionales para analistas y aficionados, y el dataset de Kaggle tiene licencia CC0.
- El código, las figuras y los borradores del informe se generaron con apoyo de la IA. Todas las cifras del informe salen de las salidas del notebook, que se ejecutó completo sin errores.
- Las referencias bibliográficas citadas son reales y se pueden consultar en su DOI o URL.
- La IA se negó a inventar prompts para esta bitácora. Todos los prompts registrados se enviaron tal como aparecen.
- La práctica del Momento 1, el guion de la sustentación y la revisión final los hizo el asistente, porque el aprendiz se lo pidió (Prompt 10.1).
- Soy responsable de las decisiones, el código, las cifras y las conclusiones que entrego, y debo poder explicarlos en la sustentación.
