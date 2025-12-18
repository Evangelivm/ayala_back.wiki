# APIs y Endpoints - Documentación Completa

Base URL: `http://localhost:3001` (desarrollo) o `http://161.132.54.103:3001` (producción)

---

## Módulo GRE (Gu

ías de Remisión Electrónica)

### Endpoints Principales

```
GET    /gre/status
```
**Descripción**: Estado general del sistema GRE
**Respuesta**: { running: boolean, pendingCount: number, processingCount: number }

```
GET    /gre/stats
```
**Descripción**: Estadísticas detalladas del sistema GRE
**Respuesta**: Estadísticas completas (total, pendientes, procesando, completadas, fallidas)

```
GET    /gre/health
```
**Descripción**: Health check del servicio

```
POST   /gre/force-detection
```
**Descripción**: Forzar detección inmediata de GRE pendientes
**Respuesta**: { detected: number }

```
POST   /gre/retry-failed
```
**Descripción**: Reintentar todas las GRE fallidas
**Respuesta**: { retriedCount: number }

```
GET    /gre/polling/:recordId
```
**Descripción**: Estado de polling de una GRE específica
**Parámetros**: recordId (id_guia)

```
POST   /gre/polling/:recordId/force-check
```
**Descripción**: Verificación forzada de polling
**Parámetros**: recordId (id_guia)

```
POST   /gre/polling/cleanup
```
**Descripción**: Limpiar tasks huérfanas de polling

```
POST   /gre/config/polling
```
**Descripción**: Actualizar configuración de polling
**Body**: { interval?: number, maxAttempts?: number }

```
GET    /gre/debug/:id
```
**Descripción**: Debug detallado de un registro GRE
**Parámetros**: id (id_guia)

```
GET    /gre/version
```
**Descripción**: Información de versión del módulo GRE

### Endpoints de Testing

```
POST   /gre/test/remitente
```
**Descripción**: Crear GRE Remitente de prueba (tipo_de_comprobante=7)
**Body**: { transportePrivado?: boolean } (default: false)
**Respuesta**: { success: true, id_guia, identificador }

```
POST   /gre/test/transportista
```
**Descripción**: Crear GRE Transportista de prueba (tipo_de_comprobante=8)
**Respuesta**: { success: true, id_guia, identificador }

```
GET    /gre/test/info
```
**Descripción**: Información de endpoints de prueba

### Endpoints CRUD Local

```
GET    /gre-crud
```
**Descripción**: Listar guías con filtros
**Query params**: fecha?, proyecto?, estado_gre?

```
GET    /gre-crud/:id
```
**Descripción**: Obtener guía por ID
**Parámetros**: id (id_guia)

```
GET    /gre-crud/numero/ultimo
```
**Descripción**: Obtener último número de guía por serie
**Query params**: serie (T001, V001, etc.)

```
POST   /gre-crud
```
**Descripción**: Crear guía manualmente
**Body**: CreateGreDto

```
PUT    /gre-crud/:id
```
**Descripción**: Actualizar guía
**Parámetros**: id (id_guia)
**Body**: UpdateGreDto

```
DELETE /gre-crud/:id
```
**Descripción**: Eliminar guía
**Parámetros**: id (id_guia)

---

## Módulo Factura

### Endpoints Principales

```
GET    /factura/health
```
**Descripción**: Health check del servicio de factura

```
GET    /factura/status
```
**Descripción**: Estado general del sistema de facturación

```
GET    /factura/stats
```
**Descripción**: Estadísticas completas de facturas

```
GET    /factura/polling/stats
```
**Descripción**: Estadísticas de polling de facturas

```
POST   /factura/polling/force-check/:id
```
**Descripción**: Verificación forzada de polling
**Parámetros**: id (id_factura)

```
POST   /factura/polling/stop/:id
```
**Descripción**: Detener polling de una factura
**Parámetros**: id (id_factura)

```
POST   /factura/detector/force/:id
```
**Descripción**: Forzar detección de una factura específica
**Parámetros**: id (id_factura)

```
GET    /factura/detector/stats
```
**Descripción**: Estadísticas del detector de facturas

```
POST   /factura/reset/:id
```
**Descripción**: Resetear factura fallida para reintentar
**Parámetros**: id (id_factura)

```
POST   /factura/retry-failed
```
**Descripción**: Reintentar todas las facturas fallidas

```
GET    /factura/polling/:id
```
**Descripción**: Información de polling de factura específica
**Parámetros**: id (id_factura)

```
POST   /factura/polling/cleanup
```
**Descripción**: Limpiar tasks huérfanas

```
GET    /factura/debug/:id
```
**Descripción**: Debug detallado de factura
**Parámetros**: id (id_factura)

### Endpoints de Testing

