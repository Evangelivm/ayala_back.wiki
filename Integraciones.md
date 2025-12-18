# Integraciones Externas

Documentación de todas las integraciones con servicios externos.

---

## 1. NUBEFACT - Facturación Electrónica

### Descripción
NUBEFACT es un proveedor de servicios de facturación electrónica autorizado por SUNAT (Perú). El sistema Ayala utiliza su API para generar guías de remisión electrónicas y facturas.

### Configuración

#### Producción (RUC para GRE)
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

### Endpoints Utilizados

#### 1. Generar Comprobante
```http
POST https://api.nubefact.com/api/v1/{ID}/send
Authorization: Bearer {NUBEFACT_TOKEN}
Content-Type: application/json
```

**Body (ejemplo GRE Remitente)**:
```json
{
  "operacion": "generar_guia",
  "tipo_de_comprobante": 7,
  "serie": "T001",
  "numero": 1,
  "fecha_emision": "2025-01-22",
  "fecha_inicio_traslado": "2025-01-22",
  "remitente_documento_tipo": 6,
  "remitente_documento_numero": "20123456789",
  "remitente_denominacion": "EMPRESA REMITENTE SAC",
  "remitente_direccion": "AV. EJEMPLO 123",
  "destinatario_documento_tipo": 6,
  "destinatario_documento_numero": "20987654321",
  "destinatario_denominacion": "EMPRESA DESTINATARIO SAC",
  "destinatario_direccion": "JR. DESTINO 456",
  "conductor_documento_tipo": 1,
  "conductor_documento_numero": "12345678",
  "conductor_nombre": "JUAN",
  "conductor_apellidos": "PEREZ GARCIA",
  "conductor_numero_licencia": "Q12345678",
  "motivo_de_traslado": "VENTA",
  "numero_de_bultos": 10,
  "peso_total": 1000.00,
  "unidad_peso": "KG",
  "tipo_de_transporte": "02",
  "punto_partida_ubigeo": "150101",
  "punto_partida_direccion": "AV. PARTIDA 789",
  "punto_llegada_ubigeo": "150102",
  "punto_llegada_direccion": "AV. LLEGADA 012",
  "items": [
    {
      "descripcion": "MATERIAL DE CONSTRUCCION",
      "unidad": "M3",
      "cantidad": 10.00
    }
  ]
}
```

**Respuesta exitosa**:
```json
{
  "success": true,
  "numero_atencion": "20250122-001",
  "mensaje": "Guía registrada correctamente. En proceso de envío a SUNAT."
}
```

#### 2. Consultar Estado
```http
GET https://api.nubefact.com/api/v1/{ID}/consult/{serie}/{numero}
Authorization: Bearer {NUBEFACT_TOKEN}
```

**Respuesta (en proceso)**:
```json
{
  "estado_sunat": "EN_PROCESO",
  "mensaje": "Guía enviada a SUNAT. Esperando respuesta."
}
```

**Respuesta (completado)**:
```json
{
  "aceptada_por_sunat": true,
  "estado_sunat": "ACEPTADO",
  "descripcion_sunat": "La Guía de Remisión Electrónica numero T001-1, ha sido aceptada",
  "pdf_url": "https://api.nubefact.com/api/v1/.../pdf/T001-1.pdf",
  "xml_url": "https://api.nubefact.com/api/v1/.../xml/T001-1.xml",
  "cdr_url": "https://api.nubefact.com/api/v1/.../cdr/R-T001-1.xml",
  "numero_atencion": "20250122-001"
}
```

### Tipos de Comprobante

| Código | Tipo | Serie | Descripción |
|--------|------|-------|-------------|
| 1 | Factura | F001 | Factura de venta |
| 2 | Boleta | B001 | Boleta de venta |
| 3 | Nota de Crédito | FC01 | Nota de crédito |
| 4 | Nota de Débito | FD01 | Nota de débito |
| 7 | GRE Remitente | T001 | Guía de remisión - remitente |
| 8 | GRE Transportista | V001 | Guía de remisión - transportista |

### Tipos de Transporte (GRE)

| Código | Descripción | Requiere Transportista |
|--------|-------------|----------------------|
| 01 | Transporte Público | Sí |
| 02 | Transporte Privado | No |

### Códigos de Error Comunes

| Código | Descripción | Solución |
|--------|-------------|----------|
| 2000 | Datos incompletos | Verificar todos los campos obligatorios |
| 2001 | RUC no válido | Verificar número de RUC |
| 2002 | Documento duplicado | Ya existe una guía con esa serie/número |
| 2003 | UBIGEO inválido | Verificar código UBIGEO (6 dígitos) |
| 2004 | Licencia de conducir inválida | Verificar formato de licencia |

