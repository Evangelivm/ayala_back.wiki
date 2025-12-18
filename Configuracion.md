# Configuración - Variables de Entorno y Deployment

## Variables de Entorno (.env)

### Base de Datos

```env
# Schema Principal (GRE, Facturas, Proyectos)
DATABASE_URL="mysql://root:XXXperu2020XXX.@161.132.54.103:3306/ayala2025"

# Schema Secundario (Kardex Combustible)
DATABASE_URL_SECOND="mysql://root:XXXperu2020XXX.@161.132.54.103:3306/fuel_kardex_system"

# Schema Terciario (Inventarios)
DATABASE_URL_THIRD="mysql://root:XXXperu2020XXX.@161.132.54.103:3306/inventariosayala2025"
```

### Servidor y Frontend

```env
# Puerto del servidor NestJS
PORT=3001

# URL del frontend (para CORS)
FRONTEND_URL="http://localhost:3000"

# Entorno
NODE_ENV=development  # development | production
```

### NUBEFACT API

#### Producción (RUC para Guías de Remisión)

```env
NUBEFACT_API_URL="https://api.nubefact.com/api/v1/95267f88-51f0-4d9d-bbc5-afda969e3005"
NUBEFACT_CONSULTAR_URL="https://api.nubefact.com/api/v1/95267f88-51f0-4d9d-bbc5-afda969e3005"
NUBEFACT_TOKEN="756af1346b594cd18d2814efd56b16d25a445b5ce8bb4cc1a3cf319b4a35dd63"
```

#### Desarrollo (RUC para Facturas)

```env
NUBEFACT_API_URL_2="https://api.nubefact.com/api/v1/5dd48d51-b1ee-4fa1-b865-7904dadf6cd9"
NUBEFACT_CONSULTAR_URL_2="https://api.nubefact.com/api/v1/5dd48d51-b1ee-4fa1-b865-7904dadf6cd9"
NUBEFACT_TOKEN_2="beb88d0d22d442cf81f5158730d25195b7466aa5a85543a6b5d464fd9ed2f269"
```

### Kafka

```env
KAFKA_URL=161.132.54.103:9092
```

### Dropbox

#### Opción 1: Con Refresh Token (Recomendado)

```env
DROPBOX_APP_KEY="kah385bksv0g6ic"
DROPBOX_APP_SECRET="nfnb1tlpkwkbsfk"
DROPBOX_REFRESH_TOKEN="-9r22Tr8vXwAAAAAAAAAAXVeRm3mnIO5HuuIU8Nm13OA0TtkrxW1cIeEx1jv3rrF"
DROPBOX_ROOT_FOLDER="/SISTEMCPE/ayala-ordenes"
```

#### Opción 2: Con Access Token (Expira en 4 horas)

```env
DROPBOX_ACCESS_TOKEN="tu_access_token_temporal"
DROPBOX_ROOT_FOLDER="/SISTEMCPE/ayala-ordenes"
```

**Nota**: El refresh token permite obtener automáticamente nuevos access tokens sin intervención manual.

---

## Archivo .env.example

```env
# Base de Datos
DATABASE_URL="mysql://usuario:password@host:3306/ayala2025"
DATABASE_URL_SECOND="mysql://usuario:password@host:3306/fuel_kardex_system"
DATABASE_URL_THIRD="mysql://usuario:password@host:3306/inventariosayala2025"

# Servidor
PORT=3001
FRONTEND_URL="http://localhost:3000"
NODE_ENV=development

# NUBEFACT API (Producción)
NUBEFACT_API_URL="https://api.nubefact.com/api/v1/TU_ID_PRODUCCION"
NUBEFACT_CONSULTAR_URL="https://api.nubefact.com/api/v1/TU_ID_PRODUCCION"
NUBEFACT_TOKEN="TU_TOKEN_PRODUCCION"

# NUBEFACT API (Desarrollo)
NUBEFACT_API_URL_2="https://api.nubefact.com/api/v1/TU_ID_DESARROLLO"
NUBEFACT_CONSULTAR_URL_2="https://api.nubefact.com/api/v1/TU_ID_DESARROLLO"
NUBEFACT_TOKEN_2="TU_TOKEN_DESARROLLO"

# Kafka
KAFKA_URL=localhost:9092

# Dropbox
DROPBOX_APP_KEY="TU_APP_KEY"
DROPBOX_APP_SECRET="TU_APP_SECRET"
DROPBOX_REFRESH_TOKEN="TU_REFRESH_TOKEN"
DROPBOX_ROOT_FOLDER="/SISTEMCPE/ayala-ordenes"
```

