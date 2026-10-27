# Registro

## Para qué sirve un registro

Una imagen que solo existe en un equipo no la puede usar nadie más. Un **registro** es un servidor que almacena y distribuye imágenes, y **Docker Hub** es el registro público por defecto. Para publicar una imagen en él, su nombre debe tener la forma `usuario/repositorio`: el usuario de Docker Hub es el *namespace* obligatorio.

## Publicación de la imagen

El repositorio se creó en Docker Hub como **público**, con el nombre `friendlyhello`, para que cualquiera pueda descargar la imagen sin iniciar sesión.

Enlace al repositorio: https://hub.docker.com/r/danielsan09/friendlyhello

Pasos realizados desde la terminal:

```
docker login
docker build -t danielsan09/friendlyhello:0.1.0 -t danielsan09/friendlyhello:latest .
docker push danielsan09/friendlyhello:0.1.0
docker push danielsan09/friendlyhello:latest
```

La misma imagen se construyó con **dos etiquetas** (`0.1.0` y `latest`):

- `0.1.0` es una versión fija. No cambia, así que siempre se puede volver a ella si algo falla.
- `latest` apunta a la imagen más reciente. Cuando se publique una nueva versión, por ejemplo `0.2.0`, ambas apuntarán a la misma imagen y `0.1.0` seguirá disponible.

El segundo `push` fue casi instantáneo porque Docker detectó que las capas ya estaban en el registro y solo subió la etiqueta.

En la pestaña **Tags** del repositorio aparecen las dos etiquetas con el **mismo digest** (`8f0e04f6f7ce`), lo que confirma que son la misma imagen con dos nombres:


<img width="1112" height="532" alt="Soft13" src="https://github.com/user-attachments/assets/06a14c6d-ed1a-4385-a604-e626dac42960" />


## Ejercicio 1: usar la imagen publicada en Compose

Se creó el archivo `docker-compose.hub.yaml`, igual al `docker-compose.yaml` original pero reemplazando `build: .` por la imagen publicada:

```
services:
  web:
    image: danielsan09/friendlyhello:0.1.0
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

Con `build: .`, Compose construye la imagen desde el código de la carpeta. Con `image:`, Compose la **descarga del registro**, así que cualquier persona puede levantar la aplicación sin tener el código ni el Dockerfile, solo con el nombre de la imagen.

Para comprobar que realmente se descargaba de Docker Hub, antes se eliminaron las etiquetas locales con `docker rmi`. Al ejecutar `docker compose -f docker-compose.hub.yaml up -d`, la salida muestra la línea `Image danielsan09/friendlyhello:0.1.0 Pulled`, `redis` en `Healthy` y `web` en `Started`:


<img width="1137" height="152" alt="Soft14" src="https://github.com/user-attachments/assets/f9509ba2-5f68-4004-92d0-7e80bac7c889" />


## Ejercicio 2: usar la imagen de un compañero

Se repitió lo mismo con la imagen publicada por un compañero, `victorlume/friendlyhello:0.1.0`. Para eso se creó `docker-compose.companero.yaml`, igual al anterior pero con la línea:

```
    image: victorlume/friendlyhello:0.1.0
```

Esto requiere que el compañero comparta tres datos: su usuario de Docker Hub, la etiqueta de su imagen, y que su repositorio sea **público**, para poder descargarla sin iniciar sesión.

Al ejecutar `docker compose -f docker-compose.companero.yaml ps`, la columna `IMAGE` del servicio `web` muestra `victorlume/friendlyhello:0.1.0` y los dos servicios están en estado `healthy`:


<img width="1116" height="172" alt="Soft15" src="https://github.com/user-attachments/assets/aa48482a-eafa-4d9a-aa60-ab2c2a3f23a9" />


## Conclusión de esta parte

Un registro permite **compartir software ya construido**: el mismo archivo de Compose sirve para usar una imagen propia o la de otra persona, cambiando solo el nombre de la imagen. Además, versionar con etiquetas (`0.1.0`) en lugar de depender solo de `latest` permite saber exactamente qué versión se está ejecutando.