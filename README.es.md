[**English**](README.md) | [简体中文](README.zh-CN.md) | **Español**

# Droso

Droso es un agente cuyo proceso de decisión corre sobre una sección reconstruida del conectoma de *Drosophila* (BANC v888). Lenguaje, memoria, planificación y síntesis de programas están implementados como órganos separados sobre ese sustrato, cada uno con su propio estado, actualizados por la actividad del propio agente mientras corre.

Es investigación, no una declaración de producto terminado. Cada conclusión de abajo corresponde a un test o un artefacto del repositorio.

## Sustrato

El grafo se construye desde las tablas fuente de BANC v888 (`connectome/data`). La construcción requiere esas tablas y falla si faltan.

| Componente | Cantidad | Rol |
|---|---|---|
| Neuronas | 12.867 | nodos del grafo núcleo con signo |
| Sinapsis | 173.294 | conexiones con signo |
| Células de Kenyon | 4.419 | codificación dispersa de la entrada |
| Neuronas de salida del cuerpo hongoso | 85, en 12 pools | salida de decisión |
| Neuronas dopaminérgicas | 83 | señal de plasticidad |
| Neuronas de proyección | 382 | camino de entrada sensorial |
| Complejo central | 961 in, 709 out | circuitos de orientación |

El grafo núcleo es un subconjunto de la reconstrucción BANC completa, que contiene unas 188.000 neuronas. La dinámica se simula a nivel de **tasa de disparo** con una regla de plasticidad de tres factores (elegibilidad, dopamina, temporización), no de biophysics de neurona individual. `build_core_graph(control=True)` construye un grafo control con distribución de grado emparejada.

Los pesos plásticos se guardan por instancia en ejecución y superan los 20.000. El grafo tallado se carga una vez por proceso y se comparte.

## Ciclo de decisión

1. El texto de entrada se hashea de forma determinística (blake2b) en un patrón disperso sobre la población de células de Kenyon.
2. La actividad se propaga por los pesos sinápticos medidos.
3. Las 85 neuronas de salida del cuerpo hongoso votan winner-take-all a través de sus 12 pools, moduladas por la meta que el agente sostiene.
4. La población dopaminérgica dispara según el resultado, y la regla de tres factores actualiza exactamente las sinapsis activas en esa decisión.

## Lenguaje

El significado de las palabras vive en una matriz de asociaciones semánticas que el aprendizaje hebbiano actualiza a medida que se leen o producen frases. Un órgano de secuencia produce la salida palabra por palabra a partir de ella y del contexto de corto plazo. Un órgano de meta sostiene un objetivo sobre la misma clase neuronal que la entrada sensorial (vida media de decaimiento de 180 segundos), y esa meta entra tanto en la decisión como en la producción del lenguaje.

La recuperación de roles, identificar quién hizo qué sobre qué en una frase recordada, es más confiable para memorias formadas por acciones que el agente tomó que para memorias formadas por lectura.

### Respuesta a preguntas

Un turno por `lang.respond()` oye el enunciado (actualización de SAN, ligadura cortical, aprendizaje de secuencia). Una pregunta va a `answer()`, que elige un rol, recupera proposiciones con `binder.recall`, y o bien recupera el rol faltante por desligadura, o prueba las rutas dedicadas de abajo, en este orden:

| ruta | se dispara con | comportamiento |
|---|---|---|
| echo | una repetición exacta declarada | repite la memoria dicha |
| glossary | una pregunta sobre una palabra usada antes | devuelve esa palabra previa |
| ordinal | `which … first/second/last` sobre memorias de sesión | elige por posición |
| disjunction | dos alternativas ofrecidas | resuelve una contra la memoria |
| record | preguntas sobre el registro de relatos | cuenta relatos, o reporta ausencia |
| quantity | `how many X`, `did any X` | aritmética sobre números dichos en relatos |
| description | el sujeto es una descripción definida | no está en el árbol: implementado y revertido |

Las palabras de pista `first`/`last` se emparejan como conjuntos (`COUNT_FIRST_CUES`, `COUNT_LAST_CUES`) y no de a una palabra.

## Razonamiento y el harness

