# Base de Datos - Esquema Completo

## Información General

- **Motor**: MySQL 8.0+
- **ORM**: Prisma 6.19.0
- **Total de tablas**: 128 modelos
- **Schemas**: 3 bases de datos diferentes

### Conexiones

```
DATABASE_URL = ayala2025              # Principal (GRE, Facturas, Proyectos)
DATABASE_URL_SECOND = fuel_kardex_system   # Kardex de combustible
DATABASE_URL_THIRD = inventariosayala2025  # Inventarios
```

---

## Estructura Jerárquica de Proyectos

### Nivel 1-5: Proyectos Principales

```
proyecto (tabla raíz)
├── etapas
│   ├── sector
│   │   ├── frente
│   │   │   └── partida
│   │   └── guia_remision (FK)
│   └── reportes_operadores (FK)
├── subproyectos
│   ├── sub_etapas
│   │   ├── subsector
│   │   │   ├── subfrente
│   │   │   │   └── subpartida
│   │   │   └── guia_remision (FK)
│   │   └── guia_remision (FK)
│   └── guia_remision (FK)
├── asignaciones_personal
├── facturas
├── reportes_operadores
├── reportes_plantilleros
└── viajes_eliminacion
```

### Tabla: `proyecto`

**Campos principales:**
- `id_proyecto` (PK, INT, AUTO_INCREMENT)
- `nombre` VARCHAR(255)
- `descripcion` TEXT
- `cliente` INT (FK → empresas_2025.codigo)
- `ubicacion` VARCHAR(255)
- `fecha_inicio` DATE
- `fecha_fin` DATE
- `estado` ENUM('activo', 'inactivo')
- `created_at` DATETIME
- `updated_at` DATETIME
- `activo` BOOLEAN
- `orden` INT

**Relaciones:**
- `etapas[]` - Etapas del proyecto
- `subproyectos[]` - Subproyectos independientes
- `asignaciones_personal[]` - Personal asignado
- `reportes_operadores[]` - Reportes de producción
- `reportes_plantilleros[]` - Reportes de personal
- `viajes_eliminacion[]` - Viajes de eliminación
- `facturas[]` - Facturas del proyecto

### Tabla: `etapas`

**Campos:**
- `id_etapa` (PK, INT, AUTO_INCREMENT)
- `id_proyecto` INT (FK → proyecto)
- `nombre` VARCHAR(255)
- `descripcion` TEXT
- `fecha_inicio` DATE
- `fecha_fin` DATE
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME
- `orden` INT

**Relaciones:**
- `sectores[]`
- `reportes_operadores[]`
- `guia_remision[]`

### Tabla: `sector`

**Campos:**
- `id_sector` (PK, INT, AUTO_INCREMENT)
- `id_etapa` INT (FK → etapas)
- `nombre` VARCHAR(255)
- `descripcion` TEXT
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME
- `orden` INT

**Relaciones:**
- `frentes[]`
- `guia_remision[]`

### Tabla: `frente`

**Campos:**
- `id_frente` (PK, INT, AUTO_INCREMENT)
- `id_sector` INT (FK → sector)
- `nombre` VARCHAR(255)
- `descripcion` TEXT
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME
- `orden` INT

**Relaciones:**
- `partidas[]`

### Tabla: `partida`

**Campos:**
- `id_partida` (PK, INT, AUTO_INCREMENT)
- `id_frente` INT (FK → frente)
- `nombre` VARCHAR(255)
- `descripcion` TEXT
- `unidad` VARCHAR(50)
- `precio_unitario` DECIMAL(10, 2)
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME
- `orden` INT

---

## Subproyectos (Estructura Paralela)

### Tabla: `subproyectos`

**Campos:**
- `id_subproyecto` (PK, INT, AUTO_INCREMENT)
- `id_proyecto` INT (FK → proyecto)
- `nombre` VARCHAR(255)
- `descripcion` TEXT
- `fecha_inicio` DATE
- `fecha_fin` DATE
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME
- `orden` INT

**Relaciones:**
- `sub_etapas[]`
- `guia_remision[]`
- `programacion_tecnica[]`

### Jerarquía Completa de Subproyectos

