## Qué es en criollo el tema

Es el equivalente a `pytest`, pero diseñado para probar y evaluar de forma sistemática sistemas con IA, desde una llamada simple a un modelo hasta agentes complejos con múltiples herramientas.

La diferencia fundamental es que el software tradicional es determinista y se valida con un `assert` binario (pasa o falla), mientras que los sistemas de IA son **probabilísticos**: frente a la misma entrada pueden generar respuestas distintas y seguir diferentes caminos de ejecución. Por eso, en lugar de limitarse a un simple `True`/`False`, Evals evalúa los resultados combinando **puntuaciones numéricas** (*scores*, por ejemplo de `0.0` a `1.0`), **etiquetas categóricas** (*labels* como `"good"` o `"poor"`) y aserciones con explicación.

Con un enfoque *code-first* en Python (como **Pydantic Evals**), definís en código un **Dataset** con tus casos de prueba (**Case**) y criterios (**Evaluator**), corrés un **Experiment** contra tu función o agente, y obtenés un **EvaluationReport** para comparar versiones y medir de forma objetiva cómo rinde el sistema.

## Qué problema resuelve

Resuelve la falta de visibilidad objetiva al desarrollar sistemas probabilísticos, atacando cuatro problemas concretos:

- **Reemplaza las pruebas "a ojo" por métricas reproducibles:** En lugar de probar un par de consultas manuales, te permite correr tu función o agente contra un conjunto fijo de escenarios (`Dataset`) y obtener un reporte con tasas de acierto, puntajes numéricos, etiquetas categóricas y tiempos de ejecución.
- **Detecta regresiones y permite comparar versiones con datos:** Al poder ejecutar múltiples experimentos sobre el mismo `Dataset`, podés comparar distintas implementaciones entre sí (por ejemplo, `v1` vs `v2` al cambiar un prompt o un modelo), hacer pruebas A/B, seguir la evolución del rendimiento en el tiempo y validar cambios antes de pasar a producción.
- **Verifica el proceso interno, no solo la respuesta final:** En agentes y sistemas RAG, un modelo puede acertar la respuesta por casualidad o usando información desactualizada en vez de consultar sus herramientas. La evaluación sobre trazas (*spans*) y trayectoria permite controlar *cómo* ejecutó: qué herramientas usó, en qué orden, con qué argumentos, si cumplió los límites de latencia y que no haya caído en bucles ni ejecutado acciones peligrosas.
- **Evita pagar de más por evaluar:** Permite armar una evaluación en capas combinando primero chequeos deterministas rápidos y sin costo (tipos de datos, subcadenas obligatorias o prohibidas, latencia máxima) y reservando el uso de otro modelo como juez (`LLMJudge`) únicamente para criterios subjetivos o semánticos que requieren comprensión de lenguaje natural.

## Funcionamiento

### Diseño

Pydantic Evals separa el trabajo en tres momentos: **definición estática** (`Dataset` con `Case` y `Evaluator`), **ejecución** (`Experiment`) y **resultados** (`EvaluationReport`).

1. **Case:** Representa un escenario de prueba individual con sus datos de entrada (`inputs`) y, opcionalmente, una salida esperada (`expected_output`) o metadatos (`metadata`).
2. **Evaluator:** Contiene la regla para evaluar la salida de tu función y puede devolver tres tipos de resultado: una **Assertion** (`bool`, pasa o falla), un **Score** (`int` o `float`, puntaje numérico) o un **Label** (`str`, etiqueta categórica).
3. **Dataset:** Agrupa los `Case` y los `Evaluator` que conforman la suite de evaluación.
4. **Experiment:** Ejecuta tu función o agente contra los casos del `Dataset`, aplica los evaluadores y registra resultados y tiempos. Podés usarlo para comparar versiones o prompts.
5. **EvaluationReport:** Resume los resultados del experimento por caso, incluidos tiempos y fallos, junto con estadísticas generales.

Para evaluar cada salida existen **dos mecanismos principales** (además de evaluadores custom en Python para reglas de negocio específicas):

- **Evaluadores deterministas (lo que vemos acá):** Reglas exactas en código común que corren en microsegundos o milisegundos, sin costo y con resultado idéntico en cada corrida (por ejemplo, `IsInstance` para validar tipo, `EqualsExpected` para coincidencia exacta, `Contains` para texto obligatorio o prohibido y `MaxDuration` para latencia máxima).

- **LLM-as-a-Judge ([[evals llm judge]]):** Delega la evaluación en un modelo de lenguaje con una rúbrica cuando hace falta juzgar cualidades subjetivas o de lenguaje natural (tono, precisión factual, completitud), lo que implica segundos de latencia por caso, costo en tokens y resultados no deterministas.

### Implementación

Ejemplo con salida de texto simple y evaluadores deterministas:

