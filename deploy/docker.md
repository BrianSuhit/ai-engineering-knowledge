## Qué es en criollo

Es meter tu aplicación en una caja cerrada que ya trae todo lo que necesita para correr: el código, la versión exacta de Python o Node, las librerías y la configuración. Esa caja anda igual en tu compu, en la de un compañero o en un servidor, y se termina el clásico "en mi máquina funciona".

Hay dos piezas clave:

* Imagen: la receta congelada de la caja, que armás con un `Dockerfile`. No cambia y se puede compartir, por ejemplo en Docker Hub.
* Contenedor: una caja corriendo, creada a partir de esa imagen. Es como la clase y el objeto en POO: de una imagen podés levantar muchos contenedores.

A diferencia de una máquina virtual, que emula una compu entera con su propio sistema operativo, un contenedor comparte el kernel del sistema donde corre. Por eso arranca en segundos y pesa mucho menos.

Cuando tu app necesita varias piezas, como una API y una base Postgres, cada una va en su contenedor y Docker Compose las levanta juntas con un solo archivo `docker-compose.yml`.

## Qué problema resuelve

Elimina el caos de "cada máquina es un mundo" a la hora de correr una app. En concreto, ataca cuatro problemas:

* El "en mi compu anda": Tu app depende de versiones exactas de lenguaje, librerías y sistema. Si en otra máquina algo cambia, se rompe. La imagen congela todo eso y garantiza que corra igual en cualquier lado.
* Instalaciones manuales y frágiles: Sin Docker, para levantar un proyecto tenés que instalar Python, Postgres, Redis y configurar todo a mano siguiendo un README. Con Docker es un `docker compose up` y listo, tanto para vos como para quien se sume al proyecto.
* Conflictos entre proyectos: Si un proyecto usa Postgres 14 y otro Postgres 16, o dos versiones distintas de una librería, en tu máquina chocan. Cada contenedor está aislado, así que conviven sin pisarse.
* Del desarrollo a producción sin sorpresas: La misma imagen que probaste localmente es la que subís al servidor. No hay que reinstalar nada allá, y si una versión nueva falla, volvés a la anterior cambiando la imagen.

## Funcionamiento

### Diseño

Docker se organiza en cuatro piezas que forman una cadena, cada una sale de la anterior:

```
Dockerfile  →  Imagen  →  Contenedor  →  (Compose si hay varias piezas)
  receta       caja armada   caja corriendo     orquesta varias cajas
```

* Dockerfile: Un archivo de texto en la raíz de tu proyecto con las instrucciones para armar la caja, paso a paso: qué versión de Python usar, qué librerías instalar, qué código copiar y qué comando ejecutar al arrancar.
* Imagen: El resultado de "construir" el Dockerfile. Es una plantilla de solo lectura armada en capas, una por cada paso de la receta. Docker guarda esas capas en caché, así que si solo cambiás tu código, no reinstala las librerías de nuevo.
* Contenedor: Una instancia de la imagen corriendo, con tu app ejecutándose adentro. Está aislado de tu compu, y para entrar le abrís un puerto. Es descartable: lo borrás y creás otro igual desde la misma imagen.
* Compose: Un archivo `docker-compose.yml` que describe varios contenedores juntos, por ejemplo tu API y una base de datos, y los levanta con un solo comando. Si tu app es una sola pieza, no lo necesitás.

Dos ideas que completan el mapa:

* Los datos del contenedor no son permanentes: Si lo borrás, se pierde lo que se escribió adentro. Para guardar datos que deben sobrevivir, como una base de datos, se usa un volumen, que es una carpeta que vive afuera del contenedor.
* Registro: Un lugar donde se suben y descargan imágenes, como Docker Hub. De ahí sale la imagen base de Python que usás en tu receta, y ahí subirías la tuya para correrla en otro lado.

### Implementación

Ejemplo con una app Python genérica manejada con `uv`, con su `pyproject.toml` y `uv.lock`. Son tres archivos que van en la raíz del proyecto.

Dockerfile (la receta):