### Límites y Restricciones

- **Rate Limiting**: 100 requests por minuto
- **Timeout**: 30 segundos por request
- **Tamaño máximo**: 5 MB por documento
- **Items por guía**: Máximo 200 líneas
- **Reintentos**: Máximo 3 reintentos automáticos

---

## 2. DROPBOX - Almacenamiento en la Nube

### Descripción
Dropbox se utiliza para almacenar documentos adjuntos (PDFs de facturas, órdenes de compra, etc.).

### Configuración

#### Opción 1: Con Refresh Token (Recomendado)
```env
DROPBOX_APP_KEY="kah385bksv0g6ic"
DROPBOX_APP_SECRET="nfnb1tlpkwkbsfk"
DROPBOX_REFRESH_TOKEN="-9r22Tr8vXwAAAAAAAAAAXVeRm3mnIO5HuuIU8Nm13OA0TtkrxW1cIeEx1jv3rrF"
DROPBOX_ROOT_FOLDER="/SISTEMCPE/ayala-ordenes"
```

#### Opción 2: Con Access Token (Expira en 4 horas)
```env
DROPBOX_ACCESS_TOKEN="sl.xxx..."
DROPBOX_ROOT_FOLDER="/SISTEMCPE/ayala-ordenes"
```

### Obtener Refresh Token

```bash
# Ejecutar script
npx ts-node scripts/get-dropbox-token.ts

# 1. Se abrirá URL en navegador
# 2. Autorizar aplicación
# 3. Copiar código de autorización
# 4. Pegar en terminal
# 5. Obtener refresh_token
# 6. Copiar al .env
```

### Estructura de Carpetas

```
/SISTEMCPE/ayala-ordenes/
├── ordenes-compra/
│   ├── 2025/
│   │   ├── Enero/
│   │   │   ├── OC-2025-001.pdf
│   │   │   ├── OC-2025-002.pdf
│   │   │   └── ...
│   │   ├── Febrero/
│   │   └── ...
│   └── 2024/
└── ordenes-servicio/
    ├── 2025/
    │   ├── Enero/
    │   └── ...
    └── 2024/
```

### Funcionalidades Implementadas

#### 1. Subir Archivo
```typescript
await dropboxService.uploadFile(
  file: Buffer,
  fileName: string,
  tipoOrden: 'compra' | 'servicio'
);
```

**Proceso**:
1. Genera ruta automática: `/SISTEMCPE/ayala-ordenes/ordenes-{tipo}/{año}/{mes}/{fileName}`
2. Crea carpetas si no existen
3. Verifica si el archivo ya existe
4. Si existe, agrega sufijo: `fileName_1.pdf`, `fileName_2.pdf`, etc.
5. Sube archivo a Dropbox
6. Retorna URL pública para descarga

**Respuesta**:
```typescript
{
  success: true,
  url: 'https://www.dropbox.com/scl/fi/xxx/fileName.pdf?rlkey=xxx&dl=0',
  path: '/SISTEMCPE/ayala-ordenes/ordenes-compra/2025/Enero/fileName.pdf'
}
```

#### 2. Manejo de Nombres Duplicados

Si se intenta subir `factura-001.pdf` y ya existe:
1. Verifica `factura-001.pdf` → Existe
2. Intenta `factura-001_1.pdf` → Existe
3. Intenta `factura-001_2.pdf` → No existe
4. Sube como `factura-001_2.pdf`

### Límites y Restricciones

- **Tamaño máximo por archivo**: 150 MB (API REST)
- **Tamaño máximo por archivo**: 350 GB (upload sessions, no implementado)
- **Rate Limiting**: Ilimitado para cuentas de pago
- **Tipos de archivos**: Sin restricción (PDF, JPG, PNG, Excel, etc.)

### Seguridad

- **Refresh Token**: No expira, pero puede ser revocado
- **Access Token**: Expira en 4 horas, se renueva automáticamente con refresh token
- **Permisos**: Solo acceso a la carpeta `/SISTEMCPE/ayala-ordenes`

---

## 3. KAFKA - Mensajería Asíncrona

### Descripción
Kafka se utiliza para procesar GRE y facturas de manera asíncrona, desacoplando la creación de documentos del envío a NUBEFACT.

### Configuración

```env
KAFKA_URL=161.132.54.103:9092
```