```
POST   /factura/test/create
```
**Descripción**: Crear factura de prueba genérica

```
POST   /factura/test/factura
```
**Descripción**: Crear factura tipo 1 (Factura)

```
POST   /factura/test/boleta
```
**Descripción**: Crear boleta tipo 2 (Boleta)

```
POST   /factura/test/nota-credito
```
**Descripción**: Crear nota de crédito tipo 3

```
POST   /factura/test/nota-debito
```
**Descripción**: Crear nota de débito tipo 4

```
GET    /factura/test/sample
```
**Descripción**: Obtener factura de ejemplo

```
POST   /factura/test/flow/:id
```
**Descripción**: Probar flujo completo de facturación
**Parámetros**: id (id_factura)

```
POST   /factura/test/validate
```
**Descripción**: Validar estructura de factura
**Body**: FacturaDto

---

## Módulo Programación

### Endpoints Programación

```
POST   /programacion
```
**Descripción**: Crear batch de hasta 100 registros de programación
**Body**: CreateProgramacionDto (array de datos)

```
GET    /programacion
```
**Descripción**: Listar todas las programaciones

```
GET    /programacion/:id
```
**Descripción**: Obtener programación por ID
**Parámetros**: id (id_prog_tecnica)

```
PATCH  /programacion/tecnica/:id
```
**Descripción**: Actualizar datos técnicos de programación
**Parámetros**: id (id_prog_tecnica)
**Body**: UpdateProgramacionTecnicaDto

```
DELETE /programacion/:id
```
**Descripción**: Eliminar programación
**Parámetros**: id (id_prog_tecnica)

### Endpoints Programación Técnica

```
GET    /programacion/tecnica
```
**Descripción**: Listar programación técnica

```
GET    /programacion/tecnica/:id
```
**Descripción**: Obtener programación técnica por ID
**Parámetros**: id (id_prog_tecnica)

```
GET    /programacion/tecnica/con-guia
```
**Descripción**: Obtener identificadores de programaciones con guía generada

```
GET    /programacion/tecnica/recien-completados
```
**Descripción**: Obtener programaciones completadas en los últimos N segundos
**Query params**: segundos (default: 30)

```
POST   /programacion/combinar-pdfs
```
**Descripción**: Combinar múltiples PDFs de guías en uno solo
**Body**: { pdfUrls: string[] }
**Respuesta**: Base64 del PDF combinado

---

## Módulo Proyectos y Estructura

### Proyectos

```
GET    /proyectos
```
**Descripción**: Listar todos los proyectos con jerarquía completa

```
GET    /proyectos/:id
```
**Descripción**: Obtener proyecto por ID
**Parámetros**: id (id_proyecto)

```
POST   /proyectos
```
**Descripción**: Crear proyecto
**Body**: CreateProyectoDto

```
PUT    /proyectos/:id
```
**Descripción**: Actualizar proyecto
**Parámetros**: id (id_proyecto)
**Body**: UpdateProyectoDto

```
DELETE /proyectos/:id
```
**Descripción**: Eliminar proyecto
**Parámetros**: id (id_proyecto)

### Etapas

```
GET    /etapas
```
**Descripción**: Listar todas las etapas

```
GET    /etapas/:id
```
**Descripción**: Obtener etapa por ID

```
GET    /etapas/proyecto/:idProyecto
```
**Descripción**: Listar etapas de un proyecto
**Parámetros**: idProyecto

```
POST   /etapas
```
**Descripción**: Crear etapa
**Body**: CreateEtapaDto

```
PUT    /etapas/:id
```
**Descripción**: Actualizar etapa

```
DELETE /etapas/:id
```
**Descripción**: Eliminar etapa

### Sectores

```
GET    /sectores
GET    /sectores/:id
GET    /sectores/etapa/:idEtapa
POST   /sectores
PUT    /sectores/:id
DELETE /sectores/:id
```

### Frentes

```
GET    /frentes
GET    /frentes/:id
GET    /frentes/sector/:idSector
POST   /frentes
PUT    /frentes/:id
DELETE /frentes/:id
```

### Partidas

```
GET    /partidas
GET    /partidas/:id
GET    /partidas/frente/:idFrente
POST   /partidas
PUT    /partidas/:id
DELETE /partidas/:id
```

### Subproyectos, Sub-etapas, Subsectores, Subfrentes, Subpartidas

**Misma estructura CRUD que proyectos principales**

```
GET    /subproyectos
GET    /subproyectos/:id
GET    /subproyectos/proyecto/:idProyecto
POST   /subproyectos
PUT    /subproyectos/:id
DELETE /subproyectos/:id
```

---

## Módulo Personal

```
GET    /personal
```
**Descripción**: Listar personal activo
**Query params**: cargo? (filtrar por cargo)

