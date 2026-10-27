# Compose

## Por qué Docker Compose

La aplicación `friendlyhello` necesita un servicio de **Redis** para guardar el contador de visitas. En lugar de levantar cada contenedor a mano, los dos servicios se describen en un archivo YAML y Compose los crea juntos con un solo comando. Todos los servicios de un mismo archivo comparten una red y se encuentran **por su nombre**: por eso `app.py` se conecta a Redis con `host="redis"`.

## Archivo `docker-compose.yaml`

```
services:
  web:
    build: .
    ports:
      - "4000:8000"
    depends_on:
      redis:
        condition: service_healthy
  redis:
    image: redis:8.8
    command: redis-server --appendonly yes
    volumes:
      - ./data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

| Elemento | Explicación |
|---|---|
| `build: .` | El servicio `web` se construye con el Dockerfile de la carpeta. El servicio `redis` usa una imagen ya publicada (`image: redis:8.8`, con versión fija). |
| `ports: "4000:8000"` | Publica el puerto 8000 del contenedor en el 4000 del equipo. |
| `volumes: ./data:/data` | Los datos de Redis se guardan en la carpeta `data/` del equipo. Sobreviven aunque el contenedor se elimine. |
| `command: redis-server --appendonly yes` | Activa la persistencia en disco de Redis, para que el contador no se pierda al reiniciar. |
| `healthcheck` en `redis` | Compose ejecuta `redis-cli ping` cada 5 segundos para saber si Redis ya responde. |
| `depends_on` con `condition: service_healthy` | `web` no arranca hasta que Redis esté **sano**. Un `depends_on` sin condición solo espera a que el contenedor **inicie**, no a que esté listo para recibir conexiones. |

## Ejecución

```
docker compose up -d --build
docker compose ps
```

El orden de arranque que muestra Compose confirma el `depends_on`: primero Redis pasa a `Healthy` y solo después arranca `web`. Los dos servicios quedan en estado `healthy`:

```
PS C:\Users\Daniel Sanabria\Documents\docker-taller\friendlyhello> docker compose ps
NAME                    IMAGE               COMMAND                  SERVICE   CREATED              STATUS                        PORTS
friendlyhello-redis-1   redis:8.8           "docker-entrypoint.s…"   redis     About a minute ago   Up About a minute (healthy)   6379/tcp
friendlyhello-web-1     friendlyhello-web   "gunicorn --bind 0.0…"   web       About a minute ago   Up About a minute (healthy)   0.0.0.0:4000->8000/tcp, [::]:4000->8000/tcp
PS C:\Users\Daniel Sanabria\Documents\docker-taller\friendlyhello>
```

## Contador de visitas funcionando

Al abrir `http://localhost:4000` y recargar la página, el contador aumenta en cada visita. Después de 5 recargas, la página mostró **5 visitas**. Ahora el contador sí funciona, a diferencia del paso anterior donde aparecía el mensaje de que no podía conectarse a Redis, porque los dos contenedores están en la misma red y `web` encuentra a Redis por su nombre.

<img width="400" height="212" alt="Soft5" src="https://github.com/user-attachments/assets/2daf37d6-2913-4326-97c0-6c05e230bf70" />

## Persistencia de los datos

Al apagar la aplicación con `docker compose down` se eliminan los contenedores, pero la carpeta `data/` se conserva. Por eso, al volver a levantar los servicios más adelante (con Traefik y con las imágenes publicadas), el contador **continuó desde donde había quedado** y no volvió a empezar en 1. Esto demuestra la diferencia entre la capa de escritura de un contenedor, que se pierde al borrarlo, y un volumen, que vive fuera del contenedor.

```
docker compose down
```