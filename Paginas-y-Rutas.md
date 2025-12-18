# Páginas y Rutas - Frontend

Documentación completa de todas las páginas disponibles en el frontend de Ayala (Next.js 15).

---

## Mapa de Rutas

| Ruta | Descripción | Componente | Tablas Relacionadas |
|------|-------------|------------|-------------------|
| `/` | Raíz (redirige a /dashboard) | page.tsx | - |
| `/dashboard` | Panel de control principal | dashboard/page.tsx | proyectos, reportes, facturas, guias |
| `/reporte-viajes` | Reporte de viajes de eliminación | reporte-viajes/page.tsx | viajes_eliminacion, detalle_viajes, detalle_horarios |
| `/reporte-plantilleros` | Reporte de personal plantillero | reporte-plantilleros/page.tsx | reportes_plantilleros |
| `/reporte-operadores` | Reporte de operadores de maquinaria | reporte-operadores/page.tsx | reportes_operadores, detalle_produccion |
| `/programacion` | Programación de rutas y transporte | programacion/page.tsx | programacion_tecnica |
| `/prog-tecnica` | Programación técnica | prog-tecnica/page.tsx | programacion_tecnica |
| `/acarreo` | Control de acarreos | acarreo/page.tsx | - |
| `/factura` | Gestión de facturas | factura/page.tsx | factura, proveedores, centros_de_costos |
| `/guia-remision` | Guías de remisión | guia-remision/page.tsx | guia_remision, items |
| `/orden-compra-servicio` | Órdenes de compra y servicio | orden-compra-servicio/page.tsx | orden_de_compra, DETALLE_ORDEN_COMPRA |
| `/inventario-lar` | Kardex LAR (combustible) | inventario-lar/page.tsx | kardex_materiales_cantera |
| `/kardexpromedio` | Kardex valorizado | kardexpromedio/page.tsx | kardex, ingresos/salidas_materiales |
| `/combustible` | Reporte de combustible | combustible/page.tsx | vales_combustible |
| `/proyectos` | Gestión de proyectos | proyectos/page.tsx | proyecto, etapas, sectores, frentes, partidas |
| `/registro-administracion` | Aprobación por administración | registro-administracion/page.tsx | orden_de_compra |
| `/registro-contabilidad` | Aprobación por contabilidad | registro-contabilidad/page.tsx | orden_de_compra |
| `/registro-finanzas` | Aprobación por finanzas | registro-finanzas/page.tsx | orden_de_compra |
| `/registro-gerencia` | Aprobación por gerencia | registro-gerencia/page.tsx | orden_de_compra |
| `/registro-jefe-proyecto` | Aprobación por jefe de proyecto | registro-jefe-proyecto/page.tsx | orden_de_compra |

---

## Páginas Detalladas

### 1. Dashboard (`/dashboard`)

**Descripción**: Panel principal con estadísticas y accesos rápidos.

**Funcionalidades**:
- Resumen de proyectos activos
- Estadísticas de reportes del mes
- Facturas pendientes/completadas
- Guías de remisión generadas
- Botones de acción rápida para crear registros
- Gráficos de actividad (si habilitados)

**APIs consumidas**:
- `GET /dashboard/stats`
- `GET /dashboard/active-projects`
- `GET /dashboard/recent-reports`

**Tablas mostradas**:
- Proyectos activos
- Reportes recientes (últimos 10)
- Facturas del mes
- GRE del mes

---

### 2. Reporte de Viajes (`/reporte-viajes`)

**Descripción**: Registro de viajes de eliminación de material con detalles de conductores y horarios.

**Estructura de datos**:
- **Master** (viajes_eliminacion):
  - Código de reporte (autogenerado)
  - Fecha
  - Proyecto
  - Personal (7 roles): Responsable, Operador, Vigía, Mantero, Controlador, Capataz, Supervisor
  - Maquinaria pesada
  - Comentarios

- **Detail** (detalle_viajes): 10 filas
  - Conductor
  - Placa
  - Número de viajes
  - M³ de tolva

- **DetailDetail** (detalle_horarios): 8 pares por fila
  - Hora inicio
  - Hora salida

**Funcionalidades**:
- Generación automática de código de reporte
- Selector jerárquico de proyectos
- Multi-select de personal por rol
- Tabla editable con 10 filas pre-cargadas
- Exportación a Excel
- Validación de fecha requerida

