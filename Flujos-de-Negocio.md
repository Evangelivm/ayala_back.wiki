# Flujos de Negocio - Procesos Principales

Esta página documenta los flujos de negocio principales del sistema Ayala, mostrando cómo interactúan los diferentes módulos y tablas.

---

## Flujo 1: Guía de Remisión Electrónica (GRE)

### Descripción
Proceso automatizado para generar guías de remisión electrónicas que cumplen con los requisitos de SUNAT a través de la integración con NUBEFACT.

### Flujo Completo

```
┌─────────────────────────────────────────────────────────────┐
│ 1. CREACIÓN                                                  │
└─────────────────────────────────────────────────────────────┘
   │
   ├─ Opción A: Programación Técnica
   │  └─ POST /programacion (batch 100 registros)
   │     └─ Inserta en tabla: programacion_tecnica
   │        ├─ identificador_unico (UNIQUE)
   │        ├─ guia_serie, guia_numero, guia_operacion
   │        ├─ Datos pre-cargados (cliente, transportista, conductor)
   │        └─ estado_gre = NULL
   │
   └─ Opción B: Creación Manual
      └─ POST /gre-crud
         └─ Inserta en tabla: guia_remision
            └─ estado_gre = NULL

┌─────────────────────────────────────────────────────────────┐
│ 2. DETECCIÓN AUTOMÁTICA (Cron cada 30 segundos)             │
└─────────────────────────────────────────────────────────────┘
   │
   ├─ GreDetectorService.detectarGREsPendientes()
   │  └─ SELECT * FROM guia_remision WHERE estado_gre IS NULL
   │     │
   │     ├─ Valida tipo_de_comprobante
   │     │  ├─ 7 = Remitente (Transporte Privado o Público)
   │     │  │  └─ Campos requeridos:
   │     │  │     ├─ remitente_* (8 campos)
   │     │  │     ├─ destinatario_* (4 campos)
   │     │  │     ├─ conductor_* (5 campos)
   │     │  │     ├─ Ubicaciones (4 campos)
   │     │  │     ├─ Traslado (5 campos)
   │     │  │     └─ items[] (al menos 1)
   │     │  │
   │     │  └─ 8 = Transportista
   │     │     └─ Campos requeridos:
   │     │        ├─ transportista_* (3 campos)
   │     │        ├─ conductor_* (5 campos)
   │     │        ├─ Ubicaciones (4 campos)
   │     │        ├─ Traslado (5 campos)
   │     │        └─ items[] (al menos 1)
   │     │
   │     └─ Si validación OK:
   │        └─ UPDATE guia_remision SET estado_gre = 'PENDIENTE'

┌─────────────────────────────────────────────────────────────┐
│ 3. ENVÍO A KAFKA                                            │
└─────────────────────────────────────────────────────────────┘
   │
   ├─ GreProducerService.enviarAKafka(guia)
   │  └─ Publica mensaje en topic: 'gre-requests'
   │     └─ Payload:
   │        {
   │          id: uuid,
   │          timestamp: ISO8601,
   │          data: {
   │            id_guia,
   │            operacion: 'generar_guia',
   │            tipo_de_comprobante,
   │            serie, numero,
   │            ... (todos los datos de GRE)
   │          }
   │        }

┌─────────────────────────────────────────────────────────────┐
│ 4. PROCESAMIENTO (Kafka Consumer)                           │
└─────────────────────────────────────────────────────────────┘
   │
   ├─ GreConsumerService.consumeGRERequests()
   │  └─ Consume mensaje de topic: 'gre-requests'
   │     │
   │     ├─ UPDATE guia_remision SET estado_gre = 'PROCESANDO'
   │     │
   │     ├─ Prepara payload para NUBEFACT API
   │     │  └─ Formato según tipo_de_comprobante (7 o 8)
   │     │
   │     ├─ POST https://api.nubefact.com/.../send
   │     │  └─ Headers: { Authorization: 'Bearer {NUBEFACT_TOKEN}' }
   │     │
   │     └─ Recibe respuesta NUBEFACT:
   │        ├─ Si éxito:
   │        │  ├─ numero_atencion (ID de trámite)
   │        │  └─ Inicia Polling
   │        │
   │        └─ Si error:
   │           └─ UPDATE guia_remision SET estado_gre = 'FALLIDO'

┌─────────────────────────────────────────────────────────────┐
│ 5. POLLING PERSISTENTE (cada 5 segundos)                    │
└─────────────────────────────────────────────────────────────┘
   │
   ├─ GrePollingService.iniciarPolling(id_guia, numero_atencion)
   │  └─ Cron cada 5 segundos (máximo 100 intentos = ~8 minutos)
   │     │
   │     ├─ GET https://api.nubefact.com/.../consult/{serie}/{numero}
   │     │
   │     └─ Procesa respuesta:
   │        ├─ Si aún procesando en SUNAT:
   │        │  └─ Esperar próximo ciclo
   │        │
   │        ├─ Si completado exitosamente:
   │        │  ├─ enlace_pdf (URL del PDF)
   │        │  ├─ enlace_xml (URL del XML)
   │        │  ├─ enlace_cdr (CDR de SUNAT)
   │        │  ├─ aceptada_por_sunat = true
   │        │  ├─ descripcion_sunat = 'ACEPTADO'
   │        │  └─ UPDATE guia_remision SET estado_gre = 'COMPLETADO'
   │        │     └─ Detener polling
   │        │
   │        └─ Si rechazado por SUNAT:
   │           ├─ descripcion_sunat = 'Error: ...'
   │           └─ UPDATE guia_remision SET estado_gre = 'FALLIDO'
   │              └─ Detener polling

┌─────────────────────────────────────────────────────────────┐
│ 6. COMPLETACIÓN                                              │
└─────────────────────────────────────────────────────────────┘
   │
   ├─ Estado final: COMPLETADO
   ├─ Documentos disponibles:
   │  ├─ PDF (enlace_pdf)
   │  ├─ XML (enlace_xml)
   │  └─ CDR (enlace_cdr)
   │
   └─ Frontend puede descargar documentos vía URLs

┌─────────────────────────────────────────────────────────────┐
│ 7. MANEJO DE ERRORES Y REINTENTOS                           │
└─────────────────────────────────────────────────────────────┘
   │
   ├─ Si estado_gre = 'FALLIDO':
   │  └─ POST /gre/retry-failed
   │     └─ Resetea estado_gre = NULL
   │        └─ Vuelve al paso 2 (Detección)
   │
   └─ Verificación manual:
      ├─ POST /gre/force-detection → Fuerza detección inmediata
      ├─ POST /gre/polling/{id}/force-check → Fuerza verificación
      └─ GET /gre/debug/{id} → Debug detallado
```

