# Guion de la sustentación (8 a 10 minutos)

Material de apoyo para el Momento 9. Se presenta recorriendo el informe (`reports/analytical_report.pdf`) o con 6 diapositivas que sigan este orden. Todas las cifras están en `notebooks/analytical_report.ipynb`.

Preparado por el asistente de IA a pedido del aprendiz (ver apartado 10 de `prompts.md`).

---

## Diapositiva 1. El problema y la pregunta (1 min)

- En League of Legends se discute mucho qué importa al inicio de una partida, pero casi siempre con opiniones.
- **Pregunta:** ¿qué variables de los primeros 15 minutos influyen más en ganar en partidas profesionales, y se mantienen en ranked de alto nivel?
- Cuatro subpreguntas: oro (SP1), primeros objetivos (SP2), variable más influyente (SP3) y profesional frente a ranked (SP4).

## Diapositiva 2. Los datos y su preparación (2 min)

- **Oracle's Elixir 2025:** 10 044 partidas profesionales de 45 ligas. **Kaggle:** 9 879 partidas ranked de Diamante a Maestro.
- **Diagnóstico (EV05):** 12 filas por partida, nulos en las partidas incompletas (toda la LPL), tipos incorrectos.
- **Preparación (EV07):** filas de equipo, solo variables de inicio de partida (sin totales de fin de partida, para no hacer trampa), tipos corregidos y validación con `assert`.
- **Dataset final:** 18 448 equipos de 9 224 partidas, sin nulos.

## Diapositiva 3. Visualización clave 1: Figura 4, oro y victoria (1,5 min)

- Del 6,1 % de victorias (más de 3 000 de oro abajo) al 93,9 % (más de 3 000 arriba).
- Con 1 000 o más de ventaja al minuto 15 se gana el **80,9 %**.
- Pero el 27,1 % de los ganadores iba detrás en oro (Figura 5).

## Diapositiva 4. Visualización clave 2: Figuras 6 y 9, objetivos y ranked (1,5 min)

- Primera torre 70,1 %, primer heraldo 66,5 %, first blood 57,8 %, primer dragón 57,6 %.
- Ranked frente a profesional, con más de 1 000 de oro de ventaja al minuto 10: 79,9 % frente a 80,8 %. **El patrón se mantiene.**

## Diapositiva 5. Respuesta y recomendaciones (1,5 min)

- **Respuesta:** la diferencia de oro es lo que más se relaciona con ganar (correlación de 0,523); entre los objetivos, la primera torre. Se cumple en profesional y en ranked.
- **Recomendaciones:** meta de 1 000 de oro de ventaja al minuto 15; priorizar torre y heraldo; entrenar el juego en desventaja; en ranked, enfocarse en los recursos de los primeros 10 minutos.

## Diapositiva 6. Limitaciones y uso de la IA (1,5 min)

- **Limitaciones:** sin la LPL; asociación no es causalidad; no se sabe en qué minuto se tomó cada objetivo; el ranked es de una versión antigua.
- **Ejemplo de la bitácora:** la práctica del Momento 1 (`docs/ai_conversations/momento1_prompt_practice.md`). El prompt zero-shot dio código con un archivo inventado; el prompt con rol, contexto, restricciones y formato dio código ejecutable; y la autoverificación mostró que la media total da 0 porque las diferencias son simétricas.
- **Error de la IA que se detectó:** el p-valor aparecía como 0; se corrigió para que diga "< 1e-300".

---

## Preguntas probables del instructor

| Pregunta | Respuesta corta |
|---|---|
| ¿Por qué cargas Parquet y no CSV? | El CSV no guarda los tipos: al leerlo, la fecha queda como texto y el `game_id` del ranked como número. El Parquet conserva fechas, categorías y enteros con nulos. |
| ¿Por qué la media de `gold_diff_15` es 0? | En cada partida, la diferencia de un equipo es la opuesta de la del otro, así que se cancelan. Por eso se compara por resultado. |
| ¿Qué significa una correlación de 0,523? | Que la diferencia de oro y ganar están relacionadas de forma positiva y moderada a fuerte: a más oro, más victorias. No significa que el oro *cause* la victoria. |
| ¿Qué hace `pd.cut` en la Figura 4? | Divide la diferencia de oro en tramos (por ejemplo, de 1 000 a 3 000) para calcular la tasa de victoria de cada tramo con `groupby`. |
| ¿Qué prueba la prueba z? | Que la diferencia entre 70,1 % y 29,9 % (con y sin primera torre) no se debe al azar (p < 0,001). No prueba causalidad. |
| ¿Cómo detectaste los atípicos? | Con el rango intercuartil: valores fuera de Q1 − 1,5·RIQ y Q3 + 1,5·RIQ (±6 208 de oro); son el 2,5 %. Quitarlos casi no cambia la correlación (de 0,523 a 0,516). |
| ¿Por qué no uniste los dos datasets con `merge`? | No comparten ninguna clave: son partidas distintas. Se apilaron con `concat` porque tienen las mismas variables a los 10 minutos. |
| ¿Qué partes hizo la IA? | El código, las figuras y los borradores, a partir de las guías. Todo está en `prompts.md`, con la verificación de cada parte y los 6 errores que se detectaron. |
