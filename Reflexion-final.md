# Reflexión final

## 1. ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

Una **imagen** es una plantilla de solo lectura: contiene el sistema base, las librerías, el código y la configuración necesarios para ejecutar una aplicación. Un **contenedor** es una instancia en ejecución de esa imagen, es decir, un proceso aislado que comparte el kernel del equipo. De una misma imagen se pueden crear muchos contenedores: en el taller, la imagen `friendlyhello` dio origen a las 5 réplicas que atendían detrás de Traefik.

Cuando un contenedor escribe archivos, lo hace en su **capa de escritura**, una capa temporal encima de la imagen. Esa capa vive y muere con el contenedor: si se elimina el contenedor, se pierde lo que se escribió ahí. Un **volumen**, en cambio, es almacenamiento que vive **fuera** del contenedor. En el taller, la carpeta `data/` montada en Redis hizo que el contador de visitas continuara desde donde había quedado aunque se ejecutara `docker compose down` y se volviera a levantar todo.

## 2. ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

Docker construye la imagen capa por capa y reutiliza una capa solo si ella y todas las anteriores no cambiaron. En cuanto una capa cambia, se vuelven a ejecutar todas las siguientes. Por eso conviene poner primero lo que cambia poco (las dependencias) y después lo que cambia mucho (el código).

En la prueba del Paso 4 se vio con números: con `requirements.txt` copiado y las dependencias instaladas **antes** del código, la reconstrucción tardó **5.06 s** y `pip install` salió como `CACHED`. Con `COPY . .` **antes** de instalar, cualquier cambio en `app.py` invalidaba la capa y se reinstalaba todo: **26.13 s**.

## 3. ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Porque las 5 réplicas comparten la misma máquina, el mismo Docker y el mismo equipo físico. Si esa máquina falla, se apaga o pierde la red, fallan las 5 a la vez. Las réplicas sí reparten la carga entre varias instancias, pero eso es **balanceo de carga**, no alta disponibilidad. Además, en la demostración Traefik y Redis también eran un único punto de falla.

Para tener alta disponibilidad, las réplicas deben distribuirse en **varios nodos** con un orquestador como Kubernetes, que además las reinicia o reubica si un nodo cae.

## 4. ¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?

**Correr como `root`:** si alguien logra comprometer la aplicación, tendría permisos de administrador dentro del contenedor y más posibilidades de dañar el sistema o intentar escapar de él. Por eso el Dockerfile crea un usuario sin privilegios (`app`) y lo activa con `USER app`; en el taller se comprobó con `docker exec ... id`, que mostró `uid=999(app)` y no `root`.

**Incluir herramientas de compilación:** Maven, el JDK y el código fuente no hacen falta para ejecutar la aplicación. Dejarlos en la imagen final la hace más grande y le agrega paquetes que pueden tener vulnerabilidades conocidas, además de darle más herramientas a un atacante que entre al contenedor. Un Dockerfile **multi-stage** resuelve esto: una etapa compila el `.jar` y la imagen final solo contiene el JRE y el `.jar`.

## Conexión con el proyecto

Estas prácticas se aplicaron al proyecto del equipo en la Parte 4: un Dockerfile multi-stage con usuario sin privilegios, un `.dockerignore` para que `target/`, `.git` y `.env` no entren a la imagen, y la configuración sensible (como las claves de la base de datos) por variables de entorno en lugar de dejarla en el código o en la imagen. Con eso la aplicación se puede construir, ejecutar y compartir de forma reproducible en cualquier equipo con Docker, que es la base para el monitoreo, la seguridad y el despliegue continuo del proyecto.