### Estados de GRE

| Estado | Descripción |
|--------|-------------|
| NULL | Recién creada, pendiente de detección |
| PENDIENTE | Detectada, esperando envío a Kafka |
| PROCESANDO | Enviada a NUBEFACT, esperando respuesta |
| COMPLETADO | Procesada exitosamente, documentos disponibles |
| FALLIDO | Error en algún paso del proceso |

### Tablas Involucradas

- `guia_remision` - Tabla principal
- `items` - Líneas de la guía
- `documento_relacionado` - Documentos adjuntos
- `vehiculos_secundarios` - Vehículos adicionales
- `conductores_secundarios` - Conductores adicionales
- `programacion_tecnica` - Origen de datos pre-cargados (opcional)
- `proyecto`, `etapas`, `sector` - Relaciones opcionales

---

## Flujo 2: Facturación Electrónica

### Descripción
Proceso similar a GRE pero para comprobantes de pago (Facturas, Boletas, Notas de Crédito/Débito).

### Flujo Completo

```
1. CREACIÓN
   ├─ POST /factura/test/factura (tipo_de_comprobante=1)
   ├─ POST /factura/test/boleta (tipo_de_comprobante=2)
   ├─ POST /factura/test/nota-credito (tipo_de_comprobante=3)
   └─ POST /factura/test/nota-debito (tipo_de_comprobante=4)
      └─ Inserta en tabla: factura
         └─ estado_factura = NULL

2. DETECCIÓN (Cron cada X segundos)
   └─ FacturaDetectorService.detectarFacturasPendientes()
      └─ SELECT * FROM factura WHERE estado_factura IS NULL
         └─ Valida campos obligatorios
            └─ UPDATE factura SET estado_factura = 'PENDIENTE'

3. ENVÍO A KAFKA
   └─ FacturaProducerService.enviarAKafka(factura)
      └─ Publica en topic: 'factura-requests'

4. PROCESAMIENTO
   └─ FacturaConsumerService.consumeFacturaRequests()
      ├─ UPDATE factura SET estado_factura = 'PROCESANDO'
      ├─ POST https://api.nubefact.com/.../enviar-comprobante
      └─ Recibe numero_atencion

5. POLLING PERSISTENTE
   └─ FacturaPollingService.iniciarPolling(id_factura)
      └─ Consulta cada 5 segundos
         └─ Obtiene PDF, XML, CDR
            └─ UPDATE factura SET estado_factura = 'COMPLETADO'

6. COMPLETACIÓN
   └─ Documentos disponibles para descarga
```

