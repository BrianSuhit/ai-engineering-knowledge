## Qué es en criollo

Es comprobar de forma automática que el comportamiento de tu código produce exactamente el resultado que esperás. En vez de mirar *cómo* o *por qué* está hecho por dentro, un test se enfoca en *qué* hace el sistema frente a una situación o estímulo concreto y verifica que la respuesta final coincida con lo esperado.

## Qué problema resuelve

Resuelve la falta de verificación automática, repetible y aislada sobre tu código, evitando que tengas que probar todo a mano cada vez que hacés un cambio. En concreto, ataca cuatro problemas cotidianos:

1. **Detección rápida de fallos sin boilerplate:** En lugar de escribir código repetitivo o recordar decenas de métodos especiales para validar resultados, verificás directamente lo que esperás y, si algo falla, el sistema te muestra los valores intermedios exactos para encontrar el error rápido.
2. **Aislamiento entre pruebas:** Evita que un test contamine a los demás dejando datos sucios o estados modificados; cada prueba arranca desde un estado limpio y limpia lo que usó al terminar para garantizar resultados consistentes y repetibles.
3. **Cero duplicación al preparar entornos:** Permite reutilizar la preparación de datos, conexiones o archivos temporales en múltiples pruebas sin copiar y pegar la misma lógica de arranque en cada una.
4. **Cobertura de múltiples casos sin repetir tests:** Evita escribir diez funciones distintas para probar la misma lógica con diferentes entradas y salidas esperadas, permitiendo correr una sola definición sobre varios escenarios a la vez.

## Funcionamientos

### Diseño

- **Dónde van y cómo los levanta `pytest`:**
  - Los archivos de prueba se nombran `test_*.py` o `*_test.py` en tu proyecto o subcarpetas.
  - Adentro, `pytest` ejecuta cualquier función que empiece con `test_`. Si querés agrupar varios tests, podés meterlos como métodos `test_` dentro de una clase que empiece con `Test` (sin heredar de nada); `pytest` crea una instancia nueva de la clase para cada test para que no compartan estado ni se pisen.
- **Cómo se estructura cada test por dentro (las 4 fases):**
  1. **Arrange (Preparar):** Armás los datos, objetos o entorno que necesita la prueba antes de arrancar (por ejemplo, un valor de entrada o una carpeta temporal aislada con `tmp_path`). Si varios tests necesitan la misma preparación, la sacás a una función decorada con `@pytest.fixture` y el test la pide pasándola como parámetro por su nombre.

  2. **Act (Actuar):** Hacés la única llamada a la función o método que querés probar.

  3. **Assert (Verificar):** Comprobás el resultado con el `assert` nativo de Python. Para casos puntuales usás `pytest.raises` (si esperás que lance una excepción) o `pytest.approx` (para comparar flotantes sin que fallen por redondeo).

  4. **Cleanup (Limpiar):** Dejás todo limpio al terminar para no ensuciar los tests siguientes. Cuando usás una *fixture*, cambiás `return` por `yield` y todo lo que escribís debajo del `yield` se ejecuta automáticamente al final como limpieza.

- **Cómo probar varios casos sin duplicar código:**
  - Cuando querés validar la misma función con distintas combinaciones de entrada y salida esperada, usás `@pytest.mark.parametrize` sobre el test con una lista de tuplas; `pytest` lo ejecuta una vez por cada caso.

### Implementación

```python
# 1. main.py -> mi codigo principal

def sumar(a,b):
    return a + b

# 2. test_main.py -> mi archivo de testing

# importo pytest solo si voy a usar cosas propias de la libreria
import pytest

# Importás la función que querés probar desde tu archivo main.py
from main import sumar

# La función de prueba también TIENE que empezar con test_
def test_sumar():
    # Arrange: preparo los datos de entrada
    a = 2
    b = 3

    # Act: llamo a la funcion
    resultado = sumar(a,b)

    # Assert: compruebo con assert que el resultado sea el esperado
    assert resultado == 5

    # Si el resultado fuera un float:
    assert resultado == pytest.approx(0.0)

    # Si esperás que se lance una excepción:
    with pytest.raises(TypeError):
        sumar("2", 3)

```

### Ejecución

- Si usás `uv` para manejar el entorno virtual: `uv run pytest`.
- Para correr un archivo puntual: `pytest test_main.py`.
- Para correr solo los tests que coincidan con un nombre o ID (por ejemplo, `TestClass` o un caso parametrizado): `pytest -k "sumar"`.
- Para una salida resumida (*quiet*), que muestra `.` (pasó), `F` (falló), `s` (*skipped*) o `x` (*xfailed*): `pytest -q`.
- Para una salida detallada (*verbose), con el nombre completo y el resultado de cada test: `pytest -v`.
- Para mostrar los `print()` por consola mientras corren los tests (por defecto, `pytest` los oculta si pasan): `pytest -s`.
- Para listar qué tests encontró y sus IDs sin ejecutarlos: `pytest --collect-only`.
- Para listar las *fixtures* disponibles (con `-v` también muestra las internas que empiezan con `_`): `pytest --fixtures`.

## Consideraciones y problemas

- **Instalar siempre en entorno virtual:** `pytest` debe instalarse dentro del entorno virtual del proyecto y no en el Python del sistema operativo.
- **Prefijos obligatorios:** Si un archivo no sigue la forma `test_*.py` o `*_test.py`, o si una clase que agrupa tests no empieza con `Test`, `pytest` no los descubre.
- **Atributos de clase compartidos:** Cada método de prueba dentro de una clase `Test*` recibe una instancia única para mantener el aislamiento, pero los atributos definidos a nivel de clase se comparten entre tests.
- **Objetos mutables en `@pytest.mark.parametrize`:** Los parámetros se pasan tal cual, sin copiarse; si pasás una lista o un diccionario y un test lo muta, esa modificación afecta a las llamadas siguientes.
- **Múltiples cambios de estado antes de `yield`:** Si una *fixture* ejecuta varios pasos que modifican estado antes del `yield` y uno lanza una excepción, el código de limpieza posterior al `yield` no se ejecuta; conviene limitar cada *fixture* a una sola acción de estado junto con su limpieza.
- **`usefixtures` sobre fixtures e imports directos:** `@pytest.mark.usefixtures` no funciona aplicado sobre funciones de *fixture*. Tampoco conviene importar *fixtures* desde otros módulos porque las registra como definidas en ese archivo; para compartirlas se usa `conftest.py` o `pytest_plugins`.

## Documentación oficial

> [pytest — Guía de inicio](https://docs.pytest.org/en/stable/getting-started.html)