```
subproyectos → sub_etapas → subsector → subfrente → subpartida
```

Misma estructura que proyectos principales pero con prefijo "sub".

---

## Guías de Remisión Electrónica (GRE)

### Tabla: `guia_remision`

**Campos principales:**

**Identificación:**
- `id_guia` (PK, INT, AUTO_INCREMENT)
- `tipo_de_comprobante` INT (7=Remitente, 8=Transportista)
- `operacion` VARCHAR(50) ('generar_guia', 'consultar_guia', 'anular_guia')
- `serie` VARCHAR(4) (T001=Remitente, V001=Transportista)
- `numero` INT
- `estado_gre` VARCHAR(20) (NULL, PENDIENTE, PROCESANDO, COMPLETADO, FALLIDO)

**Fechas:**
- `fecha_emision` DATE
- `fecha_inicio_traslado` DATE

**Remitente:**
- `remitente_documento_tipo` INT (1=DNI, 6=RUC)
- `remitente_documento_numero` VARCHAR(20)
- `remitente_denominacion` VARCHAR(255)
- `remitente_direccion` VARCHAR(255)
- `remitente_ubigeo` VARCHAR(6)

**Transportista:**
- `transportista_documento_tipo` INT
- `transportista_documento_numero` VARCHAR(20)
- `transportista_denominacion` VARCHAR(255)
- `transportista_placa` VARCHAR(10)

**Conductor:**
- `conductor_documento_tipo` INT
- `conductor_documento_numero` VARCHAR(20) (UNIQUE)
- `conductor_nombre` VARCHAR(100)
- `conductor_apellidos` VARCHAR(100)
- `conductor_numero_licencia` VARCHAR(20)
- `conductor_direccion` VARCHAR(255)

**Destinatario:**
- `destinatario_documento_tipo` INT
- `destinatario_documento_numero` VARCHAR(20)
- `destinatario_denominacion` VARCHAR(255)
- `destinatario_direccion` VARCHAR(255)
- `destinatario_ubigeo` VARCHAR(6)

**Traslado:**
- `motivo_de_traslado` VARCHAR(100)
- `numero_de_bultos` INT
- `peso_total` DECIMAL(10, 2)
- `unidad_peso` VARCHAR(10) (KG, TN)
- `tipo_de_transporte` VARCHAR(2) (01=Público, 02=Privado)
- `tuc_vehiculo_principal` VARCHAR(20)

**Ubicaciones:**
- `punto_partida_ubigeo` VARCHAR(6)
- `punto_partida_direccion` VARCHAR(255)
- `punto_llegada_ubigeo` VARCHAR(6)
- `punto_llegada_direccion` VARCHAR(255)

**Documentos de SUNAT:**
- `enlace_pdf` VARCHAR(500)
- `enlace_xml` VARCHAR(500)
- `enlace_cdr` VARCHAR(500)

**Respuesta de NUBEFACT:**
- `aceptada_por_sunat` BOOLEAN
- `descripcion_sunat` TEXT
- `pdf_base64` LONGTEXT
- `numero_atencion` VARCHAR(50)

**Relaciones:**
- `items[]` - Líneas de la guía
- `documento_relacionado[]` - Documentos adjuntos
- `vehiculos_secundarios[]` - Vehículos adicionales
- `conductores_secundarios[]` - Conductores adicionales
- `proyecto` (FK opcional)
- `etapas`, `sector`, `subproyectos` (FK opcionales)

### Tabla: `items` (Líneas de Guía)

**Campos:**
- `id_item` (PK, INT, AUTO_INCREMENT)
- `id_guia` INT (FK → guia_remision)
- `descripcion` VARCHAR(255)
- `unidad` VARCHAR(10) (M3, KG, UND, etc.)
- `cantidad` DECIMAL(10, 2)
- `codigo_producto` VARCHAR(50)
- `peso_unitario` DECIMAL(10, 2)
- `peso_total` DECIMAL(10, 2)

---

## Facturas y Comprobantes

### Tabla: `factura`

**Campos principales:**

**Identificación:**
- `id_factura` (PK, INT, AUTO_INCREMENT)
- `numero_factura` VARCHAR(50) (UNIQUE)
- `tipo_de_comprobante` INT (1=Factura, 2=Boleta, 3=NC, 4=ND)
- `serie` VARCHAR(4)
- `numero` INT