### Estados de Factura

| Estado | Descripción |
|--------|-------------|
| NULL | Recién creada |
| PENDIENTE | Detectada |
| PROCESANDO | Enviada a NUBEFACT |
| COMPLETADO | Procesada exitosamente |
| FALLIDO | Error en procesamiento |

### Tablas Involucradas

- `factura` - Tabla principal
- `proveedores` / `proveedores2025` - Proveedores
- `ordenes_compra` - Órdenes asociadas (opcional)
- `centros_de_costos_2025` - Centro de costos
- `proyecto` - Proyecto asociado (opcional)
- `vales_combustible` - Vales generados (si aplica)

---

## Flujo 3: Programación Técnica y Carga Masiva

### Descripción
Proceso para cargar hasta 100 registros de programación de rutas de una sola vez.

### Flujo Completo

```
1. CARGA MASIVA (Frontend)
   ├─ Usuario ingresa datos manualmente en /programacion
   │  └─ Guarda temporalmente en IndexedDB (local)
   │
   ├─ O usuario carga Excel con datos
   │  └─ Parsea y convierte a formato JSON
   │
   └─ Usuario hace clic en "Sincronizar"
      └─ POST /programacion
         └─ Body: { data: [ {...}, {...}, ... ] } (máx 100 items)

2. VALIDACIÓN Y CREACIÓN (Backend)
   └─ ProgramacionController.create()
      ├─ Valida con Zod schema (CreateProgramacionDto)
      │  └─ Cada item debe tener identificador_unico (UNIQUE)
      │
      ├─ INSERT INTO programacion_tecnica (batch)
      │  └─ Campos:
      │     ├─ identificador_unico
      │     ├─ id_proyecto / id_subproyecto
      │     ├─ guia_serie, guia_numero, guia_operacion
      │     ├─ Datos pre-carga GRE:
      │     │  ├─ cliente_*, transportista_*, conductor_*
      │     │  ├─ punto_partida_*, punto_llegada_*
      │     │  └─ m3, estado
      │     └─ estado_gre = NULL (listo para detección GRE)
      │
      └─ Respuesta: { success: true, created: 100 }

3. ASIGNACIÓN AUTOMÁTICA A GRE
   └─ GreDetectorService detecta programaciones con estado_gre=NULL
      └─ Copia datos a guia_remision
         └─ Inicia flujo de GRE (ver Flujo 1)

4. CONSULTAS Y VISUALIZACIÓN
   ├─ GET /programacion/tecnica/con-guia
   │  └─ Obtiene identificadores con guía generada
   │
   ├─ GET /programacion/tecnica/recien-completados?segundos=30
   │  └─ Obtiene programaciones completadas en últimos N segundos
   │
   └─ POST /programacion/combinar-pdfs
      └─ Combina múltiples PDFs de guías en un solo archivo
```

