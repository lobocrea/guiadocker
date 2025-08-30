# Docker Setup para React + Vite

## Producción

Para construir y ejecutar en producción:

```bash
# Construir y ejecutar
docker-compose up --build

# Solo ejecutar (si ya está construido)
docker-compose up

# Ejecutar en background
docker-compose up -d
```

La aplicación estará disponible en: http://localhost:3000

## Comandos útiles

```bash
# Ver logs
docker-compose logs -f

# Parar servicios
docker-compose down

# Limpiar imágenes y contenedores
docker-compose down --rmi all --volumes --remove-orphans
```

## Estructura

- `Dockerfile` - Para producción (multi-stage build con nginx)
- `docker-compose.yml` - Para producción
- `.dockerignore` - Archivos excluidos del build