```python
# 1. Partir de una imagen base oficial con Python ya instalado.
# La versión "slim" es más liviana porque trae solo lo esencial.
FROM python:3.12-slim

# 2. Copiar el binario de uv desde su imagen oficial,
# así no hay que instalarlo a mano.
# Usamos una versión fija (0.9) y no "latest": latest cambia con el
# tiempo y una versión nueva puede romper tu build sin avisar.
COPY --from=ghcr.io/astral-sh/uv:0.9 /uv /uvx /bin/

# 3. Definir la carpeta de trabajo dentro del contenedor.
# Todo lo que sigue se ejecuta y copia ahí.
WORKDIR /app

# 4. Copiar SOLO los archivos de dependencias primero.
# Si cambiás tu código pero no las dependencias, Docker reusa
# esta capa de la caché y no reinstala todo de nuevo.
COPY pyproject.toml uv.lock ./

# 5. Instalar las dependencias exactas del lock, sin las de desarrollo.
RUN uv sync --frozen --no-dev

# 6. Ahora sí, copiar el resto del código del proyecto.
COPY . .

# 7. Documentar en qué puerto escucha la app adentro del contenedor.
EXPOSE 8000

# 8. No correr la app como root.
# Creamos un usuario sin permisos especiales y lo usamos de acá en adelante.
# Si alguien logra vulnerar la app, no tiene control total del contenedor.
RUN useradd --create-home appuser
USER appuser

# 9. Comando que se ejecuta cuando arranca el contenedor.
# Cambialo según tu app, por ejemplo:
# FastAPI:   ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
# Streamlit: ["uv", "run", "streamlit", "run", "app.py", "--server.port", "8000", "--server.address", "0.0.0.0"]
CMD ["uv", "run", "python", "main.py"]
```

.dockerignore (lo que NO entra en la caja):

```python
# 1. Entornos y caché locales: se recrean dentro del contenedor.
.venv/
__pycache__/

# 2. Secretos: nunca adentro de la imagen.
.env

# 3. Cosas que no hacen falta para correr la app.
.git/
```

docker-compose.yml (opcional, solo si tu app necesita otra pieza, como una base de datos):

```python
services:
  # 1. Tu app: se construye con el Dockerfile de esta carpeta.
  app:
    build: .
    # 2. Abrir la puerta: puerto de tu compu : puerto del contenedor.
    ports:
      - "8000:8000"
    # 3. Pasar variables de entorno y secretos desde tu .env.
    env_file: .env
    # 4. Esperar a que la base esté lista para aceptar conexiones
    # (no alcanza con que el contenedor haya arrancado).
    depends_on:
      db:
        condition: service_healthy

  # 5. La base de datos, desde una imagen oficial ya hecha.
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    # 6. Chequeo de salud: cada 5 segundos pregunta si Postgres responde.
    # Si falla 5 veces seguidas, el servicio se marca como no saludable.
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5
    # 7. Volumen para que los datos sobrevivan si borrás el contenedor.
    volumes:
      - db_data:/var/lib/postgresql/data

# 8. Declarar el volumen.
volumes:
  db_data:
```

Un detalle clave: la app tiene que escuchar en `0.0.0.0` y no en `localhost`. Si no, solo responde desde adentro del contenedor y desde tu navegador no entrás.

### Ejecución

Comandos por terminal, parado en la raíz del proyecto, en el orden en que los usás.

Sin Compose (app de una sola pieza):

```python
# 1. Construir la imagen a partir del Dockerfile de esta carpeta (el ".").
# -t le pone nombre y versión para reconocerla después.
docker build -t mi-app:1.0 .

# 2. Verificar que la imagen se creó.
docker images

# 3. Levantar un contenedor desde esa imagen.
# -d lo corre en segundo plano, --name le pone nombre,
# -p abre la puerta (puerto de tu compu : puerto del contenedor)
# y --env-file le pasa tus variables de entorno.
docker run -d --name mi-app -p 8000:8000 --env-file .env mi-app:1.0

# 4. Ver los contenedores que están corriendo.
# Con -a ves también los que se frenaron o fallaron.
docker ps
docker ps -a

# 5. Probar la app: abrir en el navegador http://localhost:8000

# 6. Si algo falla, leer lo que imprimió la app.
# -f sigue mostrando los logs en vivo (Ctrl+C para salir).
docker logs -f mi-app

# 7. Frenar y borrar el contenedor cuando terminás.
docker stop mi-app
docker rm mi-app

# 8. Después de cambiar el código: reconstruir con otra versión
# y repetir desde el paso 3.
docker build -t mi-app:1.1 .
```

