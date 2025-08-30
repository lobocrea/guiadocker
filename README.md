# Guía Sencilla de Docker

## ¿Qué es Docker?

Docker es una plataforma que permite empaquetar aplicaciones y sus dependencias en contenedores ligeros y portables. Piensa en un contenedor como una "caja" que contiene todo lo necesario para que tu aplicación funcione.

## Conceptos Básicos

- **Imagen**: Plantilla de solo lectura que contiene el código, librerías y dependencias
- **Contenedor**: Instancia ejecutable de una imagen
- **Dockerfile**: Archivo de texto con instrucciones para crear una imagen
- **docker-compose.yml**: Archivo para definir y ejecutar aplicaciones multi-contenedor

---

## Dockerfile

### Estructura Básica

```dockerfile
# Imagen base
FROM ubuntu:20.04

# Información del mantenedor
LABEL maintainer="tu-email@example.com"

# Directorio de trabajo
WORKDIR /app

# Copiar archivos
COPY . /app

# Instalar dependencias
RUN apt-get update && apt-get install -y python3

# Puerto que expone la aplicación
EXPOSE 8080

# Comando por defecto
CMD ["python3", "app.py"]
```

### Instrucciones Principales

| Instrucción | Descripción | Ejemplo |
|-------------|-------------|---------|
| `FROM` | Imagen base | `FROM node:18` |
| `WORKDIR` | Directorio de trabajo | `WORKDIR /app` |
| `COPY` | Copia archivos del host al contenedor | `COPY package.json .` |
| `ADD` | Similar a COPY pero puede descomprimir | `ADD archivo.tar.gz /app` |
| `RUN` | Ejecuta comandos durante la construcción | `RUN npm install` |
| `CMD` | Comando por defecto al ejecutar | `CMD ["node", "server.js"]` |
| `ENTRYPOINT` | Punto de entrada siempre ejecutado | `ENTRYPOINT ["python"]` |
| `EXPOSE` | Puerto que expone | `EXPOSE 3000` |
| `ENV` | Variables de entorno | `ENV NODE_ENV=production` |
| `VOLUME` | Punto de montaje | `VOLUME ["/data"]` |

### Ejemplo Práctico - Aplicación Node.js

```dockerfile
# Usar imagen oficial de Node.js
FROM node:18-alpine

# Establecer directorio de trabajo
WORKDIR /usr/src/app

# Copiar package.json y package-lock.json
COPY package*.json ./

# Instalar dependencias
RUN npm ci --only=production

# Copiar código de la aplicación
COPY . .

# Crear usuario no-root
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

# Cambiar propietario de archivos
RUN chown -R nextjs:nodejs /usr/src/app
USER nextjs

# Exponer puerto
EXPOSE 3000

# Comando de inicio
CMD ["npm", "start"]
```

---

## docker-compose.yml

### Estructura Básica

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - database

  database:
    image: postgres:13
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Secciones Principales

#### Services
Define los contenedores de tu aplicación:

```yaml
services:
  nombre-servicio:
    image: nginx:alpine           # Imagen a usar
    build: ./directorio          # O construir desde Dockerfile
    ports:
      - "8080:80"               # Puerto host:contenedor
    environment:
      - VAR=valor               # Variables de entorno
    volumes:
      - ./data:/app/data        # Volúmenes host:contenedor
    depends_on:
      - otro-servicio           # Dependencias
    networks:
      - mi-red                  # Redes personalizadas
```

#### Volumes
Para persistir datos:

```yaml
volumes:
  mi_volumen:                   # Volumen gestionado por Docker
  otro_volumen:
    driver: local               # Driver específico
```

#### Networks
Para comunicación entre contenedores:

```yaml
networks:
  mi-red:
    driver: bridge
```

### Ejemplo Completo - Aplicación Web con Base de Datos

