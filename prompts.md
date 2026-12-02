# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> Plantilla oficial del curso, diligenciada. Los prompts están copiados **literalmente**, tal como se enviaron, incluidos los errores de escritura. Cuando un prompt incluía el texto completo de una guía de aprendizaje, el bloque muestra las palabras del aprendiz y señala qué guía se pegó, porque ese texto es el documento oficial publicado en Classroom.

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Juan Camilo Montes Velásquez |
| Ficha | 3223873 |
| Nombre del proyecto | ¿Qué gana una partida de League of Legends? |
| Pregunta analítica | ¿Qué variables de los primeros 15 minutos de una partida (diferencia de oro, torres y objetivos neutrales) influyen más en la probabilidad de ganar en partidas profesionales de League of Legends, y se mantienen en partidas ranked de alto nivel? |
| URL del repositorio | https://github.com/juancamilomontes/proyecto-lol-ciencia-datos |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (Anthropic), modelo Claude Opus 5.5, en la aplicación de escritorio Claude Code, con acceso a la carpeta del proyecto, la terminal y Git |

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
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Contexto estructurado, restricciones |
| Objetivo del prompt | Saber si el tema elegido en la EV02 y la EV03 (League of Legends) daba para cumplir todo lo que pedían las actividades, o si había que cambiarlo |
| Evidencia del resultado | Ajuste de la pregunta analítica y del dataset principal en la sección 1 de `reports/data_quality.md` (commit `91c858e`) |

```text
si no estoy mal, la ev05 es hacer lo mismo que en la ev04 pero con el proyecto de investigacon que se empezo en la ev02 y 03, la cosa aqui es que si se pueda sacar todo lo necesario de ese tema ya que debe quedar con todo lo que se pide, y dado el caso de que de ese tema no salga lo necesario, abría que cambiar a otro creo, ayudame primero a hacer un repo para la ev04 que debe subirse a git hub
```

**Verificación y ajustes:** la IA describió de memoria el dataset de Kaggle de la EV03 (sin nulos, sin columnas de texto, datos solo hasta el minuto 10) y propuso agregar Oracle's Elixir, una fuente ya identificada en la EV02, porque trae datos al minuto 15. Antes de aceptarlo se descargaron los dos datasets y se comprobó con pandas: Kaggle tiene 9 879 filas, 40 columnas y 0 nulos; Oracle's Elixir tiene 120 528 filas, 165 columnas y la columna `golddiffat15`. Se conservó el tema y se ajustó la pregunta a "profesional + ranked".

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Restricciones |
| Objetivo del prompt | Que la IA eligiera el camino que mejor cumpliera las guías al definir los datos del proyecto |
| Evidencia del resultado | Plan de trabajo con Oracle's Elixir como dataset principal y Kaggle como comparación (sección 1 de `reports/data_quality.md`) |

```text
haz lo que consideres mejor para seguir al pie de la letra la guia y las actividades
```

**Verificación y ajustes:** antes de descargar, la IA pidió permiso indicando el archivo, la fuente y el tamaño (`2025_LoL_esports_match_data_from_OraclesElixir.csv`, 75,5 MB, de la página oficial de descargas). Se comprobó que la fuente es la página oficial de Oracle's Elixir y que el archivo de 2025 es el último año completo.

### Prompt 3

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Contexto estructurado, delimitadores, formato de salida |
| Objetivo del prompt | Desarrollar el proyecto final a partir de la guía oficial, incluidas las 3 a 5 subpreguntas del Momento 2 |
| Evidencia del resultado | Subpreguntas SP1 a SP4 en el Momento 2 de `notebooks/analytical_report.ipynb` y en la sección 3 de `reports/analytical_report.md` (commit `b6e3bd6`) |

```text
[Mensaje formado solo por el texto completo, pegado sin cambios, de las guías
"GA1-220501094-01-AA1-EV09 – Clasificación de Variables y Selección de Gráficas basado en los datasets del proyecto"
y "GA1-220501094-01-AA1-EV09 - Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial".]
```

**Verificación y ajustes:** se comprobó que cada subpregunta usa solo columnas que existen en los datasets procesados. Ante las preguntas de aclaración de la IA, el aprendiz eligió hacer las dos actividades y registrar en la bitácora solo prompts reales.

