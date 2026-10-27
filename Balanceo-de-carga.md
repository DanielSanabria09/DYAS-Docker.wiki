# Balanceo de carga

## Qué se hizo

Se ejecutaron **5 réplicas** del servicio `web` detrás de un balanceador de carga, **Traefik**. El balanceador recibe todas las peticiones y las reparte entre las réplicas. Todas comparten el mismo Redis, por lo que el contador de visitas sigue aumentando sin importar qué réplica responda.

## Archivo `docker-compose.traefik.yaml`

```
services:
  web:
    build: .
    depends_on:
      redis:
        condition: service_healthy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.web.rule=Host(`localhost`)"
      - "traefik.http.routers.web.entrypoints=web"
      - "traefik.http.services.web.loadbalancer.server.port=8000"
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
  traefik:
    image: traefik:v3.7
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedByDefault=false"
      - "--entrypoints.web.address=:4000"
    ports:
      - "4000:4000"
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
```

### Diferencias con el archivo de Compose anterior

- El servicio `web` **ya no publica puertos**: solo Traefik recibe tráfico desde fuera (puerto 4000 de la aplicación y 8080 del dashboard).
- Traefik lee las **etiquetas** (`labels`) de los contenedores para saber a cuáles enviar tráfico, en qué puerto escuchan (`8000`) y con qué regla (``Host(`localhost`)``). No hace falta darle las direcciones IP a mano: las descubre solo a través del socket de Docker.
- Traefik solo envía tráfico a las réplicas en estado `healthy`. Por eso es importante el `HEALTHCHECK` del Dockerfile.

## Ejecución con 5 réplicas

```
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```

Los servicios `redis` y las 5 réplicas de `web` quedaron en estado `healthy`, junto con `traefik`:

<img width="1897" height="242" alt="Soft8" src="https://github.com/user-attachments/assets/ab24cbef-b633-4209-a54c-b5b188c3aa4d" />

## Evidencia del balanceo: hostnames distintos

Al abrir `http://localhost:4000` y recargar, el *Hostname* que muestra la página cambia entre recargas, porque cada petición la atiende una réplica distinta. El *Hostname* de un contenedor es su identificador, así que se pueden comparar con la columna `CONTAINER ID` de `docker ps`.

Se observaron **tres hostnames distintos**:

<img width="787" height="352" alt="Soft9" src="https://github.com/user-attachments/assets/9b9f48fc-eefb-42dd-a2b5-efcd2416b34e" />


<img width="726" height="322" alt="Soft10" src="https://github.com/user-attachments/assets/c8d98d39-55aa-4e12-b23e-a0a36d7da67a" />


<img width="581" height="227" alt="Soft6" src="https://github.com/user-attachments/assets/5e0608b0-75e9-4498-ba02-b68386655b8b" />

Mientras el hostname cambia, el contador sigue subiendo (7, 8, 9), porque las tres réplicas guardan sus visitas en el mismo Redis. Además, el contador **continuó desde el valor que había dejado el Compose anterior**, ya que los datos de Redis viven en la carpeta `data/`.

### Comparación con `docker ps`

<img width="1891" height="390" alt="Soft7" src="https://github.com/user-attachments/assets/e149d724-e69d-4819-93fe-ea31deb081fb" />


| Hostname observado | CONTAINER ID | Contenedor |
|---|---|---|
| `ae0ed20d396f` | `ae0ed20d396f` | `friendlyhello-web-3` |
| `d8b13466376b` | `d8b13466376b` | `friendlyhello-web-2` |
| `660a37b53ed6` | `660a37b53ed6` | `friendlyhello-web-5` |

Los tres hostnames coinciden con identificadores de contenedores distintos, lo que confirma que las peticiones se reparten entre réplicas diferentes.

## Dashboard de Traefik

El dashboard está en `http://localhost:8080`. En **HTTP → Services**, el servicio `web@docker` muestra los **5 servidores** que Traefik descubrió automáticamente, todos en estado `UP` (direcciones `172.18.0.4` a `172.18.0.8`, puerto 8000, peso 1):

<img width="945" height="476" alt="Soft11" src="https://github.com/user-attachments/assets/84a48adc-8690-4be6-8493-438aa7a443ec" />

En **HTTP → Routers**, el router `web@docker` muestra el camino completo de una petición: entra por el *entrypoint* `web` (`:4000`), el router aplica la regla ``Host(`localhost`)`` y la envía al servicio `web`:

<img width="947" height="322" alt="Soft12" src="https://github.com/user-attachments/assets/e0627295-0380-4831-8ef0-70e9e9c93ede" />


## Notas importantes

- **Se debe usar `localhost`, no `127.0.0.1`.** La regla del router es ``Host(`localhost`)``, así que una petición a `http://127.0.0.1:4000` responde `404 page not found`.
- **Alcance de la demostración.** Las 5 réplicas corren en la misma máquina: si esa máquina falla, fallan todas. Por eso esto es balanceo de carga, pero **no alta disponibilidad**. En producción las réplicas se distribuyen en varios nodos con un orquestador como Kubernetes.
- **Configuración solo para pruebas locales.** `--api.insecure=true` deja el dashboard sin autenticación y montar `docker.sock` le da a Traefik control sobre Docker. Ambas cosas son aceptables únicamente en un entorno local de pruebas.

Al terminar, todo se detuvo con:

```
docker compose -f docker-compose.traefik.yaml down
```