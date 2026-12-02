# ¿Qué gana una partida de League of Legends?

**Proyecto de ciencia de datos** · Juan Camilo Montes Velásquez · Tecnólogo en Análisis y Desarrollo de Software (ADSO), SENA

## Descripción

El proyecto identifica qué pasa en los primeros minutos de una partida de League of Legends que más se relaciona con ganarla, para que jugadores y entrenadores sepan en qué enfocarse al inicio basándose en datos y no en opiniones.

**Pregunta analítica:** ¿Qué variables de los primeros 15 minutos de una partida (diferencia de oro, torres y objetivos neutrales) influyen más en la probabilidad de ganar en partidas profesionales de League of Legends, y se mantienen en partidas ranked de alto nivel?

- 📄 **Informe analítico:** [`reports/analytical_report.md`](reports/analytical_report.md) · [PDF](reports/analytical_report.pdf)
- 🤖 **Bitácora de prompts (uso de IA):** [`prompts.md`](prompts.md)

## Resultados

- La **diferencia de oro al minuto 15** es la variable más relacionada con ganar (correlación de 0,523). Con 1 000 o más de oro de ventaja, un equipo profesional gana el **80,9 %** de las partidas, y con más de 3 000, el **93,9 %**.
- Entre los objetivos tempranos, la **primera torre** es el más importante (**70,1 %** de victorias), seguida del primer heraldo (66,5 %). El first blood (57,8 %) y el primer dragón (57,6 %) pesan mucho menos.
- El patrón **se mantiene en ranked**: con más de 1 000 de oro de ventaja al minuto 10 se gana el 79,9 % de las partidas ranked y el 80,8 % de las profesionales.
- Aun así, el **27,1 %** de los ganadores iba detrás en oro al minuto 15: la ventaja temprana ayuda mucho, pero no garantiza la victoria.

![Tasa de victoria según la diferencia de oro al minuto 15](reports/figures/win_rate_by_gold_diff.png)

![Tasa de victoria según el primer objetivo conseguido](reports/figures/win_rate_by_first_objective.png)

**Recomendaciones:** usar la diferencia de oro al minuto 15 como indicador principal del juego temprano (meta: 1 000 de ventaja), priorizar la primera torre y el heraldo sobre el first blood y el primer dragón, y entrenar el juego en desventaja.

## Evidencias del proyecto

| Evidencia | Contenido | Notebook | Documento |
|---|---|---|---|
| EV05 – Diagnóstico de calidad | Carga, inspección y diagnóstico de los datasets | [`data_quality.ipynb`](notebooks/data_quality.ipynb) | [`data_quality.md`](reports/data_quality.md) |
| EV07 – Preparación de datos | Limpieza, indicadores y estructuración | [`data_preparation.ipynb`](notebooks/data_preparation.ipynb) | Sección *Preparación de los datos* de este README |
| EV09 – Informe analítico | Análisis univariado y bivariado, figuras, hallazgos y recomendaciones | [`analytical_report.ipynb`](notebooks/analytical_report.ipynb) | [`analytical_report.md`](reports/analytical_report.md) · [`prompts.md`](prompts.md) |

## Fuentes de datos

| Dataset | Fuente | Archivo | Contenido |
|---|---|---|---|
| Partidas profesionales 2025 | [Oracle's Elixir](https://oracleselixir.com/tools/downloads) | `2025_LoL_esports_match_data_from_OraclesElixir.csv` | 120 528 filas × 165 columnas: 10 044 partidas de 45 ligas (12 filas por partida) |
| Partidas ranked Diamante | [Kaggle](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min) (licencia CC0) | `high_diamond_ranked_10min.csv` | 9 879 partidas × 40 columnas, datos de los primeros 10 minutos |

Los CSV originales **no se suben al repositorio** por su tamaño. Descárgalos de los enlaces y guárdalos sin modificar en `data/raw/` con el nombre indicado. Los datos de partidas son propiedad de Riot Games y su uso debe seguir sus términos y políticas.

## Estructura del repositorio

```
proyecto-lol-ciencia-datos/
├── README.md
├── prompts.md                        <- bitácora de prompts (EV09)
├── .gitignore
├── requirements.txt
├── docs/
│   ├── presentation_guide.md         <- guion de la sustentación
│   └── ai_conversations/             <- práctica de prompts del Momento 1
├── data/
│   ├── raw/                          <- datasets originales, sin modificar (no se suben)
│   └── processed/                    <- datasets limpios y estructurados (EV07) y diccionario de datos
├── notebooks/
│   ├── data_quality.ipynb            <- diagnóstico de calidad (EV05)
│   ├── data_preparation.ipynb        <- limpieza, análisis y estructuración (EV07)
│   └── analytical_report.ipynb       <- análisis del informe final (EV09)
└── reports/
    ├── data_quality.md               <- informe del diagnóstico (EV05)
    ├── analytical_report.md          <- informe analítico (EV09)
    ├── analytical_report.pdf
    └── figures/                      <- 10 figuras del informe
```

## Cómo reproducir el análisis

Requisitos: Python 3.12 o superior (pandas 3 necesita 3.11+) y Git.

```bash
git clone https://github.com/juancamilomontes/proyecto-lol-ciencia-datos.git
cd proyecto-lol-ciencia-datos
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate          # macOS / Linux
python -m pip install -r requirements.txt
jupyter lab
```

1. Descarga los dos CSV (ver **Fuentes de datos**) y guárdalos en `data/raw/`.
2. Ejecuta, en orden y completos (*Kernel → Restart & Run All*), los notebooks:
   1. `notebooks/data_quality.ipynb`: diagnóstico de calidad.
   2. `notebooks/data_preparation.ipynb`: genera los archivos de `data/processed/`.
   3. `notebooks/analytical_report.ipynb`: análisis y figuras de `reports/figures/`.

El repositorio ya incluye los archivos de `data/processed/` y las figuras, así que el tercer notebook también se puede ejecutar sin los dos primeros. `requirements.txt` se generó con `python -m pip freeze` e incluye pandas 3.1.1, NumPy, PyArrow (para Parquet), Matplotlib 3.11.2 y JupyterLab. Si PowerShell bloquea la activación, ejecuta una vez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Preparación de los datos (EV07)

| Problema (diagnóstico EV05) | Tratamiento |
|---|---|
| 12 filas por partida | Solo las filas de equipo: 20 088 filas, 2 por partida |
| 165 columnas, muchas de fin de partida | 28 columnas de inicio de partida, con nombres en inglés; se excluyen los totales de fin de partida para evitar fuga de información |
| Nulos a 10 y 15 minutos (partidas `partial`, sobre todo de la LPL) | Se marcan con `has_early_stats` y se excluyen del análisis a 15 minutos |
| Tipos incorrectos (`patch`, `date`, banderas, `gameId`) | Corregidos; se usan enteros *nullable* y categorías |
| `year` no coincide con `date` | Renombrado a `season`; el periodo se toma de `date` |
| Columnas redundantes y wards atípicos en ranked | Eliminados del dataset estructurado |
| Dos estructuras distintas | `merge` del equipo azul con el rojo (`validate='1:1'`) y `concat` de las dos fuentes con el mismo esquema |
| Los CSV pierden los tipos (detectado en EV09) | El análisis usa los archivos Parquet |

## Flujo de trabajo con Git

- `main`: versiones estables. La versión final del proyecto es el tag **`v1.0.0`**.
- `develop`: integra el trabajo de cada actividad.
- Ramas por actividad, integradas en `develop` con `git merge --no-ff`: `feat/entorno`, `feature/project-data-preparation` (EV07) y `feature/analytical-report` (EV09).