---

## Configuración de NestJS (nest-cli.json)

```json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "deleteOutDir": true,
    "plugins": [
      {
        "name": "@nestjs/swagger",
        "options": {
          "classValidatorShim": false,
          "introspectComments": true
        }
      }
    ]
  }
}
```

---

## Configuración de TypeScript (tsconfig.json)

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "declaration": true,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "allowSyntheticDefaultImports": true,
    "target": "ES2020",
    "sourceMap": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "skipLibCheck": true,
    "strictNullChecks": false,
    "noImplicitAny": false,
    "strictBindCallApply": false,
    "forceConsistentCasingInFileNames": false,
    "noFallthroughCasesInSwitch": false,
    "esModuleInterop": true
  }
}
```

---

## Configuración de Prisma

### Ubicación
- `prisma/schema.prisma` - Schema principal (ayala2025)
- `prisma_second/schema.prisma` - Schema secundario (fuel_kardex_system)
- `prisma_third/schema.prisma` - Schema terciario (inventariosayala2025)

### Generación de Clientes

```bash
# Generar cliente principal
npx prisma generate

# Generar cliente secundario
npx prisma generate --schema=./prisma_second/schema.prisma

# Generar cliente terciario
npx prisma generate --schema=./prisma_third/schema.prisma
```

### Migraciones

```bash
# Crear migración
npx prisma migrate dev --name nombre_migracion

# Aplicar migraciones en producción
npx prisma migrate deploy

# Ver estado de migraciones
npx prisma migrate status
```

---

## Docker y Docker Compose

### Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

RUN npx prisma generate
RUN npm run build

EXPOSE 3001

CMD ["npm", "run", "start:prod"]
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3001:3001"
    environment:
      - NODE_ENV=production
    env_file:
      - .env
    depends_on:
      - mysql
      - kafka

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: ayala2025
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  kafka:
    image: confluentinc/cp-kafka:latest
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    ports:
      - "9092:9092"
    depends_on:
      - zookeeper

  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
    ports:
      - "2181:2181"

volumes:
  mysql_data:
```

---

## Scripts de package.json

```json
{
  "scripts": {
    "build": "nest build",
    "format": "prettier --write \"src/**/*.ts\" \"test/**/*.ts\"",
    "start": "nest start",
    "start:dev": "nest start --watch",
    "start:debug": "nest start --debug --watch",
    "start:prod": "node dist/main",
    "lint": "eslint \"{src,apps,libs,test}/**/*.ts\" --fix",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:debug": "node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand",
    "test:e2e": "jest --config ./test/jest-e2e.json",
    "prisma:generate": "npx prisma generate && npx prisma generate --schema=./prisma_second/schema.prisma && npx prisma generate --schema=./prisma_third/schema.prisma"
  }
}
```

---

## Configuración de CORS

### Archivo: src/main.ts

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Habilitar CORS
  app.enableCors({
    origin: process.env.FRONTEND_URL || 'http://localhost:3000',
    credentials: true,
  });

  await app.listen(process.env.PORT || 3001);
}
```

---

## Configuración de Logging (Winston)

### Ubicación: src/utils/logger.module.ts

```typescript
WinstonModule.forRoot({
  transports: [
    // Consola
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        winston.format.simple()
      ),
    }),
    // Archivo con rotación diaria
    new winston.transports.DailyRotateFile({
      filename: 'logs/application-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '14d',
    }),
  ],
})
```

### Logs generados
- `logs/application-2025-01-22.log`
- Rotación diaria
- Máximo 14 días de retención
- Máximo 20MB por archivo

---

## Configuración de Kafka

### Archivo: src/kafka/kafka.service.ts

```typescript
{
  brokers: [process.env.KAFKA_URL],
  clientId: 'ayala-backend',
  connectionTimeout: 10000,
  requestTimeout: 30000,
  retry: {
    retries: 10,
    initialRetryTime: 300,
    factor: 2,
  },
}
```

### Topics utilizados
- `gre-requests` - Solicitudes de GRE
- `gre-processing` - Procesamiento de GRE
- `factura-requests` - Solicitudes de facturas
- `factura-processing` - Procesamiento de facturas

---

## Obtener Refresh Token de Dropbox

### Script: scripts/get-dropbox-token.ts

```bash
# Ejecutar script
npx ts-node scripts/get-dropbox-token.ts