**APIs consumidas**:
- `GET /proyectos` - Lista de proyectos
- `GET /personal` - Lista de personal
- `POST /viajes-eliminacion` - Crear reporte
- `GET /viajes-eliminacion` - Listar reportes

---

### 3. Reporte de Plantilleros (`/reporte-plantilleros`)

**Descripción**: Registro de actividades diarias del personal.

**Campos principales**:
- Proyecto, Fecha
- Personal (nombre), Cargo
- Sector, Frente
- Hora inicio/fin
- Material, Partida
- Maquinaria (estado, modelo, código)
- Comentarios

**Funcionalidades**:
- Tabla editable multi-fila
- Autocomplete de personal
- Selección de proyecto/sector/frente
- Exportación a Excel

**APIs consumidas**:
- `GET /proyectos` - Proyectos
- `GET /personal` - Personal
- `POST /reportes-plantilleros` - Crear reporte

---

### 4. Reporte de Operadores (`/reporte-operadores`)

**Descripción**: Registro de operación de equipos con horómetros y producción.

**Estructura de datos**:
- **Master** (reportes_operadores):
  - Código de reporte
  - Fecha, Proyecto
  - Operador
  - Equipo/Maquinaria
  - Vigías (hasta 3)
  - Horarios (hasta 3 turnos)
  - Horómetro inicial/final

- **Detail** (detalle_produccion):
  - Frente
  - Material
  - M³
  - Horas trabajadas
  - Viajes

**Funcionalidades**:
- Selector de personal (operador + vigías)
- Selector de equipo/maquinaria
- Cálculo automático de horas según horómetro
- Tabla detail editable
- Exportación a Excel

**APIs consumidas**:
- `GET /proyectos`, `GET /etapas`
- `GET /personal`
- `GET /equipos`, `GET /maquinaria`
- `POST /reportes-operadores`

---

### 5. Programación (`/programacion`)

**Descripción**: Programación de rutas de transporte con entrada manual o carga masiva de Excel.

**Campos de programación**:
- Fecha
- Unidad (camión/placa)
- Proveedor
- Programación (tipo: AFIRMADO, ELIMINACION, etc.)
- Hora partida
- Estado programación
- Punto partida (UBIGEO + dirección)
- Punto llegada (UBIGEO + dirección)
- Peso/Capacidad
- Proyecto

**Funcionalidades**:
- Entrada manual en tabla (guardado en IndexedDB)
- Carga de Excel (parseo automático)
- Sincronización con servidor (batch 100)
- 2 pestañas:
  - **Manual**: Entrada local
  - **Técnica**: Registros sincronizados con servidor
- Selector de UBIGEO (modal con búsqueda)

**APIs consumidas**:
- `POST /programacion` - Crear batch (hasta 100)
- `GET /programacion/tecnica` - Lista programación técnica
- `PATCH /programacion/tecnica/:id` - Actualizar

**Almacenamiento local**: IndexedDB (database: `ProgramacionDB`, store: `manualRows`)

---

### 6. Factura (`/factura`)

**Descripción**: Gestión completa de facturas con cálculos automáticos y detracción.

**Campos principales**:
- Proveedor (autocomplete con RUC)
- Empresa, Centro de Costo (2 niveles)
- Fase de Control, Rubro
- Placa de vehículo
- Tipo de cambio (obtiene de SUNAT)
- **Detracción**:
  - Checkbox aplica/no aplica
  - Porcentaje (%)
  - Monto calculado automáticamente
- Items:
  - Código, Descripción
  - Cantidad, Unidad
  - Precio unitario
- **Cálculos automáticos**:
  - Subtotal = SUM(cantidad × precio)
  - IGV = Subtotal × 0.18
  - Total gravada
  - Si detracción: Total = Total gravada - Monto detracción
- Observaciones
- Adjuntos/Enlaces

**Estados de factura**:
- Sin Procesar
- Pendiente
- Procesando
- Completado
- Fallado

**Funcionalidades**:
- Autocomplete de proveedores
- Búsqueda de RUC
- Cálculo automático de totales
- Cálculo de detracción
- Generación de número de documento automático
- Subida de archivos a Dropbox
- WebSocket para actualizaciones en tiempo real

**APIs consumidas**:
- `GET /facturas`
- `POST /facturas`
- `PUT /facturas/:id`
- `GET /facturas/siguiente-numero?serie=X`
- `GET /facturas/tipo-cambio`
- `POST /facturas/:id/upload`
- `GET /proveedores`
- `GET /centros-costo`

