## Qué es en criollo

Es un **framework de Python** pensado específicamente para construir **APIs HTTP** (la parte del *backend* que recibe pedidos y devuelve datos) de forma rápida y con muy poco código.

Para entenderlo desde cero: tu *frontend* (una web, una app móvil o cualquier otro cliente) es la pantalla que toca el usuario, mientras que las reglas de negocio, la base de datos o la llamada a un modelo de IA viven del lado del servidor (*backend*). La **API** es el puente estándar que permite que ambos mundos se hablen (casi siempre intercambiando **JSON** sobre **HTTP**), y FastAPI te da toda esa estructura resuelta para que no tengas que programar un servidor desde cero.

Todo su funcionamiento se apoya en tres ideas simples:

- **Rutas con funciones comunes de Python:** Conectás una URL y un verbo HTTP (por ejemplo `@app.get("/")`) directamente arriba de una función, y FastAPI se encarga de ejecutarla y convertir lo que devolvés en un JSON listo para enviar. Además soporta funciones asíncronas (`async`/`await`) para atender múltiples pedidos sin bloquear el servidor.
- **Validación automática con tipos y Pydantic:** Aprovecha los tipos de Python (*type hints*) y los modelos de Pydantic para revisar los datos que entran. Si alguien manda un número donde iba un texto o le falta un campo, FastAPI rechaza el pedido solo y avisa exactamente qué falló.
- **Documentación interactiva gratis:** Ni bien levantás el servidor, genera automáticamente una página en `/docs`(Swagger UI) y `/redoc` siguiendo el estándar OpenAPI, desde donde podés ver todas tus rutas y probarlas directo en el navegador sin instalar herramientas aparte.

## Qué problema resuelve

Te evita tener que programar a mano la infraestructura de red, validaciones y documentación de un *backend* en Python, atacando cuatro problemas concretos:

- **Construir APIs rápidas sin cargar con todo lo demás:** Picar un servidor HTTP y el manejo de estándares desde cero sería inviable. Frente a opciones más tradicionales como Django (que apunta a ser una solución completa con vistas web) o Flask, FastAPI se enfoca exclusivamente en APIs HTTP, logrando un rendimiento a la par de Node.js y Go con muy poco código.
- **Validar datos de entrada sin repetir código:** Como Python es de tipado dinámico, revisar a mano que cada dato recibido por red cumpla con el formato esperado genera código repetitivo y errores. Usando *type hints*y modelos de Pydantic (`BaseModel`), FastAPI valida todo automáticamente y, si algo viene mal, rechaza el pedido con un error `422` indicando exactamente qué campo falló y por qué.
- **Documentación que no queda vieja:** Mantener a mano la guía de una API (qué rutas existen, qué parámetros piden y qué devuelven) hace que se desactualice ni bien cambiás un campo. FastAPI genera la especificación estándar OpenAPI y dos interfaces interactivas (`/docs` con Swagger UI y `/redoc`) que se actualizan solas cada vez que modificás el código.
- **Atender pedidos lentos sin trabar el servidor:** Si tu API espera la respuesta de una base de datos o de un modelo de IA de forma síncrona, el servidor queda bloqueado para los demás usuarios hasta que termine. Al soportar programación asíncrona (`async`/`await`), puede seguir atendiendo otras peticiones en paralelo mientras espera respuestas externas, algo clave para conectar frontends, apps móviles o sistemas con LLMs y RAG.

## Implementacion

### Diseño

En FastAPI, una petición sigue siempre un recorrido simple de cuatro pasos:

```
Cliente (web / app / IA)  →  Petición HTTP (Verbo + Ruta + Datos)  →  FastAPI (Valida y ejecuta tu función)  →  Respuesta (JSON + Código HTTP)
```