**Proveedor y Cliente:**
- `id_proveedor` INT (FK → proveedores)
- `ruc_proveedor` VARCHAR(11)
- `razon_social_proveedor` VARCHAR(255)

**Fechas:**
- `fecha_factura` DATE
- `fecha_vencimiento` DATE
- `fecha_registro` DATETIME

**Montos:**
- `subtotal` DECIMAL(10, 2)
- `iva` DECIMAL(10, 2)
- `total` DECIMAL(10, 2)
- `monto_detraccion` DECIMAL(10, 2)
- `porcentaje_detraccion` DECIMAL(5, 2)

**Combustible:**
- `galones_facturados` DECIMAL(10, 2)
- `galones_utilizados` DECIMAL(10, 2)
- `precio_galon` DECIMAL(10, 2)

**Estado y Control:**
- `estado` VARCHAR(20) (PENDIENTE, PROCESADA, PAGADA, CANCELADA)
- `estado_factura` VARCHAR(20) (NULL, PENDIENTE, PROCESANDO, COMPLETADO, FALLIDO)

**Proyecto y Centro de Costos:**
- `id_proyecto` INT (FK → proyecto)
- `centro_costo` VARCHAR(100)
- `id_centro_costo` INT (FK → centros_de_costos_2025)

**Documentos:**
- `ruta_imagen_factura` VARCHAR(500)
- `enlace_pdf` VARCHAR(500)
- `enlace_xml` VARCHAR(500)
- `enlace_cdr` VARCHAR(500)

**Observaciones:**
- `observaciones` TEXT
- `descripcion` TEXT

**Relaciones:**
- `proveedores` (FK)
- `ordenes_compra` (FK opcional)
- `centros_de_costos_2025` (FK)
- `proyecto` (FK opcional)
- `vales_combustible[]`

---

## Personal y Asignaciones

### Tabla: `personal`

**Campos:**
- `id_personal` (PK, INT, AUTO_INCREMENT)
- `nombres` VARCHAR(100)
- `apellidos` VARCHAR(100)
- `dni` VARCHAR(8) (UNIQUE)
- `telefono` VARCHAR(20)
- `correo` VARCHAR(100)
- `fecha_ingreso` DATE
- `activo` BOOLEAN
- `observaciones` TEXT
- `created_at` DATETIME
- `updated_at` DATETIME

**Roles Contextuales** (deducibles según dónde aparece):
- `reportes_operadores.id_operador` → Operador
- `reportes_operadores.id_vigia1/2/3` → Vigía
- `viajes_eliminacion.id_responsable` → Responsable
- `viajes_eliminacion.id_operador` → Operador
- `viajes_eliminacion.id_mantero` → Mantero
- `viajes_eliminacion.id_controlador` → Controlador
- `viajes_eliminacion.id_capataz` → Capataz
- `viajes_eliminacion.id_supervisor` → Supervisor

### Tabla: `asignaciones_personal`

**Campos:**
- `id_asignacion` (PK, INT, AUTO_INCREMENT)
- `id_personal` INT (FK → personal)
- `id_proyecto` INT (FK → proyecto)
- `fecha_inicio` DATE
- `fecha_fin` DATE
- `cargo` VARCHAR(100)
- `activo` BOOLEAN

---

## Reportes de Producción

### Tabla: `reportes_operadores`

**Campos principales:**

**Identificación:**
- `id_reporte` (PK, INT, AUTO_INCREMENT)
- `codigo_reporte` VARCHAR(50) (UNIQUE)
- `fecha` DATE

**Proyecto y Etapa:**
- `id_proyecto` INT (FK → proyecto)
- `id_etapa` INT (FK → etapas)

**Personal:**
- `id_operador` INT (FK → personal)
- `id_vigia1` INT (FK → personal)
- `id_vigia2` INT (FK → personal)
- `id_vigia3` INT (FK → personal)

**Horarios:**
- `horario1` VARCHAR(50)
- `horario2` VARCHAR(50)
- `horario3` VARCHAR(50)

**Horómetros:**
- `horometro_inicial` DECIMAL(10, 2)
- `horometro_final` DECIMAL(10, 2)

