# Adminer Custom Docker

Este proyecto levanta una instancia de **Adminer** personalizada con soporte para plugins y temas, optimizada para conectar con motores de base de datos (MySQL/PostgreSQL) que corren en el host del servidor.

Este proyecto utiliza las referencias y carpetas oficiales de adminer (https://hub.docker.com/_/adminer) a diferencia de las carpetas propuestas en la documentación en adminer sin docker

## Requisitos
- Docker y Docker Compose
- Motores de BBDD configurados para aceptar conexiones externas (0.0.0.0)

## Instalación Rápida
1. Clona este repositorio.
2. Descargar el css de la página oficial https://www.adminer.org/en/
3. Ejemplo: https://raw.githubusercontent.com/arcs-/Adminer-Material-Theme/master/adminer.css
2. docker compose up -d