### Topics Utilizados

| Topic | Productor | Consumidor | Propósito |
|-------|-----------|------------|-----------|
| `gre-requests` | GreProducerService | GreConsumerService | Solicitudes de generación de GRE |
| `gre-processing` | GreConsumerService | - | Procesamiento de GRE (futuro) |
| `factura-requests` | FacturaProducerService | FacturaConsumerService | Solicitudes de generación de facturas |
| `factura-processing` | FacturaConsumerService | - | Procesamiento de facturas (futuro) |

### Configuración del Cliente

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

### Estructura de Mensaje (GRE)

```json
{
  "id": "uuid-v4",
  "timestamp": "2025-01-22T10:30:00.000Z",
  "data": {
    "id_guia": 123,
    "operacion": "generar_guia",
    "tipo_de_comprobante": 7,
    "serie": "T001",
    "numero": 1,
    "remitente_documento_tipo": 6,
    "remitente_documento_numero": "20123456789",
    "remitente_denominacion": "EMPRESA SAC",
    "... (todos los campos de GRE)"
  }
}
```

### Configuración de Consumer

```typescript
{
  groupId: 'gre-consumer-group',
  sessionTimeout: 30000,
  heartbeatInterval: 3000,
  maxWaitTimeInMs: 500,
  fromBeginning: false,
}
```

### Manejo de Errores

**Reintentos automáticos**:
1. Reintento inmediato
2. Reintento en 1 segundo
3. Reintento en 2 segundos
4. Reintento en 4 segundos
5. ...hasta 10 intentos

**Si todos los reintentos fallan**:
- Marca el registro como `estado_gre = 'FALLIDO'`
- Registra error en logs
- Envía notificación (futuro)

---

## 4. SUNAT - Autoridad Tributaria

### Descripción
Integración **indirecta** a través de NUBEFACT. SUNAT es la entidad que valida y aprueba las guías de remisión electrónicas y facturas.

### Documentos que Retorna SUNAT

#### 1. XML (Comprobante Electrónico)
Contiene toda la información del comprobante en formato XML firmado digitalmente.

#### 2. CDR (Constancia de Recepción)
XML que contiene la respuesta de SUNAT indicando si el comprobante fue:
- **ACEPTADO**: El comprobante es válido
- **OBSERVADO**: El comprobante tiene observaciones pero es válido
- **RECHAZADO**: El comprobante tiene errores y no es válido

#### 3. PDF (Representación Impresa)
PDF generado por NUBEFACT con el formato visual del comprobante.

### Estados de SUNAT

| Estado | Descripción |
|--------|-------------|
| EN_PROCESO | Enviado a SUNAT, esperando respuesta |
| ACEPTADO | Aceptado por SUNAT sin observaciones |
| OBSERVADO | Aceptado con observaciones |
| RECHAZADO | Rechazado por errores |

### Códigos de Rechazo Comunes

| Código | Descripción |
|--------|-------------|
| 2324 | El dato ingresado en el tipo de documento del remitente del destinatario no cumple con el formato establecido |
| 2325 | El dato ingresado en el número de documento del destinatario no cumple con el formato establecido |
| 2326 | El UBIGEO del punto de partida no existe en la base de datos |
| 2327 | El UBIGEO del punto de llegada no existe en la base de datos |
| 2328 | La licencia de conducir no tiene el formato correcto |

### UBIGEOS (Códigos de Ubicación Geográfica)

**Formato**: 6 dígitos (DDEEPPDD)
- DD: Departamento (2 dígitos)
- EE: Provincia (2 dígitos)
- DD: Distrito (2 dígitos)

**Ejemplos**:
- `150101` - Lima, Lima, Lima
- `150102` - Lima, Lima, Ancón
- `070101` - Callao, Callao, Callao

**Fuente**: Archivo `src/lib/ubigeos-lima.ts` contiene todos los ubigeos de Lima.

---

## 5. SOCKET.IO - WebSocket en Tiempo Real

### Descripción
Socket.io se utiliza para notificar al frontend en tiempo real sobre cambios en órdenes de compra, órdenes de servicio y facturas.

### Configuración (Backend)

```typescript
@WebSocketGateway({
  cors: {
    origin: process.env.FRONTEND_URL || 'http://localhost:3000',
    credentials: true,
  },
})
export class WebsocketGateway {
  @WebSocketServer()
  server: Server;

  emitOrdenCompraUpdate(orden: any) {
    this.server.emit('ordenCompraUpdated', orden);
  }
}
```

