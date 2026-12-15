## Qué es en criollo

Es ponerle una **caja negra de avión** a tu aplicación de IA para ver qué pasa por dentro en cada petición:

- **Tracing** es la capa de captura: graba paso a paso todo lo que hace tu sistema para producir una respuesta (llamadas al modelo, búsquedas en bases vectoriales, ejecución de herramientas y decisiones de agentes) con sus tiempos y jerarquía.
- **Observabilidad** es lo que hacés encima de esos registros: tableros, alertas, control de costos y detección de desvíos para entender y mejorar la calidad del sistema.

A diferencia del monitoreo clásico de software (que solo avisa si hubo una excepción, un *timeout* o un error `5xx`), un LLM puede devolver un `200 OK` con una respuesta inventada o incorrecta; por eso el tracing en IA guarda el contenido semántico completo (prompts, respuestas, contexto recuperado y argumentos de herramientas).

## Qué problema resuelve

Elimina la "caja negra" de las aplicaciones con LLMs y evita que depurar una mala respuesta sea adivinar a ciegas. En concreto, ayuda a resolver cuatro problemas:

1. **Fallos silenciosos con `200 OK`:** El monitoreo tradicional (APM) detecta excepciones, *timeouts* o errores `5xx`, pero un LLM puede responder con información inventada o fuera de política. Capturar los payloads semánticos (prompts, respuestas, fragmentos recuperados y argumentos de herramientas) permite inspeccionar estos fallos.
2. **Distinguir fallas de prompt de fallas de infraestructura:** Al ver la cadena completa, podés identificar si el problema vino del modelo o del prompt —por ejemplo, no pasarle un filtro a una herramienta o ignorar los documentos recuperados—, o de una base de datos lenta o con datos desactualizados.
3. **Controlar costos, latencia y *rate limits*:** Permite rastrear el consumo de tokens, el costo por llamada, la latencia según la entrada y los límites de peticiones de APIs externas para optimizar antes de que aumente el gasto o se degrade el servicio.
4. **Entender conversaciones largas y aprovechar casos reales:** Agrupar trazas por conversación (*threads*) ayuda a detectar fallos que aparecen tras varios turnos, como olvidar datos o contradecirse. También permite convertir errores reales de producción en nuevos casos para los datasets de evaluación.

## Funcionamiento

### Diseño

OpenTelemetry (OTel) organiza la actividad de una aplicación en tres niveles:

- **Span:** Una operación con nombre, hora de inicio y fin, y, normalmente, una relación con un span padre. Puede representar una llamada al modelo, una búsqueda en una base vectorial, la ejecución de una *tool* o un bloque propio. Sus atributos clave-valor registran datos como el modelo, el prompt, la respuesta, los tokens o la temperatura. Las convenciones semánticas GenAI de OTel estandarizan algunos de esos atributos —por ejemplo, `gen_ai.request.model`, `gen_ai.usage.input_tokens` y `gen_ai.usage.output_tokens`— para facilitar la interoperabilidad entre proveedores.
- **Trace:** El conjunto de spans relacionados que sigue una petición de punta a punta, desde que llega el mensaje hasta que se genera la respuesta. También puede incluir metadatos de versión de la aplicación, el prompt y el modelo para identificar qué configuración produjo el resultado.
- **Thread:** Una agrupación de traces asociadas a una misma sesión o conversación. Es útil en sistemas multi-turno para detectar fallos que solo aparecen a lo largo del diálogo.

Con **Logfire**, podés capturar esta información combinando dos tipos de instrumentación:

1. **Automática:** Instrumenta clientes de LLM y frameworks compatibles —como Pydantic AI, OpenAI, Anthropic o LangChain— para generar spans de sus llamadas sin tener que modificar la lógica de cada llamada.
2. **Manual:** Envolvé funciones o bloques propios con `logfire.span(...)` para registrar la lógica de negocio, las *tools* y los pasos de orquestación.

En producción suelen combinarse: la instrumentación automática da visibilidad sobre las interacciones con el modelo, mientras que la manual explica qué decisiones tomó el código alrededor de ellas.