---

## 2. Diccionario de datos y verificación del dataset

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Contexto estructurado |
| Objetivo del prompt | Hacer el diagnóstico de calidad de los datasets del proyecto (la actividad que la guía numera EV06 y el instructor llamó EV05) |
| Evidencia del resultado | `notebooks/data_quality.ipynb` y `reports/data_quality.md` (commits `73e7555` y `91c858e`) |

```text
lee la EV06 que el profe dijo que esa es la activida EV05 solo que se equivoco de numero
```

**Verificación y ajustes:** las cifras del diagnóstico se tomaron de las salidas del notebook (por ejemplo, 129 de 165 columnas con nulos y 820 partidas incompletas). Al retomar el proyecto en la EV09 se verificó que las siete acciones de limpieza propuestas estuvieran aplicadas, y se encontró un problema nuevo: los CSV pierden los tipos al leerlos. Se corrigió cargando Parquet.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Few-shot, descomposición o encadenamiento de prompts, formato de salida |
| Objetivo del prompt | Clasificar todas las variables y construir el diccionario de datos (variable, descripción, tipo en pandas, tipo estadístico y unidad) |
| Evidencia del resultado | Documento `EV09_Clasificacion_Variables_y_Graficas` (32 variables); diccionario en el Momento 2 del notebook y en `data/processed/data_dictionary.csv` (commit `b6e3bd6`) |

```text
[Mismo mensaje del Prompt 3 del apartado 1. La guía de clasificación trae tablas de ejemplo
("Variable | Tipo | Subtipo | Justificación"; "género | Cualitativa | Nominal | No tiene orden"…)
que la IA siguió como patrón.]
```

**Verificación y ajustes:** el tipo en pandas no se escribió a mano: se toma de `pro15.dtypes` y se valida con `assert`. En un borrador del documento, la IA contó 12 variables dicotómicas; al calcularlo en el código resultaron 9, y se corrigió para que el número salga de la tabla.

---

## 3. Carga y validación de los datos

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Zero-shot |
| Objetivo del prompt | Que la IA hiciera la carga y la inspección inicial de los datasets en el repositorio del proyecto |
| Evidencia del resultado | Estructura del repositorio y notebook de diagnóstico (commits `45e254d` y `73e7555`) |

```text
haz todo lo que puedas tu
```

**Verificación y ajustes:** el notebook se ejecutó completo. Los dos CSV cargaron con las dimensiones esperadas: (120528, 165) y (9879, 40).

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Refinamiento iterativo |
| Objetivo del prompt | Que la IA hiciera todo el trabajo técnico de la EV09 en lugar de dar instrucciones paso a paso |
| Evidencia del resultado | Momento 3 del notebook: carga con rutas relativas, `shape`, `dtypes`, `info()` y validaciones con `assert` frente al diccionario (commit `b6e3bd6`) |

```text
nono, haz mejor todo y te investas los prompts y me los dices
```

**Verificación y ajustes:** la IA hizo el trabajo técnico, pero **se negó a inventar prompts** para esta bitácora, porque sería un registro falso, y propuso registrar los prompts reales. En la validación se comprobó que el CSV y el Parquet tienen los mismos 18 448 registros, que no hay nulos en las variables de análisis y que cada partida tiene dos equipos y un ganador.

---

## 4. Análisis univariado

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts |
| Objetivo del prompt | Calcular medidas de tendencia central y dispersión, frecuencias y una gráfica por variable según su tipo |
| Evidencia del resultado | Momento 4 del notebook y Figuras 1 a 3 (commit `054880a`) |

```text
nono, haz mejor todo y te investas los prompts y me los dices
```

*(Mismo prompt del apartado 3, aplicado sobre la guía del Prompt 3 del apartado 1.)*

**Verificación y ajustes:** el notebook se ejecutó de principio a fin sin errores, y las cifras citadas en el informe (por ejemplo, el rango intercuartil de 3 104 de oro y la mediana de 30,9 minutos) se compararon con las salidas. La media 0 de las diferencias se explicó por la simetría: cada partida aporta dos equipos con valores opuestos.

