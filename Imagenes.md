# Imágenes

En esta parte se construyeron imágenes propias con Docker. Una **imagen** es una plantilla de solo lectura con todo lo necesario para ejecutar una aplicación (sistema base, librerías, código y configuración), y un **contenedor** es una instancia en ejecución de esa imagen.

## Paso 1: primer Dockerfile (`hello-world`)

Se construyó una imagen mínima a partir de `busybox:1.37` que copia un archivo y lo imprime durante la construcción:

```
FROM busybox:1.37
COPY hello /
RUN cat /hello
```

- `FROM` define la imagen base, con versión fija para que el resultado no cambie con el tiempo.
- `COPY` copia un archivo del contexto de construcción a la imagen.
- `RUN` ejecuta un comando **durante la construcción**, no al arrancar el contenedor. Por eso la salida del build mostró `hello`.

## Pasos 2 y 3: la aplicación `friendlyhello`

La aplicación es una página web en Flask que cuenta visitas guardadas en Redis. Se compone de cuatro archivos: `app.py`, `requirements.txt` (dependencias con versión fija), `.dockerignore` y `Dockerfile`.

### Dockerfile

```
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --system --no-create-home app
USER app

ENV NAME=World
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

### Qué hace cada decisión

| Decisión | Por qué se hace |
|---|---|
| `FROM python:3.14-slim` | Imagen base oficial y liviana con **versión fija**. Una etiqueta como `latest` cambia sin aviso y el mismo Dockerfile produciría imágenes distintas según el día. |
| `COPY requirements.txt .` y `RUN pip install` antes de `COPY . .` | Las dependencias se instalan **antes** de copiar el código. Mientras `requirements.txt` no cambie, Docker reutiliza esa capa (ver la página de caché de capas). |
| `requirements.txt` con versiones fijas | La imagen se construye igual hoy y dentro de un año. |
| `.dockerignore` | Evita que `data/`, los archivos de Compose y `.git` entren al contexto de construcción. Sin él, `COPY . .` los copiaría a la imagen. |
| `USER app` | El proceso no corre como `root`. Si alguien compromete la aplicación, tiene menos permisos dentro del contenedor. |
| `EXPOSE 8000` | Documenta el puerto de la aplicación. Se usa el 8000 porque un usuario sin privilegios no puede abrir puertos menores a 1024. No publica el puerto por sí solo. |
| `HEALTHCHECK` | Docker consulta `/health` periódicamente y marca el contenedor como `healthy` o `unhealthy`. Ese endpoint no depende de Redis. |
| `CMD ["gunicorn", ...]` | Se usa un servidor de producción. El servidor de Flask es solo para desarrollo. |

### Revisión del Dockerfile

Antes de construir se ejecutó `docker build --check`, que revisa el Dockerfile y avisa de malas prácticas. El resultado fue **sin advertencias**:

<img width="1461" height="201" alt="Soft1" src="https://github.com/user-attachments/assets/b008b712-ffad-42fa-8909-86fa4e0e86e6" />

### Ejecución del contenedor

Se construyó la imagen y se ejecutó publicando el puerto 8000 del contenedor en el 4000 del equipo:

```
docker build -t friendlyhello .
docker run --rm -p 4000:8000 friendlyhello
```

Con el contenedor corriendo, `docker ps` muestra el estado `healthy`, y `docker exec <CONTAINER_ID> id` confirma que la aplicación corre con el usuario sin privilegios `app` (uid 999) y no como `root`:

<img width="1476" height="302" alt="Soft2" src="https://github.com/user-attachments/assets/6b5e1ed8-7190-4d41-9008-f306ecd715d6" />


En este paso el contador de visitas aún no funciona (muestra que no puede conectarse a Redis), porque todavía no existe un servicio de Redis. Eso se resuelve en la página de Compose.