Con Compose (app con base de datos u otras piezas):

```python
# 1. Construir y levantar todo lo del docker-compose.yml.
# --build reconstruye la imagen si cambiaste código, -d en segundo plano.
docker compose up --build -d

# 2. Ver el estado de cada servicio.
docker compose ps

# 3. Ver los logs de un servicio puntual.
docker compose logs -f app

# 4. Bajar todo. Los datos del volumen se conservan.
# Ojo: con -v también borrás los volúmenes y se pierden los datos.
docker compose down
```

El ciclo de todos los días es: cambiás código → build → run → mirás logs si falla.

#### Desarrollo en vivo

`docker compose watch` copia los cambios de tu código al contenedor sin reconstruir la imagen. Es solo para desarrollar.

Se configura con un bloque `develop.watch` dentro del servicio `app` del `docker-compose.yml`:

```python
services:
  app:
    build: .
    # 1. Qué hacer cuando cambian archivos en tu carpeta.
    develop:
      watch:
        # 2. Si cambia el código: copiarlo al contenedor (de "." a "/app").
        # Se ignora .venv/ porque el entorno vive adentro del contenedor.
        - action: sync
          path: .
          target: /app
          ignore:
            - .venv/
        # 3. Si cambian las dependencias: reconstruir la imagen.
        - action: rebuild
          path: pyproject.toml
```

```python
# 4. Levantar en modo vigilancia (queda en primer plano, Ctrl+C para salir).
docker compose watch
```

La app tiene que recargarse sola cuando llega el código nuevo: Streamlit ya lo hace, y FastAPI necesita `--reload` en el comando de arranque. Para producción siempre se hace un build nuevo.

## Consideraciones y problemas

* Secretos fuera de la imagen: Las API keys y contraseñas nunca van en el Dockerfile ni copiadas adentro. Van en un `.env` que se pasa al correr el contenedor, y el `.env` va en el `.dockerignore`.
* "Corre pero no entro desde el navegador": Casi siempre es que la app escucha en `localhost` en vez de `0.0.0.0`, o que te olvidaste de abrir el puerto con `-p`.
* Datos que desaparecen: Todo lo que se guarda adentro del contenedor se pierde al borrarlo. Si la app guarda algo importante, como una base de datos o archivos subidos, necesita un volumen.
* El contenedor se cae apenas arranca: No adivines, mirá `docker logs`. Suele ser una dependencia que falta, una variable de entorno sin definir o un error en el comando del `CMD`.
* Orden del Dockerfile: Primero las dependencias y después el código. Si lo invertís, cada cambio chico reinstala todas las librerías y el build tarda mucho más.
* Versioná tus imágenes: Usá etiquetas como `mi-app:1.0`, `mi-app:1.1` en vez de pisar siempre la misma. Así, si una versión nueva falla en producción, volvés a la anterior.
* Desarrollo vs producción: Mientras programás usás el modo en vivo (`docker compose watch`). Para producción siempre hacés un build nuevo y reemplazás el contenedor.
* Que se levante solo si se cae: Para algo que tiene que estar siempre prendido, como un bot, agregá `--restart unless-stopped` al `docker run`, o `restart: unless-stopped` en Compose.
* Docker ocupa disco: Las imágenes y contenedores viejos se acumulan. Con `docker system df` ves cuánto ocupan y con `docker system prune` limpiás lo que no se usa.
* Docker corre sobre una VM de Linux: Docker Desktop usa una máquina virtual de Linux por debajo (WSL 2 en Windows, una VM propia en Mac). En Mac con chip Apple, si la imagen va a un servidor Linux común, construila para esa arquitectura con `docker buildx build --platform linux/amd64 -t mi-app:1.0 .`
* Llevarlo a otro lado: Subís la imagen a un registro como Docker Hub con `docker push`, y en el servidor hacés `docker pull` y `docker run`. El resto de esa parte, como servidor, dominio y HTTPS, es otro tema.

## Documentación oficial

> [Docker — Documentación](https://docs.docker.com/)