---

### 7. Orden de Compra/Servicio (`/orden-compra-servicio`)

**Descripción**: Creación de órdenes de compra con flujo de aprobaciones multi-rol.

**Estructura de datos**:
- **Información general**:
  - Serie, Número (autogenerado)
  - Fecha de emisión
  - Proveedor
  - Empresa cliente
  - Observaciones

- **Items** (DETALLE_ORDEN_COMPRA):
  - Descripción
  - Cantidad
  - Precio unitario
  - Precio total (calculado)

- **Cálculos**:
  - Subtotal
  - IGV (18%)
  - Total

**Flujo de aprobaciones**:
1. **PENDIENTE** → Usuario crea orden
2. **APROBADO_CONTABILIDAD** → Contador aprueba (`/registro-contabilidad`)
3. **APROBADO_ADMINISTRADOR** → Admin aprueba (`/registro-administracion`)
4. **APROBADO_JPM** → Jefe de proyecto aprueba (`/registro-jefe-proyecto`)
5. **APROBADO_GERENCIA** → Gerente aprueba (`/registro-gerencia`)
6. **PAGADO** → Finanzas marca como pagada (`/registro-finanzas`)

**Funcionalidades**:
- Generación automática de número de orden
- Tabla de items editable
- Subida de documentos adjuntos
- WebSocket para notificaciones en tiempo real
- Filtrado por estado

**APIs consumidas**:
- `GET /ordenes-compra`
- `POST /ordenes-compra`
- `PATCH /ordenes-compra/:id/aprobar-contabilidad`
- `PATCH /ordenes-compra/:id/aprobar-administrador`
- `PATCH /ordenes-compra/:id/aprobar-jefe-proyecto`
- `PATCH /ordenes-compra/:id/transferir`
- `PATCH /ordenes-compra/:id/pagar`
- `POST /ordenes-compra/:id/upload`

---

### 8. Guía de Remisión (`/guia-remision`)

**Descripción**: Creación de guías de remisión electrónicas.

**Campos principales**:
- Número automático (serie-número)
- Proyecto, Etapa, Sector, Frente
- Remitente (documento, denominación, dirección)
- Destinatario (documento, denominación, dirección)
- Items (descripción, unidad, cantidad)
- Peso total
- Motivo de traslado
- Conductor (documento, nombre, apellidos, licencia)

**Funcionalidades**:
- Generación automática de número
- Selector jerárquico de proyecto/etapa/sector/frente
- Tabla de items editable
- Integración con NUBEFACT (backend)

**APIs consumidas**:
- `GET /guias-remision`
- `POST /guias-remision`
- `GET /guias-remision/siguiente-numero`

---

### 9. Kardex Promedio (`/kardexpromedio`)

**Descripción**: Sistema de inventario con método de costo promedio ponderado.

**4 Pestañas**:

1. **Productos**:
   - Catálogo de productos
   - Código, Descripción, Unidad
   - CRUD de productos

2. **Entradas**:
   - Ingresos al inventario
   - Fecha, Cantidad, Costo unitario
   - Cálculo automático de costo total

3. **Salidas**:
   - Egresos del inventario
   - Fecha, Cantidad
   - Costo se toma del promedio actual

4. **Kardex**:
   - Consolidado de movimientos
   - Columnas:
     - Fecha, Tipo Movimiento
     - Ingresos (Cantidad, Costo Unit, Costo Total)
     - Salidas (Cantidad, Costo Unit, Costo Total)
     - Saldo (Cantidad, Valor, Costo Promedio)

**Cálculos automáticos**:
- **Al ingresar material**:
  - Nuevo saldo cantidad = Saldo anterior + Cantidad
  - Nuevo saldo valor = Saldo anterior valor + (Cantidad × Costo unitario)
  - Nuevo costo promedio = Nuevo saldo valor / Nuevo saldo cantidad

- **Al salir material**:
  - Costo unitario = Costo promedio actual
  - Nuevo saldo cantidad = Saldo anterior - Cantidad
  - Nuevo saldo valor = Saldo anterior valor - (Cantidad × Costo promedio)

**APIs consumidas**:
- `GET /items` - Productos
- `POST /kardex/ingresos`
- `POST /kardex/salidas`
- `GET /kardex/consolidado?id_item=X&fecha_inicio=Y&fecha_fin=Z`