```
GET    /personal/:id
```
**Descripción**: Obtener personal por ID
**Parámetros**: id (id_personal)

```
POST   /personal
```
**Descripción**: Crear personal
**Body**: CreatePersonalDto

```
PUT    /personal/:id
```
**Descripción**: Actualizar personal
**Body**: UpdatePersonalDto

```
DELETE /personal/:id
```
**Descripción**: Eliminar personal (soft delete)

---

## Módulo Reportes

### Reportes de Operadores

```
GET    /reportes-operadores
```
**Descripción**: Listar reportes con filtros
**Query params**: fecha?, id_proyecto?, id_operador?

```
GET    /reportes-operadores/:id
```
**Descripción**: Obtener reporte por ID
**Parámetros**: id (id_reporte)

```
POST   /reportes-operadores
```
**Descripción**: Crear reporte (master + detail)
**Body**: CreateReporteOperadorDto

```
PATCH  /reportes-operadores/:id
```
**Descripción**: Actualizar reporte
**Body**: UpdateReporteOperadorDto

```
DELETE /reportes-operadores/:id
```
**Descripción**: Eliminar reporte (soft delete)

### Reportes de Plantilleros

```
GET    /reportes-plantilleros
GET    /reportes-plantilleros/:id
POST   /reportes-plantilleros
PATCH  /reportes-plantilleros/:id
DELETE /reportes-plantilleros/:id
```

### Viajes de Eliminación

```
GET    /viajes-eliminacion
```
**Descripción**: Listar viajes con filtros
**Query params**: fecha?, id_proyecto?

```
GET    /viajes-eliminacion/:id
```
**Descripción**: Obtener viaje por ID

```
POST   /viajes-eliminacion
```
**Descripción**: Crear viaje (master + detail + detailDetail)
**Body**: CreateViajeEliminacionDto

```
PATCH  /viajes-eliminacion/:id
```
**Descripción**: Actualizar viaje
**Body**: UpdateViajeEliminacionDto

---

## Módulo Equipos y Maquinarias

### Equipos (Catálogo)

```
GET    /equipos
```
**Descripción**: Listar equipos
**Query params**: tipo_equipo? (EXCAVADORA, CARGADOR, etc.)

```
GET    /equipos/:id
```
**Descripción**: Obtener equipo por ID

```
POST   /equipos
```
**Descripción**: Crear equipo
**Body**: CreateEquipoDto

```
PUT    /equipos/:id
```
**Descripción**: Actualizar equipo

```
DELETE /equipos/:id
```
**Descripción**: Eliminar equipo

### Maquinarias (Inventario)

```
GET    /maquinaria
```
**Descripción**: Listar maquinarias

```
GET    /maquinaria/:id
```
**Descripción**: Obtener maquinaria por ID

```
POST   /maquinaria
```
**Descripción**: Crear maquinaria
**Body**: CreateMaquinariaDto

```
PUT    /maquinaria/:id
```
**Descripción**: Actualizar maquinaria

---

## Módulo Camiones

```
GET    /camiones
```
**Descripción**: Listar camiones activos

```
GET    /camiones/:id
```
**Descripción**: Obtener camión por ID

```
GET    /camiones/placa/:placa
```
**Descripción**: Buscar camión por placa
**Parámetros**: placa

```
POST   /camiones
```
**Descripción**: Crear camión
**Body**: CreateCamionDto

```
PUT    /camiones/:id
```
**Descripción**: Actualizar camión

```
DELETE /camiones/:id
```
**Descripción**: Eliminar camión

---

## Módulo Empresas

```
GET    /empresas
```
**Descripción**: Listar empresas

```
GET    /empresas/:id
```
**Descripción**: Obtener empresa por ID

```
GET    /empresas/documento/:numeroDocumento
```
**Descripción**: Buscar empresa por número de documento
**Parámetros**: numeroDocumento (RUC, DNI)

```
POST   /empresas
```
**Descripción**: Crear empresa
**Body**: CreateEmpresaDto

```
PUT    /empresas/:id
```
**Descripción**: Actualizar empresa

```
DELETE /empresas/:id
```
**Descripción**: Eliminar empresa

---

## Módulo Proveedores

```
GET    /proveedores
POST   /proveedores
PUT    /proveedores/:id
DELETE /proveedores/:id
```

---

## Módulo Dashboard

```
GET    /dashboard/metricas
```
**Descripción**: Métricas generales del sistema
**Respuesta**: { totalProyectos, totalReportes, totalFacturas, etc. }

```
GET    /dashboard/estadisticas
```
**Descripción**: Estadísticas detalladas del sistema

---

## Módulo Órdenes de Compra