### Implementación

Ejemplo sencillo en Python puro usando **instrumentación manual** con `logfire` (captura los *spans* localmente sin necesitar cuenta ni conectarse a ningún modelo):

```python
# 1. Instalamos el SDK de Logfire en nuestro entorno virtual (por terminal)
# uv add logfire

# 2. Importamos la librería logfire para crear trazas y spans en nuestro código
import logfire

# 3. Configuramos Logfire: captura los spans localmente sin pedir cuenta
# (con 'if-token-present', si en el futuro configurás un token, los envía a la web)
logfire.configure(send_to_logfire='if-token-present')

# 4. Definimos una función simple que simula un paso interno (ej. buscar un dato)
def buscar_dato(clave: str) -> str:
    # 5. Abrimos un span hijo con un context manager para medir y registrar este paso puntual
    with logfire.span('buscar_dato'):
        # 6. Ejecutamos la lógica de la función y devolvemos el resultado
        return f"resultado para {clave}"

# 7. Definimos la función principal que representa una petición completa
def procesar_pedido(consulta: str) -> str:
    # 8. Abrimos el span raíz (padre): todo lo que corra acá adentro queda anidado en un mismo trace
    with logfire.span('procesar_pedido'):
        # 9. Llamamos al paso hijo: su span queda registrado dentro de 'procesar_pedido'
        dato = buscar_dato(consulta)
        # 10. Devolvemos la respuesta final
        return dato.upper()

# 11. Ejecutamos la función principal para generar el trace completo con sus spans anidados
resultado = procesar_pedido("estado")
```

### **Ejecución**

Se corre como cualquier script de Python dentro de tu entorno virtual[1]:

```
uv run python tracing_basico.py
```

- **En local (sin cuenta):** Al usar `logfire.configure(send_to_logfire='if-token-present')`, el SDK captura los *spans* y su árbol de ejecución localmente sin pedir cuenta ni token. Esos *spans* quedan disponibles para inspeccionarlos o evaluarlos en código.
- **En la interfaz web (con token):** Si más adelante configurás un token de Logfire, las trazas se envían automáticamente para ver en la UI el árbol completo de *spans* anidados, su duración, mensajes y errores, e incluso consultarlas con SQL.

#### **Consideraciones y problemas**

- **Instrumentar tarde (solo en producción):** Esperar al primer incidente en producción para agregar tracing te deja sin historial para investigar; conviene instrumentar desde desarrollo para ver qué hace el flujo antes de que lo usen los usuarios.
- **Guardar solo metadatos y descartar payloads:** Los *spans* que registran únicamente tiempos de ejecución sin prompts ni respuestas solo sirven para medir latencia; si necesitás proteger datos sensibles, enmascaralos o redáctalos (*scrubbing*) en lugar de eliminarlos.
- **Omitir metadatos de versión:** Si cada *trace* no etiqueta la versión de la app, del prompt y del modelo, es imposible atribuir una regresión a un cambio puntual.
- **Ignorar threads en flujos multi-turno:** Medir peticiones aisladas en chatbots o agentes conversacionales oculta fallos de diálogo; etiquetá cada *trace* con un `thread_id` desde el inicio.
- **Trazar sin un consumidor:** Capturar trazas sin conectarlas a alertas, revisiones humanas o evaluaciones convierte la base en un archivo de solo escritura que no aporta valor.
- **Inestabilidad de convenciones GenAI y tamaño de payloads:** Las convenciones semánticas GenAI de OpenTelemetry siguen en desarrollo (conviene fijar la versión porque los nombres de atributos cambian) y no estandarizan *threads*; además, el grupo de trabajo recomienda registrar *payloads* grandes en eventos y no como atributos de *span* para no saturar los backends.
- **Alternativa self-hosted:** Si en producción preferís montar tu propia infraestructura en lugar de usar Logfire, podés combinar **OpenLIT** con un OpenTelemetry Collector enviando métricas a Prometheus, trazas a Jaeger y tableros a Grafana.