### Configuración (Frontend)

```typescript
import { io } from 'socket.io-client';

const socket = io(BACKEND_URL, {
  transports: ['websocket', 'polling'],
  reconnection: true,
  reconnectionAttempts: Infinity,
  reconnectionDelay: 1000,
  reconnectionDelayMax: 5000,
  timeout: 20000,
});

socket.on('ordenCompraUpdated', (orden) => {
  console.log('Orden actualizada:', orden);
  // Actualizar UI
});
```

### Eventos Emitidos

| Evento | Payload | Cuándo se Emite |
|--------|---------|-----------------|
| `ordenCompraUpdated` | { id_orden, numero, estado, ... } | Al aprobar/modificar orden de compra |
| `ordenServicioUpdated` | { id_orden, numero, estado, ... } | Al aprobar/modificar orden de servicio |
| `facturaUpdated` | { id_factura, numero_factura, estado_factura, ... } | Al cambiar estado de factura |
| `greUpdated` | { id_guia, serie, numero, estado_gre, ... } | Al cambiar estado de GRE |

### Uso en el Frontend

```typescript
// Hook personalizado
const useWebSocket = (eventName: string, callback: (data: any) => void) => {
  useEffect(() => {
    socket.on(eventName, callback);
    return () => {
      socket.off(eventName, callback);
    };
  }, [eventName, callback]);
};

// Uso en componente
useWebSocket('ordenCompraUpdated', (orden) => {
  // Recargar lista de órdenes
  refreshOrdenes();
});
```

### Manejo de Reconexión

```typescript
socket.on('connect', () => {
  console.log('Conectado a WebSocket');
});

socket.on('disconnect', () => {
  console.log('Desconectado de WebSocket');
});

socket.on('reconnect', (attemptNumber) => {
  console.log('Reconectado después de', attemptNumber, 'intentos');
});
```

---

## 6. MySQL - Base de Datos

### Descripción
Aunque no es una integración "externa" en el sentido estricto, MySQL es un servicio externo alojado en un servidor remoto.

### Configuración

**Host**: `161.132.54.103`
**Puerto**: `3306`
**Usuario**: `root`
**Contraseña**: `XXXperu2020XXX.`

**Schemas**:
- `ayala2025` - Principal
- `fuel_kardex_system` - Kardex combustible
- `inventariosayala2025` - Inventarios

### Versión
MySQL 8.0+

### Características Utilizadas

- **Transacciones**: Para inserts master-detail
- **Foreign Keys**: Para integridad referencial
- **Índices**: En campos de búsqueda frecuente
- **Auto Increment**: Para IDs primarias
- **UNIQUE constraints**: Para evitar duplicados (ej: dni, placa, serie-numero)

### Backup

```bash
# Backup completo
mysqldump -h 161.132.54.103 -u root -p --databases ayala2025 fuel_kardex_system inventariosayala2025 > backup_$(date +%Y%m%d).sql

# Restaurar
mysql -h 161.132.54.103 -u root -p < backup_20250122.sql
```

---

## Resumen de Integraciones

| Servicio | Propósito | Crítico | Fallback |
|----------|-----------|---------|----------|
| NUBEFACT | Facturación electrónica | Sí | Creación manual en DB |
| SUNAT | Validación de comprobantes | Sí | NUBEFACT maneja reintentos |
| Dropbox | Almacenamiento de archivos | No | Almacenar localmente |
| Kafka | Mensajería asíncrona | Sí | Procesamiento síncrono |
| Socket.IO | Notificaciones tiempo real | No | Polling manual |
| MySQL | Base de datos | Sí | Ninguno |

---

## Diagrama de Flujo de Integraciones

```
[FRONTEND]
    ↓
    ↓ HTTP REST
    ↓
[BACKEND - NestJS]
    ↓
    ├─→ [MySQL] ← Almacenamiento principal
    │
    ├─→ [Kafka] ← Mensajería asíncrona
    │      ↓
    │      ↓ Consumer
    │      ↓
    ├─→ [NUBEFACT API] ← Facturación electrónica
    │      ↓
    │      ↓ Envía a
    │      ↓
    │   [SUNAT] ← Validación tributaria
    │      ↓
    │      ↓ Retorna PDF/XML/CDR
    │      ↓
    ├─→ [Dropbox] ← Almacenamiento de archivos
    │
    └─→ [Socket.IO] ← Notificaciones tiempo real
           ↓
           ↓ WebSocket
           ↓
       [FRONTEND]
```

---

**Última actualización**: 2025-12-18
