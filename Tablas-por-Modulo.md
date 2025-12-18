# Tablas por Módulo - Referencia Rápida

Esta página es una referencia rápida para saber **qué tabla pertenece a qué módulo** del sistema.

---

## Módulo GRE (Guías de Remisión Electrónica)

### Tablas Principales
- `guia_remision` - Tabla principal de guías
- `items` - Líneas/items de la guía
- `documento_relacionado` - Documentos adjuntos a la guía
- `vehiculos_secundarios` - Vehículos adicionales en la guía
- `conductores_secundarios` - Conductores adicionales

### Relaciones con Otras Tablas
- `proyecto` (FK opcional)
- `etapas` (FK opcional)
- `sector` (FK opcional)
- `subproyectos` (FK opcional)
- `programacion_tecnica` (origen de datos pre-cargados)

**Ruta del módulo**: `src/gre/`

---

## Módulo Factura

### Tablas Principales
- `factura` - Facturas generales (combustible)
- `factura_general` - Facturas de equipos
- `factura_general_camion` - Facturas de camiones
- `factura_general_gasolina` - Facturas de gasolina
- `factura_general_reservacombustible` - Facturas de combustible en reserva

### Relaciones
- `proveedores` / `proveedores2025` (proveedores)
- `ordenes_compra` (órdenes de compra asociadas)
- `centros_de_costos_2025` (centro de costos)
- `proyecto` (proyecto asociado)
- `vales_combustible[]` (vales generados)

**Ruta del módulo**: `src/factura/`

---

## Módulo Proyectos (Estructura Jerárquica)

### Proyectos Principales
- `proyecto` - Proyectos raíz
- `etapas` - Etapas de proyecto
- `sector` - Sectores de etapa
- `frente` - Frentes de sector
- `partida` - Partidas de frente

### Subproyectos
- `subproyectos` - Subproyectos independientes
- `sub_etapas` - Etapas de subproyecto
- `subsector` - Sectores de sub-etapa
- `subfrente` - Frentes de subsector
- `subpartida` - Partidas de subfrente

**Rutas de módulos**:
- `src/proyectos/`
- `src/etapas/`, `src/sectores/`, `src/frentes/`, `src/partidas/`
- `src/subproyectos/`, `src/sub-etapas/`, `src/subsectores/`, `src/subfrentes/`, `src/subpartidas/`

---

## Módulo Programación Técnica

### Tablas Principales
- `programacion_tecnica` - Programación actual
- `programaciones_2025` - Programaciones 2025
- `programacion_tecnica_old` - Histórico
- `old_programacion` - Legacy

### Relaciones
- `proyecto` (FK)
- `subproyectos` (FK)
- Pre-carga datos para `guia_remision`

**Ruta del módulo**: `src/programacion/`

---

## Módulo Personal

### Tablas Principales
- `personal` - Registro de personas
- `asignaciones_personal` - Asignaciones a proyectos

### Relaciones (Roles Contextuales)
- `reportes_operadores` (operador, vigías)
- `viajes_eliminacion` (responsable, operador, vigia, mantero, controlador, capataz, supervisor)
- `reportes_plantilleros`

**Ruta del módulo**: `src/personal/`

---

## Módulo Reportes

### Reportes de Operadores
- `reportes_operadores` - Master de reporte
- `detalle_produccion` - Líneas de producción (frente, material, m3, horas, viajes)

### Reportes de Plantilleros
- `reportes_plantilleros` - Reporte de personal

### Viajes de Eliminación
- `viajes_eliminacion` - Master de viaje
- `detalle_viajes` - Líneas de viajes (conductor, placa, viajes, m3)
- `detalle_horarios` - Horarios de entrada/salida

**Ruta del módulo**: `src/reportes/`
**Controladores**: `src/controllers/reportes-*.controller.ts`

---

## Módulo Equipos y Maquinarias

### Catálogo de Equipos
- `equipos` - Equipos/servicios (EXCAVADORA, CARGADOR, etc.)
- `tipo_equipo` - Tipos de equipos

### Inventario de Maquinarias
- `maquinarias` - Maquinarias registradas
- `operadores` - Operadores de maquinarias
- `equipo` - Equipos generales

**Rutas de módulos**:
- `src/equipos/`
- `src/maquinaria/`

---

## Módulo Camiones y Transporte

### Tablas Principales
- `camiones` - Registro de camiones/vehículos
- `choferes` - Choferes registrados

### Relaciones
- `tipos_combustible` (combustible preferido)
- `vales_combustible` (consumo de combustible)

