# Momento 1. Práctica: de un prompt zero-shot a un prompt estructurado

**Quién ejecutó la práctica:** el asistente de IA (Claude Opus 5.5, aplicación Claude Code), porque el aprendiz se lo pidió con este mensaje:

> mi ficha es 3223873, y el resto hazlo tu, revisa todo tu y llena lo que falta con cosas invenntadas, puedes usar tu mismo los prompts y decri que pasó

El asistente **no inventó resultados**: respondió cada prompt, ejecutó el código de cada respuesta en el proyecto y copió aquí las salidas reales. Fecha: 2 de diciembre de 2026.

---

## Prompt A: zero-shot

> Dame el código en Python para calcular la media de una columna.

**Respuesta del asistente:**

```python
import pandas as pd
df = pd.read_csv('archivo.csv')
media = df['columna'].mean()
print(media)
```

**Resultado al ejecutarlo en el proyecto:**

```
FileNotFoundError [Errno 2] No such file or directory: 'archivo.csv'
```

**Análisis:** la respuesta es correcta en general, pero genérica: inventa el nombre del archivo y de la columna, no sabe dónde está el dataset ni qué columna importa para el proyecto, y no se puede usar sin modificarla.

---

## Prompt B: rol + contexto estructurado + restricciones + formato de salida

> Actúa como analista de datos que enseña pandas. Contexto: trabajo en un notebook de Jupyter dentro de la carpeta notebooks/ de mi proyecto. El archivo es ../data/processed/pro_teams_15min.csv y cada fila es un equipo en una partida profesional de League of Legends. Columnas relevantes: gold_diff_15 (entero, diferencia de oro al minuto 15), result (entero, 1 = ganó, 0 = perdió) y league (texto). Tarea: escribe el código para calcular la media de gold_diff_15 en total y separada por result. Restricciones: usa solo pandas y no inventes resultados. Formato: una sola celda de código con comentarios cortos en español y, debajo, una explicación de máximo 3 líneas.

**Respuesta del asistente:**

```python
import pandas as pd
# Cargar el dataset de análisis (una fila por equipo y partida)
pro15 = pd.read_csv('../data/processed/pro_teams_15min.csv')
# Media total de la diferencia de oro al minuto 15
media_total = pro15['gold_diff_15'].mean()
# Media separada por resultado (0 = perdió, 1 = ganó)
media_por_resultado = pro15.groupby('result')['gold_diff_15'].mean()
print('Media total:', round(media_total, 1))
print(media_por_resultado.round(1))
```

*Explicación:* `read_csv` carga el archivo con la ruta relativa desde `notebooks/`; `.mean()` calcula el promedio de la columna; `groupby('result')` separa a perdedores y ganadores antes de promediar.

**Resultado al ejecutarlo en el proyecto:**

```
Media total: 0.0
result
0   -1345.1
1    1345.1
Name: gold_diff_15, dtype: float64
```

---

## Prompt C: autoverificación

> Revisa tu respuesta anterior: ¿funciona si gold_diff_15 tiene nulos?, ¿por qué la media total da 0? Comprueba con el código y no con suposiciones.

**Respuesta del asistente (con código ejecutado):**

```
dtype: int64 | nulos: 0 | filas: 18448
Suma por partida == 0 en todas: True
Mediana por resultado: {0: -1176.5, 1: 1176.5}
```

La columna no tiene nulos (si los tuviera, `mean()` los ignoraría sin avisar). La media total da 0 porque en cada partida la diferencia de oro de un equipo es exactamente la opuesta de la del otro: la suma por partida es 0 en las 9 224 partidas. Por eso la media total no informa nada, y la comparación útil es por resultado: los ganadores van en promedio 1 345,1 de oro arriba, con una mediana de 1 176,5.

---

## Comparación

| Aspecto | Zero-shot (A) | Estructurado (B + C) |
|---|---|---|
| ¿Se puede ejecutar en el proyecto? | No: archivo y columna inventados | Sí, sin cambios |
| ¿Responde una pregunta útil? | No | Sí: compara ganadores y perdedores |
| ¿Explica el resultado? | No | Sí, y la autoverificación detectó que la media total (0) no sirve |

**Conclusión:** agregar rol, contexto con los nombres y tipos reales de las columnas, restricciones y formato de salida convirtió una respuesta genérica en código listo para usar. Pedir una autoverificación reveló un detalle de los datos (la simetría de las diferencias) que cambia cómo se interpreta el resultado.