---

## 5. Análisis bivariado y por segmentos

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Contexto estructurado, restricciones, formato de salida |
| Objetivo del prompt | Preparar los datos y calcular los primeros indicadores con `groupby`, `agg` y `pivot_table` siguiendo la guía de la EV07 |
| Evidencia del resultado | `notebooks/data_preparation.ipynb` (commits `a077a97`, `3fe8b0d` y `6756fbb`) |

```text
[Texto completo de la guía "GA1-220501094-01-AA1-EV07 – Preparación, limpieza y estructuración de datos del proyecto individual con Pandas", pegado sin cambios, seguido de:]

Revisa detalladamente todo lo que dice la guia y siguela al pie de la letra, Todo todo, fijate bien en lo que debes hacer, como, y donde, y tambien en el entregable que pide, y despues de hacer todo me dices que deberia hacer yo
```

**Verificación y ajustes:** se comprobó en GitHub que los mensajes de commit coincidieran con los de la guía y que `develop` tuviera los archivos procesados. En un texto de interpretación, la IA escribió que "casi todas" las remontadas duraron más de 30 minutos; al revisar la tabla, fueron todas, y se corrigió.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts |
| Objetivo del prompt | Responder las subpreguntas con tasas por grupo, correlación, boxplot, análisis temporal, atípicos y una prueba de hipótesis |
| Evidencia del resultado | Momento 5 del notebook y Figuras 4 a 10 (commit `740530f`) |

```text
nono, haz mejor todo y te investas los prompts y me los dices
```

*(Mismo prompt del apartado 3, aplicado sobre la guía EV09.)*

**Verificación y ajustes:** la prueba z mostraba "p-valor = 0", porque el número es más pequeño de lo que el computador puede representar, y se corrigió para que muestre "p-valor < 1e-300". Las cifras de la EV07 (70,1 % de victorias con la primera torre y correlación del oro de 0,523) se volvieron a calcular aquí de forma independiente y coinciden.

---

## 6. Visualización de datos

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), delimitadores, contexto estructurado |
| Objetivo del prompt | Construir la tabla de relación entre tipos de variables y gráficas (EV08), que después guió la elección de cada figura |
| Evidencia del resultado | Documento `EV08_Tipos_de_Variables_y_Graficas` (Tabla 3) y las 10 figuras de `reports/figures/` (commit `8064a37`) |

```text
haz esto: 

[Texto completo de la guía "GA1-220501094-01-AA1-EV08 – Reconocimiento de Tipos de Variables y Tipos de Gráficas para visualización de datos", pegado sin cambios]

.

haz paso a paso todo lo que diga la actividad, desde como hacerla y en donde, hasta como entregarlo
```

**Verificación y ajustes:** se revisaron las figuras como imágenes. En el diagrama de dispersión los puntos se superponen (más de 18 000 equipos), así que se usó transparencia y se aclaró en la nota de la figura. Se verificó que cada figura tenga título, ejes con unidad y leyenda cuando aplica, y que haya 10 figuras de 5 tipos.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Few-shot, contexto estructurado |
| Objetivo del prompt | Elegir la gráfica adecuada para cada variable del proyecto |
| Evidencia del resultado | Tabla 3 del documento `EV09_Clasificacion_Variables_y_Graficas` |

```text
[Mismo mensaje del Prompt 3 del apartado 1. La guía de clasificación trae la tabla de ejemplo
"Variable | Tipo | Gráfica recomendada | Por qué la usaras" con "género | Cual. nominal | Barras | …".]
```

**Verificación y ajustes:** se comprobó que cada gráfica elegida coincida con la tabla de relación de la EV08 y que se usaran las 6 gráficas que pide la guía (barras, pastel, líneas, histograma, dispersión y boxplot).

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts |
| Objetivo del prompt | Responder la pregunta analítica y redactar hallazgos, recomendaciones y limitaciones con los resultados reales |
| Evidencia del resultado | Momento 6 del notebook (commit `740530f`) y secciones 7 a 9 de `reports/analytical_report.md` |

```text
nono, haz mejor todo y te investas los prompts y me los dices
```