- **La aplicación central y el servidor:** Tenés una instancia principal de FastAPI que funciona como el receptor único de todas las peticiones, apoyada en un servidor rápido (como Uvicorn) para escuchar tráfico en red y poder atender múltiples pedidos en paralelo sin trabarse cuando espera respuestas externas (por ejemplo, de una base de datos o un modelo de IA).
- **Operaciones de ruta (Ruta + Verbo HTTP):** Cada puerta de entrada de tu API combina una **ruta** (el camino de la URL, como `/productos`) con un **verbo HTTP** según la intención: `GET` para leer, `POST` para crear o enviar datos a procesar, `PUT` para actualizar y `DELETE` para borrar. Esa combinación se conecta directamente a una función común de Python.
- **Por dónde entran los datos:** Según qué necesites recibir, los datos viajan por tres vías:
- **En la ruta (** **Path** **):** Datos fijos que identifican un recurso puntual (como un ID).
- **En la consulta (** **Query** **):** Filtros u opciones al final de la URL, útiles cuando son opcionales.
- **En el cuerpo (** **Body** **):** Estructuras de datos más grandes que viajan en JSON (lo habitual al usar `POST` o `PUT`).
- **Validación a la entrada y conversión a JSON a la salida:** Usando los tipos de Python y modelos de Pydantic, FastAPI revisa los datos apenas llegan; si falta algo o el tipo no coincide, rechaza el pedido solo antes de ejecutar tu código. Cuando tu función termina, convierte automáticamente lo que devolvés a **JSON**.
- **Códigos de respuesta HTTP:** Además de los datos, cada respuesta informa cómo salió el pedido con códigos estándar (`200` si salió bien, `201` si se creó algo, `404` si no existe, `422` si falló la validación de datos o `500` si hubo un error interno del servidor).
- **Orden en módulos (** **Routers** **) y documentación automática:** Para no amontonar todo en un solo archivo cuando el proyecto crece, las rutas se separan por tema usando *routers* que después se conectan a la aplicación principal. A partir de todo esto, FastAPI arma solo la especificación estándar **OpenAPI** y genera las páginas interactivas (`/docs` y `/redoc`) para probar tu API desde el navegador.

### Implementación

Primero instalás FastAPI en tu entorno virtual usando `uv` con el paquete `[standard]`. Es clave usar `"fastapi[standard]"` (y no `fastapi` solo) porque ya incluye el servidor (Uvicorn) y la herramienta de consola necesaria para levantar la API con `fastapi dev`.

```python
# 1. Inicializás el proyecto (si todavía no tenés uno) y entrás a la carpeta
uv init mi-api --bare
cd mi-api

# 2. Instalás FastAPI con las dependencias estándar (incluye el servidor y el comando fastapi dev)
uv add "fastapi[standard]"
```

Después creás un archivo `main.py` en la raíz del proyecto con el esqueleto mínimo para envolver cualquier función o lógica de negocio:

```python
# 1. Importamos FastAPI y HTTPException (para devolver errores HTTP controlados)
from fastapi import FastAPI, HTTPException

# 2. Importamos BaseModel de Pydantic para definir y validar la forma de los datos de entrada
from pydantic import BaseModel

# 3. Creamos la instancia principal de la aplicación (el núcleo de nuestra API)
app = FastAPI()

# 4. Definimos el molde (schema) de los datos que vamos a recibir en el cuerpo (Body) del pedido
class QueryData(BaseModel):
    # Exigimos que llegue un campo "texto" y que sea obligatoriamente una cadena de texto
    texto: str


# 5. Ruta simple de lectura (GET) en la raíz para comprobar que el servidor está vivo
@app.get("/")
async def home():
    """
    Return the API status.

    Returns:
        A dictionary indicating that the API is running.
    """
    # Devolvemos un diccionario de Python; FastAPI lo convierte automáticamente a JSON
    return {"estado": "ok", "mensaje": "API funcionando"}


# 6. Ruta para procesar datos (POST): recibe un JSON validado contra el molde "Consulta"
@app.post("/procesar")
async def process(data: QueryData):
    """
    Process and return the submitted text.

    Parameters:
        data: Validated request data containing the text.

    Returns:
        A dictionary containing the original and processed text.
    """
    # 7. Validación de negocio manual: si el texto viene vacío, cortamos y devolvemos error 400
    if not data.texto.strip():
        raise HTTPException(status_code=400, detail="El texto no puede estar vacío")

    # 8. Acá iría tu lógica real (una función tuya, consulta a base de datos o llamada a una IA)
    result = data.texto.strip().upper()

    # 9. Devolvemos la respuesta final en formato JSON con código 200 OK por defecto
    return {"entrada": data.texto, "resultado": result}
```

Para levantar el servidor en modo desarrollo desde la terminal:

```python
# 10. Arrancamos el servidor en vivo (se recarga solo cada vez que guardás cambios en main.py)
uv run fastapi dev main.py
```

## Ejecución