---

### 10. Inventario LAR (`/inventario-lar`)

**Descripción**: Kardex de combustible con generación de PDF.

**Funcionalidades**:
- Visualización de kardex de combustible
- Método promedio ponderado
- Generación de PDF con formato LAR
- Filtrado por fechas

**APIs consumidas**:
- `GET /kardex-pdf/generate`

---

### 11. Combustible (`/combustible`)

**Descripción**: Reporte de consumo de combustible.

**Funcionalidades**:
- Tabla de consumo de combustible
- Filtrado por fechas, vehículos
- Generación de PDF

**Tablas relacionadas**:
- `vales_combustible`
- `camiones`
- `maquinarias`
- `tipos_combustible`

---

### 12. Proyectos (`/proyectos`)

**Descripción**: Gestión de proyectos (CRUD).

**Funcionalidades** (limitadas en versión actual):
- Listar proyectos
- Ver jerarquía (etapas, sectores, frentes, partidas)

**APIs consumidas**:
- `GET /proyectos`
- `POST /proyectos` (no implementado completamente)

---

### 13-17. Páginas de Registro (Aprobaciones)

Todas comparten la misma estructura:

#### `/registro-contabilidad`
- Lista órdenes con estado PENDIENTE
- Botón: Aprobar para Contabilidad
- Acción: `PATCH /ordenes-compra/:id/aprobar-contabilidad`

#### `/registro-administracion`
- Lista órdenes con estado APROBADO_CONTABILIDAD
- Botón: Aprobar para Administración
- Acción: `PATCH /ordenes-compra/:id/aprobar-administrador`

#### `/registro-jefe-proyecto`
- Lista órdenes con estado APROBADO_ADMINISTRADOR
- Botón: Aprobar JPM
- Acción: `PATCH /ordenes-compra/:id/aprobar-jefe-proyecto`

#### `/registro-gerencia`
- Lista órdenes con estado APROBADO_JPM
- Botón: Transferir (aprobar gerencia)
- Acción: `PATCH /ordenes-compra/:id/transferir`

#### `/registro-finanzas`
- Lista órdenes con estado APROBADO_GERENCIA
- Botón: Marcar como Pagada
- Acción: `PATCH /ordenes-compra/:id/pagar`

**Funcionalidades comunes**:
- Filtrado por fechas
- Ver detalles de orden (modal)
- WebSocket para actualizaciones en tiempo real
- Histórico de aprobaciones

---

## Navegación

### Menú Lateral (app-sidebar.tsx)

**Secciones**:

1. **Dashboard**
   - Dashboard

2. **Reportes**
   - Reporte Viajes
   - Reporte Plantilleros
   - Reporte Operadores

3. **Programación**
   - Programación
   - Programación Técnica
   - Acarreo

4. **Documentos**
   - Facturas
   - Guías de Remisión
   - Órdenes de Compra/Servicio

5. **Inventario**
   - Kardex Promedio
   - Inventario LAR
   - Combustible

6. **Administración**
   - Proyectos

7. **Aprobaciones**
   - Contabilidad
   - Administración
   - Jefe de Proyecto
   - Gerencia
   - Finanzas

**Total de ítems**: 23

---

## Autenticación y Rutas Protegidas

**Status Actual**: **NO IMPLEMENTADO**

- Todas las rutas son públicas
- No hay middleware de autenticación
- No hay redirección a `/login`
- No hay verificación de roles

**Futuro**: Implementar middleware de Next.js para proteger rutas según roles.

---

## Layouts

### Layout Global (`app/layout.tsx`)

**Componentes incluidos**:
- `<html>` con metadata (título, descripción)
- `<ThemeProvider>` (tema claro/oscuro)
- `<Toaster>` (notificaciones)
- `<SidebarProvider>` (menú lateral)
- `<AppSidebar>` (sidebar principal)
- `<SidebarTrigger>` (botón toggle)

---

## Notas Importantes

1. **Sin autenticación**: Todas las rutas son accesibles sin login
2. **WebSocket**: Actualizaciones en tiempo real en órdenes y facturas
3. **IndexedDB**: Almacenamiento local para programación manual
4. **Exportación Excel**: Disponible en reportes
5. **Generación PDF**: Disponible en kardex y combustible
6. **Cálculos automáticos**: IGV, detracción, totales en facturas y órdenes

---

**Última actualización**: 2025-12-18