**Equipo:**
- `id_equipo` INT (FK → equipos)
- `id_maquinaria` INT (FK → maquinarias)

**Control:**
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME

**Relaciones:**
- `detalle_produccion[]` - Líneas de producción (frente, material, m3, horas, viajes)

### Tabla: `detalle_produccion`

**Campos:**
- `id_detalle` (PK, INT, AUTO_INCREMENT)
- `id_reporte` INT (FK → reportes_operadores)
- `frente` VARCHAR(100)
- `material` VARCHAR(100)
- `m3` DECIMAL(10, 2)
- `horas_trabajadas` DECIMAL(5, 2)
- `viajes` INT
- `observaciones` TEXT

### Tabla: `viajes_eliminacion`

**Campos principales:**

**Identificación:**
- `id_viaje` (PK, INT, AUTO_INCREMENT)
- `codigo_reporte` VARCHAR(50) (UNIQUE)
- `fecha` DATE

**Proyecto:**
- `id_proyecto` INT (FK → proyecto)

**Personal (7 roles diferentes):**
- `id_responsable` INT (FK → personal)
- `id_operador` INT (FK → personal)
- `id_vigia` INT (FK → personal)
- `id_mantero` INT (FK → personal)
- `id_controlador` INT (FK → personal)
- `id_capataz` INT (FK → personal)
- `id_supervisor` INT (FK → personal)

**Detalles:**
- `maquinaria_pesada` VARCHAR(255)
- `comentarios` TEXT
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME

**Relaciones:**
- `detalle_viajes[]` - Líneas de viajes (conductor, placa, viajes, m3_tolva)
- `detalle_horarios[]` - Horarios (hora_inicio, hora_salida)

---

## Órdenes de Compra y Proveedores

### Tabla: `orden_de_compra`

**Campos:**
- `id_orden` (PK, INT, AUTO_INCREMENT)
- `numero` VARCHAR(50) (UNIQUE)
- `fecha_emision` DATE
- `id_proveedor` INT (FK → proveedores)
- `monto_total` DECIMAL(10, 2)
- `estado` VARCHAR(20) (pendiente, aprobada, entregada, cancelada)
- `observaciones` TEXT
- `created_at` DATETIME
- `updated_at` DATETIME

**Relaciones:**
- `DETALLE_ORDEN_COMPRA[]` - Líneas de la orden

### Tabla: `DETALLE_ORDEN_COMPRA`

**Campos:**
- `id_detalle` (PK, INT, AUTO_INCREMENT)
- `id_orden` INT (FK → orden_de_compra)
- `descripcion` VARCHAR(255)
- `cantidad` DECIMAL(10, 2)
- `unidad` VARCHAR(20)
- `precio_unitario` DECIMAL(10, 2)
- `precio_total` DECIMAL(10, 2)

### Tabla: `proveedores2025`

**Campos:**
- `id_proveedor` (PK, INT, AUTO_INCREMENT)
- `nombre` VARCHAR(255)
- `nit` VARCHAR(20) (UNIQUE)
- `direccion` VARCHAR(255)
- `telefono` VARCHAR(20)
- `email` VARCHAR(100)
- `activo` BOOLEAN

---

## Combustible y Vales

### Tabla: `vales_combustible`

**Campos:**

**Identificación:**
- `id_vale` (PK, INT, AUTO_INCREMENT)
- `numero_vale` VARCHAR(50) (UNIQUE)

**Factura:**
- `id_factura` INT (FK → factura)

**Vehículo:**
- `id_camion` INT (FK → camiones)
- `id_maquinaria` INT (FK → maquinarias)

**Personal:**
- `id_chofer` INT (FK → choferes)

**Tipo:**
- `id_tipo_combustible` INT (FK → tipos_combustible)
- `id_tipo_vale` INT (FK → tipo_abastecimiento)

**Fecha y Hora:**
- `fecha_abastecimiento` DATE
- `hora_abastecimiento` TIME
- `fecha_registro` DATETIME

**Cantidades:**
- `cantidad_galones` DECIMAL(10, 2)
- `precio_galon` DECIMAL(10, 2)
- `total_vale` DECIMAL(10, 2)