- **Qué pasa al correr el servidor en desarrollo (** **uv run fastapi dev main.py** **):**
- FastAPI busca la instancia `app` dentro de tu archivo `main.py` y levanta el servidor local **Uvicorn** en `http://127.0.0.1:8000`.
- Activa la **recarga automática**: vigila los archivos de tu carpeta y, cada vez que guardás un cambio en el código, reinicia el servidor solo sin que tengas que frenarlo y volverlo a correr.
- Cuando quieras detenerlo desde la terminal, apretás `Ctrl + C`.
- **Cómo probar tu API en el momento:**
- **Ruta directa en el navegador:** Si entrás a `http://127.0.0.1:8000`, el navegador hace un `GET` y te muestra el JSON que devolviste en `/`. *(Eso sí: desde la barra de direcciones del navegador solo podés probar rutas* *GET* *, no* *POST* *ni* *PUT**).*
- **Documentación interactiva (** **/docs** **):** Si entrás a `http://127.0.0.1:8000/docs`, se abre **Swagger UI** generado automáticamente[6][7]. Ahí ves todas tus rutas y podés probar incluso los `POST` haciendo clic en **Try it out** → **Execute**: te deja mandar el JSON, te muestra el código de estado (`200`, `422`, etc.) y la respuesta sin necesitar Postman.
- **Alternativas de documentación y clientes:** También tenés la vista de lectura en `/redoc` y el esquema crudo en `/openapi.json`. Si después querés guardar colecciones de pruebas más cómodas, podés usar clientes como Postman o extensiones dentro de VS Code como Thunder Client.
- **Desarrollo vs. Producción (y conexión con Docker):**
- El comando `fastapi dev` es **solo para programar en tu máquina**, porque escucha únicamente en tu dirección local (`127.0.0.1`) y vigila cambios de archivos.
- Para llevar la app a **producción** se usa `fastapi run`[1] o se arranca el servidor Uvicorn directamente (como viste en `docker.md`: `uv run uvicorn main:app --host 0.0.0.0 --port 8000`)[14]. El detalle de `0.0.0.0` es obligatorio dentro de un contenedor para que la API acepte conexiones desde afuera y no quede encerrada en sí misma.

## Consideraciones y problemas

- **Usá** **raise HTTPException(...)** **, no** **return** **:** Si devolvés un diccionario común con `"error"` o hacés `return HTTPException(...)`, FastAPI responde con `200 OK` (o explota con un `500`), confundiendo a quien consume la API[. Para cortar la ejecución y devolver el código real (`400`, `404`, `401`), siempre lanzá la excepción con `raise`. Además, nunca lances un `500` a mano: ese código lo reserva el servidor para fallos inesperados.
- **El error** **422** **avisa qué dato entró mal:** Si un cliente manda texto donde esperaba un número o le falta un campo obligatorio de tu `BaseModel`, FastAPI frena la petición automáticamente con un código `422`detallando el campo exacto y el motivo.
- **No bloquees el servidor en rutas** **async def** **:** Si dentro de una función asíncrona hacés llamadas externas (a una API o a un modelo de IA) usando código síncrono tradicional, el servidor se traba para todos los demás usuarios hasta que termine[8]. Usá clientes asíncronos como `httpx.AsyncClient` con `await` y configurá un `timeout` acorde si la respuesta puede demorar.
- **Modo desarrollo vs. Docker y producción (** **0.0.0.0** **):** El comando `fastapi dev` escucha solo en tu máquina (`127.0.0.1`). Para producción usá `fastapi run` o Uvicorn escuchando en `--host 0.0.0.0`; si dentro de un contenedor dejás `localhost`, nadie desde afuera va a poder conectarse.
- **No amontones todo en** **main.py** **y cuidá los prefijos:** Cuando la API suma más de un tema, separá las rutas en módulos dentro de una carpeta `routers/` usando `APIRouter` (con `prefix` y `tags` para ordenar `/docs`) y registralos en `main.py` con `app.include_router(...)`. Si definís dos rutas idénticas (mismo verbo y mismo path), entran en conflicto y responde solo la primera.
- **Las listas en memoria se borran al reiniciar:** Guardar datos en listas o diccionarios de Python sirve para probar al principio, pero cada vez que el servidor se recarga o se reinicia perdés todo. Para conservar información real necesitás conectar una base de datos externa.
- **Secretos y contraseñas afuera del código y de las respuestas:** Las claves privadas (como el secreto para firmar tokens JWT o la URL con contraseña de la base de datos) deben ir en variables de entorno y nunca escritas en el código[22]. Del mismo modo, usá un `BaseModel` separado sin el campo de contraseña para las respuestas de usuarios así nunca la exponés por la red.
- **El navegador solo prueba** **GET** **:** Desde la barra de direcciones del navegador no podés probar rutas `POST`, `PUT` o `DELETE`. Para eso usá la interfaz automática en `/docs` (Swagger UI) o un cliente como Thunder Client o Postman.

## Documentación oficial

> [FastAPI — Documentación](https://www.google.com/url?sa=E&q=https%3A%2F%2Ffastapi.tiangolo.com%2F)

