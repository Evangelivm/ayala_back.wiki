# Wiki del Proyecto Ayala

Bienvenido a la documentación completa del Sistema Ayala - Sistema integral de gestión de proyectos de construcción, maquinarias y facturación electrónica.

## Descripción General

El proyecto Ayala está compuesto por dos aplicaciones principales:
- **ayala_back**: Backend en NestJS con Prisma ORM
- **ayala_front**: Frontend en Next.js 15 con React 19

### Tecnologías Principales

**Backend:**
- NestJS 11.1.6
- Prisma 6.19.0 (ORM)
- MySQL 8.0+ (3 schemas)
- Kafka (mensajería asíncrona)
- TypeScript 5.7

**Frontend:**
- Next.js 15.1.11
- React 19.1.0
- TypeScript 5
- Tailwind CSS 4
- Radix UI

## Índice de Documentación

### Base de Datos
- [[Base-de-Datos]] - Esquema completo con 128 tablas, relaciones y campos detallados

### Backend
- [[Estructura-Backend]] - Estructura de directorios y organización del código
- [[Modulos-Backend]] - Documentación de todos los módulos (GRE, Factura, Programación, etc.)
- [[APIs-y-Endpoints]] - Lista completa de endpoints disponibles

### Frontend
- [[Estructura-Frontend]] - Estructura del proyecto frontend
- [[Componentes-Frontend]] - Componentes principales y especializados
- [[Paginas-y-Rutas]] - Todas las páginas disponibles y sus funcionalidades

### Integraciones
- [[Integraciones]] - Nubefact, Dropbox, Kafka, SUNAT

### Procesos de Negocio
- [[Flujos-de-Negocio]] - Flujos principales (GRE, Facturas, Reportes, Aprobaciones)

### Configuración
- [[Configuracion]] - Variables de entorno, Docker, deployment

### Guías de Referencia Rápida
- [[Tablas-por-Modulo]] - Mapa de qué módulo usa qué tabla
- [[Relaciones-Principales]] - Diagrama de relaciones entre entidades principales
- [[Estados-y-Flujos]] - Estados de documentos y transiciones

## Inicio Rápido

### Clonar y Configurar

```bash
# Backend
cd ayala_back
npm install
cp .env.example .env
# Editar .env con tus credenciales
npx prisma generate
npm run start:dev

# Frontend
cd ayala_front
npm install
cp .env.example .env
# Editar NEXT_PUBLIC_API_URL
npm run dev
```

### URLs de Desarrollo
- Backend: http://localhost:3001
- Frontend: http://localhost:3000

## Preguntas Frecuentes

### ¿Qué tabla está asociada con...?
Consulta [[Tablas-por-Modulo]] para ver el mapa completo de módulos y tablas.

### ¿Cómo funcionan las Guías de Remisión?
Ver [[Flujos-de-Negocio#gre]] para el flujo completo desde creación hasta completado.

### ¿Qué campos tiene la tabla X?
Busca en [[Base-de-Datos]] la tabla específica con todos sus campos.

### ¿Qué endpoints existen para Y?
Consulta [[APIs-y-Endpoints]] con la lista completa organizada por módulo.

## Información de Contacto

- Repositorio Backend: https://github.com/Evangelivm/ayala_back
- Repositorio Frontend: (pendiente)

---

**Última actualización**: 2025-12-18
**Versión del sistema**: 3.0.0
