# Parte 4 · Proyecto: Orderflow Analytics en Docker

Contenerizamos la aplicación de nuestro proyecto, **Orderflow Analytics**: un sistema de pedidos para
restaurante hecho con Spring Boot 2.7, Java 17 y Maven, con arquitectura hexagonal. Como pide el
taller, los archivos están **en el repositorio del proyecto**:

**Repositorio:** https://github.com/federicovaldez14/Orderflow_Analytics

| Archivo | Enlace |
|---|---|
| `Dockerfile` (multi-stage) | [https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/Dockerfile](https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/Dockerfile) |
| `.dockerignore` | [https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/.dockerignore](https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/.dockerignore) |
| `docker-compose.yml` | [https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/docker-compose.yml](https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/docker-compose.yml) |
| `.env.example` | [https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/.env.example](https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/.env.example) |
| Documentación completa | [https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/docs/docker.md](https://github.com/federicovaldez14/Orderflow_Analytics/blob/main/docs/docker.md) |

## Dockerfile multi-stage

```dockerfile
# syntax=docker/dockerfile:1

# ---------- Etapa 1: compilar el .jar con Maven (JDK 17) ----------
FROM maven:3.9.16-eclipse-temurin-17-noble AS build
WORKDIR /src

# Primero solo el pom.xml: mientras no cambie, Docker reutiliza la capa de dependencias.
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q dependency:go-offline

# Después el código. Las pruebas corren en el CI (mvn verify), aquí no se compilan.
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q package -Dmaven.test.skip=true \
 && cp target/orderflow-analytics-*.jar /app.jar

# ---------- Etapa 2: imagen final solo con el JRE 17 y el .jar ----------
FROM eclipse-temurin:17.0.20.1_1-jre-noble

# Usuario sin privilegios; /app/data guarda la base H2 (se monta como volumen en Compose).
RUN groupadd --system app && useradd --system --gid app --no-create-home app \
 && mkdir -p /app/data && chown app:app /app/data
WORKDIR /app
COPY --from=build --chown=app:app /app.jar app.jar
USER app

# El contenedor no tiene pantalla: solo la web y la API (sin la ventana Swing).
ENV ORDERFLOW_UI_ENABLED=false
EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=60s --retries=5 \
  CMD curl -fsS http://localhost:8080/actuator/health/readiness || exit 1

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app/app.jar"]
```

| Decisión | Por qué |
|---|---|
| Dos etapas (`AS build` → `COPY --from=build`) | La etapa `build` tiene Maven y el JDK 17 y compila el `.jar`. La imagen final solo tiene el **JRE 17** y el `.jar`: Maven, el código fuente y las dependencias de compilación no llegan a la imagen que se ejecuta. |
| Versiones fijas completas | `maven:3.9.16-eclipse-temurin-17-noble` y `eclipse-temurin:17.0.20.1_1-jre-noble`, nunca `latest`, para que el build sea reproducible. El ejemplo del taller usa Java 21; nuestro proyecto usa **Java 17**. |
| `COPY pom.xml` antes que `COPY src` | Las dependencias se descargan en una capa propia que se reutiliza mientras el `pom.xml` no cambie; `--mount=type=cache` además conserva el repositorio de Maven entre builds. |
| `-Dmaven.test.skip=true` | Las 201 pruebas del proyecto ya corren en el pipeline de CI (GitHub Actions); el Dockerfile solo empaqueta. |
| `USER app` | La aplicación corre con un usuario de sistema sin privilegios, no como `root`. |
| `HEALTHCHECK` con `/actuator/health/readiness` | Se habilitó con `management.endpoint.health.probes.enabled=true`. Indica cuándo la app está lista; a diferencia de `/actuator/health`, no incluye la base de datos. |
| `ENV ORDERFLOW_UI_ENABLED=false` | El proyecto también tiene una ventana de escritorio (Swing); el contenedor no tiene pantalla, así que solo se levantan la API REST y el POS web. |
| `-XX:MaxRAMPercentage=75` | La JVM respeta el límite de memoria del contenedor. |

## .dockerignore

```text
# Solo hacen falta pom.xml y src/ para construir la imagen.
target/
.git/
.github/
.idea/
.vscode/
.claude/
*.iml
*.md
.env
.env.*
docker-compose*.yml
Dockerfile
.dockerignore

# Carpetas del proyecto que no forman parte de la aplicación
docs/
perf/
videos/
ui-tests/
ux/
data/
*.log
.jqwik-database
```

Al build solo le hacen falta `pom.xml` y `src/`. Quedan fuera `target/`, `.git`, el `.env` con las
claves, la documentación, los resultados de las pruebas de carga y los videos del proyecto.

## Docker Compose

```yaml
name: orderflow

# La aplicación usa H2 embebida (ADR-002): no hay un contenedor de base de datos aparte.
# Los datos se guardan en un archivo H2 dentro del volumen "datos-h2", así sobreviven a
# reinicios del contenedor (docker compose down los conserva; down -v los borra).
services:
  app:
    build: .
    image: orderflow-analytics:dev
    ports:
      - "${PUERTO:-8080}:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:h2:file:/app/data/orderflow;DB_CLOSE_DELAY=-1;LOCK_TIMEOUT=10000
      SPRING_DATASOURCE_USERNAME: ${BD_USUARIO:?Defina BD_USUARIO (ver .env.example)}
      SPRING_DATASOURCE_PASSWORD: ${BD_CLAVE:?Defina BD_CLAVE (ver .env.example)}
      ORDERFLOW_MESAS: ${ORDERFLOW_MESAS:-10}
      ORDERFLOW_DEMO_HISTORICO: ${ORDERFLOW_DEMO_HISTORICO:-true}
    volumes:
      - datos-h2:/app/data
    # El healthcheck viene del Dockerfile (GET /actuator/health/readiness).
    restart: unless-stopped

volumes:
  datos-h2:
```

```text
# Copie este archivo como .env y cambie los valores: cp .env.example .env
# (.env no se sube al repositorio: está en .gitignore)

# Puerto del computador donde se publica la app (http://localhost:PUERTO)
PUERTO=8080

# Credenciales de la base H2 en archivo (se fijan la primera vez que se crea el volumen)
BD_USUARIO=orderflow
BD_CLAVE=cambie-esta-clave

# Restaurante
ORDERFLOW_MESAS=10
ORDERFLOW_DEMO_HISTORICO=true
```

Nuestro proyecto usa **H2 embebida**: la base de datos corre dentro del mismo proceso de la
aplicación, no como un servidor aparte. Por eso Compose levanta un solo servicio y no hay
`depends_on`. Los datos van en modo archivo dentro del **volumen** `datos-h2`, así que sobreviven a
`docker compose down`. Las credenciales llegan desde `.env` (que no se sube al repositorio) y
`${VAR:?mensaje}` hace que Compose se detenga si faltan.

## Cómo ejecutarlo

```bash
git clone https://github.com/federicovaldez14/Orderflow_Analytics.git
cd Orderflow_Analytics
cp .env.example .env
docker compose up -d --build
docker compose ps        # esperar "healthy"
```

Abrir <http://localhost:8080>.

## Evidencia: la aplicación corriendo en un contenedor

**Contenedor `healthy`, readiness en `UP` y la app corriendo como el usuario `app` (uid 999, no root):**

![docker compose ps](https://raw.githubusercontent.com/federicovaldez14/Orderflow_Analytics/main/docs/evidencias/docker/docker-compose-ps-healthy.png)

**POS web de Orderflow servido desde el contenedor.** El pedido de la mesa 4 se creó, se ejecutó
`docker compose down` y `docker compose up -d`, y siguió ahí: el volumen conserva los datos.

![POS web en el contenedor](https://raw.githubusercontent.com/federicovaldez14/Orderflow_Analytics/main/docs/evidencias/docker/pos-web-en-contenedor.png)

| Comprobación | Resultado |
|---|---|
| `docker build` | Construye. Imagen final de **119 MB** de contenido, sin Maven ni código fuente |
| Usuario dentro del contenedor | `uid=999(app)` (no root) |
| `docker compose ps` | `Up (healthy)` |
| `GET /actuator/health/readiness` | `{"status":"UP"}` |
| Persistencia | El pedido de la mesa 4 sigue después de `down` / `up` |