```python
# 1. Instalar pydantic-evals en el entorno virtual (por terminal)
uv add pydantic-evals

# 2. Importar las piezas base para armar la suite de pruebas:
# Case define cada escenario individual; Dataset agrupa casos y evaluadores.
from pydantic_evals import Case, Dataset

# 3. Importar evaluadores deterministas:
# IsInstance valida el tipo, EqualsExpected compara con la salida esperada
# y MaxDuration limita el tiempo de ejecución.
from pydantic_evals.evaluators import EqualsExpected, IsInstance, MaxDuration

# 4. Definir la función (Task) que queremos evaluar.
def normalizar_titulo(texto: str) -> str:
    return texto.strip().upper()

# 5. Crear los casos con la entrada y la salida esperada.
casos = [
    Case(
        name="con_espacios",
        inputs=" hola mundo ",
        expected_output="HOLA MUNDO",
    ),
    Case(
        name="en_minusculas",
        inputs="pydantic evals",
        expected_output="PYDANTIC EVALS",
    ),
]

# 6. Armar el Dataset con los casos y los evaluadores de toda la suite.
dataset = Dataset(
    name="suite_normalizar",
    cases=casos,
    evaluators=[
        IsInstance(type_name="str"),
        EqualsExpected(),
        MaxDuration(seconds=1.0),
    ],
)

# 7. Ejecutar la función contra los casos y obtener el EvaluationReport.
report = dataset.evaluate_sync(normalizar_titulo)

# 8. Imprimir el resumen, sin duraciones para que no varíen entre corridas.
report.print(include_input=True, include_output=True, include_durations=False)
```

### Ejecución

Se corre como cualquier script de Python en tu entorno virtual:

```bash
uv run python eval_basico.py
```

- **`dataset.evaluate_sync(...)`:** Pasa cada `Case` a tu función, corre los evaluadores configurados y devuelve un `EvaluationReport`.
- **`report.print(...)`:** Imprime en consola la tabla resumen con cada caso (`✔`/`✗`) y la fila final de promedios (`Averages`).
- **Por código:** Podés inspeccionar `report.cases` (resultado individual), `report.averages()` (métricas globales para comparar versiones) y `report.failures` (errores).

##### **Cómo se ven los resultados**

- **En consola (`report.print(...)`):** Imprime una tabla resumen con cada caso (`Case ID`), sus entradas y salidas (si pasás `include_input=True` e `include_output=True`), las aserciones (`✔` o `✗`), los puntajes y una fila final de promedios (`Averages`, por ejemplo `100.0% ✔`). Con `include_durations=False` ocultás los milisegundos para que la salida no cambie entre corridas.

```
                              Evaluation Summary: normalizar_titulo
┏━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━┓
┃ Case ID        ┃ Inputs           ┃ Outputs        ┃ Assertions ┃
┡━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━┩
│ con_espacios   │   hola mundo     │ HOLA MUNDO     │ ✔          │
│ en_minusculas  │ pydantic evals   │ PYDANTIC EVALS │ ✔          │
├────────────────┼──────────────────┼────────────────┼────────────┤
│ Averages       │                  │                │ 100.0% ✔   │
└────────────────┴──────────────────┴────────────────┴────────────┘
```

## Consideraciones y problemas

- **`expected_output=None` hace que el caso se saltee:** En Pydantic Evals, `None` significa "no provisto", por lo que evaluadores como `EqualsExpected` omiten ese caso. Si querés verificar explícitamente que tu función devuelva `None`, usá `Equals(value=None)`.
- **Rigidez en texto libre:** Evitá validadores de coincidencia exacta demasiado estrictos sobre texto natural si diferencias menores de puntuación, formato o redacción alternativa siguen siendo respuestas válidas.
- **Evaluación por capas:** Corré primero chequeos deterministas (tipos, presencia de texto, latencia) porque son rápidos y gratuitos, y reservá `LLMJudge` únicamente para criterios cualitativos o semánticos.
- **Errores dentro de un evaluador:** Si un evaluador lanza una excepción en tiempo de ejecución, no frena el experimento: se captura como un `EvaluatorFailure` y queda guardado en `report.cases[i].evaluator_failures`.
- **Casos reales y overfitting:** Evitá datasets demasiado superficiales y mantené un conjunto de casos separado (*held-out*) para verificar que los cambios no estén sobreajustados solo para aprobar las pruebas actuales.
- **Trazas internas (*spans*):** `pydantic-evals` funciona por sí solo; para evaluar comportamiento interno mediante trazas de OpenTelemetry, necesitás instalar y configurar la integración de instrumentación correspondiente.

## Documentación oficial

> [Pydantic Evals — Documentación](https://pydantic.dev/docs/ai/evals/evals/)