### Tablas Involucradas

- `programacion_tecnica` - Tabla principal
- `guia_remision` - Guías generadas a partir de programación
- `proyecto` / `subproyectos` - Relaciones opcionales

---

## Flujo 4: Reportes de Producción (Master-Detail)

### Descripción
Creación de reportes diarios de producción de maquinarias y operadores.

### Flujo Completo

```
1. CREACIÓN (Frontend /reporte-operadores)
   └─ Usuario ingresa datos:
      ├─ Master:
      │  ├─ codigo_reporte (autogenerado)
      │  ├─ fecha, id_proyecto, id_etapa
      │  ├─ id_operador, id_vigia1, id_vigia2, id_vigia3
      │  ├─ id_equipo, id_maquinaria
      │  ├─ horario1, horario2, horario3
      │  └─ horometro_inicial, horometro_final
      │
      └─ Detail:
         └─ detalle_produccion[] (array)
            ├─ frente, material
            ├─ m3, horas_trabajadas, viajes
            └─ observaciones

2. VALIDACIÓN Y GUARDADO (Backend)
   └─ POST /reportes-operadores
      └─ ReportesOperadoresController.create()
         ├─ Valida con Zod (CreateReporteOperadorDto)
         │
         ├─ BEGIN TRANSACTION
         │  ├─ INSERT INTO reportes_operadores (master)
         │  │  └─ id_reporte (AUTO_INCREMENT)
         │  │
         │  ├─ INSERT INTO detalle_produccion (detail)
         │  │  └─ Inserta cada línea con id_reporte
         │  │
         │  └─ COMMIT
         │
         └─ Respuesta: { id_reporte, codigo_reporte }

3. CONSULTAS
   ├─ GET /reportes-operadores?fecha=2025-01-22
   │  └─ Lista reportes por fecha
   │
   ├─ GET /reportes-operadores?id_proyecto=5
   │  └─ Lista reportes por proyecto
   │
   └─ GET /reportes-operadores/:id
      └─ Obtiene reporte con detalles incluidos

4. ACTUALIZACIÓN
   └─ PATCH /reportes-operadores/:id
      ├─ Actualiza master
      ├─ DELETE detalles antiguos
      └─ INSERT nuevos detalles

5. ELIMINACIÓN (Soft Delete)
   └─ DELETE /reportes-operadores/:id
      └─ UPDATE reportes_operadores SET activo = false
```

### Tablas Involucradas

- `reportes_operadores` - Master
- `detalle_produccion` - Detail
- `proyecto`, `etapas` - Relaciones
- `personal` - Operador y vigías (4 FK)
- `equipos`, `maquinarias` - Equipo usado

---

## Flujo 5: Viajes de Eliminación (Master-Detail-DetailDetail)

### Descripción
Reporte complejo con 3 niveles: Master (viaje) → Detail (viajes) → DetailDetail (horarios).

### Flujo Completo

