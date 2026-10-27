# Caché de capas

## Qué es una capa

Cada instrucción del Dockerfile que modifica archivos (`COPY`, `RUN`) genera una **capa**. Docker reutiliza (cachea) las capas que no cambiaron, pero con una condición: una capa solo se reutiliza si ella y **todas las anteriores** no cambiaron. En cuanto una capa cambia, se vuelven a ejecutar todas las que vienen después.

Por eso el orden de las instrucciones afecta directamente el tiempo de construcción.

## Prueba 1: orden correcto (dependencias primero)

El Dockerfile de `friendlyhello` copia primero solo `requirements.txt`, instala las dependencias y **después** copia el código:

```
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

Se cambió el texto `Hello` por `Hola` en `app.py` y se reconstruyó la imagen midiendo el tiempo. En la salida, el paso `RUN pip install` aparece como `CACHED`: las dependencias no se reinstalaron porque `requirements.txt` no cambió. Lo único que se volvió a ejecutar fue `COPY . .`, que es donde entra el código modificado.

<img width="1552" height="861" alt="Soft3" src="https://github.com/user-attachments/assets/db25cd3a-5290-4dd4-a9d7-a8243cbed7cd" />

**Tiempo con el orden correcto: 5.06 segundos.**

## Prueba 2: orden incorrecto (todo el código primero)

Para comparar, se probó el orden contrario, con `COPY . .` **antes** de instalar las dependencias:

```
FROM python:3.14-slim
WORKDIR /app

# ORDEN INCORRECTO: se copia todo el código antes de instalar dependencias
COPY . .
RUN pip install --no-cache-dir -r requirements.txt

RUN useradd --system --no-create-home app
USER app
...
```

Se hizo un primer build para llenar la caché de este nuevo orden, luego se modificó `app.py` otra vez (de `Hola` a `Hello`) y se volvió a construir midiendo el tiempo. Esta vez `RUN pip install` **no** aparece como `CACHED`: Docker descargó e instaló de nuevo Flask, redis, gunicorn y todas sus dependencias, y ese paso por sí solo tardó 19.3 segundos.

<img width="1567" height="792" alt="Soft4" src="https://github.com/user-attachments/assets/cf675272-ae4c-4dd3-bdae-5e00cab4ea21" />

**Tiempo con el orden incorrecto: 26.13 segundos.**

> El aviso `WARNING: Running pip as the 'root' user...` que aparece en la salida es normal: durante la construcción se instala como `root`, y el `USER app` se aplica después, al ejecutar el contenedor.

## Comparación

| Orden del Dockerfile | `RUN pip install` | Tiempo de construcción |
|---|---|---|
| Correcto: `requirements.txt` → `pip install` → código | `CACHED` | **5.06 s** |
| Incorrecto: código → `pip install` | Se ejecuta completo (19.3 s) | **26.13 s** |

Con el orden correcto la construcción fue unas **5 veces más rápida**.

## Pregunta de discusión

> ¿Qué pasaría si el Dockerfile tuviera `COPY . .` antes de `RUN pip install`?

Cualquier cambio en el código, por pequeño que sea, modifica la capa de `COPY . .`. Como las capas siguientes dependen de ella, Docker invalida la caché desde ahí y reinstala **todas** las dependencias, aunque `requirements.txt` no haya cambiado. Con el orden correcto, la capa de dependencias solo se reconstruye cuando cambia `requirements.txt`, y el código, que cambia mucho más seguido, solo afecta a la capa final.

La regla práctica es poner primero lo que cambia poco (dependencias) y después lo que cambia mucho (código). En esta aplicación pequeña la diferencia fue de unos 20 segundos por build, pero en un proyecto real con muchas dependencias el ahorro se repite en cada cambio de código.

Después de la prueba se restauró el Dockerfile con el orden correcto, que es el que se usa en el resto del taller.