# Seguir instrucciones en consola:
# 1. Abrir URL en navegador
# 2. Autorizar aplicación
# 3. Copiar código de autorización
# 4. Pegar en terminal
# 5. Obtener refresh_token

# Copiar refresh_token al archivo .env
```

---

## Deployment en Producción

### 1. Preparación

```bash
# Clonar repositorio
git clone https://github.com/Evangelivm/ayala_back.git
cd ayala_back

# Instalar dependencias
npm install

# Copiar .env
cp .env.example .env
# Editar .env con credenciales de producción

# Generar clientes Prisma
npm run prisma:generate
```

### 2. Build

```bash
# Compilar proyecto
npm run build

# Verificar dist/
ls dist/
```

### 3. Iniciar Servidor

```bash
# Modo producción
npm run start:prod

# O con PM2 (recomendado)
npm install -g pm2
pm2 start dist/main.js --name ayala-backend
pm2 save
pm2 startup
```

### 4. Verificar

```bash
# Health check
curl http://localhost:3001

# Respuesta esperada:
# { "message": "API is running", "version": "3.0.0" }
```

---

## Configuración de Nginx (Proxy Reverso)

```nginx
server {
    listen 80;
    server_name api.ayala.com;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # WebSocket support
    location /socket.io/ {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

---

## Configuración de SSL con Let's Encrypt

```bash
# Instalar Certbot
sudo apt install certbot python3-certbot-nginx

# Obtener certificado
sudo certbot --nginx -d api.ayala.com

# Renovación automática (ya configurada por defecto)
sudo certbot renew --dry-run
```

---

## Monitoreo y Logs en Producción

### Ver logs de PM2

```bash
# Logs en tiempo real
pm2 logs ayala-backend

# Últimas 100 líneas
pm2 logs ayala-backend --lines 100

# Logs de error
pm2 logs ayala-backend --err
```

### Ver logs de Winston

```bash
# Logs del día actual
tail -f logs/application-$(date +%Y-%m-%d).log

# Buscar errores
grep "error" logs/application-*.log
```

---

## Backup de Base de Datos

```bash
# Backup de schema principal
mysqldump -u root -p ayala2025 > backup_ayala2025_$(date +%Y%m%d).sql

# Backup de todos los schemas
mysqldump -u root -p --databases ayala2025 fuel_kardex_system inventariosayala2025 > backup_completo_$(date +%Y%m%d).sql

# Restaurar backup
mysql -u root -p ayala2025 < backup_ayala2025_20250122.sql
```

---

## Mantenimiento

### Limpiar logs antiguos

```bash
# Eliminar logs mayores a 30 días
find logs/ -name "*.log" -mtime +30 -delete
```

### Reiniciar servicios

```bash
# Reiniciar backend
pm2 restart ayala-backend

# Reiniciar MySQL
sudo systemctl restart mysql

# Reiniciar Kafka
docker-compose restart kafka
```

---

## Troubleshooting

### Problema: Error de conexión a MySQL

```bash
# Verificar que MySQL está corriendo
sudo systemctl status mysql

# Verificar credenciales en .env
cat .env | grep DATABASE_URL

# Probar conexión manual
mysql -h 161.132.54.103 -u root -p ayala2025
```

### Problema: Error de conexión a Kafka

```bash
# Verificar que Kafka está corriendo
docker ps | grep kafka

# Verificar conectividad
telnet 161.132.54.103 9092

# Ver logs de Kafka
docker logs <kafka-container-id>
```

### Problema: GRE/Facturas no se procesan

```bash
# Verificar que los servicios de detector están corriendo
# Ver logs:
pm2 logs ayala-backend | grep "Detector"

# Verificar que Kafka está consumiendo mensajes
# Ver logs:
pm2 logs ayala-backend | grep "Consumer"

# Forzar detección manual
curl -X POST http://localhost:3001/gre/force-detection
curl -X POST http://localhost:3001/factura/detector/force
```

---

**Última actualización**: 2025-12-18