La resolución de tareas se organiza en dos niveles por `organs/harness.py`, que registra qué nivel resolvió cada tarea.

El primer nivel busca coincidencia exacta: un hecho ya archivado bajo la clave de la tarea, o un procedimiento ya verificado para una tarea de ese tipo, reproducido sin búsqueda.

El segundo nivel corre cuando el primero no encuentra nada. Los candidatos salen de componer procedimientos conocidos, de un conjunto chico de operaciones primitivas, y de una gramática de programas con huecos tipados. Cuando un candidato necesita un hecho que no está archivado, ese hueco es lo que se manda al modelo externo.

Cada intento pasa por el conectome antes de ejecutarse: `engine.decide()` fija la traza de elegibilidad que la regla de tres factores necesita, y el resultado de la ejecución retroalimenta como recompensa por `teach()`.

Ambos niveles reportan qué rama resolvió la tarea, así que la proporción resuelta sin ayuda externa está medida y no estimada.

## Evidencia y promoción

Un procedimiento candidato asciende a estado confiable sólo bajo evidencia específica.

| Evidencia | Peso |
|---|---|
| Un test que pasa ejecuta una línea dentro del candidato | 0.35 |
| Las aserciones de la tarea aceptan el candidato | 0.35 |
| Corre sin error pero nada de su interior es ejercitado | 0.15 |
| Parsea pero nada corre | 0.00 |
| Compila | 0.00 |

Confiable a partir de 0.70 acumulado. Evidencia idéntica repetida no suma peso. La puerta aplica a todo candidato, incluidas las respuestas del modelo externo.

## Almacén de hechos y conocimiento externo

Los hechos se archivan bajo una clave de tres partes: un concepto, un sujeto, y el tipo de valor que toma la respuesta, leído de las aserciones de la propia tarea.

El modelo externo aporta hechos que el sistema local no puede derivar, identificados desde un hueco concreto encontrado al intentar una solución. Su respuesta se acepta sólo si pasa la puerta de evidencia. Las llamadas se registran con su resultado, y las soluciones locales, asistidas por corpus y asistidas externamente se reportan como cifras separadas.

La interfaz externa habla el protocolo chat compatible con OpenAI.

## Población y fusión

Instancias independientes pueden correr en paralelo sobre subconjuntos de tareas y fusionarse después (`tools/population_experiment.py`). Una versión anterior de esta prueba parecía mostrar una ganancia al fusionar; corregida la medición para usar el estado persistente real del proceso vivo, los subconjuntos de tareas dejaron de ser independientes y la ganancia no se sostuvo. El estado del experimento es **sin resolver**.

## Gestión de estado

Los procesos de herramienta que miden al agente (puntaje de fitness, corridas de currículo, el experimento de población) cargan el estado persistente en uso, en sólo lectura. El acceso de escritura desde cualquier proceso que no sea la house activa está inhabilitado en el camino de código. Esto sigue a un incidente registrado en el que una herramienta de medición con escritura irrestricta sobreescribió el archivo de memoria acumulado; la mayor parte hubo de recuperarse por un mecanismo de linaje.

## Temas abiertos conocidos

Un test llama a un método, `_oracle_sandbox_hook`, que no está definido en el codebase. Si algún camino vivo deja ejecutar acciones directamente al modelo externo, en lugar de devolver texto que se verifica aparte, sigue sin resolverse. El canal de conocimiento acepta sólo texto.

## Medición

```bash
HYBRIDLLM_OFFLINE=1 python tools/task_battery.py
HYBRIDLLM_OFFLINE=1 python tools/fitness.py --repeat 6
```

### El arnés de scripts held-out

Seis scripts de cuatro preguntas cada uno (24 preguntas). `--independent` construye una house nueva por pregunta, de modo que una no mueve a otra:

```bash
python tools/heldout_eval.py --independent --only count-frequency
```

Scripts: `count-frequency`, `order-first-last`, `conjunction-and-absence`, `exact-repeat`, `hop-and-inventory`, `quantity-change`.

