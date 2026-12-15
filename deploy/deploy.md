**Qué es en criollo el tema:** 

Es el acto de **sacar tu aplicación de IA de tu computadora local y ponerla a correr en un entorno donde otros usuarios, sistemas o clientes puedan usarla de forma continua y confiable**. En términos simples: pasar de un script de Python o una notebook que solo anda en tu máquina a un software operativo y accesible (sea una página web, un servicio en la nube, un proceso en segundo plano o un programa instalable).

**Qué problema resuelve:** 

Resuelve la **inutilidad práctica del código confinado al entorno de desarrollo** y la fragilidad del clásico *"en mi máquina funciona"* . Ataca directamente:

1. **Aislamiento y accesibilidad:** Permite que usuarios no técnicos y otros sistemas consuman la inteligencia del modelo mediante interfaces simples o endpoints HTTP sin tener Python instalado.
2. **Disponibilidad continua:** Garantiza que el sistema siga corriendo 24/7 sin depender de que tu computadora personal esté encendida.
3. **Escalabilidad y consistencia de entorno:** Asegura que dependencias pesadas, versiones de librerías y configuraciones corran de forma idéntica en cualquier servidor o hardware.

**Técnicas clave (Las 5 vías de distribución y despliegue):**

- **Como API Backend (FastAPI / Express):** La arquitectura estándar de producción en AI Engineering; expone endpoints HTTP/REST asíncronos y streaming de tokens para que cualquier frontend (web o móvil) consuma el modelo desacoplado de la lógica de negocio. *Ejemplo:* Un endpoint `POST /chat` que recibe el mensaje en JSON, valida el esquema con Pydantic y devuelve la respuesta.

- **Como Web UI Rápida / Prototipo (Streamlit):** Aplicaciones donde el frontend y el backend de Python van juntos en un solo archivo, ideales para validación interna, demos de negocio o MVPs rápidos sin programar JavaScript. *Ejemplo:* Un script en Streamlit con un `st.chat_input` que renderiza la respuesta directamente en el navegador del usuario.

- **Como Binario / Ejecutable Local (.exe / App empaquetada):** Empaquetar el entorno de Python y los scripts mediante herramientas como PyInstaller en un archivo instalable para que corra en el sistema operativo del cliente sin requerir consola ni conexión a un servidor central. *Ejemplo:* Un archivo `asistente.exe` que el usuario abre en Windows con doble clic para procesar planillas Excel localmente.

- **Contenerizado en la nube (Docker + VPS / Cloud Serverless):** Empaquetar la app con todo su sistema operativo y dependencias en un contenedor Docker y correrlo en un servidor remoto (VPS) con proxy inverso, dominio y HTTPS. *Ejemplo:* Un `docker-compose.yml` que levanta tu contenedor de FastAPI junto a una base vectorial Chroma en un servidor de producción.

- **Como Servidor de Protocolo / Extensión (Servidor MCP):** Exponer tus modelos, bases de datos o herramientas bajo el estándar de Model Context Protocol para que clientes agénticos externos (Claude Desktop, IDEs, otros agentes) se conecten y lo consuman de forma nativa. *Ejemplo:* Un servidor MCP corriendo localmente o en la nube que expone funciones de tu base de datos a cualquier asistente compatible.

**La trampa o error común:** 

Tratar el despliegue de una app de IA como si fuera una web tradicional de CRUD, **ignorando la latencia, el bloqueo de hilos y la falta de streaming**. Un LLM tarda varios segundos en generar una respuesta completa; si desplegás un servidor síncrono estándar sin streaming (*Server-Sent Events*), el usuario se queda mirando una pantalla congelada y la conexión suele caer por *timeout* del servidor o del proxy. 

 La segunda trampa crítica es el **estado en memoria volátil**: guardar historiales de chat o colecciones vectoriales en la memoria del contenedor sin usar volúmenes persistentes o bases de datos externas, haciendo que al reiniciar el servidor o actualizar la imagen se pierda toda la información.

## Temas relacionados

- [[deploy/docker|Docker]]