```
1. CREACIÓN (Frontend /reporte-viajes)
   └─ Usuario ingresa datos:
      ├─ Master:
      │  ├─ codigo_reporte (autogenerado)
      │  ├─ fecha, id_proyecto
      │  ├─ Personal (7 roles):
      │  │  ├─ id_responsable
      │  │  ├─ id_operador
      │  │  ├─ id_vigia, id_mantero
      │  │  ├─ id_controlador
      │  │  ├─ id_capataz
      │  │  └─ id_supervisor
      │  └─ maquinaria_pesada, comentarios
      │
      ├─ Detail (detalle_viajes[]):
      │  └─ conductor, placa, viajes, m3_tolva
      │
      └─ DetailDetail (detalle_horarios[]):
         └─ hora_inicio, hora_salida (8 pares por viaje)

2. VALIDACIÓN Y GUARDADO (Backend)
   └─ POST /viajes-eliminacion
      ├─ Valida con Zod (CreateViajeEliminacionDto)
      │
      ├─ BEGIN TRANSACTION
      │  ├─ INSERT INTO viajes_eliminacion (master)
      │  │  └─ id_viaje
      │  │
      │  ├─ INSERT INTO detalle_viajes (detail)
      │  │  └─ id_detalle_viaje
      │  │
      │  ├─ INSERT INTO detalle_horarios (detailDetail)
      │  │  └─ Inserta cada horario con id_detalle_viaje
      │  │
      │  └─ COMMIT
      │
      └─ Respuesta: { id_viaje, codigo_reporte }

3. CONSULTAS
   └─ GET /viajes-eliminacion
      └─ Lista viajes con detalles anidados
```

### Tablas Involucradas

- `viajes_eliminacion` - Master
- `detalle_viajes` - Detail (nivel 1)
- `detalle_horarios` - DetailDetail (nivel 2)
- `proyecto` - Relación
- `personal` - 7 relaciones (diferentes roles)

---

## Flujo 6: Órdenes de Compra con Aprobaciones Multi-Rol

### Descripción
Flujo de aprobaciones secuenciales para órdenes de compra o servicio.

### Flujo Completo

```
1. CREACIÓN (Frontend /orden-compra-servicio)
   └─ Usuario crea orden:
      ├─ Información general:
      │  ├─ serie, numero
      │  ├─ fecha_emision
      │  ├─ id_proveedor
      │  └─ observaciones
      │
      ├─ Items (DETALLE_ORDEN_COMPRA[]):
      │  └─ descripcion, cantidad, precio_unitario
      │
      └─ Cálculos:
         ├─ subtotal = SUM(cantidad * precio_unitario)
         ├─ igv = subtotal * 0.18
         └─ total = subtotal + igv

2. GUARDADO INICIAL
   └─ POST /ordenes-compra
      ├─ INSERT INTO orden_de_compra
      │  └─ estado = 'PENDIENTE'
      │
      └─ INSERT INTO DETALLE_ORDEN_COMPRA (items)

3. APROBACIÓN POR CONTABILIDAD
   └─ Frontend: /registro-contabilidad
      └─ Contador revisa orden
         └─ PATCH /ordenes-compra/:id/aprobar-contabilidad
            └─ UPDATE orden_de_compra
               └─ estado = 'APROBADO_CONTABILIDAD'
                  └─ WebSocket: emit('ordenCompraUpdated', {...})

4. APROBACIÓN POR ADMINISTRACIÓN
   └─ Frontend: /registro-administracion
      └─ Administrador revisa
         └─ PATCH /ordenes-compra/:id/aprobar-administrador
            └─ UPDATE orden_de_compra
               └─ estado = 'APROBADO_ADMINISTRADOR'

5. APROBACIÓN POR JEFE DE PROYECTO
   └─ Frontend: /registro-jefe-proyecto
      └─ JPM revisa
         └─ PATCH /ordenes-compra/:id/aprobar-jefe-proyecto
            └─ UPDATE orden_de_compra
               └─ estado = 'APROBADO_JPM'

6. APROBACIÓN POR GERENCIA (Transferir)
   └─ Frontend: /registro-gerencia
      └─ Gerente revisa
         └─ PATCH /ordenes-compra/:id/transferir
            └─ UPDATE orden_de_compra
               └─ estado = 'APROBADO_GERENCIA'

7. PAGO
   └─ Frontend: /registro-finanzas
      └─ Finanzas marca como pagada
         └─ PATCH /ordenes-compra/:id/pagar
            └─ UPDATE orden_de_compra
               └─ estado = 'PAGADO'

8. NOTIFICACIONES EN TIEMPO REAL
   └─ Cada aprobación:
      └─ WebSocket: emit('ordenCompraUpdated', {
           id_orden, numero, estado, ...
         })
         └─ Frontend escucha y actualiza UI automáticamente
```