**Ruta del módulo**: `src/camiones/`

---

## Módulo Combustible y Vales

### Vales de Combustible
- `vales_combustible` - Vales generales
- `vale_combustible` - Vales detallados de equipos
- `vale_combustible_camion` - Vales específicos de camiones
- `vale_combustible_gasolina` - Vales de gasolina
- `vale_combustible_reservacombustible` - Vales de combustible reserva

### Tipos y Configuración
- `tipos_combustible` - Catálogo de tipos (Diesel, Gasolina 84/90, etc.)
- `tipo_abastecimiento` - Tipos de abastecimiento
- `cisterna` - Cisternas de almacenamiento

### Relaciones
- `factura` (factura asociada)
- `camiones` (vehículo)
- `maquinarias` (maquinaria)
- `choferes` (chofer)

**Ruta del módulo**: (distribuido en varios módulos)

---

## Módulo Órdenes de Compra

### Tablas Principales
- `orden_de_compra` - Órdenes principales
- `DETALLE_ORDEN_COMPRA` - Líneas de la orden
- `ordenes_compra` - Órdenes de combustible
- `orden_compra` - Órdenes generales

### Relaciones
- `proveedores` / `proveedores2025` (proveedor)
- `factura` (facturas asociadas)

**Ruta del módulo**: `src/orden-compra/`

---

## Módulo Órdenes de Servicio

### Tablas Principales
- `ordenes_trabajo2025` - Órdenes de trabajo
- (Comparte estructura con órdenes de compra)

**Ruta del módulo**: `src/orden-servicio/`

---

## Módulo Proveedores

### Tablas Principales
- `proveedores2025` - Catálogo 2025
- `proveedor` - Proveedores generales
- `nombres_proveedores` - Nombres de proveedores

### Relaciones
- `orden_de_compra` (órdenes)
- `factura` (facturas)

**Ruta del módulo**: `src/proveedores/`

---

## Módulo Empresas y Clientes

### Tablas Principales
- `empresas_2025` - Catálogo de empresas
- `clientes2025` - Clientes con datos de facturación
- `nombres_proyecto` - Nombres de proyectos

### Relaciones
- `proyecto.cliente` (FK a empresas_2025)

**Ruta del módulo**: `src/empresas/`

---

## Módulo Centros de Costos

### Tablas Principales
- `centros_de_costos_2025` - Centros de costos
- `condicion_pago` - Condiciones de pago
- `almacenes` - Catálogo de almacenes
- `obras` - Obras/proyectos adicionales

**Ruta del módulo**: `src/centros-costo/`

---

## Módulo Kardex e Inventario

### Kardex de Materiales
- `kardex_materiales_cantera` - Kardex de materiales
- `kardexpromedio` - Kardex promedio ponderado

### Movimientos de Inventario
- `ingresos_materiales` - Ingresos de materiales
- `salidas_materiales` - Salidas de materiales
- `ingresos_produccion` - Ingresos de producción
- `salidas_produccion` - Salidas de producción

### Catálogo
- `listado_items_2025` - Items 2025

**Ruta del módulo**: `src/kardex-pdf/` (generación PDF)

---

## Módulo Dashboard

### No tiene tablas propias
El dashboard **consume datos de múltiples tablas**:
- `proyecto` (proyectos activos)
- `reportes_operadores` (reportes recientes)
- `reportes_plantilleros` (reportes recientes)
- `viajes_eliminacion` (reportes recientes)
- `factura` (estadísticas)
- `guia_remision` (estadísticas)

**Ruta del módulo**: `src/dashboard/`

---

## Módulo Acarreo

### Tablas
- (Sin tabla específica, usa programación)

**Ruta del módulo**: `src/acarreo/`

---

## Módulo Dropbox

### No tiene tablas propias
Servicio de integración con Dropbox para subir archivos.

**Ruta del módulo**: `src/dropbox/`

---

## Módulo WebSocket

### No tiene tablas propias
Gateway para comunicación en tiempo real.

**Ruta del módulo**: `src/websocket/`

---

## Sistema de Seguridad

### Tablas de Usuarios y Permisos
- `sec_users` - Usuarios del sistema
- `sec_users_apps` - Permisos por aplicación
- `sec_apps` - Aplicaciones
- `sec_settings` - Configuración

### Legacy (GENSEC)
- `gensec_users`
- `gensec_groups`
- `gensec_groups_apps`
- `gensec_users_groups`

**Ruta del módulo**: (no hay módulo específico, integrado en app.module)

---

## Sistema de Notificaciones