```yaml
version: '3.8'

services:
  # Aplicación web
  web:
    build: 
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/myapp
      - NODE_ENV=production
    depends_on:
      - db
      - redis
    volumes:
      - ./uploads:/app/uploads
    networks:
      - app-network

  # Base de datos PostgreSQL
  db:
    image: postgres:13-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network

  # Cache Redis
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - app-network

  # Proxy reverso
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - web
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

---

## Mejores Prácticas

### Para Dockerfile

#### ✅ Buenas Prácticas

1. **Usar imágenes base oficiales y ligeras**
   ```dockerfile
   FROM node:18-alpine  # Alpine es más ligero
   ```

2. **Aprovechar el cache de capas**
   ```dockerfile
   # Copiar dependencias primero
   COPY package*.json ./
   RUN npm install
   # Luego copiar código
   COPY . .
   ```

3. **Crear usuario no-root**
   ```dockerfile
   RUN adduser -D -s /bin/sh appuser
   USER appuser
   ```

4. **Multi-stage builds para optimizar tamaño**
   ```dockerfile
   # Etapa de construcción
   FROM node:18 AS builder
   COPY . .
   RUN npm install && npm run build

   # Etapa de producción
   FROM node:18-alpine
   COPY --from=builder /app/dist ./dist
   ```

5. **Minimizar capas combinando comandos**
   ```dockerfile
   RUN apt-get update && \
       apt-get install -y curl wget && \
       apt-get clean && \
       rm -rf /var/lib/apt/lists/*
   ```

#### ❌ Evitar

- No usar `FROM ubuntu` sin versión específica
- No instalar paquetes innecesarios
- No ejecutar como root en producción
- No copiar archivos sensibles (usar .dockerignore)

### Para docker-compose.yml

#### ✅ Buenas Prácticas

1. **Usar variables de entorno**
   ```yaml
   # En .env
   DB_PASSWORD=mi_password_seguro
   
   # En docker-compose.yml
   environment:
     - POSTGRES_PASSWORD=${DB_PASSWORD}
   ```

2. **Definir health checks**
   ```yaml
   healthcheck:
     test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
     interval: 30s
     timeout: 10s
     retries: 3
   ```

3. **Usar restart policies**
   ```yaml
   restart: unless-stopped
   ```

4. **Configurar límites de recursos**
   ```yaml
   deploy:
     resources:
       limits:
         memory: 512M
         cpus: '0.5'
   ```

#### ❌ Evitar

- No usar `latest` como tag en producción
- No exponer puertos innecesarios
- No hardcodear passwords en el archivo
- No mezclar servicios de desarrollo y producción

---

## Comandos Útiles

### Básicos
```bash
# Construir imagen
docker build -t mi-app .

# Ejecutar contenedor
docker run -p 3000:3000 mi-app

# Listar contenedores
docker ps

# Ver logs
docker logs nombre-contenedor

# Entrar al contenedor
docker exec -it nombre-contenedor /bin/bash
```

### Docker Compose
```bash
# Levantar servicios
docker-compose up -d

# Ver logs
docker-compose logs -f

# Parar servicios
docker-compose down

# Reconstruir servicios
docker-compose up --build

# Ejecutar comando en servicio
docker-compose exec web bash
```

---

## Archivo .dockerignore

Crea un `.dockerignore` para excluir archivos innecesarios:

```
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.nyc_output
coverage
.nyc_output
```

---

## Ejemplo de Proyecto Completo

### Estructura del proyecto
```
mi-proyecto/
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .env
├── app.js
└── package.json
```

### .env
```
NODE_ENV=development
DB_HOST=db
DB_USER=myuser
DB_PASSWORD=mypassword
DB_NAME=myapp
```

### Dockerfile
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY . .

RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001 && \
    chown -R nextjs:nodejs /app

USER nextjs

EXPOSE 3000

CMD ["npm", "start"]
```

### docker-compose.yml
```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=${NODE_ENV}
      - DB_HOST=${DB_HOST}
    depends_on:
      - db
    volumes:
      - .:/app
      - /app/node_modules

  db:
    image: postgres:13-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

---

## Tips de Desarrollo

1. **Desarrollo vs Producción**: Usa docker-compose.override.yml para configuraciones específicas de desarrollo

2. **Debugging**: Monta tu código como volumen para desarrollo:
   ```yaml
   volumes:
     - .:/app
     - /app/node_modules  # Evita sobreescribir node_modules
   ```

3. **Variables de entorno**: Siempre usa archivos .env para datos sensibles

4. **Logs**: Configura logging drivers apropiados para producción

5. **Seguridad**: 
   - No ejecutes como root
   - Usa imágenes oficiales
   - Mantén imágenes actualizadas
   - Escanea vulnerabilidades

Esta guía te da las bases para empezar con Docker. ¡Practica con proyectos pequeños y ve escalando la complejidad gradualmente!