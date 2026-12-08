# BASE_UNIVERSITARIA
# Base de Datos `lake_datos` (SQL Server)

Este repositorio contiene la estructura y lógica de negocio de la base de datos **`lake_datos`**, diseñada bajo una arquitectura de **Data Lake / Data Warehouse por capas** para la ingesta, validación, transformación, consolidación y publicación de datos de matrículas estudiantiles para Business Intelligence (BI).

---

## 🏗️ Arquitectura de Esquemas

La base de datos está organizada en **6 esquemas funcionales** que representan el flujo de vida del dato (ETL/ELT) y su gobierno:

| Esquema | Nombre / Rol | Descripción |
| :--- | :--- | :--- |
| **`raw`** | *Capa Cruda (Landing)* | Almacena los datos tal como llegan de los archivos de origen, sin tipado estricto. |
| **`val`** | *Capa de Validación* | Contiene los registros que superaron reglas de calidad y tipado, así como el log de registros rechazados. |
| **`trf`** | *Capa de Transformación* | Alberga las tablas de dimensiones maestras (Modelo Estrella) normalizadas. |
| **`con`** | *Capa de Consolidación* | Contiene las tablas de hechos (`Fact Tables`) con integridad referencial y lógica de consolidación. |
| **`pub`** | *Capa de Publicación* | Expone vistas optimizadas y desnormalizadas listas para ser consumidas por herramientas de BI (Power BI, Tableau, etc.). |
| **`ctl`** | *Gobierno y Control* | Gestiona la auditoría de cargas por lotes, aprobación manual, ajustes sobre hechos y bitácora de eventos. |

---

## 📊 Diccionario de Objetos

### 1. Esquema `raw` (Ingesta)
* **`raw.matriculas`**: Tabla de aterrizaje inicial. Recibe todos los campos en formato texto (`nvarchar`) junto con metadatos de trazabilidad (`lote_id`, `archivo_origen`, `numero_fila`, `fecha_carga`).

### 2. Esquema `val` (Calidad de Datos)
* **`val.matriculas_validado`**: Registros limpios y tipados (`date`, `decimal(12,2)`).
  * *Restricciones (`CHECK`)*: `valor >= 0` y `estado` en (`inscrito`, `admitido`, `matriculado`, `cancelado`).
  * Incluye la bandera `consolidado` (`bit`) para evitar reprocesamientos.
* **`val.registros_rechazados`**: Almacena las filas que fallaron en la validación, guardando el `motivo` del rechazo y la trama original en la columna `datos`.

### 3. Esquema `trf` (Dimensiones)
Tablas dimensionales con claves subrogadas (`IDENTITY`) y restricciones `UNIQUE` en sus atributos naturales:
* **`trf.dim_fecha`**: Dimensión de tiempo (`id_fecha`, `fecha`, `anio`, `mes`, `dia`, `trimestre`, `nombre_mes`).
* **`trf.dim_sede`**: Catálogo único de sedes (`id_sede`, `sede`).
* **`trf.dim_programa`**: Catálogo único de programas académicos (`id_programa`, `programa`).
* **`trf.dim_estado`**: Catálogo de estados de matrícula (`id_estado`, `estado`).

### 4. Esquema `con` (Hechos)
* **`con.hechos_matriculas`**: Tabla central de hechos del modelo estrella.
  * *Relaciones (`FK`)*: Conecta con `dim_fecha`, `dim_sede`, `dim_programa`, `dim_estado` y `ctl.control_cargas` (`lote_id`).
  * *Métricas*: `valor` (`decimal(12,2)`, con restricción `>= 0`).
  * *Granularidad*: Un registro por estudiante, fecha y lote.

### 5. Esquema `pub` (Vistas de Consumo BI)
* **`pub.vw_matriculas_bi`**: Vista general que une `con.hechos_matriculas` con todas las dimensiones de `trf` para análisis histórico completo.
* **`pub.vw_matriculas_taller_bi`**: Vista filtrada específicamente para los lotes cuyo identificador cumple con el patrón `OFICIAL-2026-%`, incluyendo `id_hecho` y `lote_id`.

