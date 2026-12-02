# Bitácora de prompts

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial

Esta bitácora registra cómo se usaron asistentes de inteligencia artificial en cada apartado del proyecto. Por cada prompt se anotan la herramienta y el modelo, las técnicas aplicadas, el objetivo, el texto **literal** del prompt, la evidencia del resultado y la verificación hecha por el aprendiz. Se actualiza mientras avanza el proyecto, no al final.

> La IA es una herramienta de apoyo. El aprendiz es responsable de las decisiones, el código, las cifras y las conclusiones que entrega.

---

## Ficha del proyecto

| Campo | Valor |
|---|---|
| Aprendiz | Juan Camilo Montes Velásquez |
| Programa | Tecnólogo en Análisis y Desarrollo de Software (ADSO), SENA |
| Ficha | _(completar)_ |
| Proyecto | ¿Qué gana una partida de League of Legends? |
| Pregunta analítica | ¿Qué variables de los primeros 15 minutos de una partida (diferencia de oro, torres y objetivos neutrales) influyen más en la probabilidad de ganar en partidas profesionales de League of Legends, y se mantienen en partidas ranked de alto nivel? |
| Tipo de análisis | Descriptivo y diagnóstico, como base para un modelo predictivo en una etapa posterior |
| Datasets | `data/processed/pro_teams_15min.csv`, `data/processed/early_game_10min.csv` (y derivados de EV07) |
| Asistentes de IA usados | Claude (Anthropic), modelo Claude Opus 5.5, a través de la aplicación de escritorio Claude Code |
| Repositorio | https://github.com/juancamilomontes/proyecto-lol-ciencia-datos |

---

## Catálogo de técnicas de prompting

| Técnica | En qué consiste | Cuándo conviene |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos ni contexto adicional. | Tareas simples o para tener un punto de partida con el que comparar. |
| **Rol** | Indicar a la IA el papel que debe asumir (por ejemplo, "actúa como analista de datos"). | Cuando se necesita un nivel técnico o un tono específico. |
| **Contexto estructurado** | Entregar los datos del problema de forma ordenada: proyecto, columnas, tipos, objetivo. | Siempre que la respuesta dependa de los datos propios. |
| **Formato de salida** | Pedir una forma concreta de respuesta: tabla, lista, código en una sola celda, Markdown. | Cuando el resultado se va a pegar en el notebook o el informe. |
| **Restricciones** | Poner límites: librerías permitidas, longitud, qué no hacer (no inventar cifras). | Para evitar respuestas genéricas o código con dependencias no deseadas. |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado. | Cuando el formato o el estilo es difícil de describir con palabras. |
| **Paso a paso** | Pedir que el problema se resuelva o explique en pasos ordenados. | Cálculos, depuración o explicaciones de código. |
| **Encadenamiento de prompts** | Dividir una tarea grande en varios prompts, usando la salida de uno como entrada del siguiente. | Tareas largas: análisis, informe, versionamiento. |
| **Refinamiento iterativo** | Corregir o mejorar una respuesta anterior con un nuevo prompt. | Cuando la primera respuesta es parcial o tiene errores. |
| **Autoverificación** | Pedir a la IA que revise su propia respuesta contra criterios dados. | Antes de usar código, cifras o referencias. |
| **Delimitadores** | Separar con marcas claras (```` ``` ````, `"""`, etiquetas) los datos o el texto que la IA debe procesar. | Cuando el prompt incluye salidas del notebook, código o texto largo. |

---

## Momento 1. Práctica: de un prompt zero-shot a un prompt estructurado

_(Registrar aquí los dos prompts de práctica y la comparación de las respuestas.)_

---

## Apartados

Formato de cada registro:

```markdown
### Prompt N.M
- **Herramienta y modelo:**
- **Técnicas aplicadas:**
- **Objetivo:**
- **Prompt (literal):**
  > (texto exacto enviado)
- **Evidencia:** (commit, celda del notebook, figura o sección del informe)
- **Verificación y ajustes:**
```

### 1. Planteamiento
_(pendiente)_

### 2. Diccionario de datos
_(pendiente)_

### 3. Carga y validación
_(pendiente)_

### 4. Análisis univariado
_(pendiente)_

### 5. Análisis bivariado
_(pendiente)_

### 6. Visualización
_(pendiente)_

### 7. Hallazgos
_(pendiente)_

### 8. Informe analítico
_(pendiente)_

### 9. Versionamiento y documentación
_(pendiente)_

### 10. Sustentación
_(pendiente)_

### 11. Depuración
_(pendiente)_

---

## 12. Cierre

### Matriz de técnicas por apartado
_(pendiente)_

### Errores de la IA detectados
_(pendiente)_

### Reflexión final
_(pendiente)_

### Declaración de uso responsable
_(pendiente)_