Cada corrida imprime `SCORE n/4 = x.xxx` por script y, salvo que se pase `--journal`, agrega una línea por pregunta a `state/fitness/heldout_independent.jsonl`. Una pregunta fallida se imprime con su etapa (`stage=recall`, `stage=shape_arbiter`, `stage=gating`, …), que indica dónde de `answer()` se detuvo. El puntaje es por token de respuesta esperada, así que una oración completa que contenga la palabra esperada pasa.

### Los scripts de guardia

Ocho scripts, cuatro llamadas, dos por par, salida a archivo:

```bash
python tools/script_benchmark.py --only reference,accumulation > state/fitness/g.txt 2>&1
```

Pares: `reference,accumulation`, `discrimination,role_chain`, `switch_back,override`, `session_context,where_kept`.

### El arnés de selección

`tools/run_generation.py` puntúa cerebros, no cortes de código: un genoma de los escalares que los órganos ya leen se aplica a una house recién construida por pregunta, y cada cerebro se puntúa sobre los 24 congelados más 18 reformulaciones. El fitness es una tupla con una restricción dura primero: cero pases congelados perdidos, sin sumas ponderadas. Contrato en `docs/selection_design.md`.

```bash
python tools/run_generation.py --snapshot
python tools/run_generation.py --generation 0 --lines 3
python tools/run_generation.py --freeze-baseline --generation 0
```

Una línea por cerebro queda en `state/selection/generation_N.jsonl` con su genoma, su padre, ambos conjuntos de pases, cada fallo con su etapa, y los sellos de git, intérprete y estado vivo bajo los que se midió. La generación 0 son tres clones de un genoma: los tres puntuaron 19/24 y 4/18 con etapas de falla idénticas y ninguna pregunta cambiando de bando, que es el piso de ruido del instrumento medido y no supuesto.

## Cifras de snapshot

Las cifras de abajo son snapshots con el archivo del que salieron; vuelve a medir en lugar de asumirlas actuales.

| Medición | Valor |
|---|---|
| Vocabulario | 11.555 palabras (estado vivo, en `f2e1748`) |
| Proposiciones en memoria | unas 60.000 |
| Procedimientos verificados | unos 680 |
| Tareas de código resueltas en local, set de primer contacto | 0 de 10 (`state/fitness/heldout_firstcontact.json`) |
| Fitness compuesto | 0,6834 con `SAN_ROW_CAP=1024` (`state/fitness/baseline_cap1024.json`) |
| Suite de tests | 1.167 recolectados, 1.164 pasan, 0 fallan, 3 omitidos, exit 0 (`experiments/G0-prime/results/suite_manifest.json`) |
| 24 preguntas held-out, sólo órganos | 19/24 (en `f2e1748`) |
| Scripts de guardia | 8/8, 1.00 en caliente y en frío, delta +0.00 (en `f2e1748`) |

## Sobre el registro de experimentos

El registro experimental detallado del README en inglés (los pre-registros y refutaciones de E8 a E24, las diez generaciones de selección, las seis palancas cerradas, el arreglo E23 que funciona pero no es implantable, y las mediciones del modo ELECTRIC de enseñanza) queda en el original:
[README.md](README.md). Contiene nombres de etapa, coberturas y rutas de archivo muy precisos, y para no distorsionarlos en la traducción no se reescriben aquí.

## Crédito de datos y cita

El cableado es la release BANC v888 del conectoma de cerebro y cuerda nerviosa.

- Bates AS, Phelps JS, Kim M, Yang HHJ, et al. Distributed control circuits across a brain and cord connectome. *Nature* (2026), acceso abierto.
  https://doi.org/10.1038/s41586-026-10735-w
- Depósito de datos BANC v888: Harvard Dataverse,
  https://doi.org/10.7910/DVN/7WTH1N (CC BY 4.0)

## Licencia

Código bajo Licencia MIT. Copyright (c) 2026 Silent. Ver
[LICENSE](https://github.com/SebSilent/Droso/blob/main/LICENSE).

Los datos del conectoma BANC v888 están bajo CC BY 4.0 por sus autores.

---

Si esto te sirve, puedes apoyarlo en Ko-fi: https://ko-fi.com/sebsilent

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/M8R529O1PE)