### Estados de Orden

| Estado | Descripción |
|--------|-------------|
| PENDIENTE | Recién creada |
| APROBADO_CONTABILIDAD | Aprobada por contador |
| APROBADO_ADMINISTRADOR | Aprobada por administrador |
| APROBADO_JPM | Aprobada por jefe de proyecto |
| APROBADO_GERENCIA | Aprobada por gerente |
| PAGADO | Pagada y cerrada |

### Tablas Involucradas

- `orden_de_compra` - Master
- `DETALLE_ORDEN_COMPRA` - Items
- `proveedores` - Proveedor
- `empresas_2025` - Empresa cliente

---

## Flujo 7: Factura con Detracción

### Descripción
Creación de factura con cálculo automático de IGV y detracción (si aplica).

### Flujo Completo

```
1. FRONTEND: Ingreso de Datos
   ├─ Usuario selecciona proveedor (autocomplete)
   │  └─ Sistema obtiene RUC y razón social automáticamente
   │
   ├─ Usuario ingresa items:
   │  ├─ codigo, descripcion
   │  ├─ cantidad, unidad
   │  └─ precio_unitario
   │
   ├─ Cálculos automáticos:
   │  ├─ subtotal = SUM(cantidad * precio_unitario)
   │  ├─ igv = subtotal * 0.18
   │  ├─ total_sin_detraccion = subtotal + igv
   │  │
   │  ├─ Si aplica detracción:
   │  │  ├─ porcentaje_detraccion = 12% (ejemplo)
   │  │  ├─ monto_detraccion = total_sin_detraccion * 0.12
   │  │  └─ total = total_sin_detraccion - monto_detraccion
   │  │
   │  └─ Si NO aplica detracción:
   │     └─ total = total_sin_detraccion
   │
   └─ Usuario adjunta documentos (PDF escaneado de factura física)

2. GUARDADO
   └─ POST /facturas
      ├─ INSERT INTO factura
      │  ├─ tipo_de_comprobante = 1 (Factura)
      │  ├─ serie, numero
      │  ├─ id_proveedor, ruc_proveedor, razon_social_proveedor
      │  ├─ fecha_factura, fecha_vencimiento
      │  ├─ subtotal, iva, total
      │  ├─ monto_detraccion, porcentaje_detraccion
      │  ├─ estado = 'PENDIENTE'
      │  └─ estado_factura = NULL (para procesamiento NUBEFACT)
      │
      └─ Subida de archivo a Dropbox (opcional)
         └─ DropboxService.uploadFile()
            └─ ruta_imagen_factura = URL de Dropbox

3. PROCESAMIENTO NUBEFACT (Opcional)
   └─ Si estado_factura = NULL:
      └─ Inicia flujo de Facturación Electrónica (ver Flujo 2)

4. ACTUALIZACIÓN EN TIEMPO REAL
   └─ WebSocket: emit('facturaUpdated', {...})
      └─ Frontend actualiza tabla de facturas automáticamente
```

### Tablas Involucradas

- `factura` - Tabla principal
- `proveedores2025` - Proveedor
- `centros_de_costos_2025` - Centro de costos (opcional)
- `proyecto` - Proyecto asociado (opcional)

---

## Flujo 8: Kardex con Método Promedio Ponderado

### Descripción
Sistema de inventario con cálculo automático de costo promedio ponderado.

### Flujo Completo

