# Taller de Docker

**Curso:** Diseño y Arquitectura de Software (DYAS)
**Programa:** Ingeniería Informática, Universidad de La Sabana
**Profesor:** César Augusto Vega Fernández

## Integrantes

- Daniel Sanabria
- Federico Valdez

## Propósito del taller

Este taller busca aprender a **crear imágenes propias, ejecutar contenedores y componer aplicaciones de varios servicios** con Docker y Docker Compose. Se parte de una aplicación web sencilla en Python (Flask) que cuenta visitas con una base de datos Redis, se escala detrás de un balanceador de carga (Traefik), se publica la imagen en un registro (Docker Hub) y, por último, se aplica lo aprendido a la aplicación Java / Spring Boot del proyecto del curso.

## Contenido del Wiki

1. [[Imagenes]]: el Dockerfile de `friendlyhello` y sus buenas prácticas.
2. [[Cache de capas]]: cómo el orden del Dockerfile cambia el tiempo de construcción.
3. [[Compose]]: aplicación web con Redis en Docker Compose.
4. [[Balanceo de carga]]: 5 réplicas detrás de Traefik.
5. [[Registro]]: imagen publicada en Docker Hub y ejercicios de la Parte 3.
6. [[Proyecto]]: Dockerfile multi-stage de la aplicación del proyecto.
7. [[Reflexion final]]: respuestas a las preguntas del taller.

## Estructura del repositorio

```
hello-world/      # Paso 1: primer Dockerfile
friendlyhello/    # Pasos 2 a 6 y Parte 3: aplicación, Compose y Traefik
proyecto/         # Parte 4: Dockerfile del proyecto
```