**Kilometraje/Horas:**
- `kilometraje_actual` DECIMAL(10, 2)
- `horas_trabajadas` DECIMAL(10, 2)

**Documentos:**
- `imagen_vale` VARCHAR(500)
- `observaciones` TEXT

### Tabla: `tipos_combustible`

**Campos:**
- `id_tipo_combustible` (PK, INT, AUTO_INCREMENT)
- `nombre` VARCHAR(50) (Diesel, Gasolina 84, Gasolina 90, etc.)
- `descripcion` TEXT
- `activo` BOOLEAN

---

## Maquinarias y Equipos

### Tabla: `maquinarias`

**Campos:**

**Identificación:**
- `id_maquinaria` (PK, INT, AUTO_INCREMENT)
- `codigo` VARCHAR(50) (UNIQUE)
- `marca` VARCHAR(100)
- `modelo` VARCHAR(100)
- `año` INT

**Combustible:**
- `capacidad_tanque` DECIMAL(10, 2)
- `id_tipo_combustible` INT (FK → tipos_combustible)

**Operador:**
- `id_operador` INT (FK → operadores)

**Control:**
- `autorizacion` VARCHAR(255)
- `activo` BOOLEAN
- `fecha_registro` DATETIME

### Tabla: `equipos` (Catálogo de Servicios)

**Campos:**
- `id_equipo` (PK, INT, AUTO_INCREMENT)
- `tipo_equipo` VARCHAR(50) (ENUM)
- `marca` VARCHAR(100)
- `modelo` VARCHAR(100)
- `placa` VARCHAR(20)
- `descripcion` TEXT
- `unidad` VARCHAR(20)
- `precio_referencial` DECIMAL(10, 2)
- `activo` BOOLEAN
- `created_at` DATETIME
- `updated_at` DATETIME

**Tipos de equipos disponibles:**
```
EXCAVADORA
CARGADOR
MINICARGADOR
MOTONIVELADORA
PAVIMENTADORA
RODILLO
VIBROAPRISIONADOR
FLETE_TRANSPORTE
COMPRESOR
GRUA
PLATAFORMA_ELEVADORA
SERVICIO_PERSONAL
SERVICIO_ESPECIALIZADO
HERRAMIENTA_MANUAL
EQUIPO_TOPOGRAFIA
```

### Tabla: `camiones`

**Campos:**
- `id_camion` (PK, INT, AUTO_INCREMENT)
- `placa` VARCHAR(10) (UNIQUE)
- `marca` VARCHAR(100)
- `modelo` VARCHAR(100)
- `año` INT
- `capacidad_tanque` DECIMAL(10, 2)
- `id_tipo_combustible_preferido` INT (FK → tipos_combustible)
- `dni` VARCHAR(8)
- `nombre_chofer` VARCHAR(100)
- `apellido_chofer` VARCHAR(100)
- `numero_licencia` VARCHAR(20)
- `empresa` VARCHAR(255)
- `tipo` VARCHAR(50) (enum)
- `activo` BOOLEAN
- `fecha_registro` DATETIME

---

## Programación Técnica

### Tabla: `programacion_tecnica`

**Campos principales:**

**Identificación:**
- `id_prog_tecnica` (PK, INT, AUTO_INCREMENT)
- `identificador_unico` VARCHAR(100) (UNIQUE)

**Proyecto:**
- `id_proyecto` INT (FK → proyecto)
- `id_subproyecto` INT (FK → subproyectos)

**GRE Pre-carga:**
- `guia_serie` VARCHAR(4)
- `guia_numero` INT
- `guia_operacion` VARCHAR(50)

**Cliente:**
- `cliente_documento_tipo` INT
- `cliente_documento_numero` VARCHAR(20)
- `cliente_denominacion` VARCHAR(255)

**Transportista:**
- `transportista_documento_tipo` INT
- `transportista_documento_numero` VARCHAR(20)
- `transportista_denominacion` VARCHAR(255)

**Conductor:**
- `conductor_documento_tipo` INT
- `conductor_documento_numero` VARCHAR(20)
- `conductor_nombre` VARCHAR(100)
- `conductor_apellidos` VARCHAR(100)
- `conductor_numero_licencia` VARCHAR(20)