```
1. INGRESO DE MATERIAL (Compra)
   └─ Frontend: /kardexpromedio (pestaña "Entradas")
      ├─ Usuario ingresa:
      │  ├─ id_item (producto)
      │  ├─ fecha
      │  ├─ cantidad
      │  └─ costo_unitario
      │
      └─ POST /kardex/ingresos
         ├─ INSERT INTO ingresos_materiales
         │
         ├─ Cálculo de costo promedio:
         │  ├─ saldo_anterior_cantidad
         │  ├─ saldo_anterior_valor
         │  ├─ nuevo_saldo_cantidad = saldo_anterior + cantidad
         │  ├─ nuevo_saldo_valor = saldo_anterior_valor + (cantidad * costo_unitario)
         │  └─ nuevo_costo_promedio = nuevo_saldo_valor / nuevo_saldo_cantidad
         │
         └─ INSERT INTO kardex_materiales_cantera
            ├─ tipo_movimiento = 'INGRESO'
            ├─ cantidad, costo_unitario, costo_total
            ├─ saldo_cantidad = nuevo_saldo_cantidad
            ├─ saldo_valor = nuevo_saldo_valor
            └─ costo_promedio = nuevo_costo_promedio

2. SALIDA DE MATERIAL (Uso en proyecto)
   └─ Frontend: /kardexpromedio (pestaña "Salidas")
      ├─ Usuario ingresa:
      │  ├─ id_item
      │  ├─ fecha
      │  └─ cantidad
      │
      └─ POST /kardex/salidas
         ├─ Obtiene costo_promedio actual del item
         │
         ├─ INSERT INTO salidas_materiales
         │  └─ costo_unitario = costo_promedio_actual
         │
         ├─ Cálculo de nuevo saldo:
         │  ├─ nuevo_saldo_cantidad = saldo_anterior - cantidad
         │  └─ nuevo_saldo_valor = saldo_anterior_valor - (cantidad * costo_promedio)
         │
         └─ INSERT INTO kardex_materiales_cantera
            ├─ tipo_movimiento = 'SALIDA'
            ├─ cantidad, costo_unitario (promedio), costo_total
            ├─ saldo_cantidad = nuevo_saldo_cantidad
            └─ saldo_valor = nuevo_saldo_valor

3. VISUALIZACIÓN DE KARDEX
   └─ Frontend: /kardexpromedio (pestaña "Kardex")
      └─ GET /kardex/consolidado?id_item=X&fecha_inicio=Y&fecha_fin=Z
         └─ SELECT * FROM kardex_materiales_cantera
            WHERE id_item = X AND fecha BETWEEN Y AND Z
            ORDER BY fecha, id_kardex
            └─ Muestra:
               ├─ Fecha, Tipo Movimiento
               ├─ Ingresos (Cantidad, Costo Unit, Costo Total)
               ├─ Salidas (Cantidad, Costo Unit, Costo Total)
               └─ Saldo (Cantidad, Valor, Costo Promedio)

4. GENERACIÓN DE PDF
   └─ POST /kardex-pdf/generate
      └─ Genera PDF con tabla completa de kardex
```

### Tablas Involucradas

- `listado_items_2025` - Catálogo de productos
- `ingresos_materiales` - Ingresos
- `salidas_materiales` - Salidas
- `kardex_materiales_cantera` - Consolidado (con saldos y promedios)

---

## Resumen de Flujos

### Flujos Automáticos (Cron)

1. **GRE Detector** - Cada 30 segundos
2. **Factura Detector** - Cada X segundos
3. **GRE Polling** - Cada 5 segundos por guía
4. **Factura Polling** - Cada 5 segundos por factura

### Flujos Manuales (Usuario)

1. **Crear Reporte de Producción**
2. **Crear Viaje de Eliminación**
3. **Crear Orden de Compra**
4. **Aprobar Orden de Compra** (multi-rol)
5. **Crear Factura con Detracción**
6. **Cargar Programación Masiva** (batch 100)
7. **Ingresar/Salir Material de Kardex**

### Flujos Asíncronos (Kafka)

1. **GRE Requests** - Topic: `gre-requests`
2. **Factura Requests** - Topic: `factura-requests`

### Flujos en Tiempo Real (WebSocket)

1. **Actualización de Órdenes de Compra**
2. **Actualización de Órdenes de Servicio**
3. **Actualización de Facturas**
4. **Actualización de GRE**

---

**Última actualización**: 2025-12-18