### Tablas Principales
- `notif_notifications` - Notificaciones generales
- `notif_inbox` - Bandeja de entrada
- `notif_pref` - Preferencias
- `notif_profiles` - Perfiles de notificación
- `notif_tags` - Etiquetas
- `notif_user_tags` - Etiquetas por usuario

**Ruta del módulo**: (no implementado activamente)

---

## Tablas de Configuración y Auxiliares

### Sin módulo específico
- `detalles` - Detalles generales
- `ruteo` - Información de ruteo
- `tipo_contrato` - Tipos de contrato
- `tipo_movimiento_logistica_2025` - Tipos de movimiento logístico
- `estado_operaciones` - Estados de operaciones
- `mantenimiento` - Registros de mantenimiento
- `recursos` - Recursos disponibles
- `productores` - Productores/proveedores
- `canteras_2025` - Canteras registradas
- `botaderos_2025` - Botaderos registrados
- `cabecera_guia_remision` - Información adicional de GRE
- `codigo_valorizacion` - Códigos de valorización
- `informacion_adicional` - Información adicional general
- `validaciones`, `validacion` - Reglas de validación
- `almacenes_log` - Log de cambios en almacenes
- `vale_codigo_sequence` - Secuencia de códigos de vales
- `vales_salida` - Salidas de vales
- `historico_2024_2025` - Datos históricos
- `registro_produccion_2025` - Registro de producción

---

## Mapa Rápido de Consultas Frecuentes

### "¿Qué tabla tiene información de X?"

| Necesidad | Tabla(s) |
|-----------|----------|
| **Proyectos activos** | `proyecto` WHERE activo = true |
| **Etapas de un proyecto** | `etapas` WHERE id_proyecto = X |
| **Personal activo** | `personal` WHERE activo = true |
| **Guías pendientes** | `guia_remision` WHERE estado_gre IN ('PENDIENTE', 'PROCESANDO') |
| **Facturas sin procesar** | `factura` WHERE estado_factura IS NULL |
| **Órdenes pendientes de aprobación** | `orden_de_compra` WHERE estado = 'pendiente' |
| **Vales de combustible de hoy** | `vales_combustible` WHERE DATE(fecha_abastecimiento) = CURDATE() |
| **Reportes de producción del mes** | `reportes_operadores` WHERE MONTH(fecha) = MONTH(CURDATE()) |
| **Maquinarias activas** | `maquinarias` WHERE activo = true |
| **Camiones disponibles** | `camiones` WHERE activo = true |
| **Proveedores activos** | `proveedores2025` WHERE activo = true |
| **Programación técnica reciente** | `programacion_tecnica` ORDER BY fecha_registro DESC LIMIT 100 |

### "¿Qué tabla está relacionada con Y?"

| Entidad | Tablas Relacionadas |
|---------|-------------------|
| **Proyecto** | etapas, sectores, frentes, partidas, subproyectos, asignaciones_personal, reportes, facturas, guias_remision |
| **Guía de Remisión** | items, documento_relacionado, vehiculos_secundarios, conductores_secundarios, proyecto, etapas |
| **Factura** | proveedores, ordenes_compra, vales_combustible, proyecto, centros_de_costos_2025 |
| **Personal** | asignaciones_personal, reportes_operadores, reportes_plantilleros, viajes_eliminacion |
| **Maquinaria** | operadores, tipos_combustible, vales_combustible, reportes_operadores |
| **Camión** | choferes, tipos_combustible, vales_combustible |
| **Proveedor** | orden_de_compra, factura |

---

## Schemas de Base de Datos

### Schema Principal (DATABASE_URL): `ayala2025`
- Proyectos, Etapas, Sectores, Frentes, Partidas
- Personal, Asignaciones
- Guías de Remisión (GRE)
- Facturas
- Órdenes de Compra/Servicio
- Reportes (Operadores, Plantilleros, Viajes)
- Programación Técnica
- Empresas, Clientes, Proveedores
- Centros de Costos
- Seguridad, Notificaciones
- Maquinarias, Equipos, Camiones
- **~90 tablas**

### Schema Secundario (DATABASE_URL_SECOND): `fuel_kardex_system`
- Vales de Combustible
- Tipos de Combustible
- Cisternas
- **~15 tablas**

### Schema Terciario (DATABASE_URL_THIRD): `inventariosayala2025`
- Kardex de Materiales
- Ingresos/Salidas de Inventario
- Listado de Items
- **~23 tablas**

---

**Tip**: Usa Ctrl+F en esta página para buscar rápidamente una tabla específica.