**Ubicaciones:**
- `punto_partida_ubigeo` VARCHAR(6)
- `punto_partida_direccion` VARCHAR(255)
- `punto_llegada_ubigeo` VARCHAR(6)
- `punto_llegada_direccion` VARCHAR(255)

**Detalles:**
- `m3` VARCHAR(50)
- `estado` VARCHAR(50)
- `fecha_registro` DATETIME

---

## Empresas y Clientes

### Tabla: `empresas_2025`

**Campos:**
- `codigo` (PK, INT, AUTO_INCREMENT)
- `razon_social` VARCHAR(255)
- `nro_documento` VARCHAR(20)
- `tipo` VARCHAR(50) (cliente, proveedor, transportista)
- `direccion` VARCHAR(255)
- `activo` BOOLEAN

### Tabla: `clientes2025`

**Campos:**
- `id` (PK, INT, AUTO_INCREMENT)
- `nombre` VARCHAR(255)
- `ruc` VARCHAR(11)
- `direccion` VARCHAR(255)
- `direccion_compra` VARCHAR(255)
- `estado_contabilidad` VARCHAR(50)
- `estado_tesoreria` VARCHAR(50)
- `datos_facturacion` TEXT

---

## Centros de Costos y Contabilidad

### Tabla: `centros_de_costos_2025`

**Campos:**
- `id_centro_costo` (PK, INT, AUTO_INCREMENT)
- `codigo` VARCHAR(50) (UNIQUE)
- `nombre` VARCHAR(255)
- `descripcion` TEXT
- `tipo` VARCHAR(50)
- `activo` BOOLEAN

---

## Sistema de Seguridad

### Tabla: `sec_users`

**Campos:**
- `login` (PK, VARCHAR(50))
- `pswd` VARCHAR(255) (hash)
- `name` VARCHAR(255)
- `email` VARCHAR(100)
- `active` VARCHAR(1) (Y/N)
- `role` VARCHAR(50)
- `phone` VARCHAR(20)
- `picture` VARCHAR(500)
- `priv_admin` VARCHAR(1) (Y/N)
- `mfa` VARCHAR(500)
- `activation_code` VARCHAR(100)
- `pswd_last_updated` DATETIME
- `mfa_last_updated` DATETIME

### Tabla: `sec_users_apps`

**Campos:**
- `login` VARCHAR(50) (PK, FK → sec_users)
- `app_name` VARCHAR(50) (PK, FK → sec_apps)
- `priv_access` VARCHAR(1) (Y/N)
- `priv_insert` VARCHAR(1) (Y/N)
- `priv_delete` VARCHAR(1) (Y/N)
- `priv_update` VARCHAR(1) (Y/N)
- `priv_export` VARCHAR(1) (Y/N)
- `priv_print` VARCHAR(1) (Y/N)

### Tabla: `sec_apps`

**Campos:**
- `app_name` (PK, VARCHAR(50))
- `app_type` VARCHAR(50)
- `description` TEXT

---

## Notificaciones

### Tabla: `notif_notifications`

**Campos:**
- `id_notification` (PK, INT, AUTO_INCREMENT)
- `title` VARCHAR(255)
- `message` TEXT
- `type` VARCHAR(50) (info, warning, error, success)
- `created_at` DATETIME
- `read_at` DATETIME

### Tabla: `notif_inbox`

**Campos:**
- `id_inbox` (PK, INT, AUTO_INCREMENT)
- `id_notification` INT (FK → notif_notifications)
- `login` VARCHAR(50) (FK → sec_users)
- `read` BOOLEAN
- `archived` BOOLEAN

---

## Kardex e Inventario

### Tabla: `kardex_materiales_cantera`

**Campos:**
- `id_kardex` (PK, INT, AUTO_INCREMENT)
- `id_item` INT (FK → listado_items_2025)
- `fecha` DATE
- `tipo_movimiento` VARCHAR(50) (INGRESO, SALIDA)
- `cantidad` DECIMAL(10, 2)
- `costo_unitario` DECIMAL(10, 2)
- `costo_total` DECIMAL(10, 2)
- `saldo_cantidad` DECIMAL(10, 2)
- `saldo_valor` DECIMAL(10, 2)
- `observaciones` TEXT