### 6. Esquema `ctl` (Auditoría y Control)
* **`ctl.control_cargas`**: Cabecera de control de lotes (`lote_id` como PK). Registra el hash SHA-256 del archivo (`hash_archivo`), conteo de filas válidas/rechazadas, estado del proceso (`cargado`, `consolidado`) y flujo de aprobación (`pendiente`, `aprobado`, `rechazado`).
* **`ctl.ajustes_manuales`**: Historial de auditoría para modificaciones posteriores de valores en `con.hechos_matriculas` (`valor_anterior`, `valor_nuevo`, `motivo`, `usuario`, `fecha`).
* **`ctl.log_eventos`**: Bitácora transversal del sistema que registra hitos importantes (ej. `consolidacion`, `ajuste_manual`).

---

## ⚙️ Procedimientos Almacenados (Lógica de Negocio)

### `[con].[sp_consolidar_hechos]`
Transfiere los datos validados hacia la tabla de hechos bajo estrictas reglas transaccionales (`XACT_ABORT ON`).
* **Parámetro**: `@lote_id varchar(50)`
* **Reglas y Validaciones**:
  1. **Aprobación obligatoria**: Verifica que el lote tenga `estado_aprobacion = 'aprobado'` en `ctl.control_cargas` (Error `51020`).
  2. **Control de duplicados**: Impide la consolidación si existen múltiples registros para el mismo `estudiante_id` y `fecha` dentro del mismo lote (Error `51021`).
  3. **Idempotencia**: Inserta únicamente registros con `consolidado = 0` que no existan previamente en `con.hechos_matriculas`.
  4. **Actualización de estado**: Marca los registros en `val.matriculas_validado` con `consolidado = 1`, actualiza el lote a `'consolidado'` y registra el evento en `ctl.log_eventos`.

### `[ctl].[sp_registrar_ajuste]`
Permite corregir el valor monetario de un hecho ya consolidado garantizando trazabilidad completa y bloqueo pesimista (`UPDLOCK, HOLDLOCK`).
* **Parámetros**:
  * `@hecho_id int`
  * `@valor_nuevo decimal(12,2)`
  * `@motivo nvarchar(400)`
  * `@usuario varchar(100)`
* **Reglas y Validaciones**:
  1. Valida que `@valor_nuevo` no sea nulo ni negativo (Error `51030`).
  2. Verifica la existencia del registro en `con.hechos_matriculas` (Error `51031`).
  3. Si el valor nuevo difiere del anterior, guarda la foto en `ctl.ajustes_manuales`, actualiza `con.hechos_matriculas` y registra la acción en `ctl.log_eventos`.

---

## 🔄 Flujo de Procesamiento (Pipeline)

```text
[Archivo Origen] 
       │
       ▼
  (raw.matriculas) ──► Registro de lote en (ctl.control_cargas)
       │
       ├──► Filas con error ──► (val.registros_rechazados)
       │
       ▼
  (val.matriculas_validado)
       │
       ▼  [Aprobación manual en ctl.control_cargas: estado_aprobacion = 'aprobado']
       │
  EXEC con.sp_consolidar_hechos @lote_id
       │
       ▼
  (con.hechos_matriculas) ◄──► Dimensiones (trf.dim_*)
       │
       ├──► Ajustes posteriores ──► EXEC ctl.sp_registrar_ajuste
       │
       ▼
  (pub.vw_matriculas_bi / pub.vw_matriculas_taller_bi) ──► [Herramientas BI]
```

---

## 🚀 Requisitos y Despliegue

1. **Motor de Base de Datos**: Microsoft SQL Server 2016 o superior (requiere soporte para `THROW`, `datetime2` y `sysdatetime()`).
2. **Orden de ejecución**: El script proporcionado es autocontenido y crea en orden:
   1. Esquemas (`con`, `ctl`, `pub`, `raw`, `trf`, `val`).
   2. Tablas dimensionales, de hechos, de control y de etapas ETL.
   3. Vistas de publicación (`pub`).
   4. Restricciones (`DEFAULT`, `FOREIGN KEY`, `CHECK`).
   5. Procedimientos almacenados (`con.sp_consolidar_hechos` y `ctl.sp_registrar_ajuste`).