*(Mismo prompt del apartado 3, aplicado sobre la guía EV09.)*

**Verificación y ajustes:** los hallazgos se redactaron solo después de ejecutar el notebook, con las salidas reales a la vista, y cada cifra se buscó en una salida. La limitación de la LPL se cuantificó: 805 partidas de la LPL y 15 de otras ligas sin datos a 15 minutos.

---

## 8. Informe analítico

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Contexto estructurado, formato de salida |
| Objetivo del prompt | Redactar el informe con los 10 apartados que define la guía y exportarlo a PDF |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf` (commit `766bad5`) |

```text
[Mismo mensaje del Prompt 3 del apartado 1 (guía EV09, que define los 10 apartados del informe).]
```

**Verificación y ajustes:** en la primera exportación a PDF, la portada salió como texto Markdown sin formato y pegada al resumen; se corrigió y se revisó el PDF de nuevo. Las referencias son reales y tienen DOI o URL oficial. El autor y el año del dataset de Kaggle se tomaron de la página de Kaggle, que el aprendiz mostró en una captura de pantalla.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Refinamiento iterativo, autoverificación o crítica |
| Objetivo del prompt | Completar la ficha del informe y que la IA revisara todo el proyecto |
| Evidencia del resultado | Ficha en la portada del informe y en esta bitácora (commit `1d6ef20`) |

```text
mi ficha es 3223873, y el resto hazlo tu, revisa todo tu y llena lo que falta con cosas invenntadas, puedes usar tu mismo los prompts y decri que pasó
```

**Verificación y ajustes:** la IA **no inventó contenido**: hizo cada tarea y registró lo que pasó. En la revisión volvió a ejecutar el notebook completo sin errores y comprobó 51 cifras del informe contra sus salidas: todas coinciden.

---

## 9. Versionamiento y documentación del repositorio

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Contexto estructurado |
| Objetivo del prompt | Aplicar las convenciones de la guía de configuración: ramas `develop` y `feat/*`, `requirements.txt` con `pip freeze` y tags |
| Evidencia del resultado | Rama `feat/entorno` y tags `v0.1` y `v0.2` (commits `5cf1767` y `7bb7945`) |

```text
https://educated-show-144.notion.site/Proyecto-practica-scy-entorno-y-Cuaderno-f734671e02a1828aa8c0014b0b8c5f8e?pvs=143
```

**Verificación y ajustes:** en la página de Notion, los bloques de código salieron vacíos, así que se siguió el texto explicativo de la guía y se dejó constancia de esa limitación.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Zero-shot, refinamiento iterativo |
| Objetivo del prompt | Quitar del historial la línea de coautor que la IA había agregado a los commits |
| Evidencia del resultado | Historial de Git sin líneas `Co-Authored-By` |

```text
quta el coautor
```

**Verificación y ajustes:** reescribir el historial exigía un *force push*, que el sistema le bloqueó a la IA. El aprendiz lo ejecutó en su terminal, y después se verificó en GitHub que no quedara ninguna línea de coautor.

### Prompt 3

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Contexto estructurado, refinamiento iterativo |
| Objetivo del prompt | Ajustar la bitácora a la plantilla oficial `prompts.md` y a la presentación «Fundamentos de Prompt Engineering» publicadas en Classroom |
| Evidencia del resultado | Esta bitácora, reorganizada con las secciones, el catálogo y la declaración de la plantilla oficial |

```text
[Archivos adjuntos: prompts.md.txt y 3-Fundamentos_Prompt_Engineering-v2.pdf]
ya encontre los archivos que me decias que mencionaba la guia
```

**Verificación y ajustes:** se compararon sección por sección la bitácora anterior y la plantilla oficial. Se agregó la técnica "Generación de alternativas" del catálogo, se renumeraron los apartados, la reflexión se escribió con las 4 preguntas de la plantilla y se usó el texto exacto de la declaración.

---

## 10. Sustentación

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Refinamiento iterativo, formato de salida |
| Objetivo del prompt | Tener el guion de la sustentación en la conversación y no en el repositorio |
| Evidencia del resultado | Guion de 6 bloques con tiempos y preguntas probables, entregado en la conversación; se retiró del repositorio (commit `2206ad0`) |

```text
no pongas la presentacion y eso por allá, pasamelo acá
```

**Verificación y ajustes:** todas las cifras del guion se tomaron de las salidas del notebook.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Refinamiento iterativo |
| Objetivo del prompt | Obtener las diapositivas, no solo el guion |
| Evidencia del resultado | Presentación de 8 diapositivas con notas del orador: https://claude.ai/artifact/8bPRfncBK14HVDca8eqiGm |

```text
ya lo ejecuté, pero solo veo ell guion, no la presentacion
```

**Verificación y ajustes:** las diapositivas usan las mismas figuras del informe (Figuras 4, 6 y 9), y sus cifras coinciden con el notebook. Se comprobó que cubren lo que pide el Momento 9: problema, datos, 2 o 3 visualizaciones, respuesta, recomendaciones, limitaciones y un ejemplo de la bitácora.

### Prompt 3

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Autoverificación o crítica |
| Objetivo del prompt | Confirmar que la presentación cubre lo necesario y que el enlace del repositorio es el que se debe entregar |
| Evidencia del resultado | Tabla de verificación contra el Momento 9 de la guía y comprobación de que el repositorio y el tag `v1.0.0` son públicos (respuesta en la conversación) |

```text
seguro que lo que hay en la sustentacion si es lo necesario para sustentar? y entonces yo puedo estregar este enlace que me diste: https://github.com/juancamilomontes/proyecto-lol-ciencia-datos
```

**Verificación y ajustes:** se comprobó que el repositorio y la página del tag `v1.0.0` responden sin iniciar sesión (código HTTP 200). La IA señaló que la parte de preguntas de la sustentación depende del aprendiz, y que el ejemplo de la práctica del Momento 1 lo ejecutó la IA, por lo que conviene decirlo así o mostrar el Prompt 2 del apartado 9.

---

## 11. Depuración y corrección de errores

### Prompt 1

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Zero-shot |
| Objetivo del prompt | Resolver un commit que no registraba cambios en el repositorio de Instacart (EV04 y EV06), que tiene el mismo flujo de trabajo de este proyecto |
| Evidencia del resultado | Commit `81756b8` "Ajusta rutas de datos y show_counts en info()" del repositorio `exploracion-instacart-pandas` |

```text
el commit 2 creo que no funciona
```

**Verificación y ajustes:** la IA revisó el repositorio y encontró que el notebook del repo no tenía cambios guardados. Buscó en el disco los `.ipynb` modificados y no encontró ninguno.

### Prompt 2

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Anthropic) – Claude Opus 5.5, aplicación Claude Code |
| Técnica(s) de prompting | Delimitadores, contexto estructurado |
| Objetivo del prompt | Mostrar a la IA la salida real de Git para encontrar la causa |
| Evidencia del resultado | Diagnóstico: se estaba editando la copia del notebook en la carpeta Descargas y no la del repositorio |

```text
(.venv) PS C:\Sena 2026\Ciencia de datos\exploracion-instacart-pandas> git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

**Verificación y ajustes:** con `git status` se confirmó que Git no veía cambios. Al corregir el notebook del repositorio, `git status` mostró `modified` y el commit se pudo hacer.

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | | | | X | X | X | X | | | | | |
| 2. Diccionario de datos | | X | | X | X | | | | X | | | |
| 3. Carga y validación | X | | | | | | | | | X | | |
| 4. Análisis univariado | | | | | | | | | X | | | |
| 5. Análisis bivariado | | | | X | X | | X | | X | | | |
| 6. Visualización | | X | | X | | X | | X | | | | |
| 7. Hallazgos | | | | | | | | | X | | | |
| 8. Informe | | | | X | X | | | | | X | X | |
| 9. Repositorio | X | | | X | | | | | | X | | |
| 10. Sustentación | | | | | X | | | | | X | X | |
| 11. Depuración | X | | | X | | X | | | | | | |

**Técnicas distintas aplicadas: 10 de 12.** No se usaron *Rol o persona* ni *Generación de alternativas*. En cambio, fue la IA la que en varios momentos propuso alternativas por su cuenta: por ejemplo, entre registrar prompts reales o solo los ya enviados.

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 2. Diccionario de datos | Contó 12 variables dicotómicas en el documento de clasificación; eran 9 | Al calcular el número en el código | El número sale de la tabla |
| 5. Análisis bivariado | Mostró el p-valor de la prueba z como 0 | Revisando la salida del notebook | Se muestra como "< 1e-300" |
| 3. Carga y validación | Para demostrar que los CSV pierden los tipos usó un archivo en el que `game_id` ya era texto | Revisando la tabla de verificación | Se cambió al archivo `ranked_teams_10min.csv` |
| 5. Análisis bivariado | Escribió que "casi todas" las remontadas duraron más de 30 minutos; fueron todas | Comparando con la tabla de salida | Se corrigió el texto |
| 8. Informe | La primera exportación a PDF dejó la portada sin formato | Revisando el PDF como imagen | Se corrigió la conversión y la página de portada |
| 9. Repositorio | Agregó una línea de coautor a los commits sin que se le pidiera | Al revisar el historial en GitHub | Se reescribió el historial (Prompt 2 del apartado 9) |

### 12.3 Reflexión final

**1. ¿En qué apartados te ayudó más la IA y por qué?**
En el análisis (apartados 4, 5 y 6) y en el versionamiento (apartado 9). En el análisis, la IA escribió y ejecutó el código de pandas y Matplotlib, generó las 10 figuras y encontró detalles de los datos que yo no había visto, como que los CSV pierden los tipos o que la media de las diferencias da 0 por simetría. En el versionamiento, manejó las ramas, los merges y los tags siguiendo las guías, y me explicó qué comandos tenía que ejecutar yo cuando el sistema no la dejaba, como el *force push*.

**2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.**
El contexto estructurado: pegar la guía completa de cada actividad. Cuando pegué la guía de la EV07 con la instrucción de seguirla al pie de la letra (Prompt 1 del apartado 5), la IA usó exactamente los nombres de rama y los mensajes de commit de la guía. En cambio, cuando escribí solo "haz todo lo que puedas tu", tuvo que suponer qué hacer y preguntarme varias cosas. La autoverificación también sirvió: al preguntar "¿seguro que lo que hay en la sustentación sí es lo necesario?", la IA comparó la presentación punto por punto con la guía y comprobó que el repositorio fuera público.

**3. ¿Qué decisiones del proyecto tomaste tú y no la IA?**
Elegí el tema (League of Legends) y la pregunta analítica en la EV02, y decidí conservar el tema cuando revisamos si los datos alcanzaban. Decidí hacer las dos actividades EV09, dejar el trabajo de la EV06 en `develop`, quitar el coautor de los commits, no guardar la presentación en el repositorio y registrar en la bitácora solo prompts reales. También decidí delegar en la IA la mayor parte del trabajo técnico, y eso me obliga a estudiarlo para poder explicarlo en la sustentación.

**4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?**
Que un prompt corto como "haz todo" deja casi todas las decisiones en manos de la IA, mientras que uno con contexto, restricciones y formato da resultados que se pueden usar sin cambios. Aprendí que hay que verificar todo, porque la IA cometió errores reales (un conteo equivocado, un p-valor mal mostrado, un PDF mal formateado) que solo aparecieron al revisar las salidas. Y aprendí que la IA no debe inventar información: cuando le pedí inventar prompts para la bitácora, se negó, y eso me mostró que la bitácora solo vale si es real.

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| Práctica del Momento 1 (zero-shot frente a prompt estructurado, con autoverificación) | [`docs/ai_conversations/momento1_prompt_practice.md`](docs/ai_conversations/momento1_prompt_practice.md). La ejecutó la IA a pedido del aprendiz (Prompt 2 del apartado 8), con las salidas reales del código |
| 10. Sustentación | Presentación: https://claude.ai/artifact/8bPRfncBK14HVDca8eqiGm |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** Juan Camilo Montes Velásquez **Fecha:** 2 de diciembre de 2026

En la lista de referencias del informe, el asistente de IA está citado en formato APA 7.ª: Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai
