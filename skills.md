**Qué es en criollo:** 

Son **carpetas de instrucciones y recursos** (que viven en un archivo `SKILL.md`) que el agente descubre y carga **bajo demanda**, únicamente cuando tu pedido coincide con lo que esa skill sabe hacer.

Al arrancar la sesión, el agente no lee todo el manual: solo tiene a la vista el nombre (`name`) y la descripción (`description`) de cada skill. Cuando le pedís una tarea, compara tu mensaje contra esas descripciones y, si encuentra coincidencia, recién ahí carga las instrucciones completas en su contexto para ejecutarlas. La regla práctica para saber cuándo crear una es simple: si te encontrás explicándole lo mismo al agente una y otra vez (cómo armar un PR, el formato de tus commits o un checklist de revisión), eso es una Skill esperando ser escrita.

**Qué problema resuelve:** 

Resuelve el costo operativo y la pérdida de foco de tener que **explicar lo mismo en cada conversación o inflar las instrucciones globales** del proyecto. Ataca tres problemas concretos:

1. **Inflación de la ventana de contexto:** Evita que manuales largos, checklists o guías de estilo (que pueden llegar a miles de líneas) ocupen tokens en tareas donde no aplican. Un checklist de *code review* no tiene por qué consumir contexto mientras estás debuggeando; con carga bajo demanda (*progressive disclosure*), el agente solo lee el detalle cuando hace falta.
2. **Repetición manual e inconsistencia:** Convierte instrucciones que repetís a mano (formatos de PR, estilo de commits, estándares de documentación del equipo) en procedimientos fijos y versionables, logrando el mismo resultado cada vez sin depender de cómo redactaste el prompt ese día.
3. **Desperdicio de tokens y fricción operativa:** Permite delegar tareas deterministas (validaciones de entorno o transformaciones de datos) a scripts locales que el agente ejecuta sin leer su código fuente —consumiendo tokens únicamente con el resultado de salida— y pre-aprobar herramientas puntuales para evitar confirmaciones manuales repetitivas en cada paso.


# Crear una Skill

**Personal:** `~/.tu-agente/skills/nombre-skill/SKILL.md` (Windows: `C:/Users/tu-usuario/.tu-agente/skills/`). Se usa en todos tus proyectos, por ejemplo, para definir el estilo de commits, el formato de la documentación o cómo querés que te expliquen el código.

**Proyecto:** `.tu-agente/skills/nombre-skill/SKILL.md`, dentro de la raíz del repositorio. Se versiona en Git y comparte las instrucciones con todo el equipo, por ejemplo, guías de marca y estándares del repositorio.

**Regla de archivo:** cada Skill vive dentro de su propia carpeta y el archivo debe llamarse exactamente `SKILL.md` (`SKILL` en mayúsculas y `.md` en minúsculas).

## Ejemplo: Skill para descripciones de PR

El *frontmatter* YAML contiene los metadatos que el agente lee al iniciar la sesión:

```yaml
---
name: pr-description
description: Escribe descripciones de pull requests. Usar al crear un PR, redactar un PR o cuando se pida resumir cambios de una rama.
---
```

La descripción funciona como disparador semántico: explica qué hace la Skill y cuándo usarla. El cuerpo contiene instrucciones que el agente carga cuando activa la Skill.

```yaml
    Al redactar la descripción de un PR:

    1. Ejecutá `git diff main...HEAD` para revisar todos los cambios de la rama.
    2. Seguí exactamente este formato:

    ### Qué hace
    Una oración que explique qué hace este PR.

    ### Por qué
    Contexto breve sobre por qué es necesario este cambio.

    ### Cambios
    - Enumerá los cambios concretos realizados.
    - Agrupá los cambios relacionados.
    - Mencioná cualquier archivo eliminado o renombrado.
```


## Mecánica de carga

Meter todo en un solo archivo de 2.000 líneas consume la ventana de contexto y dificulta el mantenimiento. Por eso, `SKILL.md` *debe mantenerse por debajo de 500 líneas* y el resto del contenido se separa en carpetas para cargarlo solo cuando hace falta:

```text
mi-skill/
├── SKILL.md          # Instrucciones base (< 500 líneas; se carga al activar la Skill)
├── references/       # Documentación detallada; el agente la lee solo si la tarea lo requiere
├── scripts/          # Código ejecutable; se corre por consola sin leerlo (solo el output consume tokens)
└── assets/           # Templates, imágenes o datos estáticos de apoyo
```

Ejemplo de instrucciones para una Skill que guía al agente sobre qué recursos cargar según la tarea:

```markdown
---
name: codebase-guide
description: Ayuda a entender la arquitectura del proyecto, validar el entorno y generar reportes técnicos.
---

## Cómo responder según el pedido:
1. Si preguntan por diseño de sistemas o módulos, leé `references/architecture-guide.md` antes de responder.
2. Si preguntan por detalles internos avanzados, leé `references/deep-dive-guide.md`.
3. Si solo preguntan dónde agregar un componente nuevo, respondé directamente sin leer los archivos anteriores.

## Validación y formato:
- Para chequear dependencias del proyecto, ejecutá `scripts/check_env.py` (corré el script, no leas su código fuente).
- Para devolver un análisis técnico, usá la estructura de `assets/report-template.md`.
```


## Configuración del frontmatter y prioridad

Los campos del frontmatter YAML permiten controlar cuándo se activa la Skill, qué herramientas puede usar y qué modelo ejecuta:

```yaml
---
name: codebase-onboarding
description: Ayuda a entender el sistema. Usar cuando pidan explicar arquitectura o flujo.
allowed-tools: Read, Grep, Glob, Bash(git status *)
disallowed-tools: Write, Edit
model: sonnet
disable-model-invocation: true
---
```

- `name`: Opcional en local (usa el nombre de la carpeta). Obligatorio en API/web: minúsculas, números y guiones, con un máximo de 64 caracteres.
- `description`: El campo más crítico para la activación; describe qué hace la Skill y cuándo usarla. Máximo de 1.024 caracteres.
- `allowed-tools`: Preaprueba herramientas para ese turno. Acotá Bash con un patrón; `Bash` sin restricciones abre todo el shell.
- `disallowed-tools`: Bloquea las herramientas indicadas mientras la Skill está activa.
- `model`: Fuerza el modelo para ese turno. Aplica solo si la invocás manualmente con `/nombre-skill`, salvo restricciones de la organización o del plan mode.
- `disable-model-invocation: true`: Evita que el agente active la Skill automáticamente; solo se ejecuta si la invocás explícitamente con `/nombre-skill`.

Si dos Skills tienen el mismo nombre de carpeta, gana la de mayor jerarquía:

1. **Enterprise:** configuración administrada de la organización; siempre gana.
2. **Personal:** directorio de usuario.
3. **Project:** carpeta del repositorio.
4. **Plugins:** corren aparte con el namespace `/plugin:skill`; no pisan ni son pisados.

## Consideraciones y problemas

- **La Skill no se dispara:** La causa suele ser una `description` vaga (por ejemplo, *"ayuda con docs"*). Como el agente hace *semantic matching*, incluí en la descripción las frases y palabras clave que usás realmente en tus pedidos.
- **Se activa la Skill equivocada:** Puede ocurrir si dos Skills tienen descripciones demasiado parecidas. Diferenciá explícitamente qué hace cada una y en qué casos aplica.
- **La Skill no carga o no aparece:**
  - Verificá que `SKILL.md` esté dentro de su propia subcarpeta (nunca suelto en la raíz de `skills/`) y que el nombre respete las mayúsculas exactas.
  - Revisá la sintaxis del frontmatter YAML. En entornos con validador, ejecutá `claude plugin validate` o consultá los logs de debug. Si la creaste durante la sesión actual, recargá las Skills.
- **Se ignora la Skill personal:** Puede existir otra Skill con el mismo nombre en una jerarquía superior, como Enterprise. Renombrá la carpeta y el campo `name` para que sean más específicos (por ejemplo, `frontend-review` en vez de `review`).
- **Falla al ejecutarse en runtime:**
  - **Permisos:** Dales permiso de ejecución a los scripts de `scripts/` (`chmod +x`).
  - **Rutas:** Usá siempre barras normales `/`, incluso en Windows.
  - **Dependencias:** Instalá previamente los paquetes externos que necesiten los scripts y aclaralo en la Skill.
- **Riesgo de seguridad con herramientas:** Evitá habilitar `Bash` sin restricciones en `allowed-tools`; acotalo a patrones concretos, como `Bash(git diff *)`.