```
GET    /ordenes-compra
```
**Descripción**: Listar órdenes de compra
**Query params**: estado?, fecha_inicio?, fecha_fin?

```
POST   /ordenes-compra
```
**Descripción**: Crear orden de compra
**Body**: CreateOrdenCompraDto

```
PUT    /ordenes-compra/:id
```
**Descripción**: Actualizar orden

```
DELETE /ordenes-compra/:id
```
**Descripción**: Eliminar orden

```
PATCH  /ordenes-compra/:id/aprobar-contabilidad
```
**Descripción**: Aprobar orden en contabilidad

```
PATCH  /ordenes-compra/:id/aprobar-administrador
```
**Descripción**: Aprobar orden en administración

```
PATCH  /ordenes-compra/:id/aprobar-jefe-proyecto
```
**Descripción**: Aprobar orden por jefe de proyecto

```
PATCH  /ordenes-compra/:id/transferir
```
**Descripción**: Transferir orden (gerencia)

```
PATCH  /ordenes-compra/:id/pagar
```
**Descripción**: Marcar orden como pagada

```
POST   /ordenes-compra/:id/upload
```
**Descripción**: Subir archivo adjunto
**Body**: FormData con archivo

```
GET    /ordenes-compra/siguiente-numero
```
**Descripción**: Obtener siguiente número de orden

```
GET    /ordenes-compra/tipo-cambio
```
**Descripción**: Obtener tipo de cambio SUNAT

---

## Módulo Órdenes de Servicio

**Misma estructura que órdenes de compra**

```
GET    /ordenes-servicio
POST   /ordenes-servicio
PUT    /ordenes-servicio/:id
DELETE /ordenes-servicio/:id
PATCH  /ordenes-servicio/:id/aprobar-contabilidad
PATCH  /ordenes-servicio/:id/aprobar-administrador
PATCH  /ordenes-servicio/:id/aprobar-jefe-proyecto
PATCH  /ordenes-servicio/:id/transferir
PATCH  /ordenes-servicio/:id/pagar
POST   /ordenes-servicio/:id/upload
```

---

## Módulo Acarreo

```
GET    /acarreo
POST   /acarreo
PUT    /acarreo/:id
DELETE /acarreo/:id
```

---

## Módulo Items

```
GET    /items
POST   /items
PUT    /items/:id
DELETE /items/:id
```

---

## Módulo Centros de Costo

```
GET    /centros-costo
POST   /centros-costo
PUT    /centros-costo/:id
DELETE /centros-costo/:id
```

---

## Módulo Kardex PDF

```
POST   /kardex-pdf/generate
```
**Descripción**: Generar PDF de kardex
**Body**: KardexDataDto
**Respuesta**: PDF en base64

---

## Health Check General

```
GET    /
```
**Descripción**: Health check del servidor
**Respuesta**: { message: "API is running", version: "3.0.0" }

---

## Códigos de Respuesta HTTP

- **200 OK**: Operación exitosa
- **201 Created**: Recurso creado exitosamente
- **400 Bad Request**: Error en la solicitud (validación fallida)
- **404 Not Found**: Recurso no encontrado
- **500 Internal Server Error**: Error del servidor

## Formato de Respuesta de Error

```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request",
  "details": [
    {
      "field": "nombre",
      "message": "El nombre es requerido"
    }
  ]
}
```

---

## WebSocket Events

**URL**: `ws://localhost:3001` (mismo puerto que HTTP)

### Eventos Disponibles

```
ordenCompraUpdated
```
**Payload**: { id_orden, numero, estado, ... }

```
ordenServicioUpdated
```
**Payload**: { id_orden, numero, estado, ... }

```
facturaUpdated
```
**Payload**: { id_factura, numero_factura, estado_factura, ... }

```
greUpdated
```
**Payload**: { id_guia, serie, numero, estado_gre, ... }

---

## Autenticación

**Status Actual**: No implementada (planeada para v4)

**Futuro**: JWT con Bearer token

```
Authorization: Bearer <token>
```

---

## Rate Limiting

**Status Actual**: No implementado

**Recomendación**: 100 requests por minuto por IP

---

## Versionado de API

**Versión Actual**: v3.0.0

**Formato**: No hay versionado explícito en rutas (futuro: `/api/v1/...`)

---

## Tips de Uso

1. **Batch Operations**: Usa `/programacion` para crear hasta 100 registros de una vez
2. **Filtros**: La mayoría de endpoints GET soportan query params para filtrado
3. **Soft Deletes**: Los DELETE suelen ser soft deletes (marcan `activo = false`)
4. **WebSocket**: Escucha eventos de actualización para refrescar UI en tiempo real
5. **Testing**: Usa endpoints `/test/*` para crear datos de prueba rápidamente

---

**Última actualización**: 2025-12-18