### Tabla: `listado_items_2025`

**Campos:**
- `id_item` (PK, INT, AUTO_INCREMENT)
- `codigo` VARCHAR(50) (UNIQUE)
- `descripcion` VARCHAR(255)
- `unidad` VARCHAR(20)
- `categoria` VARCHAR(100)
- `subcategoria` VARCHAR(100)
- `activo` BOOLEAN

---

## Otras Tablas Importantes

### Documentos Relacionados (GRE)

**Tabla:** `documento_relacionado`
- `id_documento_relacionado` (PK)
- `id_guia` INT (FK → guia_remision)
- `tipo_documento` VARCHAR(10)
- `serie_documento` VARCHAR(10)
- `numero_documento` VARCHAR(20)

### Vehículos y Conductores Secundarios (GRE)

**Tabla:** `vehiculos_secundarios`
- `id_vehiculo_secundario` (PK)
- `id_guia` INT (FK → guia_remision)
- `placa` VARCHAR(10)

**Tabla:** `conductores_secundarios`
- `id_conductor_secundario` (PK)
- `id_guia` INT (FK → guia_remision)
- `documento_tipo` INT
- `documento_numero` VARCHAR(20)
- `nombre` VARCHAR(100)
- `apellidos` VARCHAR(100)
- `numero_licencia` VARCHAR(20)

---

## Resumen de Tablas por Categoría

### Proyectos y Estructura (10 tablas)
- proyecto, etapas, sector, frente, partida
- subproyectos, sub_etapas, subsector, subfrente, subpartida

### Personal (2 tablas)
- personal, asignaciones_personal

### GRE y Documentos (5 tablas)
- guia_remision, items, documento_relacionado
- vehiculos_secundarios, conductores_secundarios

### Facturas y Comprobantes (5 tablas)
- factura, factura_general, factura_general_camion
- factura_general_gasolina, factura_general_reservacombustible

### Órdenes (5 tablas)
- orden_de_compra, DETALLE_ORDEN_COMPRA
- ordenes_compra, orden_compra
- ordenes_trabajo2025

### Proveedores (3 tablas)
- proveedores2025, proveedor, nombres_proveedores

### Combustible (10 tablas)
- vales_combustible, vale_combustible, vale_combustible_camion
- vale_combustible_gasolina, vale_combustible_reservacombustible
- tipos_combustible, tipo_abastecimiento
- factura (relacionada), cisterna

### Maquinarias y Equipos (5 tablas)
- maquinarias, operadores, equipos, tipo_equipo
- equipo

### Camiones y Transporte (3 tablas)
- camiones, choferes, acarreo

### Reportes (5 tablas)
- reportes_operadores, detalle_produccion
- reportes_plantilleros, viajes_eliminacion
- detalle_viajes, detalle_horarios

### Programación (4 tablas)
- programacion_tecnica, programacion_tecnica_old
- old_programacion, programaciones_2025

### Empresas y Clientes (3 tablas)
- empresas_2025, clientes2025, nombres_proyecto

### Centros de Costo (4 tablas)
- centros_de_costos_2025, condicion_pago
- almacenes, obras

### Seguridad (7 tablas)
- sec_users, sec_users_apps, sec_apps, sec_settings
- gensec_users, gensec_groups, gensec_groups_apps, gensec_users_groups

### Notificaciones (5 tablas)
- notif_notifications, notif_inbox, notif_pref
- notif_profiles, notif_tags, notif_user_tags

### Kardex e Inventario (10 tablas)
- kardex_materiales_cantera, kardexpromedio
- ingresos_materiales, salidas_materiales
- ingresos_produccion, salidas_produccion
- listado_items_2025, items

### Otras (20+ tablas)
- detalles, ruteo, tipo_contrato
- tipo_movimiento_logistica_2025, estado_operaciones
- mantenimiento, recursos, productores
- canteras_2025, botaderos_2025
- cabecera_guia_remision, codigo_valorizacion
- informacion_adicional, validaciones, validacion
- almacenes_log, vale_codigo_sequence
- vales_salida, historico_2024_2025
- registro_produccion_2025

---

**Total: 128 tablas**
